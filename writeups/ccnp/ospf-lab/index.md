---
layout: page-toc
title: "CCNP - Lab OSPF: DR, Area Đặc Biệt, Virtual Link"
permalink: /writeups/ccnp/ospf-lab/
toc: true
---

Bài lab tự soạn với sơ đồ và địa chỉ riêng. **Chưa chạy trên thiết bị**, nên chưa có ảnh và output. Lý thuyết: [OSPF](/writeups/ccnp/ospf-eigrp/).

## Sơ Đồ

```text
 area 2          area 0             area 1        area 3
 R4 ------------ R2 ---- SW ---- R1 ------------ R3 ------------ R5
   10.2.24.0/30        10.0.0.0/24     10.1.13.0/30    10.3.35.0/30
```

R1 và R2 cùng nối vào switch trong area 0. Router ID của Rn là `n.n.n.n` trên Loopback0.

## Phần 1: Single Area Và DR

Bật OSPF trên đoạn `10.0.0.0/24`. Ghi ai là DR. Đặt `ip ospf priority 200` trên R1, `clear ip ospf process` cả hai, so lại. Vì sao đổi priority mà chưa clear thì DR không đổi?

## Phần 2: Cost

Đổi `auto-cost reference-bandwidth 10000` trên mọi router. Xem cost trước và sau bằng `show ip ospf interface brief`.

## Phần 3: Multi Area Và Area Đặc Biệt

1. Cho R4 redistribute một loopback vào area 2.
2. Đổi area 2 lần lượt thành thường, `nssa`, `nssa no-summary`.
3. Ở mỗi lần, ghi trên R4 và R2 các LSA loại nào xuất hiện (`show ip ospf database`).
4. Đổi area 1 thành `stub` sau khi đã gỡ virtual link ở phần 4; thử stub khi còn virtual link và đọc thông báo.

## Phần 4: Virtual Link

Area 3 chỉ nối qua area 1. Trước khi làm gì, R2 có thấy mạng area 3 không? Cấu hình trên R1 và R3:

```text
! R1
router ospf 1
 area 1 virtual-link 3.3.3.3
! R3
router ospf 1
 area 1 virtual-link 1.1.1.1
```

Kiểm tra `show ip ospf virtual-links`.

## Phần 5: Summarize, Default, Xác Thực

Thêm bốn loopback `10.3.0-3.0/24` trên R5 rồi summarize tại R3. Phát default từ R2. Bật MD5 cho area 0 (nhớ virtual link).

## Phần 6: Tự Phá Rồi Sửa

| Lỗi cài vào | Trạng thái thấy |
| --- | --- |
| Lệch hello timer | Không thấy neighbor |
| Lệch MTU | Kẹt EXSTART/EXCHANGE |
| Trùng router ID | Log báo trùng, LSA nhấp nháy |
| Lệch loại area | Không thấy neighbor |
| Sai khóa MD5 | Neighbor rớt, debug báo lỗi xác thực |

## Tiêu Chí Hoàn Thành

R5 ping được loopback của R4; giải thích được từng loại LSA trên R4 ở cả ba kiểu area.
