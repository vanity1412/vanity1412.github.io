---
layout: page-toc
title: "CCNA 14.08 - static_nat"
permalink: /writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-08/
toc: true
---

[← Quay lại danh sách NAT Và PAT](/writeups/ccna-packet-tracer-writeups/14-nat-pat/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| `static_nat.pkt` | Cisco Packet Tracer 9.0 | File tự luyện, không chấm điểm |

> Hai server trong mạng private, mỗi server được gán cố định một địa chỉ public để máy ngoài truy cập vào.

## 1. Mục Tiêu Bài Lab

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-08/topology.png)

## 2. Cấu Hình Có Sẵn Trên Router0

```text
interface GigabitEthernet0/0
 ip nat inside
interface GigabitEthernet0/1
 ip nat outside
ip nat inside source static 192.168.10.254 209.165.200.10
ip nat inside source static 192.168.10.253 209.165.200.11
```

## 3. Kiểm Tra Từ PC0

PC0 nằm phía ngoài, gọi vào bằng địa chỉ public:

![PC0 ping Server0](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-08/pc0-ping.png)

![PC0 mở web](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-08/pc0-web.png)

![show ip nat translations](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-08/nat.png)

Hai dòng `---` là ánh xạ static. Các dòng còn lại sinh ra từ lượt ping và phiên web.

![show ip nat statistics](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-08/stats.png)

## 4. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Ngoài gọi vào không được | Thiếu `ip nat outside` | Kiểm tra cổng `g0/1` |
| Gọi `192.168.10.254` từ ngoài không được | Dùng địa chỉ private | Gọi `209.165.200.10` |

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-07/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 7</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><span></span></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 8 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-01/">Lab 1: 6.2.7 Packet Tracer - Investigate NAT Operation</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-02/">Lab 2: 6.4.5 Packet Tracer - Configure Static NAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-03/">Lab 3: 6.5.6 Packet Tracer - Configure Dynamic NAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-04/">Lab 4: 6.6.7 Packet Tracer - Configure PAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-05/">Lab 5: 6.8.1 Packet Tracer - Configure NAT for IPv4</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-06/">Lab 6: Dynamic_nat</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-07/">Lab 7: nat_port</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 8: static_nat (Đang đọc)</strong></li>
    </ul>
  </details>
</div>
