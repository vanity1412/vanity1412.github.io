---
layout: page-toc
title: "CCNA 14.02 - 6.4.5 Packet Tracer - Configure Static NAT"
permalink: /writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-02/
toc: true
---

[← Quay lại danh sách NAT Và PAT](/writeups/ccna-packet-tracer-writeups/14-nat-pat/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 6.4.5 Configure Static NAT | Cisco Packet Tracer 9.0 | 100/100 |

> Cho máy ngoài Internet truy cập Server1 nằm trong mạng private bằng một địa chỉ public cố định.

## 1. Mục Tiêu Bài Lab

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-02/topology.png)

Server1 có địa chỉ trong là `172.16.16.1`, địa chỉ ngoài cần dịch thành `64.100.50.1`.

## 2. Trước Khi Có NAT

PC1 ping được cổng `209.165.201.2` của R1, nhưng mở web đến `172.16.16.1` thì hết thời gian chờ. Internet không có route về dải private:

![PC1 không truy cập được](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-02/pc1-web-before.png)

## 3. Cấu Hình Trên R1

```text
ip nat inside source static 172.16.16.1 64.100.50.1
interface g0/0
 ip nat inside
interface s0/0/0
 ip nat outside
```

## 4. Kiểm Tra

![Ping địa chỉ public](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-02/pc1-ping-after.png)

![PC1 mở web](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-02/pc1-web-after.png)

![show ip nat translations](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-02/r1-nat.png)

Dòng `---` cuối bảng là ánh xạ static. Các dòng `icmp` và `tcp` được tạo thêm theo từng phiên, đều giữ nguyên port.

![show ip nat statistics](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-02/r1-stats.png)

## 5. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Bảng NAT chỉ có dòng static, ping không được | Thiếu hoặc đặt ngược `inside`/`outside` | Kiểm tra bằng `show ip nat statistics` |
| Vẫn không truy cập được | Gõ địa chỉ private | Máy ngoài phải dùng `64.100.50.1` |
| Sai thứ tự địa chỉ | Viết public trước private | Cú pháp là `static <trong> <ngoài>` |

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-02/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-01/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 1</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-03/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 3 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 8 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-01/">Lab 1: 6.2.7 Packet Tracer - Investigate NAT Operation</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 2: 6.4.5 Packet Tracer - Configure Static NAT (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-03/">Lab 3: 6.5.6 Packet Tracer - Configure Dynamic NAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-04/">Lab 4: 6.6.7 Packet Tracer - Configure PAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-05/">Lab 5: 6.8.1 Packet Tracer - Configure NAT for IPv4</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-06/">Lab 6: Dynamic_nat</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-07/">Lab 7: nat_port</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-08/">Lab 8: static_nat</a></li>
    </ul>
  </details>
</div>
