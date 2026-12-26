---
layout: page-toc
title: "CCNP - mVPN"
permalink: /writeups/ccnp/mvpn/
toc: true
---

Config và lệnh trong trang này **chưa được chạy trên thiết bị**; hãy thử trong lab trước. Ý nghĩa các ghi chú trong bảng tài nguyên nằm ở [trang lộ trình](/writeups/ccnp/lo-trinh/#quy-ước-đánh-dấu).

## Hiểu Nhanh Trước Khi Đọc

Bài này ghép hai thứ bạn đã học: L3VPN và multicast. Khách muốn phát multicast giữa các chi nhánh, còn nhà mạng muốn chở hộ mà không phải nhớ từng kênh của từng khách. Đọc [L3VPN](/writeups/ccnp/l3vpn/) và [Multicast](/writeups/ccnp/multicast/) trước sẽ nhẹ hơn nhiều.

## 1. Bài Toán

[![mVPN profile 0: multicast của khách bọc GRE đi trong MDT](/assets/img/diagrams/mvpn-mdt.svg)](/assets/img/diagrams/mvpn-mdt.svg)

Khách hàng L3VPN muốn chạy multicast giữa các site. Core của nhà mạng phải chở traffic đó mà không để lẫn giữa các khách và không giữ state cho từng group của khách.

| Lớp | Tên | Chạy giữa |
| --- | --- | --- |
| Overlay | **C-PIM** (PIM của khách, trong VRF) | CE với PE, và PE với PE |
| Underlay | **Core tree** (PIM hoặc mLDP, RSVP-TE) | PE và P |

Một **MDT** (multicast distribution tree) trong core mang nhiều luồng của khách. P router chỉ biết cây của core.

Nếu chỉ có L3VPN thường, mỗi site của khách là một hòn đảo PIM riêng. CE nói chuyện PIM được với PE cạnh nó, nhưng PE không chuyển tiếp hộ sang site khác. Site 2 không biết RP nằm ở site 1, và join đi tới PE là dừng.

Cách nhà mạng xử lý là làm cho các PE trông như đang **cùng cắm vào một LAN ảo**. Trên LAN ảo đó chúng là PIM neighbor của nhau, nên ba hòn đảo thành một.

## 2. Hai Câu Hỏi Để Phân Biệt Profile

1. **Core dựng cây bằng gì** để chở dữ liệu: PIM + GRE, mLDP, RSVP-TE P2MP, hay SR.
2. **PE báo join của khách cho nhau bằng gì:** PIM chạy trong tunnel, hay BGP.

| Profile | Cây trong core | Báo join của khách | Ghi chú |
| --- | --- | --- | --- |
| 0 | PIM, đóng gói GRE | PIM | Draft-Rosen, phổ biến nhất trong mạng cũ |
| 1 | mLDP MP2MP | PIM | Bỏ PIM trong core |
| 14 | mLDP P2MP (partitioned) | BGP | Kiểu thế hệ mới |
| 22 | RSVP-TE P2MP | BGP | Cần giữ băng thông |

## 3. Profile 0 Chi Tiết

1. Mỗi VRF được gán một **Default MDT group**, giống nhau trên mọi PE của khách đó.
2. PE dùng BGP address family `ipv4 mdt` để báo cho nhau biết mình tham gia group nào.
3. Mỗi PE join cây `(PE-khác, G)` của các PE còn lại, thường bằng SSM.
4. PE dựng tunnel GRE có đích là group đó, và lập **PIM neighbor với mọi PE khác** ngay trong VRF.
5. Join và dữ liệu của khách đi qua tunnel. Core dùng **GRE, không dùng label MPLS** cho multicast.

### Theo Dõi Một Gói Của Khách

Nguồn `10.1.2.10` ở site 2 phát tới group `239.1.2.3`, receiver ở site 1. Default MDT là `232.1.1.1`.

```text
CE2 -> PE2:   [10.1.2.10 -> 239.1.2.3]
Trong core:   [PE2 -> 232.1.1.1][GRE][10.1.2.10 -> 239.1.2.3]
PE1 -> CE1:   [10.1.2.10 -> 239.1.2.3]
```

Router P chỉ đọc phần ngoài cùng, nên chỉ cần nhớ `(PE2, 232.1.1.1)`. Khách có một nghìn group thì P vẫn chỉ có ngần ấy dòng.

GRE thêm **24 byte**, nên MTU trong tunnel còn 1476 nếu core để 1500.

Nhược điểm của Default MDT: mọi PE trong VPN nhận mọi luồng, kể cả khi không có receiver. **Data MDT** giải quyết: luồng vượt ngưỡng băng thông được chuyển sang group riêng, chỉ PE cần mới join.

Trình tự chuyển sang Data MDT:

1. Luồng vượt ngưỡng. PE nguồn thông báo trên Default MDT: "luồng `(S,G)` này sắp chuyển sang group `232.1.2.x`".
2. PE có receiver join group mới. PE không có thì bỏ qua.
3. Sau vài giây PE nguồn chuyển luồng sang. Những PE không join sẽ hết nhận.

## 4. Cấu Hình Profile 0 (IOS XE)

```text
ip multicast-routing distributed
ip multicast-routing vrf CUST distributed
ip pim ssm default
!
vrf definition CUST
 rd 100:1
 route-target both 100:1
 address-family ipv4
  mdt default 232.1.1.1
  mdt data 232.1.2.0 0.0.0.255 threshold 100
!
interface Loopback0
 ip pim sparse-mode
interface GigabitEthernet1
 ip pim sparse-mode
!
interface GigabitEthernet2
 vrf forwarding CUST
 ip pim sparse-mode
!
router bgp 100
 address-family ipv4 mdt
  neighbor 10.10.10.10 activate
  neighbor 10.10.10.10 send-community extended
```

Loopback dùng làm nguồn MDT phải là loopback dùng để lập phiên BGP, vì RPF trong VRF kiểm tra theo next hop BGP.

## 5. mLDP

**Multipoint LDP** mở rộng LDP để dựng cây label: **P2MP** (một gốc, nhiều lá) và **MP2MP** (mọi lá gửi được cho nhau). Core không cần PIM nữa, và dùng lại được fast reroute của MPLS.

Lá gửi label **ngược về gốc**, giống PIM join. Tại chỗ rẽ, router nhận một label vào và có nhiều label ra, tức là nhân bản ngay trong bảng label.

| | P2MP | MP2MP |
| --- | --- | --- |
| Ai gửi được | Chỉ gốc | Mọi thành viên |
| Gốc là | PE có nguồn | Một router do bạn chọn trong core |
| Dùng trong Profile 1 cho | Data MDT | Default MDT |

Cấu hình Profile 1 trên IOS XE:

```text
vrf definition CUST
 vpn id 100:1
 address-family ipv4
  mdt default mpls mldp 10.0.0.20
  mdt data mpls mldp 100
  mdt data threshold 100
```

`10.0.0.20` là loopback của router làm gốc MP2MP. `vpn id` phải giống nhau trên mọi PE của khách, vì cây được nhận diện bằng nó. IOS XE bật sẵn mLDP, còn IOS XR phải bật tay, dù nó vẫn báo là có hỗ trợ:

```text
mpls ldp
 mldp
  address-family ipv4
```

Gốc MP2MP hỏng là mất Default MDT, nên mạng thật khai hai gốc.

## 6. mVPN Kiểu BGP

Các profile mới bỏ hẳn PIM giữa các PE. Join của khách được đổi thành route BGP trong address family `ipv4 mvpn`:

| Route type | Ý nghĩa |
| --- | --- |
| 1 | "PE này có tham gia mVPN" |
| 3 | "Luồng này sẽ dùng cây riêng" |
| 4 | "Tôi muốn vào cây riêng đó" |
| 5 | "Nguồn này đang phát" |
| 6, 7 | Join `(*,G)` và join `(S,G)` của khách |

Lợi ích chính là PE không phải giữ một lưới PIM neighbor với mọi PE khác cho mỗi khách. BGP cũng không cần gửi lại join mỗi 60 giây như PIM.

## 7. Kiểm Tra Theo Tầng

| Thứ tự | Kiểm tra |
| --- | --- |
| 1 | L3VPN unicast thông |
| 2 | PIM hoặc mLDP trong core đã lên |
| 3 | BGP `ipv4 mdt` hoặc `mvpn` có route của các PE |
| 4 | `show ip pim vrf CUST neighbor` thấy PE xa qua tunnel |
| 5 | RP và receiver của khách: `show ip mroute vrf CUST` |
| 6 | `show ip pim mdt` và `show ip pim vrf CUST mdt send` |

Tầng 1 đến 3 thuộc về nhà mạng, tầng 5 thuộc về khách, tầng 4 là chỗ gặp nhau. Tầng 4 đã tốt mà vẫn lỗi thì gần như chắc chắn là chuyện multicast bình thường trong VRF: RP, RPF, IGMP.

Khi trộn IOS XE với IOS XR ở Profile 0, chú ý hai khác biệt: IOS XR phải khai `mdt source` bằng tay, còn IOS XE phải có `ip pim ssm default`.

## 8. Câu Hỏi Tự Kiểm Tra

1. Hai thứ nào phân biệt các mVPN profile?
2. Profile 0 chở dữ liệu trong core bằng gì?
3. Data MDT giải quyết vấn đề gì?
4. PE không thấy nhau trong VRF dù unicast VPN thông. Xem gì trước?
5. Khách có 500 group. Ở Profile 0, router P phải nhớ bao nhiêu dòng cho Default MDT nếu có 3 PE?
6. Cây MP2MP và P2MP được dùng vào việc gì trong Profile 1?

<details markdown="1"><summary>Xem đáp án</summary>

1. Cách dựng cây trong core và cách báo join của khách.
2. GRE trên cây PIM.
3. Tránh đẩy luồng lớn tới PE không có receiver.
4. Default MDT group và multicast trong core, rồi BGP `ipv4 mdt`.
5. Ba, mỗi PE là một nguồn `(PE, G)`. Số group của khách không ảnh hưởng.
6. MP2MP cho Default MDT, P2MP cho Data MDT.

</details>

## Nguồn Tham Khảo

- CCNP SP Study Guide: [mVPN introduction](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/mvpn-introduction), [Profile 0](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/mvpn-profile-0), [Profile 1](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/mvpn-profile-1)
- Đọc thêm: [RFC 6513](https://www.rfc-editor.org/rfc/rfc6513), [RFC 6514](https://www.rfc-editor.org/rfc/rfc6514), [RFC 6388](https://www.rfc-editor.org/rfc/rfc6388)

## Tài nguyên

| Nhóm | Link | Hợp để | Lời giải | Lưu ý |
|---|---|---|---|---|
| Lý thuyết | [mVPN intro](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/mvpn-introduction.md), [Profile 0](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/mvpn-profile-0.md), [Profile 1](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/mvpn-profile-1.md) (theo mục lục) | Đi từ GRE sang mLDP | Không áp dụng | Tài liệu không chính thức |
| Lý thuyết | [NCS 560 multicast](https://www.cisco.com/c/en/us/td/docs/iosxr/ncs560/multicast/25xx/configuration/guide/b-mcast-cg-25xx-ncs560/implementing-multicast.html) | Tra profile trên XR | Có ví dụ config | Mới đọc một phần; hỗ trợ tùy platform |
| Video | Chưa tìm kiếm | | | Không kết luận là không có |
| Lab | [Profile 0](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/mvpn/profile-0.md), [Profile 27 trên SR](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/mvpn-sr/profile-27.md) (theo mục lục) | 26 lab mVPN và 7 lab mVPN-SR, có profile 1, 14, 21 | Chưa kiểm tra | Mức CCIE, cần image Cisco |

## Bài tự soạn

1. **Bảng so sánh profile.** Tự điền cho Profile 0, 1, 14: giao thức core, loại cây, cách báo join của khách, state trên P router. Đối chiếu với ba trang lý thuyết và lab.
2. **Tìm lỗi theo tầng.** Dựng L3VPN hai PE với Profile 0, sau đó tắt PIM trên một link core. Ghi lệnh đầu tiên chỉ ra lỗi. Đạt khi chứng minh được unicast VPN vẫn chạy.
