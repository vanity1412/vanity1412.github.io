---
layout: page-toc
title: "CCNA 19 - Lý thuyết tổng hợp WAN"
permalink: /writeups/ccna-packet-tracer-writeups/19-wan/theory/
toc: true
---

Những điều cần nắm trước khi làm lab WAN.

## 1. WAN Là Gì

WAN nối các mạng ở cách xa nhau, thường đi qua hạ tầng thuê của nhà cung cấp. Bên khách hàng cần thiết bị CPE, ranh giới với nhà mạng gọi là điểm phân giới.

## 2. Các Lựa Chọn Thường Gặp

| Công nghệ | Đường truyền | Ai dùng |
| --- | --- | --- |
| DSL | Đường điện thoại | Nhà riêng, văn phòng nhỏ |
| Cable | Cáp đồng trục dùng chung | Nhà riêng |
| Cáp quang (FTTH) | Sợi quang | Nhà và doanh nghiệp |
| 4G, 5G | Vô tuyến | Di động, dự phòng |
| Leased line | Kênh thuê riêng | Doanh nghiệp cần băng thông cố định |
| Metro Ethernet | Ethernet qua cáp quang | Nối chi nhánh trong thành phố |
| MPLS | Mạng của nhà cung cấp | Nối nhiều site |
| VPN qua Internet | Đường Internet có mã hóa | Chi nhánh, làm việc từ xa |

## 3. Public Và Private

Private WAN (leased line, Metro Ethernet, MPLS) không đi qua Internet công cộng. Public WAN (DSL, cable, di động) rẻ hơn, cần VPN nếu chở dữ liệu nội bộ.

## 4. Tham Khảo

- Đề bài Packet Tracer 7.6.1 của Cisco Networking Academy.
- [RFC 4364 - BGP/MPLS IP VPNs](https://www.rfc-editor.org/rfc/rfc4364)
