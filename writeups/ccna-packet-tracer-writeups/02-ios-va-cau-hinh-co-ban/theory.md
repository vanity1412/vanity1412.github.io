---
layout: page-toc
title: "CCNA 02 - Lý thuyết tổng hợp IOS và cấu hình cơ bản"
permalink: /writeups/ccna-packet-tracer-writeups/02-ios-va-cau-hinh-co-ban/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab IOS cơ bản.

## 1. Các Mode

| Dấu nhắc | Mode | Vào bằng |
| --- | --- | --- |
| `Switch>` | User EXEC | Đăng nhập |
| `Switch#` | Privileged EXEC | `enable` |
| `Switch(config)#` | Global config | `configure terminal` |
| `Switch(config-if)#` | Interface | `interface ...` |

`exit` lùi một mức, `end` về thẳng privileged. `?` liệt kê lệnh, phím Tab hoàn thành lệnh.

## 2. Cấu Hình Ban Đầu

```text
hostname S1
banner motd # Chi nguoi duoc phep #
line console 0
 logging synchronous
interface vlan 1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
```

Đặt mật khẩu cho console, VTY và `enable secret` theo đề bài.

## 3. Hai File Cấu Hình

`running-config` nằm trong RAM, mất khi tắt máy. `startup-config` nằm trong NVRAM. Lưu bằng `copy running-config startup-config`.

## 4. Kiểm Tra

| Lệnh | Cho biết |
| --- | --- |
| `show running-config` | Cấu hình đang chạy |
| `show ip interface brief` | IP và trạng thái cổng |
| `show version` | Model, phiên bản IOS |

## 5. Các Cách Truy Cập Quản Trị

| Cách | Ghi chú |
| --- | --- |
| Console | Cắm dây trực tiếp, dùng khi chưa có IP |
| Telnet | Gửi rõ cả mật khẩu, nên tránh |
| SSH | Mã hóa, là lựa chọn mặc định |
| HTTP, HTTPS | Giao diện web, ưu tiên HTTPS |
| TACACS+, RADIUS | Xác thực tập trung qua server |
| Cloud managed | Quản lý qua trang của nhà cung cấp, ví dụ Meraki |

## 6. Lệnh Chẩn Đoán Hay Dùng

| Lệnh | Cho biết |
| --- | --- |
| `show logging` | Log đã lưu trên thiết bị |
| `ping` rồi Enter (extended ping) | Chọn địa chỉ nguồn, kích thước, số lần gửi |
| `traceroute` | Đường đi từng hop |
| `show interfaces` | Lỗi vật lý, duplex, tốc độ |
