---
layout: page-toc
title: "Buổi 40: OSPFv3 cho IPv6 và VRRP"
permalink: /writeups/ccna-theory/buoi-40-ospfv3-vrrp/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Bạn đã biết OSPF và HSRP. Tin vui là buổi này gần như không có ý tưởng mới: **OSPFv3** là OSPF nói chuyện bằng IPv6, còn **VRRP** là HSRP phiên bản chuẩn mở. Phần khó nằm ở vài điểm khác biệt nhỏ, và đề CCNA v2.0 hỏi đúng những điểm đó.

Học xong, bạn sẽ:

- Cấu hình được OSPFv3 single area và chỉ ra ba điểm khác OSPFv2.
- Đọc được bảng định tuyến IPv6 do OSPF học.
- Nhìn output của HSRP, VRRP và nói được router nào đang làm việc.

Nên ôn lại trước: [Buổi 13 (IPv6)](/writeups/ccna-theory/buoi-13-ipv6/), [Buổi 24 (HSRP)](/writeups/ccna-theory/buoi-24-fhrp-hsrp-default-gateway-redundancy/), [Buổi 33 (OSPF)](/writeups/ccna-theory/buoi-33-single-area-ospf-dynamic-routing/).

## Phần 1: OSPFv3

### Giống và khác

| | OSPFv2 | OSPFv3 |
| --- | --- | --- |
| Chở route | IPv4 | IPv6 |
| Bật ở đâu | `network` trong process | **Trên từng cổng** |
| Hàng xóm nói chuyện bằng | IPv4 của cổng | **Link-local** `fe80::…` |
| Multicast | `224.0.0.5`, `224.0.0.6` | `ff02::5`, `ff02::6` |
| Router ID | 32 bit | **Vẫn 32 bit**, viết như IPv4 |
| Hai đầu phải cùng subnet | Có | Không bắt buộc |
| Cost, DR/BDR, area, timer | | Như nhau |

Router ID và link-local là hai chỗ gây bất ngờ nhất, nên nói kỹ hơn.

**Vì sao mạng toàn IPv6 vẫn cần router ID kiểu IPv4?** Router ID chưa bao giờ là địa chỉ thật. Nó là cái **tên** dài 32 bit để phân biệt các router. OSPFv2 có thói quen mượn luôn một địa chỉ IPv4 làm tên. Router chỉ có IPv6 thì không có gì để mượn, nên process không chạy cho đến khi bạn tự đặt tên.

**Vì sao dùng link-local?** Hàng xóm luôn ở ngay đầu dây bên kia, nên địa chỉ chỉ có giá trị trong đoạn dây đó là đủ. Nhờ vậy, đổi toàn bộ địa chỉ global của công ty cũng không làm đứt quan hệ hàng xóm.

### Lab: ba router

```text
LAN1 ── R1 ──── R2 ──── R3 ── LAN3
2001:db8:1::/64          2001:db8:3::/64
     R1–R2: 2001:db8:12::/64    R2–R3: 2001:db8:23::/64
```

```text
! R1
ipv6 unicast-routing
ipv6 router ospf 1
 router-id 1.1.1.1
 passive-interface g0/0
interface g0/0
 ipv6 address 2001:db8:1::1/64
 ipv6 ospf 1 area 0
 no shutdown
interface g0/1
 ipv6 address 2001:db8:12::1/64
 ipv6 address fe80::1 link-local
 ipv6 ospf 1 area 0
 no shutdown

! R2
ipv6 unicast-routing
ipv6 router ospf 1
 router-id 2.2.2.2
interface g0/0
 ipv6 address 2001:db8:12::2/64
 ipv6 address fe80::2 link-local
 ipv6 ospf 1 area 0
 no shutdown
interface g0/1
 ipv6 address 2001:db8:23::2/64
 ipv6 address fe80::2 link-local
 ipv6 ospf 1 area 0
 no shutdown

! R3
ipv6 unicast-routing
ipv6 router ospf 1
 router-id 3.3.3.3
 passive-interface g0/1
interface g0/0
 ipv6 address 2001:db8:23::3/64
 ipv6 address fe80::3 link-local
 ipv6 ospf 1 area 0
 no shutdown
interface g0/1
 ipv6 address 2001:db8:3::1/64
 ipv6 ospf 1 area 0
 no shutdown
```

