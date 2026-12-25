---
layout: page-toc
title: "CCNA 07.03 - 6.3.4 Packet Tracer - Troubleshoot EtherChannel"
permalink: /writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-03/
toc: true
---

[← Quay lại danh sách STP Và EtherChannel](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 6.3.4 Troubleshoot EtherChannel | Cisco Packet Tracer 9.0 | 100/100 |

> Bốn switch, sáu nhóm EtherChannel, người trước cấu hình sai. Đề yêu cầu tất cả là trunk và thương lượng LACP `active`.

## 1. Sơ Đồ

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-03/topology.png)

## 2. Tìm Lỗi

Chạy `show etherchannel summary` trên cả bốn switch. `SD` là nhóm đang chết, `I` là cổng đứng riêng.

![S1 trước khi sửa](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-03/s1-before.png)

![S2 trước khi sửa](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-03/s2-before.png)

![S3 trước khi sửa](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-03/s3-before.png)

![S4 trước khi sửa](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-03/s4-before.png)

Xem thêm `show running-config` thì ra ba lỗi:

| Switch | Lỗi |
| --- | --- |
| S2 | Cổng thành viên và `port-channel` đang ở mode access |
| S3 | Dùng PAgP `desirable` thay vì LACP `active` |
| S4 | `f0/21`, `f0/22` nằm nhầm nhóm 4, đúng ra là nhóm 5 |

## 3. Sửa

```text
! S2
interface range f0/21 - 24 , g0/1 - 2
 switchport mode trunk
interface port-channel 2
 switchport mode trunk
! lặp lại cho port-channel 3 và 6

! S3, làm lần lượt cho từng nhóm 1, 4, 6
interface range g0/1 - 2
 shutdown
 no channel-group
 channel-group 1 mode active
 switchport mode trunk
 no shutdown

! S4
interface range f0/21 - 22
 shutdown
 no channel-group
 channel-group 5 mode active
 switchport mode trunk
 no shutdown
```

## 4. Kiểm Tra Lại

![S1 sau khi sửa](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-03/s1-after.png)

![S2 sau khi sửa](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-03/s2-after.png)

![S3 sau khi sửa](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-03/s3-after.png)

![S4 sau khi sửa](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-03/s4-after.png)

Cả sáu nhóm đều `SU`. Cột Protocol của S3 vẫn ghi `PAgP` dù đã đổi sang `mode active`. Đầu bên kia chạy LACP vẫn gộp được và trình chấm xác nhận channel mode đúng, nên đây là cách Packet Tracer hiển thị nhóm đã tạo từ trước.

## 5. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-03/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-02/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 2</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-04/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 4 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 4 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-01/">Lab 1: 5.1.9 Packet Tracer - Investigate STP Loop Prevention</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-02/">Lab 2: 6.2.4 Packet Tracer - Configure EtherChannel</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 3: 6.3.4 Packet Tracer - Troubleshoot EtherChannel (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-04/">Lab 4: 6.4.1 Packet Tracer - Implement Etherchannel</a></li>
    </ul>
  </details>
</div>
