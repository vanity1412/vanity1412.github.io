---
layout: page-toc
title: "CCNA 14.04 - 6.6.7 Packet Tracer - Configure PAT"
permalink: /writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-04/
toc: true
---

[← Quay lại danh sách NAT Và PAT](/writeups/ccna-packet-tracer-writeups/14-nat-pat/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 6.6.7 Configure PAT | Cisco Packet Tracer 9.0 | 100/100 |

> Hai cách làm PAT: R1 dùng pool kèm `overload`, R2 dùng luôn địa chỉ của cổng ra Internet.

## 1. Mục Tiêu Bài Lab

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-04/topology.png)

## 2. PAT Với Pool Trên R1

```text
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat pool ANY_POOL_NAME 209.165.200.233 209.165.200.234 netmask 255.255.255.252
ip nat inside source list 1 pool ANY_POOL_NAME overload
interface s0/1/0
 ip nat outside
interface g0/0/0
 ip nat inside
interface g0/0/1
 ip nat inside
```

Bốn máy PC1, L1, PC2, L2 đều mở được web của Server1:

![PC1 mở web](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-04/pc1-web.png)

![NAT trên R1](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-04/r1-nat.png)

Cả bốn phiên dùng chung `209.165.200.233`, mỗi phiên một port. Pool còn địa chỉ thứ hai chưa dùng đến:

![Thống kê trên R1](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-04/r1-stats.png)

## 3. PAT Theo Cổng Trên R2

```text
access-list 2 permit 172.17.0.0 0.0.255.255
ip nat inside source list 2 interface s0/1/1 overload
interface s0/1/1
 ip nat outside
interface g0/0/0
 ip nat inside
interface g0/0/1
 ip nat inside
```

![NAT trên R2](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-04/r2-nat.png)

Địa chỉ inside global là `209.165.202.130`, chính là IP của `s0/1/1`.

![Thống kê trên R2](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-04/r2-stats.png)

Mục `Dynamic mappings` của R2 để trống vì không có pool nào để liệt kê.

## 4. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Chỉ vài máy ra được | Quên `overload` | Thêm `overload` vào lệnh `ip nat inside source` |
| Một LAN không được dịch | Thiếu `ip nat inside` trên một cổng | Đặt trên cả `g0/0/0` và `g0/0/1` |

## 5. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-04/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-03/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 3</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-05/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 5 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 8 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-01/">Lab 1: 6.2.7 Packet Tracer - Investigate NAT Operation</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-02/">Lab 2: 6.4.5 Packet Tracer - Configure Static NAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-03/">Lab 3: 6.5.6 Packet Tracer - Configure Dynamic NAT</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 4: 6.6.7 Packet Tracer - Configure PAT (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-05/">Lab 5: 6.8.1 Packet Tracer - Configure NAT for IPv4</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-06/">Lab 6: Dynamic_nat</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-07/">Lab 7: nat_port</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-08/">Lab 8: static_nat</a></li>
    </ul>
  </details>
</div>
