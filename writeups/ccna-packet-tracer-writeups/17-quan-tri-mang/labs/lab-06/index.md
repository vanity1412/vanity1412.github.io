---
layout: page-toc
title: "CCNA 17.06 - 10.8.1 Packet Tracer - Configure CDP, LLDP, and NTP"
permalink: /writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-06/
toc: true
---

[← Quay lại danh sách Quản Trị Mạng](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 10.8.1 Configure CDP, LLDP, and NTP | Cisco Packet Tracer 9.0 | 91/105, chưa làm phần SSH |

> Chỉnh giao thức dò hàng xóm trên mạng HQ và chi nhánh, rồi cho HQ lấy giờ qua NTP. Hai cổng trên BR-SW2 và BR-SW3 phải vào bằng SSH có mật khẩu, mình để lại cho bạn.

## 1. Sơ Đồ

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-06/topology.png)

## 2. Xem Trước Khi Đổi

![CDP trên HQ](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-06/hq-cdp-before.png)

HQ nối HQ-SW-1 qua `g0/0/0` và HQ-SW-2 qua `g0/0/1`. Cổng access đang dùng là `f0/24` trên HQ-SW-1 và `f0/1` trên HQ-SW-2.

## 3. LLDP Một Chiều

HQ chỉ nhận, hai switch chỉ gửi.

```text
! HQ
no cdp run
lldp run
interface g0/0/0
 no lldp transmit
 lldp receive
interface g0/0/1
 no lldp transmit
 lldp receive
ntp server 192.168.1.254

! HQ-SW-1 (HQ-SW-2 dùng f0/1)
no cdp run
lldp run
interface g0/1
 lldp transmit
 no lldp receive
interface f0/24
 no lldp transmit
 no lldp receive

! Branch
cdp run
```

Lần chạy đầu mình không gõ `lldp receive` trên HQ: hai mục đó bị chấm sai và HQ không thấy hàng xóm nào.

## 4. Kiểm Tra

![HQ thấy hai switch](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-06/hq-lldp.png)

![HQ-SW-1 không thấy gì](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-06/hqsw1-lldp.png)

Đúng theo thiết kế một chiều.

![Giờ lấy từ NTP](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-06/hq-ntp.png)

![CDP trên Branch](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-06/branch-cdp.png)

Lệnh này cho ra IP của BR-SW-1 là `192.168.4.250`.

## 5. Phần Cần Làm Tay

SSH từ Branch sang BR-SW2 và BR-SW3 bằng tài khoản trong đề, rồi:

```text
ssh -l admin <ip-switch>
enable
configure terminal
interface f0/1
 no cdp enable
```

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/labs/lab-06/check-results.png)

Hai mục còn sai là CDP trên `f0/1` của BR-SW-2 và BR-SW-3.

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-05/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 5</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><span></span></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 6 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-01/">Lab 1: 10.1.5 Packet Tracer - Use CDP to Map a Network</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-02/">Lab 2: 10.2.6  Packet Tracer - Use LLDP to Map a Network</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-03/">Lab 3: 10.3.4 Packet Tracer - Configure and Verify NTP</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-04/">Lab 4: 10.6.10 Packet Tracer - Back Up Configuration Files</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/lab-05/">Lab 5: 10.7.6 Packet Tracer - Use a TFTP Server to Upgrade a Cisco IOS Image</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 6: 10.8.1 Packet Tracer - Configure CDP, LLDP, and NTP (Đang đọc)</strong></li>
    </ul>
  </details>
</div>
