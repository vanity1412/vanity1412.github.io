---
layout: page-toc
title: "Buổi 33: OSPF single area"
permalink: /writeups/ccna-theory/buoi-33-single-area-ospf-dynamic-routing/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Ba router thì gõ static route được. Ba mươi router, mỗi router vài mạng, thêm một mạng mới là phải sửa ở khắp nơi. **Định tuyến động** để router tự nói cho nhau biết. OSPF là giao thức bạn sẽ gặp nhiều nhất.

Học xong, bạn sẽ:

- Giải thích OSPF hoạt động thế nào và giữ những bảng gì.
- Kể được 5 loại gói OSPF và các trạng thái neighbor.
- Cấu hình single-area OSPF bằng wildcard mask.

Nguồn bài giảng: [video Buổi 33 trên YouTube](https://www.youtube.com/watch?v=d3aLG0KRC2w).

## Từ router ảo đến định tuyến động

Đầu buổi nhắc lại [HSRP](/writeups/ccna-theory/buoi-24-fhrp-hsrp-default-gateway-redundancy/): PC chỉ nhớ một IP ảo, router nào đang active thì giữ IP đó; có standby, priority, preempt. HSRP giải quyết chuyện **PC chọn gateway**. Còn **router chọn đường** đến mạng xa là việc của giao thức định tuyến.

| | Static | Động |
| --- | --- | --- |
| Cấu hình | Từng route | Khai báo mạng của mình |
| Đổi topology | Sửa tay | Tự tính lại |
| Tài nguyên | Gần như không | Tốn CPU, RAM, băng thông |
| Hợp với | Mạng nhỏ, stub | Mạng vừa và lớn |

## OSPF là gì?

**Open Shortest Path First**, giao thức **link-state** chuẩn mở. OSPFv2 cho IPv4, OSPFv3 cho IPv6.

- Mỗi router không chỉ biết "đi qua ai" mà dựng được **bản đồ** topology của area.
- Link thay đổi thì loan **LSA** và tính lại bằng thuật toán **SPF** (Dijkstra), hội tụ nhanh.
- Có thể chia nhiều area để mở rộng; buổi này chỉ dùng **area 0** (backbone).
- AD là 110.

## Ba bảng

| Bảng | Tên khác | Chứa | Xem bằng |
| --- | --- | --- | --- |
| Neighbor table | Adjacency database | Router hàng xóm và trạng thái | `show ip ospf neighbor` |
| Topology table | LSDB | Bản đồ cả area, mọi đường | `show ip ospf database` |
| Routing table | Forwarding | Chỉ đường tốt nhất sau SPF | `show ip route ospf` |

## Năm loại gói

[![Năm loại gói OSPF](/assets/img/diagrams/ccna33-ospf-goi.svg)](/assets/img/diagrams/ccna33-ospf-goi.svg)

| Gói | Vai trò |
| --- | --- |
| Hello | Phát hiện và giữ quan hệ hàng xóm |
| DBD (Database Description) | Tóm tắt LSDB để so sánh |
| LSR (Link State Request) | Xin phần còn thiếu |
| LSU (Link State Update) | Gửi thông tin (chứa LSA) |
| LSAck | Xác nhận đã nhận |

OSPF chạy trực tiếp trên IP (protocol 89), gửi tới multicast `224.0.0.5` (mọi router OSPF) và `224.0.0.6` (DR/BDR).

## Trở thành hàng xóm

[![Các trạng thái neighbor của OSPF](/assets/img/diagrams/ccna33-ospf-state.svg)](/assets/img/diagrams/ccna33-ospf-state.svg)

Down → Init → **2-Way** → ExStart → Exchange → Loading → **Full**.

Full là đã đồng bộ LSDB. Hai router muốn làm hàng xóm phải **khớp**: cùng area, cùng subnet và mask, cùng hello/dead (mặc định 10/40 giây trên Ethernet), cùng MTU, cùng khóa xác thực, và **Router ID khác nhau**.

## Router ID

Số 32 bit viết giống IPv4, chọn theo thứ tự:

1. Lệnh `router-id`.
2. IP cao nhất trên loopback.
3. IP cao nhất trên cổng đang hoạt động.

Đổi router-id xong phải `clear ip ospf process` mới áp dụng.

## DR và BDR

Trên mạng multiaccess như Ethernet, n router mà ai cũng kết thân với ai thì có n(n−1)/2 cặp. OSPF bầu **Designated Router** và **Backup** làm đầu mối để giảm adjacency và LSA. Chi tiết ở [Buổi 34](/writeups/ccna-theory/buoi-34-ospf-advanced-pointtopoint-passive-drbdr/).

## Wildcard mask

Đảo của subnet mask: **0 là phải khớp, 1 là bỏ qua**. Tính nhanh: 255.255.255.255 trừ subnet mask.

| Prefix | Subnet mask | Wildcard |
| --- | --- | --- |
| /24 | 255.255.255.0 | 0.0.0.255 |
| /26 | 255.255.255.192 | 0.0.0.63 |
| /30 | 255.255.255.252 | 0.0.0.3 |

## Lab: area 0

```text
10.0.1.0/24 ── R1 ──10.0.12.0/30── R2 ──10.0.23.0/30── R3 ── 10.0.3.0/24
```

Đặt IP trước, và chắc chắn các router ping được hàng xóm trực tiếp:

| Router | Cổng | Địa chỉ |
| --- | --- | --- |
| R1 | G0/0 (LAN) | 10.0.1.1/24 |
| R1 | G0/1 → R2 | 10.0.12.1/30 |
| R2 | G0/0 → R1 | 10.0.12.2/30 |
| R2 | G0/1 → R3 | 10.0.23.1/30 |
| R3 | G0/0 → R2 | 10.0.23.2/30 |
| R3 | G0/1 (LAN) | 10.0.3.1/24 |

```text
! R1
router ospf 1
 router-id 1.1.1.1
 network 10.0.1.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
! R2
router ospf 1
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
! R3
router ospf 1
 router-id 3.3.3.3
 network 10.0.23.0 0.0.0.3 area 0
 network 10.0.3.0 0.0.0.255 area 0
```

Mỗi router chỉ khai báo mạng **nối trực tiếp** của mình. Số `1` sau `router ospf` là process ID, chỉ có nghĩa nội bộ, các router không cần giống nhau. `network` nghĩa là "cổng nào có IP khớp thì bật OSPF trên đó". Cách khác: `ip ospf 1 area 0` ngay trên cổng.

Kiểm tra:

```text
show ip ospf neighbor
show ip route
show ip protocols
show ip ospf interface brief
```

Trên R1, route học được hiện `O 10.0.3.0/24 [110/3] via 10.0.12.2`. Đọc con số `3` thế nào? Mỗi cổng Gigabit có cost 1, và R1 cộng cost các cổng **đi ra** trên đường tới đích: R1 → R2 (1) + R2 → R3 (1) + cổng LAN của R3 (1) = 3. `110` là AD.

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Không có neighbor | Sai wildcard hoặc area, cổng down, `passive-interface`, lệch timer |
| Kẹt ExStart/Exchange | Lệch MTU |
| Kẹt 2-Way | Bình thường giữa hai DROTHER |
| Có neighbor mà thiếu route | Chưa khai báo mạng đó |

## Kinh nghiệm thực tế

- Luôn đặt `router-id` bằng tay, để `show ip ospf neighbor` đọc là biết router nào.
- Lỗi đầu tiên nên soát là gõ nhầm wildcard thành subnet mask.
- Chạy `show ip ospf neighbor` trước `show ip route`: chưa có hàng xóm thì chưa thể có route.

## Tự kiểm tra

1. Wildcard của `/28`?
2. Gói nào giữ quan hệ hàng xóm?
3. Process ID hai router khác nhau có kết hàng xóm được không?
4. AD của OSPF?

<details markdown="1">
<summary>Đáp án</summary>

1. 0.0.0.15.
2. Hello.
3. Được.
4. 110.

</details>

[← Buổi 32](/writeups/ccna-theory/buoi-32-static-route-floating-route/) · [Buổi 34: OSPF nâng cao →](/writeups/ccna-theory/buoi-34-ospf-advanced-pointtopoint-passive-drbdr/)
