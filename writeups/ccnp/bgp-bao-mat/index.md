---
layout: page-toc
title: "CCNP - Bảo Mật BGP: TTL, Giới Hạn Prefix, RTBH, Flowspec, RPKI"
permalink: /writeups/ccnp/bgp-bao-mat/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Học [BGP](/writeups/ccnp/bgp/) trước bài này.

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

BGP được viết cho một thế giới các nhà mạng tin nhau. Ai quảng bá gì thì hàng xóm tin nấy. Bảo mật BGP là thêm lại những cái khóa đã thiếu, và mỗi khóa chỉ chặn đúng một kiểu nguy hiểm.

| Nguy hiểm | Khóa tương ứng |
| --- | --- |
| Kẻ ở xa giả gói để phá phiên | TTL security (GTSM) |
| Kẻ giả làm neighbor | MD5 hoặc TCP-AO |
| Neighbor đổ cả Internet sang | `maximum-prefix` |
| Neighbor quảng bá prefix không phải của họ | Lọc prefix, IRR, RPKI |
| Route chớp tắt liên tục | Dampening |
| Khách đang bị DDoS | RTBH, Flowspec |

## 1. TTL Security (GTSM)

[![GTSM chặn gói giả từ xa vì TTL không đủ 255](/assets/img/diagrams/bgpsec-gtsm.svg)](/assets/img/diagrams/bgpsec-gtsm.svg)

TCP của eBGP mặc định gửi với TTL = 1, chỉ đủ tới hàng xóm nối trực tiếp. Nhưng TTL = 1 **không bảo vệ gì**: kẻ ở cách 10 hop chỉ cần gửi TTL = 11 là gói tới nơi.

GTSM (RFC 5082) làm ngược lại: hai bên **gửi TTL = 255** và **chỉ nhận gói có TTL đủ cao**. TTL chỉ giảm khi đi qua router, không ai tăng được, nên gói từ xa không thể tới với TTL 255.

```text
! IOS XE
router bgp 65001
 neighbor 192.0.2.2 remote-as 65002
 neighbor 192.0.2.2 ttl-security hops 1
```

```text
! IOS XR
router bgp 65001
 neighbor 192.0.2.2
  ttl-security
```

Hai điểm hay ra đề:

- Phải cấu hình **cả hai đầu**, vì đầu chưa bật vẫn gửi TTL = 1 và bị đầu kia bỏ.
- Trên IOS XE, `ttl-security` và `ebgp-multihop` **không dùng cùng lúc** cho một neighbor.

Peering bằng loopback giữa hai router nối trực tiếp thường được cấu hình `ebgp-multihop 2`. Lệnh đó tắt phép kiểm tra "neighbor phải nằm trên mạng nối trực tiếp". Nếu chỉ cần tắt phép kiểm tra đó, `disable-connected-check` làm đúng một việc ấy.

## 2. Xác Thực Phiên

```text
neighbor 192.0.2.2 password <chuoi-bi-mat>
```

MD5 gắn một mã băm vào từng segment TCP. Sai hoặc thiếu mã thì segment bị bỏ từ tầng TCP, BGP không hề thấy. **TCP-AO** (RFC 5925) là bản thay thế mạnh hơn, dùng keychain và đổi khóa không làm rớt phiên.

## 3. Giới Hạn Số Prefix

Một neighbor cấu hình sai có thể quảng bá hàng trăm nghìn route, làm tràn bộ nhớ và TCAM.

```text
neighbor 192.0.2.2 maximum-prefix 100 80 restart 5
```

Cảnh báo ở 80 route, đóng phiên khi quá 100, thử lại sau 5 phút. Thêm `warning-only` nếu chỉ muốn log. Đặt giới hạn theo thực tế của từng neighbor cộng một khoảng dư, đừng đặt một con số chung.

## 4. Lọc Prefix: Lớp Quan Trọng Nhất

Mọi phiên eBGP nên có policy cả hai chiều. Tối thiểu chiều vào phải bỏ:

