---
layout: page-toc
title: "CCNA 11.03 - 2.4.11 Packet Tracer - Modify Single-Area OSPFv2"
permalink: /writeups/ccna-packet-tracer-writeups/11-ospf/lab-03/
toc: true
---

[← Quay lại danh sách OSPF](/writeups/ccna-packet-tracer-writeups/11-ospf/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 2.4.11 Modify Single-Area OSPFv2 (`.pka`) | Packet Tracer 9.0, router 2911 | Check Results 25/25 |

> OSPF đã chạy sẵn và mọi thứ đang thông. Việc của bài là chỉnh hai thứ rồi quan sát hậu quả: **hello/dead timer** làm neighbor rớt, còn **bandwidth** làm gói tin đổi đường.

## 1. Mục Tiêu Bài Lab

- Đổi hello và dead timer trên link R1 – R2, hiểu vì sao phải đổi cả hai đầu.
- Đổi giá trị `bandwidth` trên R1 để OSPF chọn đường khác.
- Kiểm tra các PC vẫn ra được web server.

![Topology lab chỉnh OSPF](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-03/topology.png)

| Link | Mạng | Cổng R đầu này | Cổng R đầu kia |
| --- | --- | --- | --- |
| R1 – R2 | 172.16.3.0/30 | R1 S0/0/0 | R2 S0/0/0 |
| R1 – R3 | 192.168.10.4/30 | R1 S0/0/1 | R3 S0/0/0 |
| R2 – R3 | 192.168.10.8/30 | R2 S0/0/1 | R3 S0/0/1 |
| R2 – Internet | 209.165.200.224/27 | R2 S0/1/0 | — |

## 2. Trước Khi Chỉnh

Từ PC1, đường ra web server đi R1 → R2 → Internet:

![tracert trước khi chỉnh](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-03/tracert-before.png)

## 3. Part 1 - Hello Và Dead Timer

Đổi trước ở **một đầu**:

```text
R1(config)# interface s0/0/0
R1(config-if)# ip ospf hello-interval 15
R1(config-if)# ip ospf dead-interval 60
```

![R1 mất neighbor R2](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-03/r1-timer-mismatch.png)

Neighbor `209.165.200.225` (R2) báo `Dead timer expired` rồi biến mất, bảng chỉ còn R3. R2 vẫn gửi Hello với timer 10/40, hai bên không khớp nên R1 bỏ qua gói Hello đó.

Cổng của R2 nối về R1 là S0/0/0. Đặt y hệt:

```text
R2(config)# interface s0/0/0
R2(config-if)# ip ospf hello-interval 15
R2(config-if)# ip ospf dead-interval 60
```

Neighbor lên lại, R1 có đủ hai neighbor `FULL`:

```text
R1# show ip ospf neighbor
Neighbor ID      Pri  State     Dead Time  Address       Interface
209.165.200.225    0  FULL/  -  00:00:56   172.16.3.2    Serial0/0/0
192.168.10.10      0  FULL/  -  00:00:38   192.168.10.6  Serial0/0/1
```

Nhìn cột `Dead Time`: neighbor R2 đếm ngược từ 60, neighbor R3 vẫn từ 40. Timer là thiết lập **theo từng cổng**.

## 4. Part 2 - Bandwidth Và Cost

```text
R1(config)# interface s0/0/0
R1(config-if)# bandwidth 64
```

Lệnh này **không làm link chậm đi**. Nó chỉ đổi con số OSPF dùng để tính cost: 100.000 / 64 = 1562, thay vì 64 như trước. Đường qua R2 trở nên đắt hơn nhiều so với vòng qua R3.

Route tới LAN của R2 trên R1, trước và sau:

```text
Trước:  O  172.16.2.0 [110/65]  via 172.16.3.2,   Serial0/0/0
Sau:    O  172.16.2.0 [110/129] via 192.168.10.6, Serial0/0/1
```

Và tracert dài thêm một chặng, đi qua R3 (`192.168.10.6`):

![tracert sau khi chỉnh](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-03/tracert-after.png)

> Cost tính theo **chiều đi ra** của từng cổng. Chỉ R1 đổi bandwidth, nên chiều về từ R2 sang R1 vẫn đi thẳng. Dấu hiệu là reply tới PC1 có TTL 125 (qua ba router); nếu cũng vòng qua R3 thì TTL sẽ là 124.

## 5. Kiểm Tra

| Test | Kết quả |
| --- | --- |
| PC1, PC2, PC3 → web server 64.100.1.2 | 4/4 |
| PC1 → PC2 (172.16.2.2) | 4/4 |
| PC1 → PC3 (192.168.1.2) | 4/4 |

## 6. Lỗi Thường Gặp Và Cách Sửa

| Dấu hiệu | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Neighbor rớt ngay sau khi đổi timer | Mới đổi một đầu | Đặt cùng hello/dead ở cổng đối diện |
| Neighbor không lên dù hai đầu đã đổi | Đổi nhầm cổng | Đối chiếu topology, xem `show ip ospf interface s0/0/0` |
| Đổi `bandwidth` mà đường không đổi | Đặt ở cổng không nằm trên chiều đi | Cost tính theo cổng ra |

## 7. Kết Quả

![Check Results 25/25](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-03/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-02/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 2</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-04/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 4 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 7 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-01/">Lab 1: 2.2.13 Packet Tracer - Point-to-Point Single-Area OSPFv2 Configuration</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-02/">Lab 2: 2.3.11 Packet Tracer - Determine the DR and BDR</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 3: 2.4.11 Packet Tracer - Modify Single-Area OSPFv2 (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-04/">Lab 4: 2.5.3 Packet Tracer - Propagate a Default Route in OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-05/">Lab 5: 2.6.6 Packet Tracer - Verify Single-Area OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-06/">Lab 6: 2.7.1 Packet Tracer - Single-Area OSPFv2 Configuration</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-07/">Lab 7: ospf_full</a></li>
    </ul>
  </details>
</div>
