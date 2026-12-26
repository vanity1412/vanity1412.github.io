---
layout: page-toc
title: "CCNP Enterprise - Phương Pháp Xử Lý Sự Cố (TSHOOT, ENARSI)"
permalink: /writeups/ccnp/ent-xu-ly-su-co/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Riêng cho giao thức định tuyến: [xử lý sự cố OSPF, IS-IS, BGP](/writeups/ccnp/xu-ly-su-co-dinh-tuyen/).

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

Sửa lỗi giống khám bệnh: hỏi triệu chứng, đo, loại trừ, rồi mới kê thuốc. Gõ lệnh sửa trước khi biết nguyên nhân thường tạo thêm lỗi thứ hai.

## 1. Quy Trình

[![Ba hướng tiếp cận theo mô hình OSI](/assets/img/diagrams/ts-approaches.svg)](/assets/img/diagrams/ts-approaches.svg)

1. **Định nghĩa** vấn đề: ai, cái gì, từ lúc nào, vừa đổi gì.
2. **Thu thập**: log, `show`, so với trạng thái bình thường.
3. **Đặt giả thuyết** và loại trừ.
4. **Thử một thay đổi**, có đường lùi.
5. **Xác nhận** với người báo lỗi.
6. **Ghi lại**.

| Cách tiếp cận | Bắt đầu từ | Hợp khi |
| --- | --- | --- |
| Bottom-up | Cáp, cổng | Nghi lỗi vật lý |
| Top-down | Ứng dụng | Một ứng dụng hỏng |
| Divide and conquer | Ping ở layer 3 | Chưa rõ tầng nào |
| Follow the path | Đi từng chặng | Đường đi rõ ràng |
| So cấu hình | Thiết bị đang chạy tốt | Có bản chuẩn |

## 2. Công Cụ

```text
show logging
show ip interface brief
show interfaces counters errors
ping 10.1.1.1 source Loopback0 size 1500 df-bit
traceroute 10.1.1.1 source Vlan10
debug condition interface GigabitEthernet1
monitor session 1 source interface GigabitEthernet1/0/5
monitor session 1 destination interface GigabitEthernet1/0/24
monitor capture CAP interface GigabitEthernet1 both match any
```

`debug` không lọc trên thiết bị đang chạy thật có thể làm treo CPU; dùng debug có điều kiện và nhớ `undebug all`.

| Bộ đếm lỗi cổng | Thường do |
| --- | --- |
| CRC, input error | Cáp, nhiễu, duplex |
| Late collision | Lệch duplex |
| Output drop | Nghẽn |
| Giant / MTU | Lệch MTU hoặc thiếu chỗ cho tag, label |

## 3. Bảng Tra Theo Triệu Chứng

| Triệu chứng | Kiểm tra theo thứ tự |
| --- | --- |
| Một máy không ra mạng | Cổng, VLAN, địa chỉ, gateway, ARP |
| Cả VLAN mất | Trunk allowed, SVI up, gateway FHRP, STP |
| Không nhận DHCP | Pool, `ip helper-address`, snooping trust, đường về của server |
| Ping được, web không | DNS, ACL, MTU/MSS, NAT |
| Ping nhỏ được, gói lớn không | MTU trên đường, tunnel, `df-bit` |
| Chậm từng lúc | CPU, lỗi cổng, STP đổi liên tục, route flap |
| Một chiều | Đường về, ACL chiều ngược, uRPF, bất đối xứng qua firewall |

SVI chỉ `up/up` khi VLAN tồn tại và có ít nhất một cổng trong VLAN đó đang forwarding.

## 4. Bài Tập

**1.** PC ping được gateway, không ping được server khác subnet; server ping được gateway của nó. Ba chỗ cần xem?

**2.** SSH tới thiết bị được, `copy` file lớn qua VPN thì treo. Nghi gì?

**3.** DHCP ngừng hoạt động sau khi bật DHCP snooping. Vì sao?

<details markdown="1">
<summary>Đáp án</summary>

1. Route chiều đi, route chiều về, ACL trên đường.
2. MTU/MSS của tunnel.
3. Cổng hướng server chưa `ip dhcp snooping trust`.

</details>