- Địa chỉ riêng và địa chỉ đặc biệt (bogon): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16`.
- Prefix của chính mình.
- Prefix dài hơn /24 với IPv4 hoặc /48 với IPv6.
- Từ khách hàng: mọi thứ ngoài danh sách khách đã đăng ký.

IOS XR **không nhận và không gửi route eBGP nào** nếu chưa gắn `route-policy` cho cả hai chiều (RFC 8212). Đó là lý do phiên lên mà bảng trống.

## 5. RPKI Và BGPsec

RPKI trả lời một câu hỏi: **AS này có quyền phát prefix này không?** Chủ địa chỉ ký một bản ghi ROA gồm prefix, độ dài tối đa và AS nguồn. Router hỏi validator qua giao thức RTR rồi gắn một trong ba trạng thái:

| Trạng thái | Nghĩa | Nên làm |
| --- | --- | --- |
| Valid | Khớp ROA | Nhận |
| Invalid | Có ROA phủ prefix nhưng sai AS hoặc dài quá mức | Bỏ |
| NotFound | Không có ROA nào | Vẫn nhận |

```text
router bgp 65001
 bgp rpki server tcp 10.0.0.50 port 3323 refresh 600
```

RPKI chỉ kiểm tra **AS nguồn**. Kẻ tấn công giữ đúng AS nguồn và chèn mình vào giữa AS path thì RPKI không phát hiện. **BGPsec** (RFC 8205) ký từng chặng để chặn việc đó, nhưng cần mọi AS trên đường cùng triển khai nên gần như chưa dùng ngoài thực tế.

## 6. Route Flap Dampening

Mỗi lần route chớp, router cộng điểm phạt. Điểm vượt ngưỡng suppress thì route bị giấu đi, điểm giảm dần theo half-life, xuống dưới ngưỡng reuse thì dùng lại. Mặc định trên IOS: half-life 15 phút, reuse 750, suppress 2000, giấu tối đa 60 phút.

Khuyến nghị hiện nay (RFC 7196): nếu bật thì nâng ngưỡng suppress lên khoảng 6000 trở lên, vì tham số mặc định phạt oan cả những route chỉ chớp vài lần khi mạng đang hội tụ.

Tính thử với tham số mặc định, mỗi lần route bị rút cộng 1000 điểm:

| Thời điểm | Sự kiện | Điểm | Trạng thái |
| --- | --- | --- | --- |
| Phút 0 | Chớp lần 1 | 1000 | Dùng bình thường |
| Phút 1 | Chớp lần 2 | khoảng 1955 | Vẫn dùng, chưa vượt 2000 |
| Phút 2 | Chớp lần 3 | khoảng 2866 | Bị suppress |
| Khoảng phút 31 | Không chớp thêm | dưới 750 | Dùng lại |

Có thể chỉ áp dampening cho một số prefix bằng route-map (IOS XE) hoặc RPL (IOS XR), ví dụ phạt nặng prefix dài và tha prefix quan trọng:

```text
ip prefix-list LONG seq 5 permit 0.0.0.0/0 ge 24
route-map DAMP permit 10
 match ip address prefix-list LONG
 set dampening 15 2000 6000 60
router bgp 65000
 address-family ipv4
  bgp dampening route-map DAMP
```

Bốn số sau `set dampening` lần lượt là half-life, reuse, suppress và thời gian giấu tối đa.

```text
show bgp ipv4 unicast dampening dampened-paths
show bgp ipv4 unicast dampening flap-statistics
```

## 7. RTBH: Hy Sinh Một Địa Chỉ Để Cứu Cả Đường

[![RTBH: trigger quảng bá route để mọi PE bỏ traffic](/assets/img/diagrams/bgpsec-rtbh.svg)](/assets/img/diagrams/bgpsec-rtbh.svg)

Server `203.0.113.10` của khách bị DDoS làm nghẽn cả link. RTBH (RFC 5635) khiến mọi router biên **vứt traffic ngay tại cửa vào**.

**Chuẩn bị trước** trên mọi PE:

```text
ip route 192.0.2.1 255.255.255.255 Null0
```

**Khi bị tấn công**, chỉ gõ trên router kích hoạt (trigger):

```text
ip route 203.0.113.10 255.255.255.255 Null0 tag 666
!
route-map RTBH-OUT permit 10
 match tag 666
 set ip next-hop 192.0.2.1
 set local-preference 200
 set community no-export
!
router bgp 65000
 address-family ipv4
  redistribute static route-map RTBH-OUT
