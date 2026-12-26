---
layout: page-toc
title: "Buổi 14: ICMP, ping và traceroute"
permalink: /writeups/ccna-theory/buoi-14-icmp-ping-traceroute/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

"Mạng không vào được." Bốn chữ đó có thể là dây tuột, sai gateway, router chết, DNS hỏng hay server đang bảo trì. Người làm mạng không đoán, họ gõ `ping` và `tracert` rồi khoanh dần vùng lỗi.

Học xong, bạn sẽ:

- Hiểu ICMP dùng để làm gì.
- Đọc đúng kết quả ping trên Windows và Cisco.
- Giải thích được traceroute dựa vào TTL thế nào.
- Có một quy trình tìm lỗi kết nối cho IPv4 và IPv6.

## Vì sao cần ICMP?

IP là [giao thức phi kết nối](/writeups/ccna-theory/buoi-9-network-layer-routing/): gửi mà không bắt tay trước, không bảo đảm tới nơi. Gói bị bỏ thì IP không tự nói gì. **ICMP** (Internet Control Message Protocol) lo phần phản hồi: báo lỗi và hỗ trợ chẩn đoán. Nó không chở dữ liệu ứng dụng, và cũng không biến IP thành giao thức tin cậy. Nó chỉ báo tin.

## Các thông điệp cần biết

| Thông điệp | ICMPv4 type | ICMPv6 type |
| --- | --- | --- |
| Echo Request | 8 | 128 |
| Echo Reply | 0 | 129 |
| Destination Unreachable | 3 | 1 |
| Time Exceeded | 11 | 3 |

Code của Destination Unreachable (IPv4) cho biết "không tới được" kiểu gì: `0` không tới được mạng, `1` không tới được host, `3` không tới được port, `4` cần phân mảnh nhưng bị cấm, `13` bị chặn bởi chính sách (ví dụ ACL).

ICMPv6 còn gánh cả **NDP**: Router Solicitation, Router Advertisement, Neighbor Solicitation, Neighbor Advertisement ([Buổi 10](/writeups/ccna-theory/buoi-10-phan-giai-dia-chi-arp-ndp/)). Vì vậy chặn sạch ICMPv6 ở firewall sẽ làm IPv6 ngừng chạy.

## Ping

`ping` gửi Echo Request và chờ Echo Reply.

Trên Windows:

| Kết quả | Nghĩa |
| --- | --- |
| `Reply from 8.8.8.8` | Đích trả lời |
| `Request timed out` | Hết giờ, không ai trả lời |
| `Destination host unreachable` | Nếu dòng đó đến từ IP của chính bạn: hỏi ARP mà không ai trả lời, hoặc máy không có đường đi. Nếu đến từ IP router: router đó không tới được đích |

Trên router, switch Cisco:

| Ký hiệu | Nghĩa |
| --- | --- |
| `!` | Nhận được reply |
| `.` | Hết giờ |
| `U` | Nhận Destination Unreachable |

Ping thành công chỉ chứng minh ICMP đi và về được, không chứng minh web hay SSH đang chạy. Ping thất bại cũng chưa chắc máy chết, có thể firewall chặn.

```text
ping -t 192.168.1.1            Windows: ping liên tục, Ctrl+C để dừng
ping -n 10 192.168.1.1         gửi 10 gói
ping 10.0.0.1 source g0/0      Cisco: chọn địa chỉ nguồn
```

Nếu Packet Tracer không nhận `source` trên cùng một dòng, gõ `ping` rồi Enter, trả lời `y` ở `Extended commands` và nhập địa chỉ nguồn.

### Extended ping: ping từ một địa chỉ khác

Router R1 ping server được, mà PC trong LAN của R1 thì không. Vì sao? Khi router tự ping, nó lấy **IP của cổng gửi ra** làm nguồn, không phải IP của LAN. Server có thể biết đường về mạng nối giữa các router mà không biết đường về LAN.

Muốn thử thay cho PC, hãy chỉ định nguồn:

```text
ping 10.0.0.10 source g0/0
ping 10.0.0.10 source 192.168.1.1 repeat 100
```

Ping thường được mà ping có `source` thì không: gần như chắc chắn thiếu **đường về** LAN đó, hoặc ACL chặn dải LAN. Gõ mỗi chữ `ping` rồi Enter, router sẽ hỏi từng tham số.

Thêm kích thước và cấm phân mảnh để tìm lỗi MTU:

```text
ping 10.0.0.10 size 1500 df-bit
```

### Xem thông số IP trên từng hệ điều hành

| Muốn xem | Windows | macOS | Linux |
| --- | --- | --- | --- |
| IP, mask | `ipconfig` | `ifconfig` | `ip addr` |
| Gateway | `ipconfig` | `netstat -rn` | `ip route` |
| DNS | `ipconfig /all` | `scutil --dns` | `resolvectl status` hoặc `cat /etc/resolv.conf` |
| Bảng ARP | `arp -a` | `arp -a` | `ip neigh` |
| Dò đường | `tracert` | `traceroute` | `traceroute` |

