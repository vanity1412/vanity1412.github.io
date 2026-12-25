---
layout: page-toc
title: "CCNA 09.01 - 9.3.3 Packet Tracer - HSRP Configuration Guide"
permalink: /writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/lab-01/
toc: true
---

[← Quay lại danh sách FHRP Và HSRP](/writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 9.3.3 HSRP Configuration Guide | Cisco Packet Tracer 9.0 | 10/10 |

> Hai router R1 và R3 cùng nối ra LAN. HSRP cho PC một gateway ảo, router này chết thì router kia nhận thay.

## 1. Sơ Đồ

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/labs/lab-01/topology.png)

Web Server là `209.165.200.226`. Ban đầu PC-A dùng gateway `192.168.1.1` (R1), PC-B dùng `192.168.1.3` (R3):

![PC-A trước khi cấu hình](/writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/labs/lab-01/pca-trace-before.png)

![PC-B trước khi cấu hình](/writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/labs/lab-01/pcb-trace-before.png)

## 2. Cấu Hình HSRP

```text
! R1
interface g0/1
 standby version 2
 standby 1 ip 192.168.1.254
 standby 1 priority 150
 standby 1 preempt

! R3
interface g0/0
 standby version 2
 standby 1 ip 192.168.1.254
```

Đổi default gateway của PC-A, PC-B, S1 và S3 thành `192.168.1.254`.

## 3. Kiểm Tra Vai Trò

![show standby trên R1](/writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/labs/lab-01/r1-standby.png)

![show standby trên R3](/writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/labs/lab-01/r3-standby.png)

R1 là `Active` nhờ priority 150, R3 là `Standby` với priority mặc định 100. Cả hai dùng chung virtual MAC `0000.0C9F.F001`.

PC-B giờ đi qua R1:

![PC-B qua gateway ảo](/writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/labs/lab-01/pcb-trace-hsrp.png)

## 4. Thử Failover

Ngắt đường từ R1 xuống S1. R3 chuyển sang `Active`:

![R3 nhận vai trò Active](/writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/labs/lab-01/r3-brief-failover.png)

PC-B vẫn tới được Web Server, hop đầu là `192.168.1.3`, gateway trên PC không phải đổi:

![Trace khi failover](/writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/labs/lab-01/pcb-trace-failover.png)

Nối lại dây thì R1 lấy lại vai trò `Active` vì có `preempt`:

![R1 lấy lại Active](/writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/labs/lab-01/r1-brief-restored.png)

![Trace sau khi khôi phục](/writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/labs/lab-01/pcb-trace-restored.png)

## 5. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| R1 sống lại nhưng vẫn là Standby | Thiếu `preempt` | Thêm `standby 1 preempt` |
| Hai router cùng Active | Khác group hoặc version, hoặc đứt đường LAN giữa chúng | So lại cấu hình, kiểm tra trunk |
| PC vẫn mất mạng khi R1 chết | Gateway còn là IP thật | Trỏ về `192.168.1.254` |

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/labs/lab-01/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><span></span></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/09-fhrp-hsrp/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><span></span></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 1 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><strong>→ Lab 1: 9.3.3 Packet Tracer - HSRP Configuration Guide (Đang đọc)</strong></li>
    </ul>
  </details>
</div>
