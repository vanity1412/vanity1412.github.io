---
layout: page-toc
title: "CCNA 11.02 - 2.3.11 Packet Tracer - Determine the DR and BDR"
permalink: /writeups/ccna-packet-tracer-writeups/11-ospf/lab-02/
toc: true
---

[← Quay lại danh sách OSPF](/writeups/ccna-packet-tracer-writeups/11-ospf/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 2.3.11 Determine the DR and BDR (`.pka`) | Packet Tracer 9.0, router 1941, switch 2960 | Check Results 30/30 |

> Ba router cắm chung một switch. Bài này cho thấy OSPF bầu DR/BDR thế nào, vì sao router mạnh hơn quay lại **không** giành được quyền, và cách dùng priority để tự chọn DR.

## 1. Mục Tiêu Bài Lab

- Xem router nào đang là DR, BDR, DROTHER.
- Tắt lần lượt cổng của router để thấy vai trò chuyển đi.
- Đặt `ip ospf priority` rồi ép bầu lại.

![Topology lab DR và BDR](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-02/topology.png)

| Router | G0/0 | Loopback0 (router ID) | Priority đặt ở Part 2 |
| --- | --- | --- | --- |
| RA | 192.168.1.1/24 | 192.168.31.11/32 | 200 |
| RB | 192.168.1.2/24 | 192.168.31.22/32 | 100 |
| RC | 192.168.1.3/24 | 192.168.31.33/32 | 1 |

## 2. Nhớ Trước Luật Bầu

1. Priority cao nhất trên segment làm DR, cao nhì làm BDR. Priority `0` thì không tham gia bầu.
2. Bằng priority thì so router ID, lớn hơn thắng.
3. **Không giành quyền (non-preemptive):** đã có DR rồi thì router mới lên, dù mạnh hơn, vẫn phải chờ.

Router còn lại là DROTHER. Nó chỉ lập neighbor `FULL` với DR và BDR.

## 3. Part 1 - Vai Trò Đổi Thế Nào

### Lúc mới mở lab

![RA lúc đầu](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-02/ra-neighbor-before.png)

![RB lúc đầu](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-02/rb-neighbor-before.png)

![RC lúc đầu](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-02/rc-neighbor-before.png)

Ghép ba bảng lại: **RC là DR, RB là BDR, RA là DROTHER**. Cột `Pri` cho thấy RC đang có priority `2`, trong khi hai router kia là `1`. Vì vậy RC thắng nhờ priority, chưa cần so router ID.

> **Để ý:** `show ip ospf neighbor` chỉ liệt kê router **khác**. Vai trò của chính mình phải suy ra từ hai router còn lại, hoặc xem bằng `show ip ospf interface g0/0`.

### Tắt cổng của DR (RC)

```text
RC(config)# interface g0/0
RC(config-if)# shutdown
```

![RA sau khi RC bị tắt](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-02/ra-rc-down.png)

Hết dead timer, RA xóa neighbor RC. RB từ BDR lên thẳng DR, RA lên làm BDR.

### Bật lại RC

```text
RC(config-if)# no shutdown
```

![RC sau khi bật lại](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-02/rc-back.png)

![RA sau khi RC quay lại](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-02/ra-rc-back.png)

RC có priority cao nhất nhưng giờ chỉ là DROTHER. RB vẫn giữ DR. Đây là luật không giành quyền ở trên, và là câu hay bị hỏi khi phỏng vấn.

Đề còn yêu cầu làm tương tự bằng cách tắt cổng của RB. Lý do và cách đọc kết quả giống hệt bước trên.

## 4. Part 2 - Tự Chọn DR Bằng Priority

```text
RA(config)# interface g0/0
RA(config-if)# ip ospf priority 200

RB(config)# interface g0/0
RB(config-if)# ip ospf priority 100

RC(config)# interface g0/0
RC(config-if)# ip ospf priority 1
```

Đổi priority xong thì DR **chưa đổi**, cũng vì luật không giành quyền. Phải ép bầu lại trên cả ba router:

```text
RA# clear ip ospf process
Reset ALL OSPF processes? [no]: yes
```

Lệnh này làm rớt toàn bộ neighbor. Trên mạng thật chỉ làm trong khung giờ bảo trì.

![RA sau khi đổi priority](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-02/ra-priority.png)

![RB sau khi đổi priority](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-02/rb-priority.png)

![RC sau khi đổi priority](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-02/rc-priority.png)

Kết quả đúng ý muốn: **RA là DR (200), RB là BDR (100), RC là DROTHER (1)**.

## 5. Lỗi Thường Gặp Và Cách Sửa

| Dấu hiệu | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Đổi priority mà DR vẫn như cũ | OSPF không giành quyền | `clear ip ospf process` trên các router trong segment |
| Một router không bao giờ làm DR | Priority đang là `0` | Đặt lại `ip ospf priority` lớn hơn 0 |
| Bầu ra DR không như mong đợi sau khi reset | Các router reset lệch nhau, router lên trước đã nhận vai | Reset lại cả ba gần như cùng lúc |
| Thấy `2WAY/DROTHER` | Hai DROTHER chỉ dừng ở 2-Way với nhau | Bình thường, không phải lỗi |

## 6. Kết Quả

![Check Results 30/30](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-02/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-01/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 1</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-03/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 3 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 7 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-01/">Lab 1: 2.2.13 Packet Tracer - Point-to-Point Single-Area OSPFv2 Configuration</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 2: 2.3.11 Packet Tracer - Determine the DR and BDR (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-03/">Lab 3: 2.4.11 Packet Tracer - Modify Single-Area OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-04/">Lab 4: 2.5.3 Packet Tracer - Propagate a Default Route in OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-05/">Lab 5: 2.6.6 Packet Tracer - Verify Single-Area OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-06/">Lab 6: 2.7.1 Packet Tracer - Single-Area OSPFv2 Configuration</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-07/">Lab 7: ospf_full</a></li>
    </ul>
  </details>
</div>
