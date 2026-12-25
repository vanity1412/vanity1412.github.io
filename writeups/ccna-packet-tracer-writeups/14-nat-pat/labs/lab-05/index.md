---
layout: page-toc
title: "CCNA 14.05 - 6.8.1 Packet Tracer - Configure NAT for IPv4"
permalink: /writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-05/
toc: true
---

[← Quay lại danh sách NAT Và PAT](/writeups/ccna-packet-tracer-writeups/14-nat-pat/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 6.8.1 Configure NAT for IPv4 | Cisco Packet Tracer 9.0 | 100/100 |

> Bài tổng hợp trên R2: PAT cho ba LAN đi ra và static NAT cho server `local.pka` để bên ngoài truy cập vào.

## 1. Mục Tiêu Bài Lab

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-05/topology.png)

| Yêu cầu | Giá trị |
| --- | --- |
| ACL chọn địa chỉ | `R2NAT`, đủ ba LAN theo thứ tự |
| Pool | `R2POOL`, địa chỉ đầu của `209.165.202.128/30` |
| Static NAT | `192.168.20.254` thành `209.165.202.130` |

Tên ACL và tên pool phải gõ đúng như trên. Trước khi cấu hình, PC1 không ping được `cisco.pka` `209.165.201.30`.

## 2. Cấu Hình Trên R2

```text
ip access-list standard R2NAT
 permit 192.168.10.0 0.0.0.255
 permit 192.168.20.0 0.0.0.255
 permit 192.168.30.0 0.0.0.255
ip nat pool R2POOL 209.165.202.129 209.165.202.129 netmask 255.255.255.252
ip nat inside source list R2NAT pool R2POOL overload
ip nat inside source static 192.168.20.254 209.165.202.130
interface f0/0
 ip nat inside
interface s0/0/0
 ip nat inside
interface s0/0/1
 ip nat inside
interface s0/1/0
 ip nat outside
```

Pool chỉ có một địa chỉ nên bắt buộc phải có `overload`.

## 3. Kiểm Tra

![PC1 ping cisco.pka](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-05/pc1-ping.png)

Từ Outside PC mở `http://209.165.202.130`:

![Outside PC mở local.pka](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-05/outside-web.png)

![show ip nat translations](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-05/r2-nat.png)

Các máy trong LAN ra ngoài bằng `.129`, còn `local.pka` luôn là `.130`.

## 4. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| LAN 1 hoặc LAN 3 không ra được | Cổng serial về R1, R3 thiếu `ip nat inside` | Đặt trên cả ba cổng trong |
| Ngoài không vào được server | Sai địa chỉ static | Dùng địa chỉ thứ hai của dải |
| Trình chấm trừ điểm | Sai tên `R2NAT` hoặc `R2POOL` | Xóa và tạo lại đúng tên |

## 5. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-05/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-04/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 4</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-06/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 6 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 8 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-01/">Lab 1: 6.2.7 Packet Tracer - Investigate NAT Operation</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-02/">Lab 2: 6.4.5 Packet Tracer - Configure Static NAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-03/">Lab 3: 6.5.6 Packet Tracer - Configure Dynamic NAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-04/">Lab 4: 6.6.7 Packet Tracer - Configure PAT</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 5: 6.8.1 Packet Tracer - Configure NAT for IPv4 (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-06/">Lab 6: Dynamic_nat</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-07/">Lab 7: nat_port</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-08/">Lab 8: static_nat</a></li>
    </ul>
  </details>
</div>
