---
layout: page-toc
title: "CCNA 17.02 - 10.2.6  Packet Tracer - Use LLDP to Map a Network"
permalink: /writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-02/
toc: true
---

[← Quay lại danh sách Quản Trị Mạng](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 10.2.6 Use LLDP to Map a Network | Cisco Packet Tracer 9.0 | Chưa thực hành |

> Giống bài CDP nhưng dùng LLDP, chuẩn mở IEEE 802.1AB. Mình chưa làm, nên bên dưới chỉ là hướng làm, chưa có ảnh hay kết quả.

## 1. Mục Tiêu

- Trên Edge: tắt CDP, bật LLDP, cổng `g0/0` chỉ nhận không gửi.
- SSH sang văn phòng chi nhánh `209.165.200.10`.
- Bật LLDP trên RBO-Edge, tắt hẳn ở cổng ra Internet.
- Lần theo từng hàng xóm để hoàn thành bảng địa chỉ.

Tài khoản và mật khẩu có trong phần đề của file lab.

## 2. Các Lệnh Chính

```text
! Edge
no cdp run
lldp run
interface g0/0
 no lldp transmit

! RBO-Edge
lldp run
interface g0/0
 no lldp transmit
 no lldp receive

show lldp neighbors
show lldp neighbors detail
```

`transmit` và `receive` bật tắt độc lập theo từng cổng, khác CDP chỉ có một công tắc `cdp enable`.

## 3. Lỗi Thường Gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| `% LLDP is not enabled` | Chưa bật toàn cục | `lldp run` |
| S1 không thấy Edge | Đúng theo đề, vì Edge đã `no lldp transmit` | Không cần sửa |

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-01/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 1</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-03/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 3 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 6 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-01/">Lab 1: 10.1.5 Packet Tracer - Use CDP to Map a Network</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 2: 10.2.6  Packet Tracer - Use LLDP to Map a Network (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-03/">Lab 3: 10.3.4 Packet Tracer - Configure and Verify NTP</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-04/">Lab 4: 10.6.10 Packet Tracer - Back Up Configuration Files</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-05/">Lab 5: 10.7.6 Packet Tracer - Use a TFTP Server to Upgrade a Cisco IOS Image</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-06/">Lab 6: 10.8.1 Packet Tracer - Configure CDP, LLDP, and NTP</a></li>
    </ul>
  </details>
</div>
