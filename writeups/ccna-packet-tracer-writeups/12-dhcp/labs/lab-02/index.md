---
layout: page-toc
title: "CCNA 12.02 - 7.4.1 Packet Tracer - Implement DHCPv4"
permalink: /writeups/ccna-packet-tracer-writeups/12-dhcp/lab-02/
toc: true
---

[← Quay lại danh sách DHCP](/writeups/ccna-packet-tracer-writeups/12-dhcp/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 7.4.1 Implement DHCPv4 | Cisco Packet Tracer 9.0 | 34/34 |

> Cùng sơ đồ với lab 7.2.10 nhưng đề không cho sẵn lệnh, phải tự suy ra từ yêu cầu.

## 1. Mục Tiêu Bài Lab

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-02/topology.png)

- R2 cấp DHCP cho LAN của R1 và R3, chừa 10 địa chỉ đầu mỗi LAN.
- R1, R3 relay về R2.
- R2 `g0/1` nhận địa chỉ từ ISP.

## 2. Tự Suy Ra Từng Giá Trị

| Cần biết | Lấy từ đâu |
| --- | --- |
| Network, gateway của pool | Cổng LAN của R1, R3 trong bảng địa chỉ |
| DNS | DNS Server `192.168.20.254` |
| Helper của R1 | IP serial của R2 phía R1: `10.1.1.2` |
| Helper của R3 | IP serial của R2 phía R3: `10.2.2.2` |

Cấu hình giống hệt [lab 1](/writeups/ccna-packet-tracer-writeups/12-dhcp/lab-01/): hai lệnh exclude, hai pool `R1-LAN` và `R3-LAN`, `ip helper-address` trên `g0/0` của R1 và R3, `ip address dhcp` trên `g0/1` của R2.

## 3. Kiểm Tra

![ipconfig trên PC1](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-02/pc1-ipconfig.png)

![ipconfig trên PC2](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-02/pc2-ipconfig.png)

![show ip dhcp binding](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-02/r2-binding.png)

![show ip interface brief](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-02/r2-int.png)

![PC1 ping ra ngoài](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-02/pc1-ping-web.png)

## 4. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/12-dhcp/labs/lab-02/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/12-dhcp/lab-01/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 1</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/12-dhcp/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><span></span></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 2 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/12-dhcp/lab-01/">Lab 1: 7.2.10 Packet Tracer - Configure DHCPv4</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 2: 7.4.1 Packet Tracer - Implement DHCPv4 (Đang đọc)</strong></li>
    </ul>
  </details>
</div>
