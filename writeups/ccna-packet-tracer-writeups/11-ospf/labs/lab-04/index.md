---
layout: page-toc
title: "CCNA 11.04 - 2.5.3 Packet Tracer - Propagate a Default Route in OSPFv2"
permalink: /writeups/ccna-packet-tracer-writeups/11-ospf/lab-04/
toc: true
---

[← Quay lại danh sách OSPF](/writeups/ccna-packet-tracer-writeups/11-ospf/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 2.5.3 Propagate a Default Route in OSPFv2 (`.pka`) | Packet Tracer 9.0, router 2911 | Check Results 100/100 |

> Mạng nội bộ đã chạy OSPF và thông với nhau, nhưng chưa ai ra được Internet. Chỉ cần **một default route trên R2** rồi để OSPF phát nó cho R1 và R3.

## 1. Mục Tiêu Bài Lab

- Tạo default route trên router biên R2.
- Phát route đó vào OSPF bằng `default-information originate`.
- Kiểm tra ba PC ra được web server `64.100.1.2`.

![Topology lab default route](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-04/topology.png)

## 2. Trước Khi Cấu Hình

![ping trước khi cấu hình](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-04/ping-before.png)

Câu trả lời đến từ `172.16.1.1`, tức chính R1: nó không biết đường tới `64.100.1.2`. Bảng định tuyến nói rõ điều đó ở dòng `Gateway of last resort is not set`:

![R1 show ip route trước khi cấu hình](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-04/r1-route-before.png)

## 3. Part 1 - Default Route Trên R2

```text
R2(config)# ip route 0.0.0.0 0.0.0.0 Serial0/1/0
%Default route without gateway, if not a point-to-point interface, may impact performance
```

Cảnh báo này bỏ qua được vì S0/1/0 là link serial point-to-point. Trên Ethernet thì nên chỉ rõ IP next-hop.

## 4. Part 2 - Phát Vào OSPF

```text
R2(config)# router ospf 1
R2(config-router)# default-information originate
```

Chỉ gõ trên R2, router đang giữ default route. R1 và R3 không cần cấu hình gì thêm.

![R1 sau khi cấu hình](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-04/r1-route-after.png)

![R3 sau khi cấu hình](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-04/r3-route-after.png)

Đọc dòng `O*E2 0.0.0.0/0 [110/1]`:

| Ký hiệu | Ý nghĩa |
| --- | --- |
| `O` | Học từ OSPF |
| `*` | Ứng viên default route |
| `E2` | Route từ ngoài OSPF đưa vào, metric không cộng dồn theo đường đi |
| `[110/1]` | Administrative distance 110, metric 1 |

Vì là `E2`, R1 và R3 đều thấy metric 1 dù khoảng cách tới R2 có thể khác nhau.

## 5. Kiểm Tra

![ping sau khi cấu hình](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-04/ping-after.png)

PC2 và PC3 cũng ping được 4/4. TTL của PC2 là 126, còn PC1 và PC3 là 125 vì xa web server hơn một router.

> Lần ping đầu tiên từ PC1 sau khi cấu hình mất 1 gói, lần sau đủ 4/4.

## 6. Lỗi Thường Gặp Và Cách Sửa

| Dấu hiệu | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| R1, R3 không thấy `O*E2` | R2 chưa có default route trong bảng định tuyến | Kiểm tra `show ip route static` trên R2 và trạng thái S0/1/0 |
| R2 ra được Internet, R1 và R3 thì không | Thiếu `default-information originate` | Thêm lệnh trong `router ospf 1` |
| Gõ lệnh nhầm trên R1 | R1 không có default route để phát | Gỡ đi, cấu hình trên R2 |

## 7. Kết Quả

![Check Results 100/100](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-04/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-03/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 3</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-05/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 5 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 7 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-01/">Lab 1: 2.2.13 Packet Tracer - Point-to-Point Single-Area OSPFv2 Configuration</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-02/">Lab 2: 2.3.11 Packet Tracer - Determine the DR and BDR</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-03/">Lab 3: 2.4.11 Packet Tracer - Modify Single-Area OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 4: 2.5.3 Packet Tracer - Propagate a Default Route in OSPFv2 (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-05/">Lab 5: 2.6.6 Packet Tracer - Verify Single-Area OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-06/">Lab 6: 2.7.1 Packet Tracer - Single-Area OSPFv2 Configuration</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-07/">Lab 7: ospf_full</a></li>
    </ul>
  </details>
</div>
