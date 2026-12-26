---
layout: page-toc
title: "Buổi 34: OSPF nâng cao"
permalink: /writeups/ccna-theory/buoi-34-ospf-advanced-pointtopoint-passive-drbdr/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

OSPF đã chạy, route đã đủ. Nhưng router vẫn đang gửi Hello vào LAN nơi chỉ có PC, vẫn bầu DR trên đường nối chỉ có hai router, và coi cổng 1 Gbps ngang với cổng 100 Mbps. Buổi này dọn những thứ đó.

Học xong, bạn sẽ:

- Dùng point-to-point và passive interface đúng chỗ.
- Điều khiển bầu DR/BDR.
- Chỉnh cost, dùng loopback, quảng bá default route.

Nguồn bài giảng: [video Buổi 34 trên YouTube](https://www.youtube.com/watch?v=o0rkx-yeZ6Y). Đầu buổi có ôn lại router ảo trong [HSRP](/writeups/ccna-theory/buoi-24-fhrp-hsrp-default-gateway-redundancy/): đó không phải thiết bị mới mà là Virtual IP do nhóm router cùng giữ. Phần OSPF cơ bản ở [Buổi 33](/writeups/ccna-theory/buoi-33-single-area-ospf-dynamic-routing/).

## Point-to-point

Link chỉ có hai router, ví dụ serial, thì không cần bầu DR/BDR. Cổng serial tự là point-to-point. Cổng Ethernet mặc định là **broadcast**, nên dù chỉ nối hai router vẫn bầu. Sửa trên **cả hai đầu**:

```text
interface g0/0
 ip ospf network point-to-point
```

Lên neighbor nhanh hơn, LSDB gọn hơn, trạng thái hiện `FULL/  -`.

## Passive interface

Cổng xuống LAN người dùng vẫn cần được quảng bá, nhưng PC không chạy OSPF. `passive-interface` **không** ngừng quảng bá mạng, nó chỉ ngừng gửi Hello ra cổng đó: đỡ gói thừa và không ai giả router để kết thân.

```text
router ospf 1
 passive-interface g0/1
```

Hoặc đóng hết rồi mở cổng cần:

```text
router ospf 1
 passive-interface default
 no passive-interface g0/0
```

Đặt passive lên link nối router là mất neighbor.

### Vì sao im lặng lại an toàn hơn?

Để OSPF nói vào LAN người dùng, một chiếc laptop chạy phần mềm định tuyến có thể kết hàng xóm với router của bạn rồi quảng bá: "Muốn ra Internet thì qua tôi, cost rất thấp." Các router tin ngay, và lưu lượng rẽ sang laptop đó. Passive interface đóng cánh cửa này vì không có Hello thì không có hàng xóm.

## DR, BDR, DROTHER

[![DR và BDR giảm số adjacency trên mạng broadcast](/assets/img/diagrams/ccna34-dr-bdr.svg)](/assets/img/diagrams/ccna34-dr-bdr.svg)

| Vai | Ý nghĩa |
| --- | --- |
| DR | Đầu mối trao đổi LSA trên segment |
| BDR | Dự phòng, lên thay khi DR chết |
| DROTHER | Các router còn lại, chỉ Full với DR và BDR, giữa nhau dừng ở 2-Way |

Bầu theo: **priority** trên cổng cao hơn (mặc định 1), bằng nhau thì **router ID** cao hơn. **Priority 0** là không tham gia.

```text
interface g0/0
 ip ospf priority 100
```

### Vì sao phải có DR?

Cắm sáu router vào cùng một switch. Nếu ai cũng đồng bộ với ai thì cần 6 × 5 / 2 = **15** cặp, và mỗi thay đổi được kể đi kể lại khắp phòng. Mười router thì thành 45 cặp.

DR giống lớp trưởng: có tin mới, DROTHER báo cho DR và BDR (địa chỉ `224.0.0.6`), rồi DR thông báo cho cả lớp (`224.0.0.5`). BDR nghe hết mọi thứ để thay ngay khi lớp trưởng vắng.

DR chỉ là đầu mối **trao đổi thông tin định tuyến**. Gói dữ liệu của người dùng vẫn đi thẳng giữa các router, không phải vòng qua DR.

### Vào trước thì giữ ghế

Bầu **không preempt**: router priority cao bật sau cũng không cướp được. Nhờ vậy mạng khỏi xáo trộn mỗi lần có router mới. Mặt trái là sau khi mất điện cả tủ, router nào khởi động xong trước có thể thành DR, dù nó yếu nhất. Muốn bầu lại thì `clear ip ospf process` (nhiều router) hoặc tắt mở cổng.

## Metric: cost

`cost = reference bandwidth / bandwidth của cổng`, reference mặc định 100 Mbps, kết quả tối thiểu là 1.

| Cổng | Cost mặc định |
| --- | --- |
| 10 Mbps | 10 |
| 100 Mbps | 1 |
| 1 Gbps | 1 |
| 10 Gbps | 1 |

Mọi cổng từ 100 Mbps trở lên đều bằng 1. Sửa trên **mọi** router:

```text
router ospf 1
 auto-cost reference-bandwidth 10000
```

Khi đó 1 Gbps có cost 10, 100 Mbps cost 100. Hoặc đặt thẳng `ip ospf cost 50` trên cổng. Route tốt nhất là tổng cost nhỏ nhất.

## Loopback

Interface ảo, không phụ thuộc cổng vật lý nên không bao giờ down vì đứt dây. Dùng làm định danh router, và trong lab để **giả lập** một mạng đích hay Internet mà không cần thêm thiết bị.

```text
interface loopback0
 ip address 8.8.8.8 255.255.255.255
```

## Quảng bá default route

Chỉ router biên biết đường ra ngoài. Để nó nói cho cả area:

```text
ip route 0.0.0.0 0.0.0.0 loopback0
router ospf 1
 default-information originate
```

(Thực tế trỏ default route tới next-hop của ISP.) Các router khác thấy `O*E2 0.0.0.0/0`. Lệnh này chỉ phát khi router **đang có** default route, trừ khi thêm `always`.

## Kiểm tra

```text
show ip ospf neighbor
show ip ospf interface g0/0     network type, cost, priority, timer
show ip protocols               passive interface, router ID
show ip route ospf
```

## Thực hành

1. Lấy lab Buổi 33, đặt các link router thành point-to-point.
2. Đặt passive cho các cổng LAN, xác nhận mạng LAN vẫn có ở router kia.
3. Ở R2 thêm `default-information originate`, kiểm tra R1, R3.
4. Nối ba router vào một switch, đoán DR/BDR rồi kiểm tra, đổi priority và bầu lại.

## Kinh nghiệm thực tế

- Thống nhất reference bandwidth trên toàn mạng, lệch một router là đường đi kỳ quặc.
- Đặt priority 0 cho router yếu để nó không bao giờ làm DR.
- Đổi network type một đầu: có thể vẫn lên neighbor nhưng route không vào bảng, rất khó thấy.

## Tự kiểm tra

1. Passive interface có còn quảng bá mạng đó không?
2. Priority 0 nghĩa là gì?
3. Vì sao 100 Mbps và 1 Gbps cùng cost 1?

<details markdown="1">
<summary>Đáp án</summary>

1. Có.
2. Không tham gia bầu DR/BDR.
3. Reference bandwidth mặc định 100 Mbps và cost không nhỏ hơn 1.

</details>

[← Buổi 33](/writeups/ccna-theory/buoi-33-single-area-ospf-dynamic-routing/) · [Buổi 35: ACL →](/writeups/ccna-theory/buoi-35-acl-access-control-list/)
