---
layout: page-toc
title: "CCNP - Hội Tụ Nhanh: BFD, LFA, BGP PIC, NSF, NSR"
permalink: /writeups/ccnp/hoi-tu-nhanh/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Liên quan: [QoS và HA](/writeups/ccnp/qos-ha/), [Segment Routing](/writeups/ccnp/segment-routing/). Tương ứng mục hội tụ nhanh của đề SPRI.

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

Đứt link mất traffic bao lâu? **Phát hiện** + **báo tin** + **tính lại** + **cài vào phần cứng**. Mỗi công cụ chỉ rút ngắn một khoảng.

| Khoảng | Công cụ |
| --- | --- |
| Phát hiện | BFD, tín hiệu quang |
| Báo tin và tính lại | Timer LSA/LSP, SPF throttle |
| Không chờ tính lại | LFA, TI-LFA, BGP PIC |
| Router tự khởi động lại | NSF/GR, NSR |

## 1. BFD

Hello của routing protocol tính bằng giây. BFD là hello rất nhẹ, phát hiện trong vài chục tới vài trăm mili giây rồi **báo cho** OSPF, IS-IS, BGP, static route.

```text
interface GigabitEthernet1
 bfd interval 50 min_rx 50 multiplier 3
router ospf 1
 bfd all-interfaces
router bgp 65000
 neighbor 10.0.0.2 fall-over bfd
```

Thời gian phát hiện = interval × multiplier. **Echo mode** để gói được đầu kia phản lại ở data plane. Timer quá thấp trên link trễ biến động sẽ gây chớp giả.

### Vì sao cần BFD khi đã có tín hiệu link

[![Link đứt phía sau thiết bị tầng 2 nhưng cổng router vẫn up](/assets/img/diagrams/fast-bfd-l2.svg)](/assets/img/diagrams/fast-bfd-l2.svg)

Hai router nối qua một switch hay thiết bị truyền dẫn ở giữa thì một đoạn cáp đứt không làm cổng đầu bên kia down. Router vẫn thấy link up và chỉ biết có chuyện khi routing protocol hết hold time, với eBGP mặc định là 180 giây. BFD kiểm tra đường đi đầu cuối nên phát hiện được. Nhiều protocol trên cùng link dùng chung một phiên BFD.

### Control packet và echo

[![Gói echo đi vòng qua data plane của đầu bên kia](/assets/img/diagrams/fast-bfd-echo.svg)](/assets/img/diagrams/fast-bfd-echo.svg)

| | Control packet | Echo packet |
| --- | --- | --- |
| Cổng UDP | 3784 | 3785 |
| Việc làm | Lập phiên, trao tham số | Phát hiện lỗi nhanh |
| Ai xử lý | Đầu bên kia xử lý | Đầu bên kia chỉ chuyển ngược lại ở data plane |

Gói echo có **IP nguồn và IP đích đều là của router gửi**. Đầu bên kia nhận, tra bảng chuyển tiếp và đẩy trả về mà không cần CPU. Vì gói đi ra đúng cổng vừa vào, Cisco khuyên đặt `no ip redirects` trên interface; nếu có uRPF thì kiểm tra nó không bỏ gói echo.

Khi echo đang chạy, control packet giãn ra theo `bfd slow-timers`. Tắt echo (`no bfd echo`) thì control packet phải gánh việc phát hiện ở tốc độ đã cấu hình.

### Hai đầu khác timer thì sao

Mỗi đầu khai báo tốc độ muốn gửi (`interval`) và tốc độ nhanh nhất chịu nhận (`min_rx`). Khoảng gửi thực tế của một đầu là **số lớn hơn** giữa `interval` của nó và `min_rx` của đầu kia.

```text
R1: bfd interval 100 min_rx 300 multiplier 3
R2: bfd interval 200 min_rx 150 multiplier 3
```

R1 gửi mỗi max(100, 150) = 150 ms, R2 gửi mỗi max(200, 300) = 300 ms. Nhờ vậy router yếu không bị đối phương dồn gói.

### Đăng ký thêm client

BFD chỉ lập phiên khi interface có `bfd interval` **và** có ít nhất một protocol đăng ký.

```text
! IOS XE: static route, phải ghi rõ interface ra
ip route static bfd GigabitEthernet2 10.1.1.2
ip route 0.0.0.0 0.0.0.0 GigabitEthernet2 10.1.1.2
! IS-IS
router isis 1
 bfd all-interfaces
```

IOS XR cấu hình ngay dưới protocol thay vì dưới interface:

