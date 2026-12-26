---
layout: page-toc
title: "Buổi 25: Ôn tập DHCP relay, HSRP và static route"
permalink: /writeups/ccna-theory/buoi-25-dhcp-relay-hsrp-static-routing-review/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Cấu hình `ip helper-address` đúng, pool đúng, mà PC vẫn không nhận IP. Thủ phạm thường là thứ không ai nghĩ tới trong bài DHCP: **thiếu route**. Buổi này ghép ba mảnh lại: DHCP, HSRP và định tuyến tĩnh.

Học xong, bạn sẽ:

- Phân biệt bốn tình huống cấp DHCP.
- Dựng được một router làm DHCP server cho LAN ở hai router khác.
- Thêm static route để mọi thứ đi và về được.

Nguồn bài giảng: [video Buổi 25 trên YouTube](https://www.youtube.com/watch?v=sE7bp1kT7Yo). Bài thực hành đi kèm là **7.4.1 Packet Tracer – Implement DHCPv4** của Cisco (7.4.1 là số bài, không phải phiên bản phần mềm). Lời giải từng bước có ở [lab 47](/writeups/ccna-packet-tracer-writeups/00-full-lab-tu-dau-den-cuoi/lab-47/).

## Nhắc lại DORA

Client chưa có IP nên gửi Discover dạng broadcast.

| Bản tin | Ý nghĩa |
| --- | --- |
| Discover | "Ai là DHCP server?" |
| Offer | Đề nghị IP, mask, gateway, DNS, lease |
| Request | Chọn một offer (nếu có nhiều server) |
| ACK | Xác nhận, client bắt đầu dùng |

## Bốn tình huống

| Tình huống | Cần gì |
| --- | --- |
| Client và server cùng LAN | Không cần gì thêm, broadcast tới thẳng |
| Server khác LAN | `ip helper-address` trên cổng gateway của client |
| Một server cho nhiều LAN/VLAN | Mỗi LAN một pool đúng network, gateway, DNS |
| Lab nhỏ không có server riêng | Router, switch layer 3 hoặc firewall làm DHCP server |

## Hiểu đúng thông số trong pool

| Thông số | Ý nghĩa | Lỗi hay gặp |
| --- | --- | --- |
| Tên pool | Ví dụ `R1_LAN`, `VLAN2` | Đặt tên tùy tiện, khó quản lý |
| `network` | Dải cấp phát | Sai network hoặc mask |
| `default-router` | Gateway **của client** | Nhầm với gateway của DHCP server |
| `dns-server` | DNS của client | Bỏ trống: có IP mà không vào web bằng tên |
| `excluded-address` | Địa chỉ không cấp | Quên loại router, server nên trùng IP |

## Lab: R2 cấp DHCP cho LAN của R1 và R3

[![R2 làm DHCP server cho LAN của R1 và R3](/assets/img/diagrams/ccna25-lab-dhcp.svg)](/assets/img/diagrams/ccna25-lab-dhcp.svg)

```text
PC ── R1 ──── R2 (DHCP server) ──── R3 ── PC
   192.168.10.0/24                     192.168.30.0/24
        R1–R2: 10.0.12.0/30     R2–R3: 10.0.23.0/30
```

Sơ đồ này cùng ý tưởng với bài 7.4.1 nhưng địa chỉ do blog tự đặt, đừng chép sang file `.pka` của Cisco.

**R2:**

```text
interface g0/0
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface g0/1
 ip address 10.0.23.1 255.255.255.252
 no shutdown
ip route 192.168.10.0 255.255.255.0 10.0.12.1
ip route 192.168.30.0 255.255.255.0 10.0.23.2
ip dhcp excluded-address 192.168.10.1
ip dhcp excluded-address 192.168.30.1
ip dhcp pool R1_LAN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
ip dhcp pool R3_LAN
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 8.8.8.8
```

**R1:**

```text
interface g0/0
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 10.0.12.2
 no shutdown
interface g0/1
 ip address 10.0.12.1 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 10.0.12.2
```

**R3:** tương tự R1, với LAN `192.168.30.1`, link `10.0.23.2`, helper và default route trỏ `10.0.23.1`.

Hai dòng `ip route` trên R2 là chỗ hay thiếu: server nhận được Discover nhưng không biết gửi Offer về đâu.

### Theo chân một Discover

PC ở LAN của R1 vừa bật lên:

1. PC hét lên trong LAN: "Ai là DHCP server?" R2 ở xa, không nghe thấy.
2. R1 nghe thấy và có `ip helper-address`, nên ghi địa chỉ cổng LAN của mình, `192.168.10.1`, vào ô **giaddr** trong bản tin rồi gửi **unicast** tới `10.0.12.2`.
3. R2 có hai pool. Nó nhìn giaddr `192.168.10.1`, thấy thuộc `192.168.10.0/24`, và chọn pool `R1_LAN`.
4. R2 gửi Offer về **`192.168.10.1`**. Muốn gửi được, bảng định tuyến của R2 phải có đường tới `192.168.10.0/24`.
5. R1 chuyển Offer vào LAN cho PC.

Bước 3 trả lời câu "một server, nhiều LAN, sao nó biết cấp dải nào". Bước 4 trả lời câu ở đầu bài: helper đúng, pool đúng, mà thiếu route thì Offer không có đường về.

### R2 cũng có thể làm DHCP client

Cổng R2 nối ra ngoài nhận IP động:

```text
interface g0/2
 ip address dhcp
 no shutdown
```

## Ôn HSRP

PC trỏ gateway vào **virtual IP**. Router active phục vụ, standby chờ. `standby 1 ip`, `priority`, `preempt`, kiểm tra bằng `show standby brief`. Xem [Buổi 24](/writeups/ccna-theory/buoi-24-fhrp-hsrp-default-gateway-redundancy/). Nếu có HSRP mà dùng relay, đặt `ip helper-address` trên **cả hai** router.

## Ôn static route

```text
ip route <mạng đích> <mask> <next-hop>
ip route 0.0.0.0 0.0.0.0 <next-hop>
```

Đi được phải về được: mỗi router trên đường cần biết cả hai chiều. Chi tiết ở [Buổi 31](/writeups/ccna-theory/buoi-31-routing-static-route-ipv4-ipv6/).

## Quy trình tìm lỗi

1. `show ip interface brief` trên ba router: mọi cổng `up/up`.
2. Từ R1 ping `10.0.12.2`.
3. `show ip route` trên R2: có hai mạng LAN chưa.
4. `show run | include helper`.
5. `show ip dhcp binding` và `show ip dhcp pool` trên R2.

## Kinh nghiệm thực tế

- Dựng và kiểm tra **định tuyến trước**, bật DHCP sau. Cho PC đặt IP tay, ping được R2 rồi mới chuyển sang DHCP.
- `ping 10.0.12.2 source g0/0` trên R1 mô phỏng đúng đường về tới LAN. Ping không kèm `source` thành công chưa chứng minh được gì.

## Tự kiểm tra

1. Server khác mạng cần lệnh gì, đặt ở đâu?
2. `default-router` là gateway của ai?
3. R2 nhận Discover nhưng client không nhận Offer. Nghi gì đầu tiên?

<details markdown="1">
<summary>Đáp án</summary>

1. `ip helper-address`, trên cổng gateway của client.
2. Của client.
3. R2 thiếu route về mạng client.

</details>

[← Buổi 24](/writeups/ccna-theory/buoi-24-fhrp-hsrp-default-gateway-redundancy/) · [Buổi 26: AAA, RADIUS, 802.1X →](/writeups/ccna-theory/buoi-26-lan-security-aaa-radius-8021x/)