Không có lệnh `network`, cũng không có wildcard mask để gõ nhầm. Muốn cổng nào chạy OSPF thì vào đúng cổng đó mà bật. `R2` dùng `fe80::2` trên cả hai cổng được, vì link-local chỉ cần duy nhất trong từng đoạn dây.

Trên IOS XE mới, bạn sẽ gặp kiểu viết khác cho cùng việc này:

```text
router ospfv3 1
 router-id 1.1.1.1
 address-family ipv6 unicast
interface g0/1
 ospfv3 1 ipv6 area 0
```

### Point-to-point và DR/BDR

Giống hệt [Buổi 34](/writeups/ccna-theory/buoi-34-ospf-advanced-pointtopoint-passive-drbdr/), chỉ đổi `ip` thành `ipv6`:

```text
interface g0/1
 ipv6 ospf network point-to-point
 ipv6 ospf priority 100
```

(Trên link point-to-point không bầu DR, nên `priority` chỉ có tác dụng ở mạng broadcast.)

### Kiểm tra

```text
show ipv6 ospf neighbor
show ipv6 ospf interface brief
show ipv6 route ospf
show ipv6 protocols
```

Trên R1, route tới LAN3 trông như sau:

```text
O   2001:DB8:3::/64 [110/3]
     via FE80::2, GigabitEthernet0/1
```

Hãy đọc từng mảnh: `O` là học từ OSPF, `110` là AD, `3` là cost (ba cổng Gigabit, mỗi cổng 1). Next-hop là `FE80::2`, và vì link-local nào cũng bắt đầu bằng `fe80`, router **phải** ghi kèm cổng ra. Không có `GigabitEthernet0/1` thì `FE80::2` không biết là máy nào.

## Phần 2: VRRP

[![VRRP với master và backup](/assets/img/diagrams/ccna40-vrrp.svg)](/assets/img/diagrams/ccna40-vrrp.svg)

### Vì sao có tới hai giao thức?

HSRP là của Cisco. Công ty có một router Cisco và một router hãng khác thì hai máy không dự phòng cho nhau bằng HSRP được. **VRRP** là chuẩn mở, làm đúng việc đó: hai router dùng chung một IP ảo, một chiếc làm, một chiếc chờ.

| | HSRP | VRRP |
| --- | --- | --- |
| Của ai | Cisco | IETF, chuẩn mở |
| Router đang làm | **Active** | **Master** |
| Router chờ | **Standby** (một), còn lại Listen | **Backup** (mọi router còn lại) |
| Priority mặc định | 100 | 100 |
| Preempt | Mặc định **tắt** | Mặc định **bật** |
| Báo hiệu | Hello 3 giây, hold 10 giây | Advertisement 1 giây |
| Multicast | `224.0.0.2` (v1), `224.0.0.102` (v2) | `224.0.0.18` |
| MAC ảo | `0000.0c07.acXX` (v1) | `0000.5e00.01XX` |
| IP ảo trùng IP thật của router | Không | **Được**, router đó có priority 255 |

`XX` là số group viết dạng hex. Group 10 có MAC ảo `0000.5e00.010a`.

Khác biệt đáng nhớ nhất là **preempt**. Với HSRP, router mạnh khởi động lại xong phải ngồi chờ, trừ khi bạn bật `preempt`. Với VRRP, nó tự giành lại vai trò.

### Cấu hình

```text
! R1, muốn làm Master
interface g0/0
 ip address 192.168.1.2 255.255.255.0
 vrrp 1 ip 192.168.1.254
 vrrp 1 priority 150

! R2, dự phòng
interface g0/0
 ip address 192.168.1.3 255.255.255.0
 vrrp 1 ip 192.168.1.254
```

PC đặt gateway `192.168.1.254`. Packet Tracer có thể không hỗ trợ lệnh `vrrp`; đề v2.0 chỉ yêu cầu **đọc trạng thái**, nên phần dưới quan trọng hơn.

### Đọc trạng thái

```text
R1# show vrrp brief
Interface   Grp  Pri  Time  Own  Pre  State   Master addr   Group addr
Gi0/0       1    150  3414       Y    Master  192.168.1.2   192.168.1.254
```

