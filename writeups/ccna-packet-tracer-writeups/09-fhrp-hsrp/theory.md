---
layout: page-toc
title: "CCNA 09 - Lý thuyết tổng hợp FHRP và HSRP"
permalink: /writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/theory/
toc: true
---

Những điều cần nắm trước khi làm lab HSRP.

## 1. Vấn Đề

Máy trạm chỉ có một default gateway. Router gateway hỏng thì cả LAN mất đường ra, dù còn router khác. FHRP cho nhiều router chia sẻ một **IP ảo** và một **MAC ảo**, máy trạm trỏ về IP ảo.

| Giao thức | Của ai | Ghi chú |
| --- | --- | --- |
| HSRP | Cisco | Một active, một standby |
| VRRP | Chuẩn mở | Một master, các backup |
| GLBP | Cisco | Chia tải giữa nhiều router |

## 2. Chọn Active

Priority cao hơn thắng, mặc định `100`. Bằng nhau thì IP cổng lớn hơn thắng. Không bật `preempt` thì router mạnh hơn quay lại cũng không giành lại vai trò.

Hello mặc định 3 giây, hold 10 giây, nên chuyển đổi mất khoảng 10 giây.

## 3. Cấu Hình

```text
interface g0/1
 standby version 2
 standby 1 ip 192.168.1.254
 standby 1 priority 150
 standby 1 preempt
```

Router standby chỉ cần `version`, group và IP ảo giống hệt. MAC ảo của HSRP v2 có dạng `0000.0C9F.Fxxx`, với `xxx` là số group viết ở hệ 16 (group 10 là `00A`). Bản v1 dùng `0000.0C07.ACxx`.

## 4. Kiểm Tra

| Lệnh | Cho biết |
| --- | --- |
| `show standby` | Trạng thái, priority, IP và MAC ảo |
| `show standby brief` | Tóm tắt từng group |
| `tracert` từ PC | Đang đi qua router nào |

## 5. Lỗi Hay Gặp

- Hai router khác số group hoặc khác version.
- PC vẫn trỏ gateway vào IP thật của một router.
- Hai router không thấy nhau qua LAN nên cả hai cùng `Active`.

## 6. VRRP Và Cách Đọc Trạng Thái

| | HSRP | VRRP |
| --- | --- | --- |
| Vai trò | Active, Standby | Master, Backup |
| Priority mặc định | 100 | 100 |
| Preempt | Tắt | Bật |
| Hello | 3 giây | Advertisement 1 giây |
| Multicast | `224.0.0.2` (v1), `224.0.0.102` (v2) | `224.0.0.18` |
| MAC ảo | `0000.0C07.ACxx`, `0000.0C9F.Fxxx` | `0000.5E00.01xx` |

VRRP cho phép dùng chính IP thật của một router làm IP ảo, router đó luôn là Master. Đọc bằng `show vrrp brief` hoặc `show standby brief`: xem ai đang giữ vai trò, priority và có preempt không. Hai router cùng Active hoặc Master nghĩa là chúng không nghe được nhau.

## 7. Tham Khảo

- Đề bài Packet Tracer 9.3.3 của Cisco Networking Academy.
- [RFC 2281 - Cisco Hot Standby Router Protocol](https://www.rfc-editor.org/rfc/rfc2281)
