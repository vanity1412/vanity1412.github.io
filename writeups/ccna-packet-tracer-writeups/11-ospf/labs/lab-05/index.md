---
layout: page-toc
title: "CCNA 11.05 - 2.6.6 Packet Tracer - Verify Single-Area OSPFv2"
permalink: /writeups/ccna-packet-tracer-writeups/11-ospf/lab-05/
toc: true
---

[← Quay lại danh sách OSPF](/writeups/ccna-packet-tracer-writeups/11-ospf/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 2.6.6 Verify Single-Area OSPFv2 (`.pka`) | Packet Tracer 9.0, router 1941 và ISR4321 | Check Results: hoàn thành |

> Bài thiên về **đọc và kiểm tra**: mạng OSPF đã chạy sẵn, việc của mình là xác nhận nó đúng rồi nối thêm một LAN chi nhánh qua router R4.

## 1. Mục Tiêu Bài Lab

- Dùng các lệnh `show` để biết route đến từ đâu và neighbor đang ở trạng thái nào.
- Nối R4 vào S3 và kiểm tra OSPF quảng bá LAN mới.

![Topology trước khi nối R4](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-05/topology.png)

## 2. Part 1 - Kiểm Tra Mạng Hiện Có

![R3 show ip protocols](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-05/r3-protocols.png)

Nhìn vào đây biết được: process `10`, router ID `3.3.3.3`, ba mạng đang tham gia area 0 và các router đang gửi thông tin (`1.1.1.1`, `2.2.2.2`).

![R3 neighbor trước khi nối R4](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-05/r3-neighbor-before.png)

Cả hai neighbor đều qua serial nên là `FULL/ -`, không có DR/BDR.

> Đề còn yêu cầu đăng nhập R1 và R2 bằng tài khoản chỉ đọc ghi trong đề để xem `show ip route` và `show ip ospf interface`. Bài này chưa ghi lại output của hai router đó.

## 3. Part 2 - Thêm LAN Chi Nhánh

R4 đã được cấu hình sẵn. Đọc trước khi cắm cáp:

![R4 cấu hình OSPF](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-05/r4-ospf-config.png)

`GigabitEthernet0/0/1` là cổng passive vì đó là phía LAN không dây, không có router nào để làm neighbor.

Nối cáp **thẳng** (straight-through) từ `R4 G0/0/0` tới `S3 G0/1`, router nối switch nên không dùng cáp chéo.

![Topology sau khi nối R4](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-05/topology-after.png)

![R4 neighbor](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-05/r4-neighbor.png)

![R3 neighbor sau khi nối R4](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-05/r3-neighbor-after.png)

R3 và R4 chung segment Ethernet nên có bầu cử: **R3 là DR, R4 là BDR**. Hai neighbor serial vẫn là `FULL/ -`. Đó là khác biệt đề muốn bạn nhận ra.

R3 lên DR vì nó đã có mặt trên segment từ trước. Kể cả R4 có router ID cao hơn (`4.4.4.4`), OSPF cũng không giành quyền.

## 4. Kiểm Tra

Laptop ở LAN mới ping PC2:

![Laptop ping PC2](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-05/laptop-ping.png)

## 5. Lỗi Thường Gặp Và Cách Sửa

| Dấu hiệu | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Đèn link đỏ sau khi cắm | Sai loại cáp hoặc sai cổng | Dùng cáp thẳng vào đúng G0/0/0 và G0/1 |
| R4 chưa thấy neighbor ngay | Switch còn chạy STP, OSPF đang chờ bầu DR | Đợi đèn xanh hoặc bấm Fast Forward Time |
| Laptop không ping được | Laptop chưa nhận IP từ DHCP | Kiểm tra `ipconfig` và kết nối tới Access Point |

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-05/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-04/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 4</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-06/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 6 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 7 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-01/">Lab 1: 2.2.13 Packet Tracer - Point-to-Point Single-Area OSPFv2 Configuration</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-02/">Lab 2: 2.3.11 Packet Tracer - Determine the DR and BDR</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-03/">Lab 3: 2.4.11 Packet Tracer - Modify Single-Area OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-04/">Lab 4: 2.5.3 Packet Tracer - Propagate a Default Route in OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 5: 2.6.6 Packet Tracer - Verify Single-Area OSPFv2 (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-06/">Lab 6: 2.7.1 Packet Tracer - Single-Area OSPFv2 Configuration</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-07/">Lab 7: ospf_full</a></li>
    </ul>
  </details>
</div>
