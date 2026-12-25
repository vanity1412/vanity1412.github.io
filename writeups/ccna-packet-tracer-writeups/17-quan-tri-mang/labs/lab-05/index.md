---
layout: page-toc
title: "CCNA 17.05 - 10.7.6 Packet Tracer - Use a TFTP Server to Upgrade a Cisco IOS Image"
permalink: /writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-05/
toc: true
---

[← Quay lại danh sách Quản Trị Mạng](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 10.7.6 Use a TFTP Server to Upgrade a Cisco IOS Image | Cisco Packet Tracer 9.0 | 75/75 |

> Nâng IOS cho router R2 và switch S1 từ TFTP server, đồng thời backup IOS của R1.

## 1. Sơ Đồ

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-05/topology.png)

TFTP server là `192.168.2.254`. Bật dịch vụ tại Services > TFTP trước khi copy.

## 2. Nâng Cấp Router R2

```text
copy tftp: flash:
! 192.168.2.254
! c1900-universalk9-mz.SPA.155-3.M4a.bin
```

![Copy IOS về R2](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-05/r2-copy.png)

![Flash của R2](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-05/r2-flash.png)

Flash còn đủ chỗ nên bản cũ `151-4.M4` được giữ lại làm đường lui.

```text
boot system flash c1900-universalk9-mz.SPA.155-3.M4a.bin
copy running-config startup-config
reload
```

![R2 đang chạy image mới](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-05/r2-version.png)

## 3. Nâng Cấp Switch S1

```text
copy tftp: flash:
! c2960-lanbasek9-mz.150-2.SE4.bin
boot system c2960-lanbasek9-mz.150-2.SE4.bin
```

![Copy IOS về S1](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-05/s1-copy.png)

![Flash của S1](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-05/s1-flash.png)

Sau khi reload, S1 chạy `15.0(2)SE4`:

![show version trên S1](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-05/s1-version.png)

## 4. Backup IOS Của R1

![Flash của R1](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-05/r1-flash.png)

```text
copy flash: tftp:
! isr4300-universalk9.03.16.05.S.155-3.S5-ext.SPA.bin
! 192.168.2.254
```

File này gần 487 MB nên chạy lâu hơn hẳn. Phải chờ dấu `!` chạy hết và có dấu nhắc trở lại rồi mới chấm, nếu không mục này bị tính sai.

## 5. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Reload xong vẫn bản cũ | Thiếu `boot system` hoặc chưa lưu | Gõ lại rồi `copy run start` |
| `copy` báo lỗi cú pháp | Thiếu dấu `:` sau `flash` | `copy flash: tftp:` |

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-05/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-04/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 4</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-06/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 6 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 6 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-01/">Lab 1: 10.1.5 Packet Tracer - Use CDP to Map a Network</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-02/">Lab 2: 10.2.6  Packet Tracer - Use LLDP to Map a Network</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-03/">Lab 3: 10.3.4 Packet Tracer - Configure and Verify NTP</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-04/">Lab 4: 10.6.10 Packet Tracer - Back Up Configuration Files</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 5: 10.7.6 Packet Tracer - Use a TFTP Server to Upgrade a Cisco IOS Image (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-06/">Lab 6: 10.8.1 Packet Tracer - Configure CDP, LLDP, and NTP</a></li>
    </ul>
  </details>
</div>
