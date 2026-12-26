---
layout: page-toc
title: "CCNP - MPLS-TE Nâng Cao: TED, RSVP, CSPF, Dẫn Traffic, FRR"
permalink: /writeups/ccnp/mpls-te-nang-cao/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Học [MPLS Traffic Engineering](/writeups/ccnp/mpls-te/) trước.

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

Một tunnel TE đi qua bốn việc theo thứ tự: **biết bản đồ** (TED), **chọn đường** (CSPF), **đặt chỗ** (RSVP), **đưa traffic vào**. Tunnel "up" mà traffic không đi là thiếu việc thứ tư.

## 1. TED: Bản Đồ Có Thêm Thuộc Tính

IS-IS và OSPF được mở rộng để quảng bá, cho mỗi link: băng thông còn đặt được theo 8 mức priority, TE metric, attribute flag (màu link).

```text
mpls traffic-eng tunnels
interface GigabitEthernet1
 mpls traffic-eng tunnels
 ip rsvp bandwidth 750000
 mpls traffic-eng attribute-flags 0x1
router isis 1
 metric-style wide
 mpls traffic-eng router-id Loopback0
 mpls traffic-eng level-2
```

- `ip rsvp bandwidth` không kèm số: đặt được 75% băng thông cổng. Không cấu hình thì bằng 0.
- TE metric mặc định **bằng IGP metric**; chỉnh riêng được để hai topology khác nhau.

```text
show mpls traffic-eng topology
show ip rsvp interface
```

## 2. RSVP-TE

[![PATH đi xuống, RESV mang label đi ngược](/assets/img/diagrams/te-adv-rsvp.svg)](/assets/img/diagrams/te-adv-rsvp.svg)

| Bản tin | Chiều | Chở gì |
| --- | --- | --- |
| PATH | Head-end tới tail-end | ERO (đường phải đi), xin label, băng thông, priority |
| RESV | Tail-end về head-end | **Label** cho từng chặng |

PATH có Router Alert nên mọi router trên đường đều xử lý. Trạng thái được làm mới khoảng 30 giây một lần ở mỗi chặng, đó là giá phải trả so với [Segment Routing](/writeups/ccnp/segment-routing/). Đặt chỗ băng thông là **sổ sách ở control plane**, không police traffic.

## 3. CSPF Và Priority

CSPF cắt bỏ các link không thỏa ràng buộc rồi chạy SPF trên phần còn lại. Chỉ head-end làm việc này.

```text
ip explicit-path name AVOID-R2 enable
 exclude-address 10.0.0.2
interface Tunnel1
 ip unnumbered Loopback0
 tunnel mode mpls traffic-eng
 tunnel destination 10.0.0.5
 tunnel mpls traffic-eng bandwidth 200000
 tunnel mpls traffic-eng priority 3 3
 tunnel mpls traffic-eng affinity 0x1 mask 0x1
 tunnel mpls traffic-eng path-option 1 explicit name AVOID-R2
 tunnel mpls traffic-eng path-option 2 dynamic
```

`path-option` số nhỏ được thử trước; luôn để một `dynamic` làm dự phòng.

| Priority | Ý nghĩa |
| --- | --- |
| Setup | Dùng khi tunnel đang dựng, để giành chỗ |
| Hold | Dùng khi tunnel đã lên, để giữ chỗ |

**0 là mạnh nhất, 7 yếu nhất.** Tunnel mới giành được chỗ nếu setup của nó mạnh hơn hold của tunnel cũ. Hold không được yếu hơn setup, nếu không hai tunnel cứ đuổi nhau.

Đường tốt hơn xuất hiện thì tunnel chỉ chuyển khi **reoptimize** (định kỳ, mặc định 1 giờ, hoặc `mpls traffic-eng reoptimize`).

## 4. Đưa Traffic Vào Tunnel

| Cách | Tác dụng | Lưu ý |
| --- | --- | --- |
| Static route | Một đích cụ thể | Thủ công |
| `autoroute announce` | IGP của **head-end** coi tunnel là một đường | Router khác không thấy |
| Forwarding adjacency | Quảng bá tunnel thành link cho **cả mạng** | Cần tunnel hai chiều |
| CBTS | Chọn tunnel theo EXP | Xem [QoS nâng cao](/writeups/ccnp/qos-nang-cao/) |

Với autoroute, metric tunnel mặc định bằng metric IGP ngắn nhất tới đích, không phải độ dài thật của tunnel. Chỉnh bằng `tunnel mpls traffic-eng autoroute metric absolute 30` hoặc `relative -5`.

## 5. Fast Reroute

[![FRR bảo vệ link bằng bypass tunnel](/assets/img/diagrams/te-adv-frr.svg)](/assets/img/diagrams/te-adv-frr.svg)

Router ngay trước chỗ hỏng (**PLR**) chuyển gói vào một **bypass tunnel** dựng sẵn, gói nhập lại đường cũ tại **merge point**.

| Bảo vệ | Bypass kết thúc ở |
| --- | --- |
| Link | Next hop (NHOP) |
| Node | Next-next hop (NNHOP) |

```text
! Head-end
interface Tunnel1
 tunnel mpls traffic-eng fast-reroute
! PLR: gán bypass cho cổng cần bảo vệ
interface GigabitEthernet2
 mpls traffic-eng backup-path Tunnel100
```

Bypass `Tunnel100` phải đi đường **không qua** cổng được bảo vệ. FRR chỉ giữ traffic cho tới khi head-end tính được đường mới.

```text
show mpls traffic-eng fast-reroute database
show mpls traffic-eng tunnels protection
```

Trạng thái `ready` là sẵn sàng, `active` là đang cứu traffic.

## 6. Phá Án

| Triệu chứng | Kiểm tra |
| --- | --- |
| Tunnel down, không tìm được đường | Băng thông, affinity, explicit path sai địa chỉ, TE chưa bật trên một chặng |
| Tunnel up, traffic không đi | Thiếu autoroute, static route hoặc CBTS |
| FRR không `ready` | Chưa gắn backup-path, bypass down, head-end chưa bật fast-reroute |

## 7. Câu Hỏi Tự Kiểm Tra

1. Tunnel A hold 1, tunnel B setup 0, không đủ chỗ cho cả hai. Ai thắng?
2. Autoroute announce khác forwarding adjacency ở đâu?
3. Muốn bảo vệ khi cả router kế tiếp chết, bypass phải kết thúc ở đâu?

<details markdown="1">
<summary>Đáp án</summary>

1. B: setup 0 mạnh hơn hold 1.
2. Autoroute chỉ head-end dùng; FA quảng bá cho mọi router.
3. Next-next hop.

</details>

## Nguồn Tham Khảo

RFC 3209 (RSVP-TE), RFC 3630 (OSPF TE), RFC 5305 (IS-IS TE), RFC 4090 (Fast Reroute).
