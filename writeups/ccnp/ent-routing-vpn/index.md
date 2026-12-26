---
layout: page-toc
title: "CCNP Enterprise - Redistribution, PBR, DMVPN, Bảo Vệ Định Tuyến"
permalink: /writeups/ccnp/ent-routing-vpn/
toc: true
---

Phục vụ đề ENARSI 300-410. OSPF, EIGRP, BGP xem các trang riêng. Cấu hình **chưa được chạy trên thiết bị**.

## 1. Administrative Distance Và Redistribution

Khi đổ route giữa hai giao thức, metric mất ý nghĩa gốc nên phải đặt **seed metric**.

```text
router ospf 1
 redistribute eigrp 100 subnets route-map EIGRP-TO-OSPF
router eigrp 100
 redistribute ospf 1 metric 100000 100 255 1 1500
```

Redistribute hai chiều ở **hai router** dễ sinh loop: route đi vòng rồi quay về với AD tốt hơn. Cách chặn là gắn **tag** khi đổ ra và lọc tag đó khi đổ vào.

```text
route-map EIGRP-TO-OSPF deny 10
 match tag 110
route-map EIGRP-TO-OSPF permit 20
 set tag 90
!
route-map OSPF-TO-EIGRP deny 10
 match tag 90
route-map OSPF-TO-EIGRP permit 20
 set tag 110
```

| Công cụ chống loop | Ý nghĩa |
| --- | --- |
| Split horizon | Không quảng bá ngược ra cổng đã học |
| Route poisoning | Báo metric vô cùng cho route chết |
| Distribute-list, prefix-list | Lọc prefix |
| Tag | Đánh dấu nguồn gốc |

## 2. Policy-Based Routing

Chuyển gói theo nguồn, giao thức... thay vì chỉ theo đích.

```text
ip access-list extended GUEST
 permit ip 10.10.20.0 0.0.0.255 any
!
route-map PBR permit 10
 match ip address GUEST
 set ip next-hop 203.0.113.1
!
interface GigabitEthernet0/1
 ip policy route-map PBR
```

PBR áp ở cổng **vào**. Gói do chính router tạo cần `ip local policy route-map`. Kiểm tra bằng `show route-map`.

## 3. VRF-Lite

Nhiều bảng định tuyến trên router mà không dùng MPLS. Mỗi VRF cần cổng (hoặc subinterface) riêng và một instance định tuyến riêng.

```text
router ospf 2 vrf CUST-A
 network 10.1.1.0 0.0.0.255 area 0
show ip route vrf CUST-A
ping vrf CUST-A 10.1.1.2
```

## 4. DMVPN

[![DMVPN hub và spoke với tunnel spoke-to-spoke động](/assets/img/diagrams/ent-dmvpn.svg)](/assets/img/diagrams/ent-dmvpn.svg)

Hub-and-spoke nhưng spoke nói thẳng với nhau được.

| Thành phần | Việc |
| --- | --- |
| mGRE | Một tunnel cho nhiều đầu |
| NHRP | Spoke đăng ký địa chỉ thật với hub và hỏi địa chỉ spoke khác |
| IPsec | Mã hóa |
| Định tuyến động | EIGRP, BGP hoặc OSPF trên tunnel |

```text
! Hub
interface Tunnel0
 ip address 172.16.0.1 255.255.255.0
 ip nhrp network-id 1
 ip nhrp map multicast dynamic
 ip nhrp redirect
 tunnel source GigabitEthernet0/0
 tunnel mode gre multipoint
! Spoke
interface Tunnel0
 ip address 172.16.0.2 255.255.255.0
 ip nhrp network-id 1
 ip nhrp nhs 172.16.0.1 nbma 203.0.113.1 multicast
 ip nhrp shortcut
 tunnel source GigabitEthernet0/0
 tunnel mode gre multipoint
```

`redirect` ở hub và `shortcut` ở spoke là Phase 3: gói đầu đi qua hub, sau đó spoke nối thẳng. Với EIGRP nhớ tắt split horizon trên tunnel của hub. Kiểm tra bằng `show dmvpn` và `show ip nhrp`. Thêm mã hóa bằng `tunnel protection ipsec profile <tên>`.

## 5. uRPF Và IPv6 First Hop Security

```text
interface GigabitEthernet0/0
 ip verify unicast source reachable-via rx
```

**Strict** (`rx`) đòi đường về đúng cổng nhận; **loose** (`any`) chỉ đòi có route. Mạng đi bất đối xứng nên dùng loose.

| Tính năng IPv6 | Chặn |
| --- | --- |
| RA Guard | Router giả |
| DHCPv6 Guard | DHCP server giả |
| ND inspection | Giả mạo Neighbor Discovery |
| Source Guard | Địa chỉ nguồn không có trong binding table |

## 6. Chẩn Đoán Theo Thứ Tự

1. Route có trong bảng không, từ giao thức nào, AD bao nhiêu?
2. Neighbor có lên không?
3. Có route-map, distribute-list, ACL nào lọc không?
4. Đường về có không?

## Tự Kiểm Tra

1. Vì sao redistribution hai điểm dễ loop?
2. PBR đặt ở cổng vào hay ra?
3. NHRP dùng để làm gì?
4. Khi nào dùng uRPF loose?

<details markdown="1">
<summary>Đáp án</summary>

1. Route bị đổ vòng lại và có thể thắng route gốc nhờ AD.
2. Cổng vào.
3. Ánh xạ địa chỉ tunnel sang địa chỉ thật.
4. Khi đường đi và đường về khác cổng.

</details>
