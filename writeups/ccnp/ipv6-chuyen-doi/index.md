---
layout: page-toc
title: "CCNP - Chuyển Đổi Sang IPv6: Tunnel, 6PE, NAT64, MAP-T"
permalink: /writeups/ccnp/ipv6-chuyen-doi/
toc: true
---

Phục vụ mục 1.6 của đề SPRI 300-510. Cấu hình trong trang này **chưa được chạy trên thiết bị**.

## 1. Ba Nhóm Cách Làm

[![Ba nhóm kỹ thuật chuyển đổi IPv6](/assets/img/diagrams/v6-ba-nhom.svg)](/assets/img/diagrams/v6-ba-nhom.svg)

| Cách | Ý tưởng | Ví dụ |
| --- | --- | --- |
| Dual stack | Chạy song song IPv4 và IPv6 | Mọi mạng mới |
| Tunnel | Bọc IPv6 trong IPv4 hoặc MPLS để qua vùng chưa có IPv6 | 6in4, 6to4, 6PE |
| Dịch hoặc ánh xạ | Cho IPv6 và IPv4 nói chuyện, hoặc chở IPv4 qua mạng IPv6 | NAT64, MAP-T |

## 2. Tunnel IPv6 Trong IPv4 Tĩnh

```text
ipv6 unicast-routing
interface Tunnel0
 ipv6 address 2001:DB8:FF::1/64
 tunnel source 203.0.113.1
 tunnel destination 198.51.100.1
 tunnel mode ipv6ip
!
ipv6 route 2001:DB8:2::/48 Tunnel0
```

`tunnel mode ipv6ip` là protocol 41. Đơn giản và đoán trước được, nhưng mỗi cặp site cần một tunnel.

## 3. Tunnel 6to4 Động

Địa chỉ site lấy từ IPv4 public: `2002::/16` ghép với IPv4 viết hex. `203.0.113.1` cho prefix `2002:CB00:7101::/48`. Router đọc IPv4 đích ngay trong địa chỉ IPv6, nên không cần `tunnel destination`.

```text
interface Tunnel0
 ipv6 address 2002:CB00:7101::1/64
 tunnel source 203.0.113.1
 tunnel mode ipv6ip 6to4
!
ipv6 route 2002::/16 Tunnel0
```

Phần relay công cộng của 6to4 (anycast `192.88.99.1`) đã bị khai tử ([RFC 7526](https://www.rfc-editor.org/rfc/rfc7526)). Học để thi, không triển khai mới.

## 4. 6PE: IPv6 Qua Core MPLS IPv4

[![6PE chở IPv6 qua lõi MPLS IPv4](/assets/img/diagrams/v6-6pe.svg)](/assets/img/diagrams/v6-6pe.svg)

Core và P router giữ nguyên IPv4. Chỉ PE chạy dual stack, trao đổi route IPv6 bằng iBGP **kèm label**. Gói IPv6 đi trong LSP IPv4 với hai label.

```text
router bgp 65000
 neighbor 10.0.0.2 remote-as 65000
 neighbor 10.0.0.2 update-source Loopback0
 address-family ipv6
  neighbor 10.0.0.2 activate
  neighbor 10.0.0.2 send-label
```

Next hop là IPv4 viết dạng `::FFFF:10.0.0.2`. Khác với **6VPE**, 6PE nằm trong bảng global, không tách VRF.

## 5. NAT64

Cho client chỉ có IPv6 tới server chỉ có IPv4. Cần **DNS64** đi kèm: tên chỉ có bản ghi A thì DNS64 tạo AAAA bằng cách ghép IPv4 vào prefix `64:ff9b::/96`.

```text
interface GigabitEthernet0/0
 ipv6 address 2001:DB8:1::1/64
 nat64 enable
interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.0
 nat64 enable
!
ipv6 access-list V6-CLIENTS
 permit ipv6 2001:DB8:1::/64 any
!
nat64 prefix stateful 64:FF9B::/96
nat64 v4 pool P64 203.0.113.10 203.0.113.20
nat64 v6v4 list V6-CLIENTS pool P64 overload
```

Stateful NAT64 giữ bảng phiên như PAT.

## 6. MAP-T

Chở dịch vụ IPv4 cho thuê bao qua mạng truy cập **thuần IPv6**, mà thiết bị của nhà mạng **không giữ trạng thái**.

- CE làm NAT44 vào một phần dải port được cấp, rồi dịch gói sang IPv6.
- **Border Relay** dịch ngược về IPv4.
- Quy tắc ánh xạ (prefix IPv6, prefix IPv4, số bit port) cho phép tính địa chỉ bằng công thức, nên nhiều thuê bao chia chung một IPv4.

So với CGNAT: MAP-T không cần log từng phiên và mở rộng ngang dễ, đổi lại mỗi thuê bao bị giới hạn một số port cố định.

## 7. Chính Sách IPv6 Ở Biên

```text
ipv6 access-list IN-FILTER
 deny ipv6 FC00::/7 any
 permit icmp any any
 permit ipv6 any 2001:DB8:1::/48
interface GigabitEthernet0/1
 ipv6 traffic-filter IN-FILTER in
 ipv6 verify unicast source reachable-via rx
```

Đừng chặn hết ICMPv6: NDP và Path MTU Discovery cần nó.

## Tự Kiểm Tra

1. IPv4 `198.51.100.1` cho prefix 6to4 nào?
2. 6PE cần P router hỗ trợ IPv6 không?
3. NAT64 cần thêm thành phần gì để client dùng tên miền?
4. MAP-T khác CGNAT ở đâu?

<details markdown="1">
<summary>Đáp án</summary>

1. `2002:C633:6401::/48`.
2. Không, P chỉ chuyển label.
3. DNS64.
4. Không giữ trạng thái ở nhà mạng, mỗi thuê bao có dải port tính trước.

</details>
## Thêm: 6rd Và DS-Lite

| | 6rd (RFC 5969) | DS-Lite (RFC 6333) |
| --- | --- | --- |
| Lõi nhà mạng | IPv4 | IPv6 |
| Khách dùng được | IPv6 qua lõi IPv4 | IPv4 qua lõi IPv6 |
| Cách làm | Prefix IPv6 của khách **tính ra từ địa chỉ IPv4** của CE, bọc IPv6 trong IPv4 | CE (**B4**) bọc IPv4 trong IPv6 tới **AFTR**, AFTR làm NAT44 tập trung |
| Trạng thái ở nhà mạng | Border relay không giữ trạng thái | AFTR giữ bảng NAT |

6rd khác 6to4 ở chỗ dùng **prefix của chính nhà mạng** thay cho `2002::/16`, nên đường về do nhà mạng kiểm soát. Với DS-Lite, nhiều khách trùng địa chỉ riêng vẫn phân biệt được vì AFTR ghi thêm địa chỉ IPv6 của B4 vào bảng NAT.

