---
layout: page-toc
title: "CCNA 11.06 - 2.7.1 Packet Tracer - Single-Area OSPFv2 Configuration"
permalink: /writeups/ccna-packet-tracer-writeups/11-ospf/lab-06/
toc: true
---

[← Quay lại danh sách OSPF](/writeups/ccna-packet-tracer-writeups/11-ospf/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 2.7.1 Single-Area OSPFv2 Configuration (`.pka`) | Packet Tracer 9.0, router ISR4321 | Check Results 103/103 |

> Bài tổng hợp của chương: sáu router, một nửa nối point-to-point (Headquarters), một nửa chung một switch (Data Services). Đề chỉ đưa **yêu cầu**, không đưa lệnh.

## 1. Mục Tiêu Bài Lab

![Topology bài tổng hợp](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-06/topology.png)

| Yêu cầu trong đề | Lệnh tương ứng |
| --- | --- |
| Process ID 10 trên mọi router | `router ospf 10` |
| Headquarters dùng `network` và wildcard | `network ... area 0` |
| Data Services bật trên interface | `ip ospf 10 area 0` |
| Router ID cho BC-1, BC-2, BC-3 | `router-id 6.6.6.6`, `5.5.5.5`, `4.4.4.4` |
| Không gửi update vào nơi không cần | `passive-interface` |
| BC-1 luôn là DR | `ip ospf priority 255` |
| Default route ra ISP và phát cho cả mạng | `ip route` và `default-information originate` |
| Cost Gigabit 10, FastEthernet 100 | `auto-cost reference-bandwidth 10000` |
| Cost S0/1/1 của P2P-1 bằng 50 | `ip ospf cost 50` |
| Hello/dead gấp đôi trên link P2P-1 và BC-1 | `ip ospf hello-interval 20`, `dead-interval 80` |

## 2. Headquarters: P2P-1, P2P-2, P2P-3

```text
P2P-1(config)# router ospf 10
P2P-1(config-router)# auto-cost reference-bandwidth 10000
P2P-1(config-router)# network 10.0.0.0 0.0.0.3 area 0
P2P-1(config-router)# network 10.0.0.8 0.0.0.3 area 0
P2P-1(config-router)# network 10.0.0.12 0.0.0.3 area 0
P2P-1(config-router)# interface s0/1/1
P2P-1(config-if)# ip ospf cost 50
P2P-1(config-if)# interface s0/2/0
P2P-1(config-if)# ip ospf hello-interval 20
P2P-1(config-if)# ip ospf dead-interval 80
```

```text
P2P-2(config)# router ospf 10
P2P-2(config-router)# auto-cost reference-bandwidth 10000
P2P-2(config-router)# network 10.0.0.0 0.0.0.3 area 0
P2P-2(config-router)# network 10.0.0.4 0.0.0.3 area 0
P2P-2(config-router)# network 192.168.1.0 0.0.0.255 area 0
P2P-2(config-router)# network 192.168.2.0 0.0.0.255 area 0
P2P-2(config-router)# passive-interface g0/0/0
P2P-2(config-router)# passive-interface g0/0/1
```

```text
P2P-3(config)# router ospf 10
P2P-3(config-router)# auto-cost reference-bandwidth 10000
P2P-3(config-router)# network 10.0.0.4 0.0.0.3 area 0
P2P-3(config-router)# network 10.0.0.8 0.0.0.3 area 0
P2P-3(config-router)# network 192.168.3.0 0.0.0.15 area 0
P2P-3(config-router)# passive-interface g0/0/0
```

LAN của P2P-3 là `/28` nên wildcard là `0.0.0.15`, không phải `0.0.0.255`.

## 3. Data Services: BC-1, BC-2, BC-3

BC-1 là router biên, giữ default route:

```text
BC-1(config)# ip route 0.0.0.0 0.0.0.0 s0/1/1
BC-1(config)# router ospf 10
BC-1(config-router)# router-id 6.6.6.6
BC-1(config-router)# auto-cost reference-bandwidth 10000
BC-1(config-router)# passive-interface s0/1/1
BC-1(config-router)# default-information originate
BC-1(config-router)# interface g0/0/0
BC-1(config-if)# ip ospf priority 255
BC-1(config-if)# ip ospf 10 area 0
BC-1(config-if)# interface s0/1/0
BC-1(config-if)# ip ospf 10 area 0
BC-1(config-if)# ip ospf hello-interval 20
BC-1(config-if)# ip ospf dead-interval 80
```

BC-2 (BC-3 làm y hệt, đổi router ID thành `4.4.4.4`):

```text
BC-2(config)# router ospf 10
BC-2(config-router)# router-id 5.5.5.5
BC-2(config-router)# auto-cost reference-bandwidth 10000
BC-2(config-router)# passive-interface g0/0/0
BC-2(config-router)# interface g0/0/0
BC-2(config-if)# ip ospf 10 area 0
BC-2(config-if)# interface g0/0/1
BC-2(config-if)# ip ospf 10 area 0
```

Sau đó `clear ip ospf process` trên ba router BC để bầu lại DR.

## 4. Chỗ Mình Bị Vấp

Lần chấm đầu chưa đạt, và không PC nào ping ra được Internet:

1. **Thiếu passive ở cổng ra ISP.** `s0/1/1` của BC-1 nối ra ngoài, không được gửi Hello ra đó.
2. **Default route biến mất sau `clear ip ospf process`.** BC-1 vẫn có `S* 0.0.0.0/0` và cấu hình vẫn có `default-information originate`, nhưng P2P-2 không nhận được `O*E2`. Gỡ lệnh rồi gõ lại thì route xuất hiện:

```text
BC-1(config-router)# no default-information originate
BC-1(config-router)# default-information originate
```

Bài học: cấu hình đúng chưa đủ, phải nhìn bảng định tuyến ở **đầu bên kia**.

## 5. Kiểm Tra

![BC-1 neighbor](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-06/bc1-neighbor.png)

`FULL/BDR` và `FULL/DROTHER` là BC-2 và BC-3, vậy BC-1 đang là DR. `FULL/ -` là link serial tới P2P-1, dead time đếm từ 80 giây.

![P2P-1 cost từng cổng](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-06/p2p1-cost.png)

Cổng serial có cost 6476 vì reference bandwidth đã nâng lên 10000, riêng `Se0/1/1` là 50 do mình đặt tay.

![P2P-2 bảng định tuyến OSPF](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-06/p2p2-route.png)

![PC1 ping Internet server](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-06/pc1-ping.png)

Laptop 1, PC2, PC3 và Workgroup Server cũng ping được 4/4.

## 6. Kết Quả

![Check Results 103/103](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-06/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-05/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 5</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-07/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 7 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 7 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-01/">Lab 1: 2.2.13 Packet Tracer - Point-to-Point Single-Area OSPFv2 Configuration</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-02/">Lab 2: 2.3.11 Packet Tracer - Determine the DR and BDR</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-03/">Lab 3: 2.4.11 Packet Tracer - Modify Single-Area OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-04/">Lab 4: 2.5.3 Packet Tracer - Propagate a Default Route in OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-05/">Lab 5: 2.6.6 Packet Tracer - Verify Single-Area OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 6: 2.7.1 Packet Tracer - Single-Area OSPFv2 Configuration (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-07/">Lab 7: ospf_full</a></li>
    </ul>
  </details>
</div>