| Cột | Đọc ra |
| --- | --- |
| Pri 150 | Priority đang dùng |
| Time 3414 | Mili giây chờ trước khi coi Master đã chết |
| Own (trống) | Không phải chủ thật của IP ảo |
| Pre Y | Preempt đang bật |
| State | Chính R1 là Master |
| Master addr | IP thật của Master |
| Group addr | IP ảo, thứ PC dùng làm gateway |

Con số 3414 không tùy tiện: ba lần advertisement (3 giây) cộng `(256 − 150) / 256` giây. Priority càng cao thì phần cộng thêm càng nhỏ, nên khi Master chết, Backup mạnh nhất hết kiên nhẫn trước và lên thay. Không cần họp bầu.

HSRP đọc tương tự:

```text
R1# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active       Standby       Virtual IP
Gi0/0       1    150 P Active   local        192.168.1.3   192.168.1.254
```

`local` nghĩa là "chính tôi". Thấy `Active` là `local` thì router bạn đang đứng là chiếc đang làm việc.

### Thử phá án

Bạn chạy lệnh trên hai router và thấy:

```text
R1:  Gi0/0  1  150  Master  192.168.1.2  192.168.1.254
R2:  Gi0/0  1  100  Master  192.168.1.3  192.168.1.254
```

**Cả hai đều là Master.** Chúng không cãi nhau, mà là không biết có nhau: mỗi bên không nghe được advertisement của bên kia nên tưởng mình là người duy nhất còn sống. Vậy đừng sửa priority. Hãy tìm chỗ đứt ở **tầng 2** giữa hai router: sai VLAN, trunk không cho VLAN đó qua, hoặc ACL chặn multicast.

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| OSPFv3 báo chưa có router ID | Router không có IPv4, chưa gõ `router-id` |
| Neighbor không lên | Khác area, khác timer, cổng passive, hoặc lệch MTU |
| Có neighbor mà PC không ra được | Thiếu `ipv6 unicast-routing`, hoặc chưa bật OSPF trên cổng LAN |
| Hai router cùng Master hoặc Active | Không nghe được nhau ở tầng 2 |
| Router mạnh không giành lại vai trò | HSRP thiếu `preempt` |
| Router chờ không lên thay | Khác số group hoặc khác IP ảo |

## Kinh nghiệm thực tế

- Đặt link-local ngắn (`fe80::1`, `fe80::2`) theo số router. Đọc `via FE80::2` là biết ngay R2, thay vì một chuỗi EUI-64 dài.
- Mạng chạy cả IPv4 lẫn IPv6 thì OSPFv2 và OSPFv3 là **hai process riêng**. IPv4 thông không có nghĩa IPv6 cũng thông, phải kiểm tra cả hai.
- Đặt router Active/Master trùng với root bridge của VLAN đó, nếu không gói tin đi đường vòng.

## Tự kiểm tra

1. OSPFv3 bật ở đâu thay cho lệnh `network`?
2. Router chỉ có IPv6, bật OSPFv3 mà process không chạy. Thiếu gì?
3. Next-hop trong route OSPFv3 là loại địa chỉ nào?
4. Preempt mặc định ở HSRP và VRRP khác nhau thế nào?
5. MAC `0000.5e00.0105` là của giao thức nào, group mấy?

<details markdown="1">
<summary>Đáp án</summary>

1. Trên từng cổng: `ipv6 ospf 1 area 0`.
2. `router-id`.
3. Link-local, kèm cổng ra.
4. HSRP tắt, VRRP bật.
5. VRRP, group 5.

</details>

## Tham khảo

- [Cisco: Implementing OSPFv3](https://www.cisco.com/en/US/docs/ios-xml/ios/ipv6/configuration/xe-3s/ip6-ospf.html)
- [Cisco: Configuring VRRP](https://www.cisco.com/en/US/docs/ios-xml/ios/ipapp_fhrp/configuration/15-0s/fhp-vrrp.html)
- [RFC 5340: OSPF for IPv6](https://www.rfc-editor.org/rfc/rfc5340)

[← Buổi 39](/writeups/ccna-theory/buoi-39-giam-sat-mang-syslog-snmp-ntp-cdp-lldp/) · [Buổi 41: VPN IPsec và bảo mật nâng cao →](/writeups/ccna-theory/buoi-41-vpn-ipsec-bao-mat-nang-cao/)
