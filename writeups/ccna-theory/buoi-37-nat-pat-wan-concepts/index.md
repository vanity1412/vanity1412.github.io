---
layout: page-toc
title: "Buổi 37: Ôn NAT/PAT và khái niệm WAN"
permalink: /writeups/ccna-theory/buoi-37-nat-pat-wan-concepts/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

LAN trong một tòa nhà thì bạn tự kéo dây. Nối trụ sở Hà Nội với chi nhánh Sài Gòn thì không ai tự kéo được: phải thuê nhà cung cấp. Đó là **WAN**. Trước đó, ôn lại phần NAT hay sai nhất.

Học xong, bạn sẽ:

- Hiểu đúng vai trò ACL trong NAT và tìm lỗi NAT.
- So sánh các topology WAN.
- Cấu hình link serial và biết các công nghệ WAN cũ, mới.

Nguồn bài giảng: [video Buổi 37 trên YouTube](https://www.youtube.com/watch?v=USxb7nBoRLw).

## ACL trong NAT không phải ACL lọc

Trong bài NAT, ACL standard dùng để **chọn nguồn được dịch**. Nó không áp lên cổng và không chặn ai. Gói không khớp ACL vẫn được định tuyến, chỉ là không được dịch.

```text
ip access-list standard R2NAT
 permit 192.168.10.0 0.0.0.255
 permit 192.168.20.0 0.0.0.255
 permit 192.168.30.0 0.0.0.255
ip nat inside source list R2NAT interface s0/0/0 overload
```

(Cổng ra trong ví dụ là `s0/0/0`, đổi theo sơ đồ của bạn.)

## Khi NAT/PAT chưa chạy

```text
show ip nat translations
show ip nat statistics
show running-config | include ip nat|access-list
ping <địa chỉ ngoài>
traceroute <địa chỉ ngoài>
clear ip nat translation *
```

| Thấy gì | Nghĩa |
| --- | --- |
| `Hits: 0`, `Misses` tăng | Traffic không khớp ACL hoặc sai inside/outside |
| Có translation mà ping vẫn hỏng | Đường về |
| Không có translation | Chưa đánh dấu cổng, thiếu default route |

Ôn đầy đủ ở [Buổi 36](/writeups/ccna-theory/buoi-36-nat-ipv4-static-dynamic-pat/).

## WAN

| | LAN | WAN |
| --- | --- | --- |
| Phạm vi | Nhà, phòng lab, một tòa nhà | Nhiều địa điểm xa nhau |
| Hạ tầng | Của bạn | Thuê nhà cung cấp |
| Công nghệ | Ethernet, Wi-Fi | Leased line, MPLS, Internet, VPN… |
| Chi phí | Đầu tư một lần | Trả định kỳ |

### Thử thiết kế: chuỗi 10 cửa hàng cà phê

Chuỗi cà phê có trụ sở ở Hà Nội và 10 cửa hàng. Bạn nối chúng thế nào?

- **Full mesh** cần 11 × 10 / 2 = **55** đường. Mà cửa hàng Cầu Giấy có bao giờ cần nói chuyện trực tiếp với cửa hàng Đống Đa? Phí tiền.
- **Hub-and-spoke** cần 10 đường, mọi cửa hàng về trụ sở. Hợp lý, vì phần mềm bán hàng nằm ở đó.
- Nhưng trụ sở mất mạng là cả chuỗi ngừng bán. Vậy cho riêng trụ sở **dual-homed**: hai nhà mạng.
- Cửa hàng chỉ cần cáp quang thường kèm **VPN** về trụ sở, rẻ hơn thuê đường riêng rất nhiều.

Để ý cách nghĩ: bắt đầu từ **ai cần nói với ai** và **hỏng chỗ nào thì đau nhất**, rồi mới đến tên công nghệ.

## Topology

| Topology | Cách nối | Khi dùng |
| --- | --- | --- |
| Point-to-point | Hai site nối thẳng | Đơn giản, ổn định; nhiều site thì tốn |
| Hub-and-spoke | Chi nhánh đi qua trung tâm | Tiết kiệm, quản lý tập trung; hub là điểm yếu |
| Dual-homed | Một site có hai đường, hai nhà mạng | Cần sẵn sàng cao |
| Full mesh | Site nào cũng nối nhau | Dự phòng tốt, đắt: n(n−1)/2 đường |
| Partial mesh | Nối chéo các site quan trọng | Cân bằng chi phí và dự phòng |

## Tầng 1, tầng 2 và thuật ngữ

WAN hoạt động chủ yếu ở tầng 1 (đường truyền) và tầng 2 (đóng gói).

| Thuật ngữ | Nghĩa |
| --- | --- |
| CPE | Thiết bị đặt tại nhà khách hàng |
| DTE | Đầu dữ liệu, thường là router của bạn |
| DCE | Đầu cấp xung clock, thường là modem, CSU/DSU |
| Demarcation point | Ranh giới trách nhiệm giữa bạn và nhà mạng |
| Local loop | Đoạn từ khách hàng đến tổng đài |
| CO (central office) | Tổng đài của nhà cung cấp |

## Link serial trong lab

```text
interface s0/0/0
 ip address 192.168.1.1 255.255.255.252
 clock rate 64000
 no shutdown
```

`clock rate` chỉ cần ở đầu **DCE** trong lab. Xem đầu nào: `show controllers s0/0/0`. Cisco mặc định đóng gói **HDLC**; **PPP** (`encapsulation ppp`) là chuẩn mở, có xác thực. Hai đầu phải giống nhau.

## WAN truyền thống và hiện đại

[![Các lựa chọn kết nối WAN](/assets/img/diagrams/ccna37-wan.svg)](/assets/img/diagrams/ccna37-wan.svg)

| Truyền thống | Ghi chú |
| --- | --- |
| Leased line | Đường thuê riêng, ổn định, đắt |
| PSTN, ISDN | Circuit switching: thiết lập mạch rồi mới truyền |
| Frame Relay, ATM | Packet/cell switching, gần như đã ngừng |

| Hiện đại | Ghi chú |
| --- | --- |
| Metro Ethernet | Nhà mạng cung cấp Ethernet giữa các site |
| MPLS | Chuyển tiếp theo nhãn trong mạng nhà cung cấp |
| Cáp quang, DSL, cable, 4G/5G | Truy cập Internet |
| VPN qua Internet | Đường hầm mã hóa, rẻ |
| SD-WAN | Điều khiển tập trung, chọn đường theo ứng dụng |

**Circuit switching** giống bao trọn một chuyến xe: đường là của riêng bạn, kể cả lúc xe chạy không. **Packet switching** giống gửi hàng qua bưu điện: kiện của mọi người đi chung xe, rẻ hơn nhiều, đổi lại giờ cao điểm có thể chậm. Internet chạy theo cách thứ hai.

### MPLS và VPN qua Internet khác nhau chỗ nào?

Cả hai đều nối chi nhánh với nhau, nên hay bị lẫn.

| | MPLS | VPN qua Internet |
| --- | --- | --- |
| Đi trên | Mạng riêng của nhà cung cấp | Internet công cộng |
| Mã hóa | Không tự có, chỉ **tách riêng** khách hàng | Có (IPsec) |
| Chất lượng | Thường được cam kết | Tùy Internet lúc đó |
| Chi phí | Cao hơn | Thấp hơn |

Điểm dễ sai trong đề: MPLS "riêng tư" theo nghĩa tách biệt, **không** có nghĩa là đã mã hóa.

## Kinh nghiệm thực tế

- Cổng serial `up/down`: kiểm tra encapsulation và clock rate trước.
- Trước khi gọi nhà mạng, xác định lỗi nằm bên nào của demarc và chuẩn bị mã đường truyền.
- Hai đường dự phòng chung một ống cáp thì một máy xúc là mất cả hai. Hỏi nhà mạng về đường đi vật lý.

## Tự kiểm tra

1. ACL trong NAT có chặn gói không khớp không?
2. 6 site full mesh cần mấy đường?
3. Đầu nào đặt `clock rate`?

<details markdown="1">
<summary>Đáp án</summary>

1. Không, chỉ không dịch.
2. 15.
3. DCE.

</details>

[← Buổi 36](/writeups/ccna-theory/buoi-36-nat-ipv4-static-dynamic-pat/) · [Buổi 38: Tổng kết và project →](/writeups/ccna-theory/buoi-38-tong-ket-ccna-final-project/)
