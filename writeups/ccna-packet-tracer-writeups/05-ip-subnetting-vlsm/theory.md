---
layout: page-toc
title: "CCNA 05 - Lý thuyết tổng hợp IP Addressing, Subnetting và VLSM"
permalink: /writeups/ccna-packet-tracer-writeups/05-ip-subnetting-vlsm/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab chia subnet.

## 1. Bảng Cần Thuộc

| Prefix | Mask | Host dùng được | Bước nhảy |
| --- | --- | --- | --- |
| /24 | 255.255.255.0 | 254 | 256 |
| /25 | 255.255.255.128 | 126 | 128 |
| /26 | 255.255.255.192 | 62 | 64 |
| /27 | 255.255.255.224 | 30 | 32 |
| /28 | 255.255.255.240 | 14 | 16 |
| /29 | 255.255.255.248 | 6 | 8 |
| /30 | 255.255.255.252 | 2 | 4 |

Host dùng được là `2^(32 - prefix) - 2`.

## 2. VLSM

1. Xếp các mạng theo số host từ lớn đến nhỏ.
2. Với mỗi mạng, chọn prefix nhỏ nhất vẫn đủ host.
3. Cấp liên tiếp, địa chỉ mạng phải là bội của bước nhảy.

## 3. IPv6

Địa chỉ 128 bit. LAN dùng `/64`. Link-local bắt đầu bằng `FE80`. Rút gọn: bỏ số 0 đầu nhóm, thay một dãy nhóm toàn 0 bằng `::` đúng một lần.

```text
ipv6 unicast-routing
interface g0/0
 ipv6 address 2001:db8:acad:1::1/64
 ipv6 address fe80::1 link-local
```

## 4. IPv4 Private

`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. Địa chỉ `169.254.0.0/16` là APIPA, máy tự gán khi không xin được DHCP.

## 5. Loại Địa Chỉ IPv6

| Loại | Dải | Dùng |
| --- | --- | --- |
| Global unicast | `2000::/3` | Định tuyến trên Internet |
| Unique local | `FC00::/7`, thực tế là `FD00::/8` | Nội bộ |
| Link-local | `FE80::/10` | Trong một link, cổng IPv6 nào cũng có |
| Multicast | `FF00::/8` | `FF02::1` mọi node, `FF02::2` mọi router |
| Anycast | Lấy từ dải unicast | Nhiều thiết bị chung một địa chỉ, đến thiết bị gần nhất |

IPv6 không có broadcast.

## 6. Modified EUI-64 Và SLAAC

Tạo 64 bit định danh từ MAC: chèn `FFFE` vào giữa và đảo bit thứ 7.

```text
MAC          00:1A:2B:3C:4D:5E
Interface ID 021A:2BFF:FE3C:4D5E

interface g0/0
 ipv6 address 2001:db8:acad:1::/64 eui-64
```

Với **SLAAC**, router gửi RA chứa prefix, máy tự ghép phần định danh (EUI-64 hoặc ngẫu nhiên) và lấy router làm gateway.

## 7. Tham Khảo

- [RFC 4632 - Classless Inter-domain Routing](https://www.rfc-editor.org/rfc/rfc4632)
- [RFC 4291 - IPv6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291)
