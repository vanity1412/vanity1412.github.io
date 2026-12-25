---
layout: page-toc
title: "CCNA 07.04 - 6.4.1 Packet Tracer - Implement Etherchannel"
permalink: /writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-04/
toc: true
---

[← Quay lại danh sách STP Và EtherChannel](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 6.4.1 Implement EtherChannel | Cisco Packet Tracer 9.0 | 96/96 |

> Bài bắt đầu từ vùng trống: tự đặt ba switch, nối dây và cấu hình ba EtherChannel.

## 1. Yêu Cầu

| Nhóm | Giữa | Cổng | Giao thức |
| --- | --- | --- | --- |
| 1 | SWA - SWB | `g0/1`, `g0/2` | PAgP, cả hai chủ động |
| 2 | SWA - SWC | `f0/21`, `f0/22` | LACP, cả hai chủ động |
| 3 | SWB - SWC | `f0/23`, `f0/24` | LACP, chỉ SWC chủ động |

Ba switch là `2960`, tên hiển thị phải đúng `SWA`, `SWB`, `SWC`, dây là loại thẳng.

![Sơ đồ đã dựng](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-04/topology.png)

## 2. Cấu Hình

Mỗi nhóm đều theo một khuôn: đặt trunk, tắt cổng, gán nhóm, bật lại.

| Switch | Nhóm và mode |
| --- | --- |
| SWA | 1 `desirable`, 2 `active` |
| SWB | 1 `desirable`, 3 `passive` |
| SWC | 2 `active`, 3 `active` |

```text
interface range g0/1 - 2
 switchport mode trunk
 shutdown
 channel-group 1 mode desirable
 no shutdown
interface port-channel 1
 switchport mode trunk
```

## 3. Kiểm Tra

![SWA](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-04/swa-summary.png)

![SWB](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-04/swb-summary.png)

![SWC](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-04/swc-summary.png)

## 4. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Nhóm 3 không lên | Cả hai đầu `passive` | Một đầu phải `active` |
| Trình chấm không nhận thiết bị | Sai tên hiển thị | Đổi nhãn đúng `SWA`, `SWB`, `SWC` |

## 5. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-04/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-03/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 3</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><span></span></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 4 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-01/">Lab 1: 5.1.9 Packet Tracer - Investigate STP Loop Prevention</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-02/">Lab 2: 6.2.4 Packet Tracer - Configure EtherChannel</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-03/">Lab 3: 6.3.4 Packet Tracer - Troubleshoot EtherChannel</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 4: 6.4.1 Packet Tracer - Implement Etherchannel (Đang đọc)</strong></li>
    </ul>
  </details>
</div>
