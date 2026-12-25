---
layout: page-toc
title: "CCNP - Lab Redistribution, PBR Và IP SLA"
permalink: /writeups/ccnp/redistribution-lab/
toc: true
---

Bài lab tự soạn với sơ đồ và địa chỉ riêng. **Chưa chạy trên thiết bị**, nên chưa có ảnh và output. Lý thuyết: [redistribution](/writeups/ccnp/redistribution-path-control/).

## Sơ Đồ

```text
   EIGRP 100            OSPF area 0
 R1 -------- R2 ======================= R4
              \                        /
               ------ R3 --------------
```

R2 và R3 đều chạy cả EIGRP (về phía R1) và OSPF (về phía R4). R1 có `Loopback 172.16.1.1/24`, R4 có `Loopback 192.168.4.1/24`.

## Phần 1: Một Chiều

Chỉ trên R2, đổ EIGRP vào OSPF. Xem R4 có route `O E2` chưa. Thử bỏ `metric` khi đổ chiều ngược để thấy vì sao route không hiện.

## Phần 2: Hai Chiều Ở Hai Điểm

Redistribute hai chiều trên cả R2 và R3 **không lọc**. So `show ip route` và `traceroute` giữa R2 và R3: có router nào đi vòng để tới `172.16.1.0/24` không?

## Phần 3: Chặn Bằng Tag

Áp route map gắn tag như trang lý thuyết. Kiểm tra lại đường đi, và `show ip ospf database external` để thấy tag.

## Phần 4: AD

Thay vì tag, thử `distance ospf external 180`. Ghi khác biệt giữa hai cách.

## Phần 5: PBR

Ép traffic từ một loopback thứ hai của R1 đi qua R3 trong khi traffic còn lại đi R2. Kiểm tra bằng `traceroute ... source` và `show route-map`.

## Phần 6: IP SLA

Trên R1 tạo probe ICMP tới loopback R4, gắn `track` vào một static route dự phòng. Tắt cổng của R4 (không tắt cổng của R1) và đo thời gian chuyển.

## Tiêu Chí Hoàn Thành

Không còn đường đi vòng; giải thích được vì sao phần 2 xảy ra.