```text
router ospf 1
 area 0
  interface GigabitEthernet0/0/0/0
   bfd fast-detect
   bfd minimum-interval 150
   bfd multiplier 3
router bgp 65000
 neighbor 10.0.0.1
  bfd fast-detect
```

## 2. Timer Của IGP

```text
router ospf 1
 timers throttle spf 50 200 5000
 timers throttle lsa 50 200 5000
router isis 1
 spf-interval 5 50 200
 lsp-gen-interval 5 50 200
```

Sự cố đầu tiên được xử lý ngay; link chớp liên tục thì khoảng chờ tăng dần để CPU không bị vùi. Thứ tự tham số khác nhau giữa OSPF và IS-IS, đọc `?` trước khi gõ.

## 3. LFA

[![Điều kiện loop-free alternate](/assets/img/diagrams/fast-lfa.svg)](/assets/img/diagrams/fast-lfa.svg)

Hàng xóm N là **loop-free alternate** của S tới đích D nếu:

```text
dist(N, D) < dist(N, S) + dist(S, D)
```

N không gửi gói vòng lại qua S, nên S cài sẵn N vào FIB.

```text
router ospf 1
 fast-reroute per-prefix enable prefix-priority low
```

LFA không phủ hết mọi topology (vòng ring là ví dụ). **Remote LFA** đẩy qua tunnel tới router xa hơn; [TI-LFA](/writeups/ccnp/sr-te-nang-cao/) dùng label stack nên phủ được mọi topology còn đường đi.

## 4. BGP PIC

[![BGP PIC Edge có đường dự phòng sẵn](/assets/img/diagrams/fast-bgp-pic.svg)](/assets/img/diagrams/fast-bgp-pic.svg)

Nếu FIB ghi next hop vào từng prefix thì đổi đường phải sửa hàng trăm nghìn dòng. **Prefix Independent Convergence** để prefix trỏ tới một con trỏ next hop dùng chung và cài sẵn đường thứ hai, nên thời gian **không phụ thuộc số prefix**.

| Loại | Bảo vệ khi |
| --- | --- |
| PIC Core | Đường trong lõi đổi, next hop BGP vẫn còn |
| PIC Edge | PE ra hoặc link ra ngoài đứt, phải đổi next hop |

```text
router bgp 65000
 address-family ipv4
  bgp additional-paths install
```

PIC Edge cần biết đường thứ hai. Route reflector chỉ gửi best path nên đường dự phòng bị giấu:

| Cách mở | Ý tưởng |
| --- | --- |
| Add-Path (RFC 7911) | Gửi nhiều path cho cùng prefix, thêm path ID |
| Best external | PE vẫn quảng bá đường eBGP dù đang chọn đường iBGP |
| RD khác nhau mỗi PE | RR coi là hai route khác nhau (L3VPN) |

## 5. NSF/GR Và NSR

RP chính hỏng, RP dự phòng lên (**SSO**), line card giữ FIB. Vấn đề là hàng xóm thấy phiên rớt.

| | NSF / Graceful Restart | NSR |
| --- | --- | --- |
| Ai phải hỗ trợ | Cả hàng xóm (helper) | Chỉ router đó |
| Cách làm | Báo "tôi khởi động lại, đừng xóa route" | Đồng bộ phiên sang RP dự phòng |
| Cái giá | Route có thể cũ trong lúc chờ | Tốn bộ nhớ và CPU |

```text
router ospf 1
 nsf ietf
 nsr
router bgp 65000
 bgp graceful-restart
```

GR và BFD dễ mâu thuẫn: BFD báo đứt thì phiên bị hạ dù GR muốn giữ. BFD có cờ **C-bit** cho biết nó độc lập với control plane hay không.

## 6. Kiểm Tra

```text
show bfd neighbors details
show ip route repair-paths
show ip cef 10.1.1.1 detail
show bgp ipv4 unicast 203.0.113.0/24
```

Dòng `repair` trong CEF là đường dự phòng đã cài sẵn.

## 7. Câu Hỏi Tự Kiểm Tra

1. BFD interval 300, multiplier 3: phát hiện sau bao lâu?
2. Vì sao route reflector làm khó BGP PIC Edge?
3. NSR khác NSF ở chỗ ai cần hỗ trợ?
4. dist(S,D)=20, dist(N,D)=15, dist(N,S)=10. N có phải LFA không?

<details markdown="1">
<summary>Đáp án</summary>

1. 900 ms.
2. RR chỉ phản chiếu best path.
3. NSF/GR cần hàng xóm làm helper; NSR không cần.
4. Có: 15 < 10 + 20.

</details>
