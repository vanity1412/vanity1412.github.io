---
layout: page-toc
title: "CCNA 07.01 - 5.1.9 Packet Tracer - Investigate STP Loop Prevention"
permalink: /writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-01/
toc: true
---

[← Quay lại danh sách STP Và EtherChannel](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 5.1.9 Investigate STP Loop Prevention | Cisco Packet Tracer 9.0 | Bài quan sát, không có bảng chấm |

> Ba switch nối thành vòng. Việc cần làm là xem STP khóa cổng nào, rồi rút một dây và xem cổng đó mở ra.

## 1. Sơ Đồ

![Sơ đồ ban đầu](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-01/topology.png)

Đèn cam ở `g0/2` của S3 là cổng đang bị khóa.

## 2. Trạng Thái Khi Đã Hội Tụ

![S1](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-01/s1-stp.png)

![S2](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-01/s2-stp.png)

![S3](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-01/s3-stp.png)

| Switch | Vai trò | Cổng trunk |
| --- | --- | --- |
| S2 | Root bridge | `g0/1`, `g0/2` designated |
| S1 | | `g0/2` root, `g0/1` designated |
| S3 | | `g0/1` root, `g0/2` alternate, **BLK** |

Cả ba có priority bằng nhau (`32769`), S2 thắng nhờ MAC nhỏ nhất. Traffic từ PC1 sang PC2 đi thẳng S1 đến S2, không qua S3.

## 3. Rút Dây S1 - S2

Ngay sau khi rút, `g0/2` của S3 vẫn còn `BLK`:

![S3 đang hội tụ](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-01/s3-converging.png)

Chờ thêm thì cổng chuyển sang designated và `FWD`:

![S3 đã hội tụ](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-01/s3-converged.png)

![Sơ đồ sau khi rút dây](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-01/topology-after.png)

PC1 ping PC2 lại được, lần này đi qua S3:

![Ping sau khi hội tụ](/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/labs/lab-01/ping-after.png)

## 4. Ghi Nhớ

- 802.1D không mở cổng ngay: phải chờ hết max age rồi qua listening và learning.
- Cổng bị khóa là đường dự phòng, không phải cổng hỏng.

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><span></span></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-02/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 2 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 4 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><strong>→ Lab 1: 5.1.9 Packet Tracer - Investigate STP Loop Prevention (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-02/">Lab 2: 6.2.4 Packet Tracer - Configure EtherChannel</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-03/">Lab 3: 6.3.4 Packet Tracer - Troubleshoot EtherChannel</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/lab-04/">Lab 4: 6.4.1 Packet Tracer - Implement Etherchannel</a></li>
    </ul>
  </details>
</div>