```

PE nhận `203.0.113.10/32` với next hop `192.0.2.1`, mà next hop đó trỏ về `Null0`, nên gói bị bỏ trong phần cứng.

- **Destination-based**: địa chỉ bị tấn công mất kết nối hoàn toàn. Kẻ tấn công đạt mục đích, nhưng các khách khác sống.
- **Source-based**: thêm uRPF loose trên interface biên. Quảng bá **địa chỉ nguồn** tấn công với next hop `Null0`, uRPF thấy nguồn trỏ vào `Null0` và bỏ gói. Nguồn giả mạo hàng loạt thì cách này ít tác dụng.

```text
interface GigabitEthernet1
 ip verify unicast source reachable-via any
```

## 8. BGP Flowspec

Flowspec (RFC 8955) phát **luật lọc** qua BGP, không chỉ route. Một luật gồm điều kiện khớp (nguồn, đích, giao thức, port, cờ TCP, độ dài gói, DSCP) và hành động gửi kèm trong extended community: giới hạn tốc độ (tốc độ 0 là bỏ), chuyển sang VRF để làm sạch, đánh dấu lại DSCP.

| | RTBH | Flowspec |
| --- | --- | --- |
| Khớp theo | Một địa chỉ | Nhiều trường L3 và L4 |
| Hành động | Bỏ hết | Bỏ, giới hạn, chuyển hướng |
| Dịch vụ của nạn nhân | Mất | Có thể giữ được |
| Cần | Static route, BGP thường | Address family flowspec, phần cứng hỗ trợ |

```text
! IOS XR, router điều khiển
class-map type traffic match-all DNS-ATTACK
 match destination-address ipv4 203.0.113.10/32
 match protocol udp
 match source-port 53
 end-class-map
policy-map type pbr FS-POLICY
 class type traffic DNS-ATTACK
  drop
 class class-default
flowspec
 address-family ipv4
  service-policy type pbr FS-POLICY
router bgp 65000
 address-family ipv4 flowspec
 neighbor 10.0.0.1
  address-family ipv4 flowspec
```

Sức mạnh của Flowspec cũng là rủi ro: một luật viết rộng sẽ cắt traffic toàn mạng trong vài giây. Nên có kiểm duyệt và chỉ nhận flowspec từ router điều khiển.

## 9. Kiểm Tra

```text
show bgp ipv4 unicast neighbors 192.0.2.2
show bgp ipv4 unicast summary
show bgp ipv4 unicast rpki table
show bgp ipv4 unicast 203.0.113.10
show ip cef 203.0.113.10
show bgp ipv4 flowspec
show flowspec ipv4 detail
```

| Triệu chứng | Nguyên nhân thường gặp |
| --- | --- |
| Phiên đứng ở Active sau khi bật TTL security | Đầu kia chưa bật, hoặc số hop khai thiếu |
| Log `No MD5 digest` / `Invalid MD5 digest` | Một đầu thiếu mật khẩu / hai đầu khác nhau |
| `Idle (PfxCt)` | Vượt maximum-prefix, chờ `clear` hoặc `restart` |
| RTBH đã quảng bá mà vẫn thấy traffic | PE thiếu static `192.0.2.1 → Null0`, hoặc next hop bị `next-hop-self` đổi |

## 10. Câu Hỏi Tự Kiểm Tra

1. Vì sao gửi TTL = 255 an toàn hơn gửi TTL = 1?
2. Route `Invalid` và `NotFound` khác nhau thế nào?
3. Source-based RTBH cần thêm tính năng gì?
4. Vì sao phiên eBGP trên IOS XR lên mà không nhận route?

<details markdown="1">
<summary>Đáp án</summary>

1. TTL không thể tăng dọc đường, nên gói đến với TTL 255 chắc chắn chưa qua router nào.
2. Invalid là có ROA phủ prefix nhưng không khớp; NotFound là không có ROA.
3. uRPF loose mode trên interface biên.
4. Chưa gắn route-policy cho chiều vào và ra.

</details>

## Nguồn Tham Khảo

RFC 5082 (GTSM), RFC 5925 (TCP-AO), RFC 6811 (kiểm tra nguồn bằng RPKI), RFC 7196 (tham số dampening), RFC 5635 (RTBH), RFC 8955 (Flowspec), RFC 8212. Đọc thêm: [CCNP-SP Study Guide, mục BGP Security](https://ccnp-sp.gitbook.io/studyguide/routing/bgp-security).
