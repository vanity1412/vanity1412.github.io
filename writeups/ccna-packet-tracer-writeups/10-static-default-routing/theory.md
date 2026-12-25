---
layout: page-toc
title: "CCNA 10 - Lý thuyết tổng hợp Static và Default Routing"
permalink: /writeups/ccna-packet-tracer-writeups/10-static-default-routing/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab định tuyến tĩnh.

## 1. Cú Pháp

```text
ip route <mạng> <mask> <next-hop | cổng ra> [AD]
ip route 0.0.0.0 0.0.0.0 <next-hop>
ipv6 route 2001:db8:acad:2::/64 2001:db8:acad:3::1
ipv6 route ::/0 s0/0/0
```

## 2. Các Loại

| Loại | Dùng khi |
| --- | --- |
| Static thường | Biết rõ mạng đích |
| Default | Mọi đích còn lại, thường ra Internet |
| Host route `/32` | Một máy cụ thể |
| Floating static | Đường dự phòng, AD lớn hơn đường chính |

AD mặc định: connected `0`, static `1`, OSPF `110`.

## 3. Chọn Đường

Router chọn route có prefix khớp dài nhất, rồi mới đến AD và metric.

## 4. Kiểm Tra

| Lệnh | Cho biết |
| --- | --- |
| `show ip route static` | `S` là static, `S*` là default |
| `show ipv6 route` | Bảng IPv6 |
| `traceroute` | Gói dừng ở đâu |

Luôn kiểm tra cả chiều về: request đến được nhưng router đích không biết đường trả lời.

## 5. Đọc Bảng Định Tuyến

```text
O     10.1.2.0/24 [110/65] via 10.1.1.2, 00:05:12, Serial0/0/0
S*    0.0.0.0/0 [1/0] via 209.165.200.226
```

| Thành phần | Trong ví dụ |
| --- | --- |
| Mã nguồn route | `O` OSPF, `S` static, `C` connected, `L` local, `*` ứng viên default |
| Prefix và mask | `10.1.2.0/24` |
| `[AD/metric]` | `[110/65]` |
| Next hop, cổng ra | `10.1.1.2`, `Serial0/0/0` |

Dòng `Gateway of last resort` cho biết gói không khớp route nào sẽ đi đâu. Thứ tự quyết định: prefix khớp dài nhất, sau đó AD, sau đó metric.
