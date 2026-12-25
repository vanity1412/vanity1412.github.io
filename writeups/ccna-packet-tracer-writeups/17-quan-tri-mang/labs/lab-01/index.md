---
layout: page-toc
title: "CCNA 17.01 - 10.1.5 Packet Tracer - Use CDP to Map a Network"
permalink: /writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-01/
toc: true
---

[← Quay lại danh sách Quản Trị Mạng](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 10.1.5 Use CDP to Map a Network | Cisco Packet Tracer 9.0 | Chưa thực hành |

> Bài này đi từ router Edge1 sang văn phòng chi nhánh bằng SSH, rồi dùng CDP lần ra từng thiết bị để vẽ lại sơ đồ mạng. Mình chưa làm, nên bên dưới chỉ là hướng làm, chưa có ảnh hay kết quả.

## 1. Mục Tiêu

- Vào Edge1 bằng SSH, từ đó SSH tiếp sang `209.165.200.10`.
- Bật CDP trên Branch-Edge nhưng tắt ở cổng ra ISP.
- Lần theo từng hàng xóm, ghi hostname, cổng và IP.
- Tìm tên switch chưa có địa chỉ IP.

Tài khoản và mật khẩu có trong phần đề của file lab.

## 2. Các Lệnh Chính

```text
! trên Admin-PC
ssh -l admin01 192.168.1.1

! trên Edge1
ssh -l branchadmin 209.165.200.10

! trên Branch-Edge
configure terminal
 cdp run
 interface s0/0/1
  no cdp enable
 end
show cdp neighbors
show cdp neighbors detail
```

Mỗi khi `show cdp neighbors detail` cho ra IP mới, SSH sang đó và chạy lại hai lệnh `show`.

## 3. Lỗi Thường Gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| `% CDP is not enabled` | CDP đang tắt toàn thiết bị | `cdp run` |
| Chưa thấy hàng xóm | CDP gửi theo chu kỳ | Bấm Fast Forward |

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><span></span></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-02/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 2 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 6 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><strong>→ Lab 1: 10.1.5 Packet Tracer - Use CDP to Map a Network (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-02/">Lab 2: 10.2.6  Packet Tracer - Use LLDP to Map a Network</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-03/">Lab 3: 10.3.4 Packet Tracer - Configure and Verify NTP</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-04/">Lab 4: 10.6.10 Packet Tracer - Back Up Configuration Files</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-05/">Lab 5: 10.7.6 Packet Tracer - Use a TFTP Server to Upgrade a Cisco IOS Image</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-06/">Lab 6: 10.8.1 Packet Tracer - Configure CDP, LLDP, and NTP</a></li>
    </ul>
  </details>
</div>
