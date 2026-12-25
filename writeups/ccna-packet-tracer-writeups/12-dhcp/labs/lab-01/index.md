---
layout: page-toc
title: "CCNA 12.01 - 7.2.10 Packet Tracer - Configure DHCPv4"
permalink: /writeups/ccna-packet-tracer-writeups/12-dhcp/lab-01/
toc: true
---

[← Quay lại danh sách DHCP](/writeups/ccna-packet-tracer-writeups/12-dhcp/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 7.2.10 Configure DHCPv4 | Cisco Packet Tracer 9.0 | 103/103 |

> R2 làm DHCP server cho hai LAN nằm sau R1 và R3, đồng thời tự xin địa chỉ từ ISP trên cổng `g0/1`.

## 1. Mục Tiêu Bài Lab

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-01/topology.png)

DHCP Discover là broadcast nên không qua được router. R1 và R3 phải chuyển tiếp bằng `ip helper-address`.

## 2. DHCP Server Trên R2

```text
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.30.1 192.168.30.10
ip dhcp pool R1-LAN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.20.254
ip dhcp pool R3-LAN
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 192.168.20.254
```

## 3. Relay Và DHCP Client

```text
! R1
interface g0/0
 ip helper-address 10.1.1.2
! R3
interface g0/0
 ip helper-address 10.2.2.2
! R2
interface g0/1
 ip address dhcp
 no shutdown
```

Sau đó chuyển PC1 và PC2 sang DHCP.

## 4. Kiểm Tra

PC1 nhận địa chỉ, gateway, DNS và ghi rõ server cấp là `10.1.1.2`:

![ipconfig trên PC1](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-01/pc1-ipconfig.png)

![ipconfig trên PC2](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-01/pc2-ipconfig.png)

![show ip dhcp binding](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-01/r2-binding.png)

`g0/1` của R2 có địa chỉ với cột Method là `DHCP`:

![show ip interface brief](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-01/r2-int.png)

PC1 ping ra `www.publicsite.com`. Gói đầu mất do chờ ARP:

![PC1 ping ra ngoài](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-01/pc1-ping-web.png)

## 5. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| PC nhận `169.254.x.x` | Thiếu helper-address | Đặt trên cổng LAN, không phải cổng serial |
| Cấp trùng địa chỉ gateway | Chưa exclude | Thêm `ip dhcp excluded-address` |
| Trình chấm không nhận pool | Sai tên | `R1-LAN`, `R3-LAN` phân biệt hoa thường |

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-01/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><span></span></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/12-dhcp/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/12-dhcp/lab-02/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 2 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 2 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><strong>→ Lab 1: 7.2.10 Packet Tracer - Configure DHCPv4 (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/12-dhcp/lab-02/">Lab 2: 7.4.1 Packet Tracer - Implement DHCPv4</a></li>
    </ul>
  </details>
</div>
