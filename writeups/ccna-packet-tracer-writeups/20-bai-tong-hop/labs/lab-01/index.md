---
layout: page-toc
title: "CCNA 20.01 - 1.6.1 Packet Tracer - Implement a Small Network"
permalink: /writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-01/
toc: true
---

[← Quay lại danh sách Bài Tổng Hợp](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 1.6.1 Implement a Small Network | Cisco Packet Tracer 9.0 | 37/49, chưa đặt mật khẩu |

> Bắt đầu từ vùng trống: dựng một router, hai switch, hai PC rồi cấu hình để hai mạng thông nhau. Phần đặt mật khẩu mình để lại cho bạn tự gõ, nên điểm chưa trọn.

## 1. Sơ Đồ Và Bảng Địa Chỉ

![Sơ đồ đã dựng](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/labs/lab-01/topology.png)

| Thiết bị | Cổng | Địa chỉ | Gateway |
| --- | --- | --- | --- |
| RTA | `g0/0` | `10.10.10.1/24` | |
| RTA | `g0/1` | `10.10.20.1/24` | |
| SW1 | `vlan 1` | `10.10.10.2/24` | `10.10.10.1` |
| SW2 | `vlan 1` | `10.10.20.2/24` | `10.10.20.1` |
| PC-1 | | `10.10.10.10/24` | `10.10.10.1` |
| PC-2 | | `10.10.20.10/24` | `10.10.20.1` |

Tên hiển thị phải đúng từng chữ, nếu không trình chấm bỏ qua thiết bị đó.

## 2. Cấu Hình

```text
! RTA
hostname RTA
banner motd #Chi nguoi duoc phep moi truy cap#
interface g0/0
 description LAN SW1
 ip address 10.10.10.1 255.255.255.0
 no shutdown
interface g0/1
 description LAN SW2
 ip address 10.10.20.1 255.255.255.0
 no shutdown

! SW1 (SW2 tương tự)
hostname SW1
interface vlan 1
 ip address 10.10.10.2 255.255.255.0
 no shutdown
ip default-gateway 10.10.10.1
```

Phần mật khẩu theo đề, thay `<mật-khẩu>` bằng giá trị trong file lab, làm trên cả ba thiết bị:

```text
enable secret <mật-khẩu>
line console 0
 password <mật-khẩu>
 login
line vty 0 4
 password <mật-khẩu>
 login
```

## 3. Kiểm Tra

![Interface trên RTA](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/labs/lab-01/rta-brief.png)

![PC-1 ping PC-2](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/labs/lab-01/pc1-ping.png)

![PC-1 ping SW2](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/labs/lab-01/pc1-ping-sw2.png)

Gói đầu bị mất là do ARP. Ping được SW2 từ mạng khác chứng tỏ `ip default-gateway` đã đúng.

## 4. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/labs/lab-01/check-results.png)

Trong phần bảng chấm xem được, các mục sai là `Login`, `Password` và `Enable Secret`.

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><span></span></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-02/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 2 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 3 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><strong>→ Lab 1: 1.6.1 Packet Tracer - Implement a Small Network (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-02/">Lab 2: 17.8.2 Packet Tracer - Skills Integration Challenge</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-03/">Lab 3: BaiTap_Cuoi_KyLop37 (1)</a></li>
    </ul>
  </details>
</div>
