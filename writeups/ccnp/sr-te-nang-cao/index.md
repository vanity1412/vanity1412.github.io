---
layout: page-toc
title: "CCNP - SR-TE Và TI-LFA Nâng Cao"
permalink: /writeups/ccnp/sr-te-nang-cao/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Học [Segment Routing](/writeups/ccnp/segment-routing/) trước.

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

Segment Routing cho head-end viết sẵn đường đi vào gói. Bài này trả lời ba câu: **chuyển từ LDP sang SR thế nào**, **đứt link thì cứu ra sao**, **làm sao traffic đúng khách tự vào đúng đường**.

## 1. Chuyển Từ LDP Sang SR

Bật SR không tắt LDP. Hai bên cùng tồn tại, router mặc định **ưu tiên LDP**.

```text
! IOS XE
segment-routing mpls
 set-attributes
  address-family ipv4
   sr-label-preferred
```

Thứ tự an toàn: bật SR mọi nơi, kiểm tra đủ label SR, đổi ưu tiên, rồi mới gỡ LDP. Node chỉ chạy LDP không có prefix SID; **SR Mapping Server** quảng bá SID thay cho chúng:

```text
segment-routing mpls
 mapping-server
  prefix-sid-map
   address-family ipv4
    10.0.0.6/32 6 range 1
 connected-prefix-sid-map
```

Router ở ranh giới nối hai loại LSP với nhau.

## 2. TI-LFA: Ba Mức Bảo Vệ

| Mức | Khi tính đường dự phòng, bỏ ra khỏi topology | Chống được |
| --- | --- | --- |
| Link (mặc định) | Link đang dùng | Đứt link |
| Node | Cả router next hop | Router đó chết |
| SRLG | Mọi link cục bộ cùng nhóm rủi ro | Đứt một ống cáp nhiều sợi |

```text
! IOS XR
router isis 1
 interface GigabitEthernet0/0/0/0
  address-family ipv4 unicast
   fast-reroute per-prefix
   fast-reroute per-prefix ti-lfa
   fast-reroute per-prefix tiebreaker node-protecting index 100
   fast-reroute per-prefix tiebreaker srlg-disjoint index 200
```

Tiebreaker có index **lớn hơn được xét trước**. **Microloop** xảy ra khi các router cập nhật FIB lệch nhau; **microloop avoidance** dùng tạm một label stack tường minh trong lúc hội tụ.

```text
show isis fast-reroute 10.0.0.6/32 detail
show cef 10.0.0.6/32 detail
```

## 3. SR-TE Policy

[![SR-TE policy ép đường bằng segment list](/assets/img/diagrams/srte-adv-segmentlist.svg)](/assets/img/diagrams/srte-adv-segmentlist.svg)

Định danh bởi **(head-end, color, endpoint)**. Candidate path **hợp lệ có preference cao nhất** được dùng.

```text
! IOS XR
segment-routing
 traffic-eng
  segment-list VIA-R4
   index 10 mpls label 16004
   index 20 mpls label 16006
  policy LOW-DELAY
   color 10 end-point ipv4 10.0.0.6
   candidate-paths
    preference 200
     explicit segment-list VIA-R4
    preference 100
     dynamic
      metric
       type delay
```

| Metric / ràng buộc | Ý nghĩa |
| --- | --- |
| `igp`, `te`, `delay`, `hopcount` | Tối ưu theo gì |
| `affinity include-any/exclude-any` | Chọn hoặc né link theo màu |
| `segments sid-algorithm 128` | Chỉ đi trong một Flex-Algo |

**Binding SID** là một label đại diện cho cả policy: gói tới head-end mang label đó sẽ vào policy. Dùng để nối các miền và rút ngắn stack.

## 4. Đưa Traffic Vào Policy

**Automated steering**: PE ra gắn **color extended community** lên route BGP. PE vào thấy color khớp policy và next hop khớp endpoint thì route tự đi qua policy.

```text
extcommunity-set opaque BLUE
  10
end-set
route-policy SET-COLOR
  set extcommunity color BLUE
  pass
end-policy
```

**On-Demand Next Hop**: chỉ khai color và yêu cầu; policy sinh ra khi route mang color đó xuất hiện.

```text
segment-routing
 traffic-eng
  on-demand color 10
   dynamic
    metric
     type delay
```

## 5. PCE

[![PCE học topology và trả đường cho PCC](/assets/img/diagrams/srte-adv-pce.svg)](/assets/img/diagrams/srte-adv-pce.svg)

Head-end chỉ thấy area của mình. **PCE** nhận topology toàn mạng (qua IGP hoặc **BGP-LS**) và tính hộ. Head-end là **PCC**, nói chuyện bằng **PCEP** (TCP 4189).

```text
segment-routing
 traffic-eng
  pcc
   pce address ipv4 10.0.0.100
```

| PCE | Hành vi |
| --- | --- |
| Stateless | Trả lời khi được hỏi |
| Stateful passive | Biết các LSP đang có |
| Stateful active | Được sửa hoặc khởi tạo policy |

## 6. Flex-Algo

Algorithm 128-255 do nhà mạng định nghĩa: metric (IGP, delay, TE) cộng ràng buộc affinity. Mỗi node có thêm một prefix SID cho algo đó, nên chỉ cần **một label** để đi theo "mặt phẳng trễ thấp". Router không tham gia algo không nằm trong topology của nó.

## 7. Sửa Lỗi

```text
show segment-routing traffic-eng policy color 10
show segment-routing traffic-eng pcc ipv4 peer
show isis segment-routing label table
```

| Triệu chứng | Nguyên nhân |
| --- | --- |
| Policy down | Endpoint không tới được, SID đầu không phân giải, không có đường thỏa ràng buộc |
| Route không vào policy | Color không khớp, next hop khác endpoint, community bị bỏ giữa đường |
| Không có label SR tới một PE | Chưa có prefix SID, SRGB lệch, thiếu mapping server |

## 8. Câu Hỏi Tự Kiểm Tra

1. Ba thành phần định danh một SR-TE policy?
2. ODN khác policy khai tay ở đâu?
3. Khi nào cần SR Mapping Server?

<details markdown="1">
<summary>Đáp án</summary>

1. Head-end, color, endpoint.
2. Không khai endpoint trước, policy sinh theo route.
3. Khi có node chỉ chạy LDP mà phía SR cần SID tới nó.

</details>
