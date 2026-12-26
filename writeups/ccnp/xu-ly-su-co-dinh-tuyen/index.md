---
layout: page-toc
title: "CCNP - Xử Lý Sự Cố OSPF, IS-IS, BGP"
permalink: /writeups/ccnp/xu-ly-su-co-dinh-tuyen/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Lý thuyết: [OSPF và EIGRP](/writeups/ccnp/ospf-eigrp/), [IS-IS](/writeups/ccnp/isis/), [BGP](/writeups/ccnp/bgp/).

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

Hỏng định tuyến chỉ có ba tầng: **không lên neighbor**, **lên rồi mà không có route**, **có route mà đi sai đường**. Xác định tầng trước khi sửa.

## 1. OSPF Kẹt Ở State Nào

| State | Nghĩa và nguyên nhân hay gặp |
| --- | --- |
| Không thấy gì | Sai area, hello/dead, mask (broadcast), cờ stub/NSSA, xác thực; passive interface; ACL chặn protocol 89 |
| `INIT` | Mình nghe họ, họ không nghe mình: ACL hoặc multicast một chiều |
| `2WAY` | Bình thường giữa hai DROther; bất thường nếu mọi router priority 0 |
| `EXSTART` / `EXCHANGE` | Lệch MTU, trùng router ID |
| `LOADING` | Gói LSA hỏng hoặc bị mất |
| `FULL` nhưng thiếu route | Một đầu network type point-to-point, đầu kia broadcast |

```text
show ip ospf interface brief
show ip ospf neighbor
debug ip ospf adj
```

## 2. Xác Thực OSPF

| Type | Loại |
| --- | --- |
| 0 | Không |
| 1 | Mật khẩu rõ |
| 2 | Mã băm (MD5, hoặc SHA qua key chain) |

```text
interface GigabitEthernet1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 <khoa>
```

Cấu hình trên interface thắng cấu hình `area ... authentication`.

## 3. NSSA: Type 7 Thành Type 5

- Trong NSSA, ASBR sinh **Type 7**.
- Khi có nhiều ABR, chỉ **ABR router ID cao nhất** làm translator sang Type 5.
- **Forwarding address** của Type 7 được giữ sang Type 5. Router ngoài area tính đường tới địa chỉ đó, không phải tới ABR; nếu địa chỉ đó bị lọc hay tóm tắt mất thì route ngoài không vào bảng.

```text
router ospf 1
 area 1 nssa translate type7 suppress-fa
```

## 4. IS-IS Không Lên Hoặc Thiếu Route

| Triệu chứng | Nguyên nhân |
| --- | --- |
| Không có adjacency L1 | Khác area |
| Kẹt `INIT` | Lệch MTU (hello được đệm đầy), xác thực hello |
| Không lên, một đầu point-to-point | Hai đầu dùng loại PDU hello khác nhau |
| Adjacency up, không có route | Một bên metric `narrow`, một bên `wide` |
| IPv6 mất dù IPv4 chạy | Single topology mà IPv6 không bật đủ trên mọi link |

```text
show clns neighbors
show clns interface
show isis database detail
```

### Multitopology

Single topology dùng **chung một cây SPF** cho IPv4 và IPv6, nên mọi link phải chạy cả hai. **Multitopology** tính riêng.

```text
! IOS XE
router isis 1
 metric-style wide
 address-family ipv6
  multi-topology
```

IOS XR mặc định đã là multitopology; lệnh `single-topology` đổi lại. Nối XE với XR mà quên điểm này thì IPv6 mất route.

### Đường Đi Bất Đối Xứng

Router L1 chỉ có default route tới L1/L2 **gần nhất**, không biết đích ở area khác gần cửa nào hơn. Chiều đi và chiều về có thể qua hai cửa khác nhau. Sửa bằng cách đưa route cụ thể xuống:

```text
router isis 1
 redistribute isis ip level-2 into level-1 route-map LEAK
```

## 5. BGP Synchronization

Luật cũ: không dùng hay quảng bá route iBGP nếu **IGP chưa có cùng route**, để tránh đen lỗ ở router giữa không chạy BGP. Ngày nay mặc định tắt vì lõi dùng iBGP đầy đủ hoặc MPLS. Đề thi vẫn hỏi: thấy `not synchronized` trong `show bgp` thì đây là lý do.

## 6. BGP Multipath

Mặc định chỉ cài **một** best path.

```text
router bgp 65000
 address-family ipv4
  maximum-paths 2
  maximum-paths ibgp 2
```

| Loại | Điều kiện phải bằng nhau |
| --- | --- |
| eBGP | Weight, local preference, độ dài và nội dung AS path, origin, MED |
| iBGP | Như trên, thêm metric IGP tới next hop |

Muốn cân bằng giữa hai **AS khác nhau** có AS path cùng độ dài: `bgp bestpath as-path multipath-relax`. `maximum-paths eibgp` (trong VRF) trộn cả eBGP lẫn iBGP.

## 7. Route Flap Dampening

Route chớp liên tục bị cộng **penalty** và tạm bị giấu.

| Tham số mặc định trên Cisco | Giá trị |
| --- | --- |
| Penalty mỗi lần flap | 1000 |
| Suppress | 2000 |
| Reuse | 750 |
| Half-life | 15 phút |
| Giấu tối đa | 60 phút |

```text
router bgp 65000
 address-family ipv4
  bgp dampening 15 750 2000 60
```

```text
show bgp ipv4 unicast dampening dampened-paths
show bgp ipv4 unicast dampening flap-statistics
clear bgp ipv4 unicast dampening
```

Dampening chỉ áp cho route **eBGP**. Giá trị mặc định khá gắt, một prefix đổi đường vài lần có thể mất cả giờ.

## 8. Câu Hỏi Tự Kiểm Tra

1. OSPF `FULL` cả hai đầu nhưng không có route. Kiểm tra gì?
2. Vì sao lọc forwarding address làm mất route NSSA ở area khác?
3. Hai eBGP path từ AS 65001 và 65002, cùng độ dài. `maximum-paths 2` đủ chưa?

<details markdown="1">
<summary>Đáp án</summary>

1. Network type hai đầu (point-to-point so với broadcast).
2. Router ngoài area tính đường tới forwarding address; không tới được thì Type 5 bị bỏ qua.
3. Chưa, cần thêm `bgp bestpath as-path multipath-relax`.

</details>
