---
layout: page-toc
title: "CCNP - LDP Nâng Cao Và MPLS OAM"
permalink: /writeups/ccnp/ldp-nang-cao/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Học [MPLS và LDP](/writeups/ccnp/mpls/) trước.

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

Sự cố LDP nằm ở năm chỗ: phiên bám vào địa chỉ nào, phát label cho cái gì, ai được nói chuyện với mình, IGP và LDP lên lệch nhau, và làm sao biết đường label bị gãy.

## 1. Ba Tính Chất Mặc Định

| Tính chất | Nghĩa |
| --- | --- |
| Downstream unsolicited | Tự phát label, không đợi xin |
| Liberal retention | Giữ label của mọi neighbor |
| Independent control | Tự cấp label cho prefix có trong bảng |

Nhờ liberal retention, IGP đổi đường thì label của next hop mới đã có sẵn.

## 2. Router ID Và Transport Address

Hello đi UDP 646 tới `224.0.0.2`; phiên TCP 646 dựng giữa **transport address**, mặc định là LDP router ID. Địa chỉ đó phải định tuyến tới được.

```text
mpls ldp router-id Loopback0 force
interface GigabitEthernet1
 mpls ldp discovery transport-address interface
```

Thấy discovery mà không có neighbor: thường là không tới được transport address.

## 3. Chỉ Phát Label Cho Loopback

```text
! IOS XE
mpls ldp label
 allocate global host-routes
```

```text
! IOS XR
mpls ldp
 address-family ipv4
  label
   local
    allocate for host-routes
```

Chọn theo đích và neighbor (conditional advertisement):

```text
no mpls ldp advertise-labels
mpls ldp advertise-labels for PE-LOOPBACKS to CORE-PEERS
```

## 4. Xác Thực

```text
mpls ldp neighbor 10.0.0.2 password <chuoi-bi-mat>
mpls ldp password required
```

`password required` từ chối neighbor chưa có mật khẩu.

## 5. LDP-IGP Sync

Link vừa lên, IGP hội tụ trước, LDP chưa kịp: gói VPN đi vào đó không có label và bị vứt. **Sync** khiến IGP quảng bá **max metric** trên link tới khi LDP xong.

```text
router ospf 1
 mpls ldp sync
router isis 1
 mpls ldp sync
```

```text
show ip ospf mpls ldp interface
show mpls ldp igp sync
```

## 6. Session Protection

[![LDP session protection giữ phiên qua đường vòng](/assets/img/diagrams/ldp-session-protect.svg)](/assets/img/diagrams/ldp-session-protect.svg)

Link chớp làm mất phiên và toàn bộ binding. **Session protection** dựng thêm **targeted hello** tới neighbor nối trực tiếp; link đứt, phiên TCP sống qua đường vòng.

```text
mpls ldp session protection duration 300
```

Cần còn đường khác tới neighbor. LDP **Graceful Restart** giải quyết chuyện khác: giữ forwarding state khi control plane của neighbor khởi động lại.

## 7. Targeted LDP

Neighbor không nối trực tiếp, hello gửi unicast. Dùng cho pseudowire L2VPN.

```text
mpls ldp neighbor 10.0.0.9 targeted ldp
mpls ldp discovery targeted-hello accept
```

## 8. MPLS OAM: LSP Ping Và Traceroute

[![LSP ping đi theo label tới PE đích](/assets/img/diagrams/ldp-lsp-ping.svg)](/assets/img/diagrams/ldp-lsp-ping.svg)

Ping ICMP **có thể thành công dù LSP gãy**, vì router chuyển bằng IP khi mất label. LSP ping (RFC 8029) gửi UDP 3503 tới đích trong `127.0.0.0/8` kèm label của FEC, nên gói **không thể được định tuyến bằng IP**.

```text
ping mpls ipv4 10.0.0.2/32
traceroute mpls ipv4 10.0.0.2/32
```

| Mã trả về | Nghĩa |
| --- | --- |
| `!` | Thành công |
| `B` | Gói đi ra mà không còn label (unlabeled) |
| `F` | Không có mapping cho FEC |
| `Q` | Request không gửi được |
| `.` | Timeout |

Mặc định TTL của IP được chép sang label (**TTL propagation**), nên khách thấy các hop P. Tắt cho gói của khách:

```text
no mpls ip propagate-ttl forwarded
```

## 9. Thứ Tự Kiểm Tra

```text
show mpls interfaces
show mpls ldp discovery
show mpls ldp neighbor
show mpls ldp bindings 10.0.0.2 32
show mpls forwarding-table 10.0.0.2
```

| Triệu chứng | Nguyên nhân |
| --- | --- |
| Không có discovery | Chưa bật `mpls ip`, ACL chặn UDP 646 |
| Có discovery, không có neighbor | Không tới được transport address, TCP 646 bị chặn, sai MD5 |
| `No Label` trong LFIB | Next hop không phát label: LDP tắt, hoặc prefix bị summarize |

## 10. Câu Hỏi Tự Kiểm Tra

1. Vì sao LSP ping dùng đích 127/8?
2. LDP-IGP sync làm gì khi LDP chưa xong?
3. Session protection cần điều kiện gì mới có ích?

<details markdown="1">
<summary>Đáp án</summary>

1. Để gói không thể được chuyển bằng IP khi LSP gãy.
2. Quảng bá metric cực đại trên link đó.
3. Còn đường thay thế tới neighbor.

</details>
