---
layout: page-toc
title: "CCNP - QoS Nâng Cao: MQC, Hàng Đợi, Shaping, MPLS QoS, DS-TE"
permalink: /writeups/ccnp/qos-nang-cao/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Học [QoS và HA](/writeups/ccnp/qos-ha/) trước.

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

Mọi cấu hình QoS trên Cisco đi theo ba câu: **traffic nào** (class map), **làm gì với nó** (policy map), **ở đâu** (service policy, chiều vào hay ra). Bộ khung đó gọi là MQC.

## 1. MQC

[![Ba bước của MQC](/assets/img/diagrams/qos-mqc-steps.svg)](/assets/img/diagrams/qos-mqc-steps.svg)

```text
class-map match-any CM-VOICE
 match dscp ef
class-map match-any CM-SIGNAL
 match dscp cs3 af31
!
policy-map PM-WAN
 class CM-VOICE
  priority percent 10
 class CM-SIGNAL
  bandwidth percent 5
 class class-default
  fair-queue
  random-detect dscp-based
!
interface GigabitEthernet1
 service-policy output PM-WAN
```

- `match-all` (mặc định) là AND, `match-any` là OR.
- Gói khớp **class đầu tiên** trong policy map.
- Gói không khớp class nào rơi vào `class-default`.

| Phân loại theo | Câu lệnh |
| --- | --- |
| Header IP | `match dscp`, `match precedence`, `match access-group` |
| Ứng dụng (NBAR) | `match protocol ssh` |
| MPLS | `match mpls experimental topmost 5` |
| Layer 2 | `match cos 5` |
| Đánh dấu nội bộ trên router | `match qos-group 3` |

## 2. Hàng Đợi

| Thuật toán | Cách chia | Vấn đề |
| --- | --- | --- |
| FIFO | Vào trước ra trước | Một luồng lớn làm nghẽn tất cả |
| PQ | Hàng cao hết mới tới hàng thấp | Hàng thấp bị đói |
| WFQ | Chia công bằng theo luồng, có trọng số | Không đảm bảo băng thông cụ thể |
| CBWFQ | Mỗi class được đảm bảo tối thiểu | Không ưu tiên độ trễ |
| LLQ | CBWFQ cộng hàng ưu tiên | Đúng cho voice |

| Lệnh | Ý nghĩa |
| --- | --- |
| `bandwidth 2000` / `bandwidth percent 20` | Đảm bảo tối thiểu khi nghẽn; được mượn thêm khi rảnh |
| `bandwidth remaining percent 30` | Chia phần còn lại sau priority |
| `priority percent 10` | Vào hàng ưu tiên; khi nghẽn **bị police** ở mức đó |
| `priority level 1` / `level 2` | Hai mức ưu tiên, dùng kèm `police` |

Hàng đợi chỉ có tác dụng **chiều ra** và khi **nghẽn**.

### Tránh Nghẽn: WRED

Hàng đầy thì bỏ mọi gói đến (tail drop), khiến nhiều luồng TCP cùng giảm tốc rồi cùng tăng lại. **WRED** bỏ ngẫu nhiên sớm, gói có drop precedence cao bị bỏ trước. Dùng cho data TCP, không dùng cho voice.

## 3. Policing

| Kiểu | Tham số | Màu |
| --- | --- | --- |
| Một tốc độ, hai màu | CIR, Bc | conform, exceed |
| Một tốc độ, ba màu | CIR, Bc, Be | conform, exceed, violate |
| Hai tốc độ, ba màu | CIR, PIR | conform, exceed, violate |

```text
policy-map PM-IN
 class CM-BULK
  police cir 10000000 pir 20000000
   conform-action transmit
   exceed-action set-dscp-transmit af12
   violate-action drop
```

Policer không đệm gói. Burst quá nhỏ làm TCP không đạt nổi CIR.

## 4. Shaping Và Policy Lồng Nhau

Khi cổng vật lý 1 Gbps nhưng hợp đồng 100 Mbps, router không bao giờ thấy nghẽn nên hàng đợi không chạy. **Shape ở ngoài, xếp hàng ở trong**:

```text
policy-map PM-PARENT
 class class-default
  shape average 100000000
  service-policy PM-WAN
interface GigabitEthernet1
 service-policy output PM-PARENT
```

`Tc = Bc / CIR`. Shaping chỉ áp được chiều ra.

## 5. MPLS QoS

Trên label chỉ có 3 bit **EXP** (nay gọi là Traffic Class). Khi gắn label, IP precedence được chép sang EXP; chiều ngược lại **mặc định không chép**.

| Chế độ | Mạng nhà mạng đổi EXP có ảnh hưởng gói khách? | PE ra xếp hàng theo |
| --- | --- | --- |
| Uniform | Có | Giá trị đã chép về IP |
| Pipe | Không | Marking của nhà mạng |
| Short-pipe | Không | DSCP của khách |

PHP gỡ label trước khi tới PE ra, mang theo EXP. Muốn PE thấy EXP ngoài cùng thì dùng **explicit null**:

