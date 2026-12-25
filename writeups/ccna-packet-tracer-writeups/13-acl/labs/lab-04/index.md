---
layout: page-toc
title: "CCNA 13.04 - 5.4.12 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 1"
permalink: /writeups/ccna-packet-tracer-writeups/13-acl/lab-04/
toc: true
---

[← Quay lại danh sách ACL](/writeups/ccna-packet-tracer-writeups/13-acl/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 5.4.12 Configure Extended IPv4 ACLs, Scenario 1 | Cisco Packet Tracer 9.0 | 100/100 |

> Cùng một server, PC1 chỉ được dùng FTP, PC2 chỉ được dùng web, cả hai đều được ping.

## 1. Mục Tiêu Bài Lab

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-04/topology.png)

| Nguồn | Được phép đến server `172.22.34.62` | ACL | Cổng |
| --- | --- | --- | --- |
| `172.22.34.64/27` (PC1) | FTP, ICMP | `100` | `g0/0` in |
| `172.22.34.96/28` (PC2) | HTTP, ICMP | `HTTP_ONLY` | `g0/1` in |

ACL extended biết rõ đích nên đặt sát nguồn.

## 2. Cấu Hình Trên R1

```text
access-list 100 permit tcp 172.22.34.64 0.0.0.31 host 172.22.34.62 eq ftp
access-list 100 permit icmp 172.22.34.64 0.0.0.31 host 172.22.34.62
interface g0/0
 ip access-group 100 in

ip access-list extended HTTP_ONLY
 permit tcp 172.22.34.96 0.0.0.15 host 172.22.34.62 eq www
 permit icmp 172.22.34.96 0.0.0.15 host 172.22.34.62
interface g0/1
 ip access-group HTTP_ONLY in
```

Hai wildcard khác nhau vì hai LAN khác kích thước: `/27` là `0.0.0.31`, `/28` là `0.0.0.15`.

## 3. Kiểm Tra

PC1 ping được server nhưng không ping được PC2, vì ACL `100` chỉ cho đến đúng một host:

![PC1 không đến được PC2](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-04/pc1-pc2-blocked.png)

FTP từ PC1 đến được lời nhắc đăng nhập, tức là kết nối đã qua ACL:

![FTP từ PC1](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-04/pc1-ftp.png)

PC2 mở được trang web:

![Web từ PC2](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-04/pc2-web.png)

PC2 dùng FTP thì hết thời gian chờ:

![PC2 bị chặn FTP](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-04/pc2-ftp-blocked.png)

![show access-lists](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-04/r1-acl.png)

## 4. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Web hoặc FTP được nhưng ping không | Thiếu dòng `permit icmp` | Thêm dòng ICMP |
| Chặn nhầm một phần LAN | Sai wildcard | Tính lại từ subnet mask |
| Không lọc được gì | Gắn `out` thay vì `in` | `ip access-group ... in` trên cổng LAN |

## 5. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-04/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-03/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 3</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/13-acl/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-05/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 5 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 5 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-01/">Lab 1: 5.1.8 Packet Tracer - Configure Numbered Standard IPv4 ACLs</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-02/">Lab 2: 5.1.9 Packet Tracer - Configure Named Standard IPv4 ACLs</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-03/">Lab 3: 5.2.7 Packet Tracer - Configure and Modify Standard IPv4 ACLs</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 4: 5.4.12 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 1 (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-05/">Lab 5: 5.4.13 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 2</a></li>
    </ul>
  </details>
</div>
