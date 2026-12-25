---
layout: page-toc
title: "CCNA 14.06 - Dynamic_nat"
permalink: /writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-06/
toc: true
---

[← Quay lại danh sách NAT Và PAT](/writeups/ccna-packet-tracer-writeups/14-nat-pat/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| `Dynamic_nat.pkt` | Cisco Packet Tracer 9.0 | File tự luyện, không chấm điểm |

> File đã cấu hình sẵn dynamic NAT. Việc làm ở đây là đọc cấu hình, cho traffic chạy và xem pool hai địa chỉ cạn khi có máy thứ ba.

## 1. Mục Tiêu Bài Lab

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-06/topology.png)

## 2. Cấu Hình Có Sẵn Trên Router0

```text
interface GigabitEthernet0/0
 ip nat inside
interface GigabitEthernet0/1
 ip nat outside
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat pool DynamicNat 209.165.200.9 209.165.200.10 netmask 255.255.255.252
ip nat inside source list 1 pool DynamicNat
```

## 3. Kiểm Tra

Ping PC0 `209.165.200.2` lần lượt từ Server0, Server1 rồi Server2. Hai máy đầu đi được, gói đầu tiên của Server0 mất do còn chờ ARP:

![Server0 ping được](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-06/server0-ping.png)

Server2 mất cả bốn gói:

![Server2 không ra được](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-06/server2-ping.png)

![show ip nat translations](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-06/nat.png)

Bảng chỉ có `.253` và `.254`, mỗi máy giữ một địa chỉ của pool.

![show ip nat statistics](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-06/stats.png)

`allocated 2 (100%)` nghĩa là pool đã hết. Muốn cả bốn server ra được thì thêm `overload`, hoặc dùng PAT như [lab 7](/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-07/).

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-05/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 5</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-07/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 7 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 8 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-01/">Lab 1: 6.2.7 Packet Tracer - Investigate NAT Operation</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-02/">Lab 2: 6.4.5 Packet Tracer - Configure Static NAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-03/">Lab 3: 6.5.6 Packet Tracer - Configure Dynamic NAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-04/">Lab 4: 6.6.7 Packet Tracer - Configure PAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-05/">Lab 5: 6.8.1 Packet Tracer - Configure NAT for IPv4</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 6: Dynamic_nat (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-07/">Lab 7: nat_port</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-08/">Lab 8: static_nat</a></li>
    </ul>
  </details>
</div>
