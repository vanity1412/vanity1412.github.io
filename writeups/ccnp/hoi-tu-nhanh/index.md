---
layout: page-toc
title: "CCNP - Hội Tụ Nhanh: BFD, LFA, BGP PIC, NSF, NSR"
permalink: /writeups/ccnp/hoi-tu-nhanh/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Liên quan: [QoS và HA](/writeups/ccnp/qos-ha/), [Segment Routing](/writeups/ccnp/segment-routing/). Tương ứng mục hội tụ nhanh của đề SPRI.

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

Đứt link mất traffic bao lâu? **Phát hiện** + **báo tin** + **tính lại** + **cài vào phần cứng**. Mỗi công cụ chỉ rút ngắn một khoảng.

| Khoảng | Công cụ |
| --- | --- |
| Phát hiện | BFD, tín hiệu quang |
| Báo tin và tính lại | Timer LSA/LSP, SPF throttle |
| Không chờ tính lại | LFA, TI-LFA, BGP PIC |
| Router tự khởi động lại | NSF/GR, NSR |

## 1. BFD

Hello của routing protocol tính bằng giây. BFD là hello rất nhẹ, phát hiện trong vài chục tới vài trăm mili giây rồi **báo cho** OSPF, IS-IS, BGP, static route.

```text
interface GigabitEthernet1
 bfd interval 50 min_rx 50 multiplier 3
router ospf 1
 bfd all-interfaces
router bgp 65000
 neighbor 10.0.0.2 fall-over bfd
```

Thời gian phát hiện = interval × multiplier. **Echo mode** để gói được đầu kia phản lại ở data plane. Timer quá thấp trên link trễ biến động sẽ gây chớp giả.

## 2. Timer Của IGP

```text
router ospf 1
 timers throttle spf 50 200 5000
 timers throttle lsa 50 200 5000
router isis 1
 spf-interval 5 50 200
 lsp-gen-interval 5 50 200
```

Sự cố đầu tiên được xử lý ngay; link chớp liên tục thì khoảng chờ tăng dần để CPU không bị vùi. Thứ tự tham số khác nhau giữa OSPF và IS-IS, đọc `?` trước khi gõ.

## 3. LFA

[![Điều kiện loop-free alternate](/assets/img/diagrams/fast-lfa.svg)](/assets/img/diagrams/fast-lfa.svg)

Hàng xóm N là **loop-free alternate** của S tới đích D nếu:

```text
dist(N, D) < dist(N, S) + dist(S, D)
```

N không gửi gói vòng lại qua S, nên S cài sẵn N vào FIB.

```text
router ospf 1
 fast-reroute per-prefix enable prefix-priority low
```

LFA không phủ hết mọi topology (vòng ring là ví dụ). **Remote LFA** đẩy qua tunnel tới router xa hơn; [TI-LFA](/writeups/ccnp/sr-te-nang-cao/) dùng label stack nên phủ được mọi topology còn đường đi.

## 4. BGP PIC

[![BGP PIC Edge có đường dự phòng sẵn](/assets/img/diagrams/fast-bgp-pic.svg)](/assets/img/diagrams/fast-bgp-pic.svg)

Nếu FIB ghi next hop vào từng prefix thì đổi đường phải sửa hàng trăm nghìn dòng. **Prefix Independent Convergence** để prefix trỏ tới một con trỏ next hop dùng chung và cài sẵn đường thứ hai, nên thời gian **không phụ thuộc số prefix**.

| Loại | Bảo vệ khi |
| --- | --- |
| PIC Core | Đường trong lõi đổi, next hop BGP vẫn còn |
| PIC Edge | PE ra hoặc link ra ngoài đứt, phải đổi next hop |

```text
router bgp 65000
 address-family ipv4
  bgp additional-paths install
```

PIC Edge cần biết đường thứ hai. Route reflector chỉ gửi best path nên đường dự phòng bị giấu:

| Cách mở | Ý tưởng |
| --- | --- |
| Add-Path (RFC 7911) | Gửi nhiều path cho cùng prefix, thêm path ID |
| Best external | PE vẫn quảng bá đường eBGP dù đang chọn đường iBGP |
| RD khác nhau mỗi PE | RR coi là hai route khác nhau (L3VPN) |

## 5. NSF/GR Và NSR

RP chính hỏng, RP dự phòng lên (**SSO**), line card giữ FIB. Vấn đề là hàng xóm thấy phiên rớt.

| | NSF / Graceful Restart | NSR |
| --- | --- | --- |
| Ai phải hỗ trợ | Cả hàng xóm (helper) | Chỉ router đó |
| Cách làm | Báo "tôi khởi động lại, đừng xóa route" | Đồng bộ phiên sang RP dự phòng |
| Cái giá | Route có thể cũ trong lúc chờ | Tốn bộ nhớ và CPU |

```text
router ospf 1
 nsf ietf
 nsr
router bgp 65000
 bgp graceful-restart
```

GR và BFD dễ mâu thuẫn: BFD báo đứt thì phiên bị hạ dù GR muốn giữ. BFD có cờ **C-bit** cho biết nó độc lập với control plane hay không.

## 6. Kiểm Tra

```text
show bfd neighbors details
show ip route repair-paths
show ip cef 10.1.1.1 detail
show bgp ipv4 unicast 203.0.113.0/24
```

Dòng `repair` trong CEF là đường dự phòng đã cài sẵn.

## 7. Câu Hỏi Tự Kiểm Tra

1. BFD interval 300, multiplier 3: phát hiện sau bao lâu?
2. Vì sao route reflector làm khó BGP PIC Edge?
3. NSR khác NSF ở chỗ ai cần hỗ trợ?
4. dist(S,D)=20, dist(N,D)=15, dist(N,S)=10. N có phải LFA không?

<details markdown="1">
<summary>Đáp án</summary>

1. 900 ms.
2. RR chỉ phản chiếu best path.
3. NSF/GR cần hàng xóm làm helper; NSR không cần.
4. Có: 15 < 10 + 20.

</details>
