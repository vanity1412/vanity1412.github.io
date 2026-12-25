---
layout: page-toc
title: "CCNA 07.02 - 6.2.4 Packet Tracer - Configure EtherChannel"
permalink: /writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-02/
toc: true
---

[← Quay lại danh sách STP Và EtherChannel](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 6.2.4 Configure EtherChannel | Cisco Packet Tracer 9.0 | 100/100 |

> Ba switch, ba EtherChannel: một nhóm PAgP, hai nhóm LACP.

## 1. Yêu Cầu

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-02/topology.png)

| Nhóm | Giữa | Cổng | Mode |
| --- | --- | --- | --- |
| 1 | S1 - S3 | `f0/21`, `f0/22` | PAgP, `desirable` cả hai đầu |
| 2 | S1 - S2 | `g0/1`, `g0/2` | LACP, `active` cả hai đầu |
| 3 | S2 - S3 | `f0/23`, `f0/24` | LACP, S2 `passive`, S3 `active` |

## 2. Cấu Hình

```text
! S1 (S2, S3 làm tương tự theo bảng)
hostname S1
interface range f0/21 - 22 , g0/1 - 2
 switchport mode trunk
interface range f0/21 - 22
 shutdown
 channel-group 1 mode desirable
 no shutdown
interface port-channel 1
 switchport mode trunk
interface range g0/1 - 2
 shutdown
 channel-group 2 mode active
 no shutdown
interface port-channel 2
 switchport mode trunk
```

Trình chấm tính cả `hostname`. Lần chạy đầu mình bỏ qua ba lệnh này và chỉ được 97/100.

## 3. Kiểm Tra

![S1](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-02/s1-summary.png)

![S2](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-02/s2-summary.png)

`SU` là nhóm Layer 2 đang chạy, `P` là cổng đã vào nhóm.

## 4. STP Trên EtherChannel

```text
spanning-tree vlan 1 root primary
```

![STP trên S1](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-02/s1-stp-after.png)

STP nhìn cả nhóm như một cổng, nên không khóa dây nào bên trong. Cost của Po2 (hai cổng Gigabit) là `3`, của Po1 (hai cổng FastEthernet) là `12`.

![Cấu hình priority](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-02/s1-stp-config.png)

Trong file mình mở, S1 đã có priority `24576` từ trước khi gõ lệnh trên.

## 5. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Nhóm ở trạng thái `SD`, cổng `I` | Hai đầu khác giao thức hoặc đều bị động | Ghép `desirable` hoặc `active` |
| Cổng bị `s` | Cấu hình trunk giữa các cổng thành viên lệch nhau | Cấu hình bằng `interface range` |

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-02/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-01/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 1</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-03/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 3 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 4 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-01/">Lab 1: 5.1.9 Packet Tracer - Investigate STP Loop Prevention</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 2: 6.2.4 Packet Tracer - Configure EtherChannel (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-03/">Lab 3: 6.3.4 Packet Tracer - Troubleshoot EtherChannel</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-04/">Lab 4: 6.4.1 Packet Tracer - Implement Etherchannel</a></li>
    </ul>
  </details>
</div>
