---
layout: page-toc
title: "CCNA 17.04 - 10.6.10 Packet Tracer - Back Up Configuration Files"
permalink: /writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-04/
toc: true
---

[← Quay lại danh sách Quản Trị Mạng](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 10.6.10 Back Up Configuration Files | Cisco Packet Tracer 9.0 | 98/98 |

> Router mới thay còn trắng cấu hình. Bản backup nằm trên TFTP server, kéo về rồi backup lại cả cấu hình lẫn IOS.

## 1. Sơ Đồ

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-04/topology.png)

## 2. Cho Router Thấy TFTP Server

```text
interface g0/0
 ip address 172.16.1.1 255.255.255.0
 no shutdown
```

![Ping TFTP server](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-04/ping-tftp.png)

Gói đầu bị mất do ARP, bốn gói sau thông.

## 3. Khôi Phục Cấu Hình

```text
Router# copy tftp running-config
Address or name of remote host []? 172.16.1.2
Source filename []? RTA-confg
Destination filename [running-config]?
[OK - 785 bytes]
RTA#
```

Dấu nhắc đổi thành `RTA#` là cấu hình đã nạp. `copy` vào running-config chỉ gộp thêm, không bật lại cổng đang tắt:

![Trước khi bật g0/1](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-04/brief-before.png)

```text
interface g0/1
 no shutdown
```

![Sau khi bật g0/1](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-04/brief-after.png)

![PCA ping TFTP server](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-04/pca-ping.png)

## 4. Backup Cấu Hình Và IOS

```text
hostname RTA-1
copy running-config startup-config
```

![Backup cấu hình](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-04/backup-config.png)

![Nội dung flash](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-04/flash.png)

![Backup IOS](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-04/backup-ios.png)

Mỗi dấu `!` là một đợt dữ liệu đã chép xong.

## 5. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Khôi phục xong vẫn mất mạng | Cổng còn `administratively down` | `no shutdown` từng cổng |
| `copy` báo không tìm thấy file | Sai tên, phân biệt hoa thường | Xem tên file trong Services > TFTP |

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-04/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-03/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 3</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-05/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 5 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 6 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-01/">Lab 1: 10.1.5 Packet Tracer - Use CDP to Map a Network</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-02/">Lab 2: 10.2.6  Packet Tracer - Use LLDP to Map a Network</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-03/">Lab 3: 10.3.4 Packet Tracer - Configure and Verify NTP</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 4: 10.6.10 Packet Tracer - Back Up Configuration Files (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-05/">Lab 5: 10.7.6 Packet Tracer - Use a TFTP Server to Upgrade a Cisco IOS Image</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-06/">Lab 6: 10.8.1 Packet Tracer - Configure CDP, LLDP, and NTP</a></li>
    </ul>
  </details>
</div>