`ping` trên Windows gửi 4 gói rồi dừng, còn macOS và Linux chạy mãi tới khi bạn bấm **Ctrl+C** (hoặc đặt trước số gói: `ping -c 4`).

## Traceroute

[![Traceroute dùng TTL tăng dần để lộ từng router](/assets/img/diagrams/ccna14-traceroute.svg)](/assets/img/diagrams/ccna14-traceroute.svg)

Traceroute lợi dụng [TTL](/writeups/ccna-theory/buoi-9-network-layer-routing/):

1. Gửi gói TTL = 1. Router thứ nhất giảm còn 0, bỏ gói, trả **Time Exceeded**. Bạn biết địa chỉ chặng 1.
2. Gửi TTL = 2, biết chặng 2.
3. Cứ tăng đến khi đích trả lời.

Windows dùng `tracert` (gửi ICMP Echo). Linux và Cisco dùng `traceroute` (mặc định gửi UDP).

| | Ping | Traceroute |
| --- | --- | --- |
| Trả lời câu hỏi | Tới được đích không | Đi qua những đâu, đứt ở chỗ nào |
| Thông điệp | Echo Request/Reply | Time Exceeded từ từng chặng |
| TTL | Mặc định của hệ điều hành | Tăng dần từ 1 |

## Quy trình tìm lỗi

[![Thứ tự ping để khoanh vùng lỗi](/assets/img/diagrams/ccna14-quy-trinh-ping.svg)](/assets/img/diagrams/ccna14-quy-trinh-ping.svg)

Đi từ gần ra xa, dừng ở bước đầu tiên thất bại:

| Bước | Lệnh | Thất bại thì nghi |
| --- | --- | --- |
| 1. Xem cấu hình | `ipconfig /all` | Sai IP, mask, gateway |
| 2. Ping loopback | `ping 127.0.0.1` hoặc `ping ::1` | Bộ giao thức trên máy |
| 3. Ping gateway | `ping <gateway>` | Dây, VLAN, cổng router |
| 4. Ping đích xa | `ping <đích>` | Định tuyến, ACL |
| 5. Tìm chặng lỗi | `tracert <đích>` | Router ngay sau chặng cuối trả lời |
| 6. Ping theo tên | `ping <tên miền>` | DNS |

Trên router:

```text
show ip interface brief
show ipv6 interface brief
show ip route
show ipv6 route
```

Nguyên tắc: **xác nhận trước, sửa sau**, sửa một thứ rồi kiểm tra lại.

### Thử phá án

Một bạn báo: "Máy em không vào được web." Bạn đi theo bảng:

| Bạn làm | Kết quả | Suy ra |
| --- | --- | --- |
| `ipconfig` | `192.168.1.50/24`, gateway `192.168.1.1` | Có địa chỉ, không phải `169.254.x.x`, DHCP ổn |
| `ping 192.168.1.1` | Reply | Dây, VLAN, switch ổn |
| `ping 8.8.8.8` | Reply | Định tuyến và NAT ổn |
| `ping` tên trang web | Không tìm thấy host | Chỉ còn **DNS** |

Bốn lệnh, chưa đầy một phút, và bạn đã loại được gần hết mạng mà không đụng vào cấu hình nào. Đó là lý do đi theo thứ tự: mỗi bước thành công xóa hẳn một vùng nghi vấn.

## Thực hành

Làm hai bài Packet Tracer **13.2.6** và **13.2.7**: kiểm tra địa chỉ IPv4 và IPv6 trên PC1, PC2 và các router R1, R2, R3 bằng `ipconfig`, `ping`, `tracert` và lệnh `show`, tìm chỗ sai IP hoặc sai default gateway rồi sửa. Trên PC, xem cấu hình IPv6 bằng `ipv6config`.

## Kinh nghiệm thực tế

- Chạy `ping -t` trong lúc rút cắm dây hay đổi cấu hình, bạn thấy ngay thời điểm mạng sống lại.
- Ghi lại kết quả `tracert` khi mạng còn tốt. Lúc hỏng, so hai bản là biết đường đi đổi ở đâu.
- Gói đầu timeout rồi các gói sau bình thường thường do ARP.
- Thời gian ở một chặng giữa cao nhưng các chặng sau thấp thì không đáng lo: router đó chỉ trả lời ICMP chậm.

## Tự kiểm tra

1. Cisco trả `.!!!!`. Chuyện gì xảy ra?
2. Ping được gateway, không ping được server ở mạng khác. Bước tiếp theo?
3. Traceroute biết địa chỉ router thứ ba nhờ đâu?

<details markdown="1">
<summary>Đáp án</summary>

1. Gói đầu hết giờ (thường do ARP), bốn gói sau thành công.
2. `tracert` đến server để xem dừng ở chặng nào, rồi kiểm tra route (cả đường về).
3. Gói có TTL = 3 hết hạn tại router đó, router gửi Time Exceeded.

</details>

[← Buổi 13](/writeups/ccna-theory/buoi-13-ipv6/) · [Buổi 15: Transport và application layer →](/writeups/ccna-theory/buoi-15-transport-application-layer/)
