---
layout: page-toc
title: "CCNP - Lab Chi Nhánh (NAT, IPsec) Và IPv6"
permalink: /writeups/ccnp/branch-ipv6-lab/
toc: true
---

Bài lab tự soạn với sơ đồ và địa chỉ riêng. **Chưa chạy trên thiết bị**, nên chưa có ảnh và output. Lý thuyết: [chuyển đổi IPv6](/writeups/ccnp/ipv6-chuyen-doi/), [OSPF](/writeups/ccnp/ospf-eigrp/).

## Sơ Đồ

```text
 LAN 10.10.0.0/24 -- BR ---- ISP ---- HQ -- LAN 10.20.0.0/24
                    203.0.113.0/30  198.51.100.0/30
```

## Phần 1: NAT Ra Internet

PAT trên BR và HQ. ACL của NAT phải **deny** traffic giữa hai LAN trước khi permit phần còn lại, nếu không traffic VPN bị NAT.

## Phần 2: GRE Over IPsec

```text
! BR
crypto ikev2 keyring KR
 peer HQ
  address 198.51.100.2
  pre-shared-key <khoa-bi-mat>
crypto ikev2 profile PROF
 match identity remote address 198.51.100.2 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KR
crypto ipsec profile IPSEC
 set ikev2-profile PROF
interface Tunnel0
 ip address 172.16.0.1 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 198.51.100.2
 tunnel protection ipsec profile IPSEC
```

HQ cấu hình đối xứng. Chạy OSPF hoặc EIGRP trên tunnel. Kiểm tra `show crypto ikev2 sa`, `show crypto ipsec sa`. Đừng quảng bá địa chỉ `tunnel destination` qua chính tunnel (recursive routing).

## Phần 3: IPv6 Và OSPFv3

Thêm `2001:db8:10::/64` và `2001:db8:20::/64`, một cổng dùng `eui-64`, đặt link-local thủ công `FE80::1`. Bật `ipv6 unicast-routing` và OSPFv3.

## Phần 4: IPv6 Qua Tunnel

Khi ISP chỉ có IPv4, dựng `tunnel mode ipv6ip` giữa BR và HQ, chạy EIGRP IPv6 trên tunnel.

## Tiêu Chí Hoàn Thành

Hai LAN ping được qua IPv4 (mã hóa) và IPv6; capture trên ISP chỉ thấy ESP cho traffic IPv4 giữa hai LAN. Traffic IPv6 ở phần 4 **không** được mã hóa: giải thích vì sao.
