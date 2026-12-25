---
layout: page-toc
title: "CCNA 14.03 - 6.5.6 Packet Tracer - Configure Dynamic NAT"
permalink: /writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-03/
toc: true
---

[← Quay lại danh sách NAT Và PAT](/writeups/ccna-packet-tracer-writeups/14-nat-pat/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 6.5.6 Configure Dynamic NAT | Cisco Packet Tracer 9.0 | 100/100 |

> Pool chỉ có hai địa chỉ public mà trong mạng có ba máy. Lab này cho thấy máy thứ ba bị gì.

## 1. Mục Tiêu Bài Lab

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-03/topology.png)

Dịch mạng `172.16.0.0/16` qua pool hai địa chỉ trong `209.165.200.228/30` trên R2.

## 2. Cấu Hình Trên R2

```text
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat pool NAT_POOL 209.165.200.229 209.165.200.230 netmask 255.255.255.252
ip nat inside source list 1 pool NAT_POOL
interface s0/0/1
 ip nat inside
interface s0/0/0
 ip nat outside
```

Ở đây ACL không chặn gói nào, nó chỉ chọn địa chỉ nào được dịch.

## 3. Kiểm Tra

Mở web đến Server1 `209.165.201.5` lần lượt từ PC1, L1 rồi PC2. Hai máy đầu vào được:

![PC1 mở web](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-03/pc1-web.png)

Máy thứ ba thì không, vì pool đã hết địa chỉ:

![PC2 hết thời gian chờ](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-03/pc2-web-third.png)

![show ip nat translations](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-03/r2-nat.png)

![show ip nat statistics](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-03/r2-stats.png)

`allocated 2 (100%)` và số `misses` là dấu hiệu pool cạn. Muốn nhiều máy dùng chung thì thêm `overload`, xem [lab PAT](/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-04/).

## 4. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Một số máy vào được, một số không | Pool cạn | Thêm `overload` hoặc mở rộng pool |
| Không máy nào được dịch | ACL sai dải | `show access-lists` |
| Bảng NAT trống | Chưa có traffic | Ping hoặc mở web rồi xem lại |

## 5. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-03/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-02/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 2</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-04/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 4 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 8 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-01/">Lab 1: 6.2.7 Packet Tracer - Investigate NAT Operation</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-02/">Lab 2: 6.4.5 Packet Tracer - Configure Static NAT</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 3: 6.5.6 Packet Tracer - Configure Dynamic NAT (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-04/">Lab 4: 6.6.7 Packet Tracer - Configure PAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-05/">Lab 5: 6.8.1 Packet Tracer - Configure NAT for IPv4</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-06/">Lab 6: Dynamic_nat</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-07/">Lab 7: nat_port</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-08/">Lab 8: static_nat</a></li>
    </ul>
  </details>
</div>
