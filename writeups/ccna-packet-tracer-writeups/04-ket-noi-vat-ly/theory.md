---
layout: page-toc
title: "CCNA 04 - Lý thuyết tổng hợp Kết nối vật lý"
permalink: /writeups/ccna-packet-tracer-writeups/04-ket-noi-vat-ly/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab kết nối vật lý.

## 1. Loại Cáp

| Cáp | Nối |
| --- | --- |
| Thẳng (straight-through) | Thiết bị khác loại: PC với switch, switch với router |
| Chéo (crossover) | Cùng loại: switch với switch, router với router, PC với router |
| Console (rollover) | PC với cổng console để cấu hình |
| Serial | Router với router qua WAN |
| Quang | Đường dài, băng thông cao |

Nhiều cổng hiện nay tự đảo chiều (auto-MDIX), nhưng đề lab vẫn chấm theo loại cáp.

## 2. Đèn Link

Xanh là thông, cam là switch đang chạy STP, đỏ là chưa lên. Cổng router mặc định tắt, cần `no shutdown`. Đầu DCE của cáp serial cần `clock rate`.

## 3. Kiểm Tra

| Lệnh | Cho biết |
| --- | --- |
| `show ip interface brief` | `up/up` là tốt |
| `show interfaces` | Lỗi, duplex, tốc độ |
| `show controllers serial` | Đầu DCE hay DTE |

## 4. Cáp Đồng Và Cáp Quang

| Loại | Đặc điểm |
| --- | --- |
| Cáp đồng xoắn đôi | Tối đa 100 m, rẻ, cấp được PoE, chịu nhiễu kém hơn quang |
| Quang multimode | Lõi lớn, nguồn LED hoặc VCSEL, vài trăm mét |
| Quang single-mode | Lõi rất nhỏ, nguồn laser, hàng chục km |

Ethernet chạy point-to-point khi nối qua switch (full-duplex). Môi trường dùng chung (hub, Wi-Fi) phải tranh chấp, hub chỉ chạy half-duplex.

## 5. Đọc Lỗi Trên `show interfaces`

| Dấu hiệu | Nguyên nhân hay gặp |
| --- | --- |
| CRC, input errors tăng | Cáp hỏng, đầu bấm kém, nhiễu |
| Late collisions | Lệch duplex hoặc cáp quá dài |
| Collisions trên cổng full-duplex | Lệch duplex |
| Runts, giants | Frame quá nhỏ hoặc quá lớn, card lỗi, lệch MTU |
| `down/down` | Không cắm, sai cáp, hoặc đầu kia tắt |
| `administratively down` | Chưa `no shutdown` |
| `up/down` | Lớp 2 lỗi: sai encapsulation, thiếu clock rate, không có keepalive |

## 6. Tham Khảo

- Đề bài Packet Tracer chương Physical Layer của Cisco Networking Academy.
