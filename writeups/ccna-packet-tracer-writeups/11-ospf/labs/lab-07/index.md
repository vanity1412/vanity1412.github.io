---
layout: page-toc
title: "CCNA 11.07 - ospf_full"
permalink: /writeups/ccna-packet-tracer-writeups/11-ospf/lab-07/
toc: true
---

[← Quay lại danh sách OSPF](/writeups/ccna-packet-tracer-writeups/11-ospf/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| `ospf_full.pkt` (bài tự luyện, không chấm điểm) | Packet Tracer 9.0, router 2911 và 2811 | PC01 ra được router ISP, 4/4 |

> File này không có đề và không có Check Results. Bài viết đi theo hướng ngược lại: **đọc cấu hình đang có**, kiểm tra nó chạy thế nào và tìm chỗ chưa ổn.

## 1. Sơ Đồ Mạng

![Topology ospf_full](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-07/topology.png)

| Khu vực | Gồm | Ghi chú |
| --- | --- | --- |
| Phía trên | R1, R2, bốn LAN `10.0.1.0` đến `10.0.5.0`, router ISP (Router2) | R1 và R2 cấp DHCP cho PC |
| Vòng dưới | Router0, Router1, Router3, Router4 | Nối với R1 và R2 bằng hai link serial |
| Đảo riêng | Router5, Router6 | Chạy OSPF với nhau, không nối vào phần còn lại |

Mọi router dùng `router ospf 10`, area 0. Các cổng nối xuống Switch1 ở vòng dưới đang tắt (đèn đỏ).

## 2. Những Thứ Đáng Chú Ý Trong Cấu Hình

Trên R2, default route trỏ vào loopback để giả lập đường ra Internet, rồi được phát vào OSPF:

```text
ip route 0.0.0.0 0.0.0.0 Loopback1
router ospf 10
 passive-interface GigabitEthernet0/1
 passive-interface GigabitEthernet0/2
 default-information originate
```

Trên link serial R1 – Router0, cả hai đầu đặt `ip ospf network point-to-point`.

## 3. Kiểm Tra

### Neighbor

![R1 neighbor](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-07/r1-neighbor.png)

![Router1 neighbor](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-07/router1-neighbor.png)

Link Ethernet giữa hai router vẫn bầu DR/BDR dù chỉ có hai thiết bị, còn link serial thì `FULL/ -`.

Router ID `200.200.200.200` là của R2: không đặt `router-id` nên nó lấy IP loopback.

### Cost trên R1

![R1 cost từng cổng](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-07/r1-interfaces.png)

### Bảng định tuyến của R1

![R1 route OSPF](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-07/r1-route.png)

PC01 ping router ISP:

![PC01 ping ISP](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-07/pc-ping-isp.png)

## 4. Chỗ Chưa Ổn: Reference Bandwidth Lệch Nhau

Mọi thứ đều ping được, nhưng đường đi không hợp lý. `10.0.7.0/24` nằm ngay sau Router0, mà Router0 nối **trực tiếp** với R1 bằng serial. Vậy mà R1 lại đi qua R2:

```text
O  10.0.7.0 [110/77] via 10.0.3.2, GigabitEthernet0/0
```

Nguyên nhân là chỉ R1 có `auto-cost reference-bandwidth 10000`:

| Đường đi từ R1 | Cách cộng cost | Tổng |
| --- | --- | --- |
| R1 → Router0 (serial trực tiếp) | 6476 + 1 | 6477 |
| R1 → R2 → Router4 → Router3 → Router1 | 10 + 64 + 1 + 1 + 1 | 77 |

Trên R1, cổng serial bị tính theo thang 10000 nên cost là 6476. Các router khác vẫn dùng thang 100 nên serial chỉ là 64. So hai con số từ hai thang khác nhau thì kết quả vô nghĩa.

Cách sửa là đặt **cùng một giá trị trên mọi router**:

```text
router ospf 10
 auto-cost reference-bandwidth 10000
```

Phần sửa này là đề xuất, file lab gốc được giữ nguyên khi kiểm tra.

## 5. Việc Nên Làm Thêm

- Đặt `router-id` thủ công trên mọi router để dễ đọc bảng neighbor.
- Đồng bộ reference bandwidth.
- Nếu muốn dùng đảo Router5 – Router6, cần nối nó vào một router của mạng chính và khai báo mạng nối đó.

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-06/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 6</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><span></span></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 7 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-01/">Lab 1: 2.2.13 Packet Tracer - Point-to-Point Single-Area OSPFv2 Configuration</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-02/">Lab 2: 2.3.11 Packet Tracer - Determine the DR and BDR</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-03/">Lab 3: 2.4.11 Packet Tracer - Modify Single-Area OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-04/">Lab 4: 2.5.3 Packet Tracer - Propagate a Default Route in OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-05/">Lab 5: 2.6.6 Packet Tracer - Verify Single-Area OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-06/">Lab 6: 2.7.1 Packet Tracer - Single-Area OSPFv2 Configuration</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 7: ospf_full (Đang đọc)</strong></li>
    </ul>
  </details>
</div>
