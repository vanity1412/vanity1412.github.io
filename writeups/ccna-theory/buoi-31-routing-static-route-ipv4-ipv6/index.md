---
layout: page-toc
title: "Buổi 31: Static route cho IPv4 và IPv6"
permalink: /writeups/ccna-theory/buoi-31-routing-static-route-ipv4-ipv6/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Router R1 biết rất rõ ba mạng đang cắm vào nó. Mạng thứ tư nằm sau R2, cách một sợi dây, mà R1 hoàn toàn không biết là có tồn tại. Gói gửi tới đó bị vứt. Bạn phải chỉ đường cho nó.

Học xong, bạn sẽ:

- Hiểu router chọn đường bằng longest prefix match.
- Đọc được bảng định tuyến.
- Cấu hình static route và default route cho IPv4, IPv6.
- Dựng lab hai router có DHCP và đường ra ISP.

Nguồn bài giảng: [video Buổi 31 trên YouTube](https://www.youtube.com/watch?v=XzzNjDm29GQ). Không có buổi 30.

## Router làm hai việc

1. **Chọn đường** tốt nhất cho địa chỉ đích.
2. **Chuyển** gói ra đúng cổng hoặc tới next-hop.

## Bảng định tuyến

```text
show ip route
```

| Ký hiệu | Nghĩa | Ví dụ |
| --- | --- | --- |
| C | Mạng nối trực tiếp | `C 10.0.1.0/24 is directly connected, G0/1` |
| L | Địa chỉ của chính cổng router | `L 10.0.1.1/32 is directly connected, G0/1` |
| S | Static route | `S 10.0.4.0/24 [1/0] via 10.0.3.2` |
| S* | Default route tĩnh | `S* 0.0.0.0/0 [1/0] via ...` |

Trong `[1/0]`, số đầu là **administrative distance**, số sau là **metric**.

## Longest prefix match

[![Ví dụ longest prefix match cho đích 10.1.1.130](/assets/img/diagrams/ccna31-longest-match.svg)](/assets/img/diagrams/ccna31-longest-match.svg)

Nhiều dòng cùng khớp đích thì dòng có **prefix dài nhất** thắng.

Gói đến `10.0.4.25`, bảng có `0.0.0.0/0`, `10.0.0.0/8`, `10.0.4.0/24`: router chọn `/24`. Giống đọc địa chỉ: "số 5 ngõ 2 phố X" cụ thể hơn "đâu đó ở Hà Nội".

## Ba loại route

| Loại | Router biết bằng cách nào | Dùng khi |
| --- | --- | --- |
| Connected | Tự có khi cổng có IP và `up/up` | Mạng nối trực tiếp |
| Remote | Static hoặc định tuyến động | Mạng sau router khác |
| Default | Đại diện mọi mạng chưa biết | Đẩy ra ISP, router phía trên |

## Lab IPv4

[![Ba router với static route hai chiều](/assets/img/diagrams/ccna31-lab-static.svg)](/assets/img/diagrams/ccna31-lab-static.svg)

| Thiết bị | Cổng | Địa chỉ |
| --- | --- | --- |
| R1 | G0/1, LAN PC1 | 10.0.1.1/24 |
| R1 | G0/2, LAN PC2 | 10.0.2.1/24 |
| R1 | G0/0, nối R2 | 10.0.3.1/24 |
| R2 | G0/0, nối R1 | 10.0.3.2/24 |
| R2 | G0/1, LAN PC3 | 10.0.4.1/24 |
| R2 | G0/2, LAN PC4 | 10.0.5.1/24 |
| R2 ↔ ISP | Serial /30 | R2 209.165.200.225, ISP 209.165.200.226 |

R1 ban đầu chỉ biết `10.0.1.0`, `10.0.2.0`, `10.0.3.0`. PC1 muốn ping PC3 thì R1 cần được chỉ đường.

### Đặt IP

```text
hostname R1
interface g0/1
 ip address 10.0.1.1 255.255.255.0
 no shutdown
interface g0/2
 ip address 10.0.2.1 255.255.255.0
 no shutdown
interface g0/0
 ip address 10.0.3.1 255.255.255.0
 no shutdown
```

R2 làm tương tự theo bảng. Router cần module serial (HWIC-2T) cho cổng nối ISP, và đầu DCE cần `clock rate`.

### DHCP trên router

```text
ip dhcp excluded-address 10.0.1.1
ip dhcp excluded-address 10.0.2.1
ip dhcp pool PC1
 network 10.0.1.0 255.255.255.0
 default-router 10.0.1.1
ip dhcp pool PC2
 network 10.0.2.0 255.255.255.0
 default-router 10.0.2.1
```

### Static route

```text
! R1: hai mạng cụ thể
ip route 10.0.4.0 255.255.255.0 10.0.3.2
ip route 10.0.5.0 255.255.255.0 10.0.3.2

! R1: hoặc gọn hơn, một default route
ip route 0.0.0.0 0.0.0.0 10.0.3.2

! R2: đường về và đường ra ISP
ip route 10.0.1.0 255.255.255.0 10.0.3.1
ip route 10.0.2.0 255.255.255.0 10.0.3.1
ip route 0.0.0.0 0.0.0.0 209.165.200.226

! ISP: đường về các mạng trong
ip route 10.0.0.0 255.255.248.0 209.165.200.225
```

Dòng cuối gộp `10.0.0.0` đến `10.0.7.255` vào một route (**summarization**).

### Theo chân một lần ping, cả đi lẫn về

PC1 (`10.0.1.10`) ping PC3 (`10.0.4.10`):

| Bước | Ai xử lý | Tra đích | Dòng được dùng |
| --- | --- | --- | --- |
| 1 | PC1 | `10.0.4.10` | Khác mạng, đưa cho gateway `10.0.1.1` |
| 2 | R1 | `10.0.4.10` | `S 10.0.4.0/24 via 10.0.3.2` |
| 3 | R2 | `10.0.4.10` | `C 10.0.4.0/24`, giao thẳng PC3 |
| 4 | PC3 trả lời | `10.0.1.10` | Khác mạng, đưa cho gateway `10.0.4.1` |
| 5 | R2 | `10.0.1.10` | `S 10.0.1.0/24 via 10.0.3.1` |
| 6 | R1 | `10.0.1.10` | `C 10.0.1.0/24`, giao thẳng PC1 |

Bước 5 là nơi bài lab của nhiều người hỏng. Gói tin không nhớ mình đã đi đường nào. Lượt về là một gói **hoàn toàn mới**, và R2 phải tự có câu trả lời cho nó. Thiếu route ở R2 thì PC3 đã nhận được ping, đã trả lời, mà PC1 vẫn báo timeout.

### Next-hop hay cổng ra?

Trên link serial chỉ có một đầu bên kia, nên `ip route … s0/0/0` là đủ rõ. Trên Ethernet thì khác: chỉ ghi cổng ra là nói "nó ở đâu đó phía cổng này". Router phải ARP cho từng địa chỉ đích và trông vào việc router bên kia trả lời hộ (**proxy ARP**). Bên kia tắt tính năng đó là đường hỏng. Trên Ethernet, hãy luôn ghi next-hop.

## IPv6

```text
ipv6 unicast-routing
interface g0/0
 ipv6 address 2001:db8:acad:3::1/64
 no shutdown
ipv6 route 2001:db8:acad:4::/64 2001:db8:acad:3::2
ipv6 route ::/0 2001:db8:acad:3::2
show ipv6 route
```

Next-hop là địa chỉ link-local thì phải kèm cổng ra: `ipv6 route ::/0 g0/0 fe80::2`.

## Host route: đường riêng cho đúng một máy

Mask dài nhất là `/32`, khớp với **một địa chỉ duy nhất**. IPv6 tương ứng là `/128`.

```text
ip route 10.0.0.10 255.255.255.255 192.168.23.2
ipv6 route 2001:db8:a::10/128 2001:db8:23::2
```

Dùng khi một server cần đi đường khác phần còn lại của mạng. Theo longest prefix match, `/32` luôn thắng mọi route ngắn hơn, dù route kia có AD tốt hơn.

Bạn cũng sẽ thấy các dòng `L` (local) với `/32` tự xuất hiện trong bảng định tuyến. Đó là host route tới **chính cổng của router**, để nó biết gói nào gửi cho mình.

## Gặp lỗi thì xem gì?

| Triệu chứng | Kiểm tra |
| --- | --- |
| Không thấy dòng `S` | Next-hop không tới được, hoặc cổng đang down |
| Đi được mà không về | Router bên kia thiếu route ngược |
| Sai đường | Có route prefix dài hơn đang thắng |
| Cổng serial `up/down` | Thiếu `clock rate` hoặc lệch encapsulation |

## Kinh nghiệm thực tế

- Gõ xong route nào, `show ip route` ngay. IOS không báo lỗi khi next-hop sai, nó chỉ lặng lẽ không đưa route vào bảng hoặc đưa đi sai chỗ.
- Mạng đầu cuối chỉ có một đường ra (stub) thì một default route là đủ.
- Hai router default route trỏ vào nhau cho địa chỉ không tồn tại sẽ tạo vòng lặp đến khi TTL hết.

## Tự kiểm tra

1. Đích `10.0.4.9`, có `10.0.0.0/16` và `10.0.4.0/28`. Chọn dòng nào?
2. Lệnh default route IPv4?
3. PC1 ping PC3 thất bại dù R1 đã có route. Kiểm tra gì?

<details markdown="1">
<summary>Đáp án</summary>

1. `10.0.4.0/28` (9 nằm trong 0–15).
2. `ip route 0.0.0.0 0.0.0.0 <next-hop>`.
3. R2 có route về `10.0.1.0/24` chưa, gateway của hai PC.

</details>

[← Buổi 29](/writeups/ccna-theory/buoi-29-wireless-lan-wrt300n-packettracer/) · [Buổi 32: Floating static route →](/writeups/ccna-theory/buoi-32-static-route-floating-route/)
