---
layout: page-toc
title: "CCNP - L3VPN Nâng Cao: Extranet, Inter-AS, CSC, Unified MPLS"
permalink: /writeups/ccnp/l3vpn-nang-cao/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Học [L3VPN](/writeups/ccnp/l3vpn/) trước.

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

L3VPN cơ bản là một khách, một nhà mạng. Thực tế: khách muốn dùng chung dịch vụ, mạng khách nằm trên hai nhà mạng, hoặc khách của bạn cũng là nhà mạng.

## 1. Thiết Kế RT: Hub-Spoke Và Extranet

| Mô hình | Export | Import |
| --- | --- | --- |
| Full mesh | 65000:1 | 65000:1 |
| Spoke | 65000:20 | 65000:10 |
| Hub | 65000:10 | 65000:20 |
| Dịch vụ dùng chung | 65000:99 | RT của các khách được dùng |

```text
vrf definition SHARED
 rd 65000:99
 address-family ipv4
  route-target export 65000:99
  route-target import 65000:1
  route-target import 65000:2
```

VRF của khách phải import `65000:99`. Địa chỉ trùng nhau sẽ phá extranet. Dùng `import map` / `export map` để gắn hoặc lọc RT theo prefix.

Hub-spoke mà traffic phải qua firewall ở hub thì PE hub cần **hai VRF**: một nhận từ spoke, một phát lại cho spoke.

## 2. Inter-AS: Ba Phương Án

[![Ba phương án Inter-AS L3VPN](/assets/img/diagrams/l3vpn-interas-compare.svg)](/assets/img/diagrams/l3vpn-interas-compare.svg)

### Option A: VRF tới VRF

```text
interface GigabitEthernet2.100
 encapsulation dot1q 100
 vrf forwarding CUST-A
 ip address 10.100.0.1 255.255.255.252
router bgp 65000
 address-family ipv4 vrf CUST-A
  neighbor 10.100.0.2 remote-as 65100
```

### Option B: VPNv4 giữa ASBR

```text
router bgp 65000
 no bgp default route-target filter
 neighbor 192.0.2.2 remote-as 65100
 address-family vpnv4
  neighbor 192.0.2.2 activate
  neighbor 10.0.0.1 activate
  neighbor 10.0.0.1 next-hop-self
interface GigabitEthernet2
 mpls bgp forwarding
```

`no bgp default route-target filter` để ASBR giữ route dù không VRF nào import.

### Option C: VPNv4 giữa hai route reflector

ASBR trao **loopback của PE kèm label** (BGP-LU). Hai RR dựng eBGP multihop VPNv4 và **giữ nguyên next hop**:

```text
router bgp 65000
 neighbor 10.1.0.100 remote-as 65100
 neighbor 10.1.0.100 ebgp-multihop 255
 neighbor 10.1.0.100 update-source Loopback0
 address-family vpnv4
  neighbor 10.1.0.100 activate
  neighbor 10.1.0.100 next-hop-unchanged
```

| | A | B | C |
| --- | --- | --- | --- |
| ASBR giữ route khách | Có, theo VRF | Có, VPNv4 | Không |
| LSP xuyên biên | Không | Từng chặng | PE tới PE |
| Khả năng mở rộng | Thấp | Trung bình | Cao |
| Mức tin cậy cần giữa hai AS | Thấp | Trung bình | Cao |

## 3. CSC: Nhà Mạng Của Nhà Mạng

[![Carrier Supporting Carrier](/assets/img/diagrams/l3vpn-csc.svg)](/assets/img/diagrams/l3vpn-csc.svg)

Backbone carrier bán L3VPN cho một ISP nhỏ để nối các PoP. Khác khách thường: **link CE-PE phải trao label** (IGP + LDP, hoặc BGP-LU).

- **CSC-PE**: giữ VRF cho ISP khách, chỉ học loopback và địa chỉ hạ tầng của họ.
- **CSC-CE**: router của ISP khách, có MPLS.
- Route khách cuối đi bằng VPNv4 giữa các PE của ISP khách, backbone không thấy.

```text
! CSC-PE, BGP-LU
router bgp 65000
 address-family ipv4 vrf ISP-B
  neighbor 10.50.0.2 remote-as 65010
  neighbor 10.50.0.2 send-label
  neighbor 10.50.0.2 as-override
```

## 4. PE NAT: Ra Internet Từ VRF

```text
interface GigabitEthernet1
 vrf forwarding CUST-A
 ip nat inside
interface GigabitEthernet3
 ip nat outside
ip nat inside source list NAT-A interface GigabitEthernet3 vrf CUST-A overload
ip route vrf CUST-A 0.0.0.0 0.0.0.0 203.0.113.1 global
```

Bảng NAT ghi cả VRF nên hai khách trùng địa chỉ vẫn phân biệt được.

## 5. Unified MPLS

Mạng rất lớn không để mọi PE chung một IGP. **Unified (seamless) MPLS** chia nhiều miền IGP + LDP và dùng **BGP-LU** nối loopback PE giữa các miền. ABR làm route reflector và **đặt next-hop-self cả chiều phản chiếu**.

```text
router bgp 65000
 neighbor 10.0.1.1 route-reflector-client
 neighbor 10.0.1.1 next-hop-self all
 neighbor 10.0.1.1 send-label
```

Trong miền giữa, gói mang: label LDP tới ABR, label BGP-LU tới PE xa, label VPN.

## 6. Câu Hỏi Tự Kiểm Tra

1. Vì sao ASBR ở Option B cần tắt RT filter?
2. Option C giữ nguyên next hop giữa hai RR để làm gì?
3. CSC khác L3VPN thường ở link CE-PE thế nào?

<details markdown="1">
<summary>Đáp án</summary>

1. ASBR không có VRF nên mặc định vứt mọi route VPNv4.
2. Để LSP chạy PE tới PE, traffic không phải đi qua RR.
3. Phải trao label.

</details>
