---
layout: page-toc
title: "CCNA 17.03 - 10.3.4 Packet Tracer - Configure and Verify NTP"
permalink: /writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-03/
toc: true
---

[← Quay lại danh sách Quản Trị Mạng](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 10.3.4 Configure and Verify NTP | Cisco Packet Tracer 9.0 | 20/20 |

> Hai router đang chạy đồng hồ mặc định năm 1993. Trỏ chúng về NTP server N1 để giờ khớp nhau, đọc log mới có ý nghĩa.

## 1. Sơ Đồ

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-03/topology.png)

N1 là `209.165.200.225`, R1 là `.226`, R2 là `.227`, cùng một LAN.

## 2. Trước Khi Cấu Hình

![Đồng hồ R1 trước khi cấu hình](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-03/r1-before.png)

Nguồn giờ là `hardware calendar`.

## 3. Cấu Hình

```text
! R1 và R2
ntp server 209.165.200.225
```

## 4. Kiểm Tra

Bấm Fast Forward vài lần rồi xem lại.

![R1 sau khi đồng bộ](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-03/r1-after.png)

![R2 sau khi đồng bộ](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-03/r2-after.png)

Cả hai báo `Time source is NTP` và cùng ngày. Lệnh `show ntp status` và `show ntp associations` cho biết stratum và server đang được chọn.

## 5. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Vẫn là `hardware calendar` | Chưa đủ thời gian đồng bộ | Chờ thêm hoặc Fast Forward |
| Không đồng bộ được | Không ping tới server, hoặc NTP trên server đang tắt | Kiểm tra IP và Services > NTP |

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-03/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-02/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 2</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-04/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 4 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 6 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-01/">Lab 1: 10.1.5 Packet Tracer - Use CDP to Map a Network</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-02/">Lab 2: 10.2.6  Packet Tracer - Use LLDP to Map a Network</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 3: 10.3.4 Packet Tracer - Configure and Verify NTP (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-04/">Lab 4: 10.6.10 Packet Tracer - Back Up Configuration Files</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-05/">Lab 5: 10.7.6 Packet Tracer - Use a TFTP Server to Upgrade a Cisco IOS Image</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-06/">Lab 6: 10.8.1 Packet Tracer - Configure CDP, LLDP, and NTP</a></li>
    </ul>
  </details>
</div>
