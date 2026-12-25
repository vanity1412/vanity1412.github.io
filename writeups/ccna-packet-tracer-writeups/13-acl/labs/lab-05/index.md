---
layout: page-toc
title: "CCNA 13.05 - 5.4.13 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 2"
permalink: /writeups/ccna-packet-tracer-writeups/13-acl/lab-05/
toc: true
---

[← Quay lại danh sách ACL](/writeups/ccna-packet-tracer-writeups/13-acl/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 5.4.13 Configure Extended IPv4 ACLs, Scenario 2 | Cisco Packet Tracer 9.0 | 100/100 (xem mục 4) |

> Ba máy trong một LAN, mỗi máy bị cấm một dịch vụ đến hai server ngoài Internet. Bài này có một chỗ trình chấm không khớp với đề.

## 1. Mục Tiêu Bài Lab

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-05/topology.png)

| Máy | Bị chặn đến `64.101.255.254` và `64.103.255.254` |
| --- | --- |
| PC1 `172.31.1.101` | HTTP, HTTPS |
| PC2 `172.31.1.102` | FTP |
| PC3 `172.31.1.103` | ICMP |

Mọi traffic còn lại được đi qua. ACL đặt ở `g0/0` của RT1, chiều `in`.

## 2. Cấu Hình Trên RT1

```text
ip access-list extended LimitedAccess
 deny tcp host 172.31.1.101 host 64.101.255.254 eq 80
 deny tcp host 172.31.1.101 host 64.101.255.254 eq 443
 deny tcp host 172.31.1.101 host 64.103.255.254 eq 80
 deny tcp host 172.31.1.101 host 64.103.255.254 eq 443
 deny tcp host 172.31.1.102 host 64.101.255.254 eq 21
 deny tcp host 172.31.1.102 host 64.103.255.254 eq 21
 deny icmp host 172.31.1.103 host 64.101.255.254
 deny icmp host 172.31.1.103 host 64.103.255.254
 permit ip any any
interface g0/0
 ip access-group LimitedAccess in
```

## 3. Kiểm Tra

PC1 mở web thì hết thời gian chờ, PC2 mở được:

![PC1 bị chặn web](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-05/pc1-web-blocked.png)

![PC2 vào được web](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-05/pc2-web-ok.png)

PC2 dùng FTP bị chặn:

![PC2 bị chặn FTP](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-05/pc2-ftp-blocked.png)

PC3 ping bị chặn:

![PC3 bị chặn ping](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-05/pc3-ping-blocked.png)

![show access-lists](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-05/rt1-acl.png)

## 4. Trình Chấm Đòi Thêm ACL Tên `ACL`

Đề bảo đặt tên `LimitedAccess`, nhưng file `.pka` chấm như sau trên Packet Tracer 9.0:

| Cấu hình | Mục ACL (80 điểm) | Mục gắn vào cổng (20 điểm) |
| --- | --- | --- |
| Chỉ có `LimitedAccess` | Sai | Đúng |
| Chỉ có `ACL` | Đúng | Sai |

Mục thứ nhất tìm ACL tên `ACL`, mục thứ hai tìm `LimitedAccess` trên cổng. Để đủ điểm, tạo thêm một ACL tên `ACL` với đúng chín dòng trên, còn cổng vẫn gắn `LimitedAccess`. ACL `ACL` không gắn vào đâu nên không ảnh hưởng gói tin. Ngoài thực tế chỉ cần `LimitedAccess`.

Ảnh ping, web và FTP ở mục 3 chụp khi cổng gắn ACL tên `ACL`, có cùng nội dung. Ảnh `show access-lists` chụp sau khi đã đổi sang `LimitedAccess`.

## 5. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Mất toàn bộ Internet | Thiếu `permit ip any any` | Thêm dòng cuối |
| Chỉ chặn được một server | Thiếu dòng cho server còn lại | Mỗi dịch vụ cần một dòng cho mỗi server |
| Điểm 80 hoặc 20 | Lệch tên ACL như mục 4 | Xem mục 4 |

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-05/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-04/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 4</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/13-acl/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><span></span></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 5 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-01/">Lab 1: 5.1.8 Packet Tracer - Configure Numbered Standard IPv4 ACLs</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-02/">Lab 2: 5.1.9 Packet Tracer - Configure Named Standard IPv4 ACLs</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-03/">Lab 3: 5.2.7 Packet Tracer - Configure and Modify Standard IPv4 ACLs</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-04/">Lab 4: 5.4.12 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 1</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 5: 5.4.13 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 2 (Đang đọc)</strong></li>
    </ul>
  </details>
</div>
