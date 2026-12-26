---
layout: page-toc
title: "Buổi 9: Network layer và routing"
permalink: /writeups/ccna-theory/buoi-9-network-layer-routing/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Từ máy ở nhà bạn đến website của trường, dữ liệu đi qua router gia đình, qua nhà mạng, qua vài router nữa rồi mới tới server. MAC và switch chỉ lo được trong phạm vi một mạng LAN. Muốn đi xa hơn cần **Network layer**, tầng 3.

Học xong, bạn sẽ:

- Kể được bốn việc Network layer làm.
- Hiểu vì sao IP "không hứa gì cả" mà Internet vẫn chạy.
- Đọc được các trường quan trọng trong header IPv4 và IPv6.
- Đọc được bảng định tuyến trên máy tính và router.

## Vai trò của Network layer

Network layer là tầng 3 của OSI, tương ứng tầng Internet của TCP/IP, nơi IPv4 và IPv6 hoạt động. Nó giống người giao hàng: không cần biết trong kiện là ảnh hay tin nhắn, chỉ nhìn địa chỉ người gửi, người nhận rồi chuyển đi.

| Việc | Thuật ngữ | Ví dụ |
| --- | --- | --- |
| Đánh địa chỉ | Addressing | PC `192.168.1.10` gửi đến server `203.0.113.88` |
| Đóng gói | Encapsulation | Gắn IP header vào segment TCP/UDP thành packet |
| Chọn đường | Routing | Router chuyển packet sang router kế tiếp |
| Mở gói | Decapsulation | Server gỡ IP header, đưa dữ liệu lên TCP/UDP |

Network layer coi toàn bộ dữ liệu từ tầng Transport là **payload** và chỉ thêm header của mình. Địa chỉ MAC dùng theo từng chặng, còn địa chỉ IP xác định nguồn và đích cho cả hành trình.

## Ba tính chất của IP

**Connectionless (không kết nối).** IP không gọi trước để hỏi đích đã sẵn sàng chưa. Có gói thì gửi, giống bỏ thư vào hòm.

**Best effort (cố hết sức, không cam kết).** IP không bảo đảm gói tới nơi, không tự gửi lại, không giữ thứ tự. Mạng nghẽn thì router bỏ gói. Ứng dụng nào cần chắc chắn thì dựa vào **TCP** ở tầng trên.

**Media independent (không phụ thuộc đường truyền).** Cùng một packet đi qua Ethernet, Wi-Fi rồi cáp quang đều được. Mỗi môi trường chỉ giới hạn kích thước tối đa một frame chở được, gọi là **MTU** (Ethernet là 1500 byte). Gói IPv4 lớn hơn MTU có thể bị router **phân mảnh**; IPv6 thì router không phân mảnh, máy gửi phải tự chọn cỡ phù hợp.

Đổi lại sự đơn giản đó, router không phải nhớ từng cuộc trao đổi, nên chuyển được rất nhiều gói.

### Vì sao IP lại "vô trách nhiệm" như vậy?

Nghe thì dở, nhưng đó là lựa chọn có chủ đích. Một router lớn chuyển gói cho hàng triệu cuộc trao đổi cùng lúc. Nếu nó phải nhớ từng cuộc, giữ bản sao để gửi lại và sắp đúng thứ tự, nó sẽ quá tải.

Nên việc khó được đẩy ra **hai đầu**. Router chỉ hỏi "gói này đi hướng nào?", còn máy của bạn lo "đã đủ chưa, thiếu thì xin lại". Một router chết giữa chừng, các gói sau đi đường khác, và TCP hai đầu vá lại chỗ thiếu. Có khi bạn không hề nhận ra.

## Header IPv4

[![Header IPv4](/assets/img/diagrams/ccna09-ipv4-header.svg)](/assets/img/diagrams/ccna09-ipv4-header.svg)

Dài tối thiểu 20 byte.

| Trường | Ý nghĩa |
| --- | --- |
| Version | 4 |
| IHL | Độ dài header |
| DSCP / ECN | Đánh dấu ưu tiên (QoS) và báo nghẽn |
| Total Length | Độ dài cả packet |
| Identification, Flags, Fragment Offset | Phục vụ phân mảnh |
| **TTL** | Số chặng còn được đi |
| **Protocol** | Bên trong chở gì: 1 là ICMP, 6 là TCP, 17 là UDP |
| Header Checksum | Kiểm lỗi header |
| **Source Address**, **Destination Address** | IP nguồn và đích |

**TTL** giảm 1 mỗi khi qua một router. Về 0 thì gói bị bỏ và router gửi ICMP *Time Exceeded* về nguồn. Nhờ vậy gói lạc trong vòng lặp không sống mãi, và lệnh `traceroute` cũng dựa vào cơ chế này.

## Header IPv6

