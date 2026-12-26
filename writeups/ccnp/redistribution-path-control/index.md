---
layout: page-toc
title: "CCNP - Redistribution, AD, PBR Và IP SLA"
permalink: /writeups/ccnp/redistribution-path-control/
toc: true
---

Theo mục 1.1 đến 1.6 và 4.5 của đề ENARSI. Cấu hình **chưa được chạy trên thiết bị**. Thực hành ở [lab redistribution](/writeups/ccnp/redistribution-lab/).

## 1. Administrative Distance

| Nguồn | AD |
| --- | --- |
| Connected | 0 |
| Static | 1 |
| EIGRP summary | 5 |
| eBGP | 20 |
| EIGRP nội | 90 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| EIGRP ngoại | 170 |
| iBGP | 200 |

AD chỉ có ý nghĩa **trong một router**. Chỉnh được theo giao thức, theo neighbor và theo prefix:

```text
router ospf 1
 distance ospf external 180
 distance 95 2.2.2.2 0.0.0.0 10
access-list 10 permit 172.16.0.0 0.0.255.255
```

## 2. Seed Metric

| Đổ vào | Metric mặc định | Cần làm |
| --- | --- | --- |
| RIP, EIGRP | Vô cùng (không quảng bá) | Đặt `metric` hoặc `default-metric` |
| OSPF | 20, type E2 (từ BGP là 1) | Thêm `subnets` trên IOS cũ |
| BGP | Lấy metric IGP làm MED | |

**E1** cộng thêm cost nội bộ dọc đường, **E2** giữ nguyên metric ngoài. Nhiều điểm redistribute thì E1 giúp chọn lối ra gần nhất.

## 3. Loop Khi Redistribute Hai Chiều

[![Redistribute hai chiều ở hai điểm có thể tạo loop](/assets/img/diagrams/rd-loop.svg)](/assets/img/diagrams/rd-loop.svg)

Route từ miền A đổ sang B ở router 1, rồi router 2 đổ nó ngược về A. Hậu quả là đường đi vòng hoặc loop. Cách chặn:

- **Tag** khi đổ ra, lọc tag khi đổ vào (ví dụ ở [trang Enterprise](/writeups/ccnp/ent-routing-vpn/)).
- Chỉnh AD của route ngoài.
- Summarize, hoặc chỉ redistribute một chiều và phát default chiều kia.

## 4. Lọc Route

```text
ip prefix-list CUST seq 5 permit 10.0.0.0/8 ge 24 le 28
ip prefix-list CUST seq 10 deny 0.0.0.0/0 le 32
!
router eigrp 100
 distribute-list prefix CUST in GigabitEthernet0/0
```

Không có `ge`, `le` thì prefix-list khớp **đúng** độ dài. Có `ge`/`le` thì khớp trong khoảng. Cuối danh sách luôn là deny ngầm.

Với OSPF, `distribute-list in` chỉ chặn route vào bảng định tuyến, **LSA vẫn được flood**. Muốn lọc LSA type 3 thì dùng `area X filter-list`.

## 5. Route Map

Các `match` khác loại trong một mục là **AND**; nhiều giá trị trên cùng một dòng `match` là **OR**. Không có `match` thì khớp mọi thứ. Hết danh sách mà không khớp là deny.

## 6. PBR

Chuyển gói theo nguồn hoặc ứng dụng thay vì đích; đặt ở cổng **vào**. Cấu hình mẫu ở [trang Enterprise](/writeups/ccnp/ent-routing-vpn/).

`set ip next-hop` chỉ dùng khi next hop tới được; không tới được thì gói đi theo bảng định tuyến. `set ip default next-hop` ngược lại: chỉ dùng khi bảng **không có** route cụ thể.

## 7. IP SLA Và Tracking

IP SLA đo đường thật (ping, jitter, TCP), `track` biến kết quả thành up/down, rồi gắn vào static route, PBR (`set ip next-hop verify-availability`) hoặc HSRP. Cổng vẫn up mà đường phía xa chết thì chỉ cách này phát hiện được.

## Tự Kiểm Tra

1. Vì sao route redistribute vào EIGRP không xuất hiện?
2. `ip prefix-list X permit 10.0.0.0/8` có khớp `10.1.0.0/16` không?
3. E1 khác E2 thế nào?

<details markdown="1">
<summary>Đáp án</summary>

1. Chưa đặt seed metric.
2. Không.
3. E1 cộng cost nội bộ, E2 không.

</details>
