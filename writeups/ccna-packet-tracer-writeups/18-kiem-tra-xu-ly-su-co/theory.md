---
layout: page-toc
title: "CCNA 18 - Lý thuyết tổng hợp Kiểm tra và xử lý sự cố"
permalink: /writeups/ccna-packet-tracer-writeups/18-kiem-tra-xu-ly-su-co/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab xử lý sự cố.

## 1. Quy Trình

1. Xác định triệu chứng: ai không đến được ai.
2. Khoanh vùng theo lớp.
3. Đưa ra một giả thuyết và kiểm tra.
4. Sửa một chỗ, rồi thử lại.
5. Ghi lại nguyên nhân và cách sửa.

## 2. Ba Cách Đi

| Cách | Bắt đầu từ |
| --- | --- |
| Bottom-up | Dây và đèn link |
| Top-down | Ứng dụng |
| Divide and conquer | Ping ở lớp 3 rồi đi lên hoặc xuống |

## 3. Chuỗi Ping

`127.0.0.1` rồi IP của chính máy, gateway, máy ở mạng xa, cuối cùng là tên miền. Bước nào hỏng thì lỗi nằm quanh đó.

## 4. Lệnh

| Lệnh | Cho biết |
| --- | --- |
| `ipconfig /all` | IP, mask, gateway, DNS |
| `show ip interface brief` | Cổng nào xuống |
| `show ip route` | Có đường đến đích không |
| `show vlan brief`, `show interfaces trunk` | Lỗi lớp 2 |
| `show access-lists` | ACL đang chặn gì |
| `show cdp neighbors` | Cắm đúng cổng chưa |