```text
mpls ldp explicit-null
! hoặc với SR
segment-routing mpls
 set-attributes
  address-family ipv4
   explicit-null
```

PE ra không đọc được EXP sau khi đã bỏ label ở chiều ra, nên ghi tạm vào `qos-group` lúc vào:

```text
class-map CM-EXP5
 match mpls experimental topmost 5
policy-map PM-FROM-CORE
 class CM-EXP5
  set qos-group 5
class-map CM-QG5
 match qos-group 5
policy-map PM-TO-CE
 class CM-QG5
  priority percent 10
```

`PM-FROM-CORE` gắn chiều vào cổng hướng core, `PM-TO-CE` gắn chiều ra cổng hướng khách.

### Pipe hay Uniform: mặc định đang là gì

[![Pipe giữ nguyên marking của khách, Uniform ghi đè](/assets/img/diagrams/qos-pipe-uniform.svg)](/assets/img/diagrams/qos-pipe-uniform.svg)

Lúc gắn label, IP precedence được chép lên EXP. Lúc gỡ label, EXP **không** được chép xuống. Vì vậy không cấu hình gì thêm thì gói của khách ra khỏi mạng vẫn giữ nguyên marking. Muốn Uniform thì phải tự chép bằng qos-group:

```text
class-map CM-EXP2
 match mpls experimental topmost 2
policy-map PM-EXP-TO-QG
 class CM-EXP2
  set qos-group 2
class-map CM-QG2
 match qos-group 2
policy-map PM-QG-TO-IP
 class CM-QG2
  set precedence 2
```

`PM-EXP-TO-QG` gắn chiều vào phía core, `PM-QG-TO-IP` gắn chiều ra phía khách. Đừng quên explicit null, nếu không P cuối đã gỡ mất label mang EXP trước khi gói tới PE.

### QoS cho IPv6

Byte Traffic Class của IPv6 chia giống byte DS của IPv4: 6 bit DSCP và 2 bit ECN.

| Lệnh | Khớp gì |
| --- | --- |
| `match dscp ef` | Cả IPv4 và IPv6 |
| `match ip dscp ef` | Chỉ IPv4 |
| `set dscp ef` | Áp cho cả hai |

IPv6 có thêm trường **Flow Label** 20 bit. Nó chủ yếu giúp chia tải ECMP, không dùng để đánh dấu QoS như DSCP.

## 6. DS-TE

MPLS-TE thường chỉ có một kho băng thông, nên nhiều LSP voice có thể dồn cùng một đường và vượt hàng ưu tiên. **DS-TE** đặt chỗ riêng theo **class type** (IOS hỗ trợ CT0 là global pool, CT1 là sub-pool). Đặt chỗ chỉ là việc của control plane, không tự tạo hàng đợi.

| Mô hình | Cách chia | Đánh đổi |
| --- | --- | --- |
| MAM | Mỗi CT một phần riêng, không mượn | Cách ly tốt, dễ lãng phí |
| RDM (Russian Dolls) | Ràng buộc lồng nhau, CT thấp mượn phần CT cao bỏ trống | Tận dụng tốt, cần preemption để bảo vệ |

```text
mpls traffic-eng ds-te bc-model mam
```

## 7. CBTS Và PBTS: Chọn Tunnel Theo Class

```text
! IOS XE (CBTS)
interface Tunnel0
 tunnel mpls traffic-eng exp 5
interface Tunnel1
 tunnel mpls traffic-eng exp default
interface Tunnel100
 tunnel mpls traffic-eng exp-bundle master
 tunnel mpls traffic-eng exp-bundle member Tunnel0
 tunnel mpls traffic-eng exp-bundle member Tunnel1
 tunnel mpls traffic-eng autoroute announce
```

IOS XR gọi là **PBTS**, đặt `policy-class 5` ngay trên từng `tunnel-te`, không cần master.

## 8. Kiểm Tra

```text
show policy-map interface GigabitEthernet1
show class-map
show mpls traffic-eng exp
```

`show policy-map interface` cho số gói khớp và số bị drop theo từng class. Class đúng mà không đếm: sai match, hoặc gói đã bị đổi marking trước đó.

## 9. Câu Hỏi Tự Kiểm Tra

1. Cổng 1 Gbps, hợp đồng 50 Mbps, gắn thẳng policy LLQ. Vì sao voice vẫn mất?
2. P router đổi EXP ngoài cùng nhưng PE ra không thấy. Vì sao?
3. MAM và RDM khác nhau thế nào khi CT1 đang rảnh?

<details markdown="1">
<summary>Đáp án</summary>

1. Router không thấy nghẽn ở 1 Gbps nên không xếp hàng; nhà mạng police phần vượt, gồm cả voice. Cần policy cha shape 50 Mbps.
2. PHP đã gỡ label đó; dùng explicit null.
3. MAM: CT0 không được mượn. RDM: CT0 được dùng phần đó.

</details>
