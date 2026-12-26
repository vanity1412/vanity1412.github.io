---
layout: page-toc
title: "CCNP - Routing Policy: Route Map, RPL, Regex, Community"
permalink: /writeups/ccnp/routing-policy/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Liên quan: [BGP](/writeups/ccnp/bgp/), [Redistribution](/writeups/ccnp/redistribution-path-control/). Tương ứng nhóm "Routing Policy and Manipulation" của đề SPRI 300-510.

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

Policy là bộ lọc đặt ở cửa: mỗi route đi qua được khớp rồi nhận một trong ba số phận: **bị bỏ, được cho qua, hoặc được sửa rồi cho qua**. IOS XE viết bằng route map, IOS XR viết bằng RPL, giống một ngôn ngữ lập trình nhỏ.

## 1. Công Cụ Khớp

| Khớp theo | IOS XE | IOS XR |
| --- | --- | --- |
| Địa chỉ và độ dài | `ip prefix-list` | `prefix-set` |
| Chuỗi AS | `ip as-path access-list` | `as-path-set` |
| Community | `ip community-list` | `community-set` |
| Tag, route type | `match tag`, `match route-type` | `if tag is`, `if route-type is` |

### Prefix list: ge và le

```text
ip prefix-list P seq 5 permit 10.0.0.0/8 ge 24 le 28
```

Nghĩa: 8 bit đầu phải giống `10`, độ dài prefix từ 24 tới 28.

| Câu lệnh | Khớp |
| --- | --- |
| `permit 10.0.0.0/8` | Đúng một route 10.0.0.0/8 |
| `permit 10.0.0.0/8 le 32` | Mọi route nằm trong 10/8 |
| `permit 0.0.0.0/0` | Chỉ default route |
| `permit 0.0.0.0/0 le 32` | Tất cả |

## 2. Regular Expression Cho AS Path

| Ký hiệu | Nghĩa |
| --- | --- |
| `^` / `$` | Đầu / cuối chuỗi |
| `_` | Ranh giới AS |
| `.` | Một ký tự bất kỳ |
| `*` `+` `?` | Lặp 0+, 1+, 0 hoặc 1 lần |
| `[0-9]` | Một chữ số |

| Regex | Khớp route |
| --- | --- |
| `^$` | Do chính AS mình sinh ra |
| `^65001_` | Nhận trực tiếp từ AS 65001 |
| `_65001$` | Do AS 65001 sinh ra |
| `_65001_` | Có đi qua AS 65001 |
| `^65001$` | Do hàng xóm 65001 sinh ra, nhận trực tiếp |
| `^[0-9]+$` | Đường dài đúng một AS |

`_65001` thiếu `_` cuối sẽ khớp cả AS 650012.

```text
show bgp ipv4 unicast regexp _65001$
```

## 3. Community

Số 32 bit viết dạng `ASN:giá-trị`. Một route mang được nhiều community.

| Community chuẩn | Nghĩa |
| --- | --- |
| `no-export` | Không gửi ra ngoài AS (hoặc confederation) |
| `no-advertise` | Không gửi cho bất kỳ peer nào |
| `local-AS` | Không gửi ra khỏi sub-AS |

```text
route-map SET-COMM permit 10
 set community 65000:100 additive
!
router bgp 65000
 neighbor 10.0.0.2 send-community both
```

Quên `additive` là **xóa hết community cũ**. Quên `send-community` là community không rời router IOS XE. IOS XR gửi community cho iBGP mặc định, eBGP cần `send-community-ebgp`.

## 4. Route Map (IOS XE)

```text
route-map CUST-IN permit 10
 match ip address prefix-list CUST-PREFIX
 match community GOLD
 set local-preference 200
route-map CUST-IN deny 20
 match as-path 10
route-map CUST-IN permit 30
```

- Xét theo số thứ tự, **khớp entry nào dừng ở đó**.
- Nhiều dòng `match` khác loại là **AND**; nhiều giá trị trên một dòng là **OR**.
- Entry không có `match` khớp mọi thứ.
- Hết danh sách mà không khớp: **bị bỏ**.
- `deny` trong prefix list được route map gọi nghĩa là "không khớp entry này".

## 5. RPL (IOS XR)

[![Bốn hành động trong RPL](/assets/img/diagrams/policy-rpl-verbs.svg)](/assets/img/diagrams/policy-rpl-verbs.svg)

```text
prefix-set CUST-PREFIX
  203.0.113.0/24 le 32
end-set
!
route-policy SET-PREF($LP)
  set local-preference $LP
end-policy
!
route-policy CUST-IN
  if destination in CUST-PREFIX then
    apply SET-PREF(200)
    done
  elseif as-path passes-through '65010' then
    drop
  else
    pass
  endif
end-policy
```

| Lệnh | Tác dụng |
| --- | --- |
| `pass` | Cho phép, **chạy tiếp** |
| `done` | Cho phép và **dừng** |
| `drop` | Bỏ và dừng |
| `set ...` | Sửa thuộc tính, đồng thời tính là cho phép |

Cuối policy, route chưa được `pass`, `done` hoặc `set` sẽ bị **drop**. RPL hơn route map ở **tham số** (`$LP`), **lồng policy** (`apply`) và điều kiện `and`, `or`, `not`.

eBGP trên XR **không nhận và không gửi gì** nếu chưa gắn `route-policy` cả hai chiều.

## 6. Điều Khiển IGP

| Việc | OSPF | IS-IS |
| --- | --- | --- |
| Tóm tắt giữa area | `area 1 range` trên ABR | `summary-address` trên L1/L2 |
| Tóm tắt route ngoài | `summary-address` trên ASBR | `summary-address` trên router redistribute |
| Lọc | `area filter-list` | Route leaking có điều kiện |
| Đưa route L2 xuống L1 | Không áp dụng | `redistribute isis ip level-2 into level-1` kèm route map |

`distribute-list in` trong OSPF **không chặn LSA lan truyền**, chỉ không cài route vào bảng của router đó.

## 7. Điều Khiển Lưu Lượng BGP

| Muốn | Dùng |
| --- | --- |
| Chọn đường **ra** | Local preference (áp chiều vào) |
| Gợi ý đường **vào** | AS path prepend, MED, community của nhà mạng |
| Ép đường vào | Quảng bá prefix dài hơn |

```text
clear bgp ipv4 unicast 10.0.0.2 soft in
show bgp ipv4 unicast neighbors 10.0.0.2 advertised-routes
```

## 8. Phá Án

| Triệu chứng | Nghi ngờ |
| --- | --- |
| Áp policy xong mất sạch route | Thiếu entry cho phép cuối, hoặc thiếu `pass` |
| Community không tới nơi | Thiếu `send-community`, hoặc `set community` không `additive` |
| Prefix list không khớp /32 | Thiếu `le 32` |
| Đổi policy mà bảng không đổi | Chưa soft clear, hoặc áp sai chiều |

## 9. Câu Hỏi Tự Kiểm Tra

1. `_65001$` và `^65001_` khác gì?
2. `pass` và `done` khác gì?
3. Muốn traffic Internet vào mạng mình ưu tiên link A, dùng local preference được không?
4. `permit 192.168.0.0/16 ge 24 le 24` khớp gì?

<details markdown="1">
<summary>Đáp án</summary>

1. Cái đầu là route sinh ra tại AS 65001; cái sau là route nhận trực tiếp từ AS 65001.
2. `pass` chạy tiếp, `done` dừng.
3. Không. Local preference chỉ có nghĩa trong AS mình.
4. Mọi /24 nằm trong 192.168.0.0/16.

</details>