[![Header IPv6 cố định 40 byte](/assets/img/diagrams/ccna09-ipv6-header.svg)](/assets/img/diagrams/ccna09-ipv6-header.svg)

Dài cố định 40 byte, gọn hơn để router xử lý nhanh.

| Trường | Ý nghĩa | Tương ứng IPv4 |
| --- | --- | --- |
| Version | 6 | Version |
| Traffic Class | Ưu tiên | DSCP/ECN |
| Flow Label | Đánh dấu một luồng dữ liệu | Không có |
| Payload Length | Độ dài phần sau header | Total Length |
| Next Header | Loại dữ liệu tiếp theo | Protocol |
| **Hop Limit** | Số chặng còn được đi | TTL |
| Source, Destination | Địa chỉ 128 bit | 32 bit |

IPv6 bỏ header checksum (tầng 2 và tầng 4 đã kiểm lỗi). Thông tin phụ được đưa vào **extension header**.

## Bảng định tuyến

Cả PC lẫn router đều có bảng định tuyến. Trên máy tính:

```text
route print        (Windows)
netstat -r         (Windows, Linux)
ip route           (Linux)
```

Trên Windows, dòng có đích `0.0.0.0` mask `0.0.0.0` là **default route**, trỏ tới default gateway. Máy có ba lựa chọn khi gửi:

- Gửi cho chính nó (`127.0.0.1`).
- Gửi cho máy cùng mạng: đi thẳng.
- Gửi ra mạng khác: đưa cho gateway.

Trên router:

```text
show ip route
```

| Mã | Nghĩa |
| --- | --- |
| `C` | Mạng nối trực tiếp |
| `L` | Địa chỉ của chính cổng router (/32) |
| `S` | Static route, cấu hình tay |
| `O` | Học từ OSPF |
| `S*` | Default route tĩnh |

Nhiều dòng cùng khớp đích thì router chọn dòng có **prefix dài nhất** (cụ thể nhất). Không dòng nào khớp và không có default route thì gói bị bỏ.

### Tập làm router

Bảng của bạn có bốn dòng:

```text
C   192.168.1.0/24  is directly connected, G0/0
O   10.0.0.0/8      via 172.16.0.2
S   10.1.1.0/24     via 172.16.0.6
S*  0.0.0.0/0       via 203.0.113.1
```

| Gói tới | Các dòng khớp | Bạn gửi đi đâu |
| --- | --- | --- |
| `192.168.1.20` | `/24` nối trực tiếp, `/0` | Thẳng ra G0/0 |
| `10.1.1.5` | `/8`, `/24`, `/0` | `172.16.0.6`, vì `/24` dài nhất |
| `10.9.9.9` | `/8`, `/0` | `172.16.0.2` |
| `8.8.8.8` | chỉ `/0` | `203.0.113.1` |

Default route khớp với **mọi** gói, nhưng prefix `/0` là ngắn nhất nên nó luôn đứng cuối hàng. Nó chỉ được dùng khi không còn dòng nào khác khớp.

## Thực hành

Dùng lại sơ đồ hai mạng ở [Buổi 1](/writeups/ccna-theory/buoi-1-thanh-phan-mang-packettracer-formatted/):

1. Trên router chạy `show ip route`, tìm hai dòng `C`.
2. Trong Simulation Mode, ping sang mạng kia, mở PDU ở hai phía router: TTL giảm 1, MAC đổi, IP giữ nguyên.
3. Trên máy thật, chạy `tracert 8.8.8.8` và đếm số chặng.

## Kinh nghiệm thực tế

- `tracert` có vài dòng `* * *` rồi đi tiếp là bình thường: router đó không trả lời, không phải đứt mạng.
- Khi một chiều đi được mà không có phản hồi, kiểm tra **đường về** trên router phía xa trước. Đây là lỗi routing phổ biến nhất trong lab.
- Ping được IP mà không mở được web theo tên thì lỗi nằm ở DNS, không phải routing.

## Tự kiểm tra

1. TTL bằng 1 đến router thì chuyện gì xảy ra?
2. Trường nào của IPv6 thay cho Protocol của IPv4?
3. Bảng có `10.0.0.0/8` và `10.1.1.0/24`. Gói đến `10.1.1.5` đi theo dòng nào?
4. IP mất gói thì ai gửi lại?

<details markdown="1">
<summary>Đáp án</summary>

1. Router giảm về 0, bỏ gói, gửi ICMP Time Exceeded.
2. Next Header.
3. `10.1.1.0/24`.
4. Tầng trên, ví dụ TCP. Với UDP thì ứng dụng tự lo.

</details>

[← Buổi 8](/writeups/ccna-theory/buoi-8-switch-mac-arp-ssh/) · [Buổi 10: ARP và NDP →](/writeups/ccna-theory/buoi-10-phan-giai-dia-chi-arp-ndp/)
