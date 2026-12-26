---
layout: page-toc
title: "Buổi 15: Transport layer và application layer"
permalink: /writeups/ccna-theory/buoi-15-transport-application-layer/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Bạn vừa nghe nhạc, vừa mở ba tab web, vừa nhận email. Tất cả cùng đi qua một card mạng, một địa chỉ IP. Làm sao máy biết gói nào của nhạc, gói nào của tab thứ hai? Câu trả lời nằm ở **Transport layer** và những con số gọi là **port**.

Học xong, bạn sẽ:

- Phân biệt TCP và UDP và chọn đúng cho từng việc.
- Hiểu port và socket.
- Mô tả bắt tay ba bước và đóng kết nối TCP.
- Biết DNS, HTTP, email và vài dịch vụ tầng Application.

Nguồn bài giảng: [video Buổi 15 trên YouTube](https://www.youtube.com/watch?v=b8hU8E2E_fE).

## Transport layer làm gì?

IP đưa gói đến đúng **máy**. Transport layer đưa dữ liệu đến đúng **ứng dụng** trên máy đó. Nó nằm trên IP, không thay thế IP, và lo:

- Theo dõi từng cuộc trao đổi giữa các ứng dụng.
- Chia dữ liệu thành mảnh và ghép lại đúng thứ tự.
- Nhận diện ứng dụng bằng số port.
- Gộp nhiều cuộc trao đổi chung một đường truyền (multiplexing).

## TCP và UDP

[![So sánh TCP và UDP](/assets/img/diagrams/ccna15-tcp-udp.svg)](/assets/img/diagrams/ccna15-tcp-udp.svg)

TCP như gửi bảo đảm có ký nhận. UDP như thả bưu thiếp vào hòm.

| | TCP | UDP |
| --- | --- | --- |
| Kết nối | Bắt tay trước khi gửi | Gửi luôn |
| Xác nhận, gửi lại | Có | Không |
| Giữ thứ tự | Có | Không |
| Điều khiển luồng | Có (window) | Không |
| Header | 20 byte trở lên | 8 byte |
| Ưu tiên | Đầy đủ, đúng | Nhanh, nhẹ |
| Dùng cho | Web, email, truyền file, SSH | DNS, DHCP, thoại, video trực tiếp, TFTP |

Gọi video mà chờ gửi lại một khung hình cũ thì vô ích, nên bỏ qua và đi tiếp. Tải file thì thiếu một byte cũng hỏng. (HTTP/3 chạy trên QUIC, mà QUIC dùng UDP và tự lo độ tin cậy.)

## Header và port

| Trường TCP | Ý nghĩa |
| --- | --- |
| Source Port, Destination Port | Ứng dụng gửi và nhận |
| Sequence Number | Vị trí của dữ liệu để ghép đúng thứ tự |
| Acknowledgment Number | Byte tiếp theo đang chờ nhận |
| Flags | SYN, ACK, FIN, RST, PSH, URG |
| Window | Còn nhận được bao nhiêu |
| Checksum | Phát hiện lỗi |

UDP chỉ có bốn trường: port nguồn, port đích, độ dài, checksum.

| Dải port | Tên |
| --- | --- |
| 0–1023 | Well-known |
| 1024–49151 | Registered |
| 49152–65535 | Dynamic (cổng tạm của client) |

Mở web HTTPS, máy bạn chọn port nguồn tạm, ví dụ 51524, và gửi đến port đích 443. Server trả lời thì đảo hai số lại. **Socket** là cặp IP:port; một kết nối xác định bởi hai socket, ví dụ `192.168.1.10:51524` ↔ `203.0.113.5:443`. Mở hai tab là hai port nguồn khác nhau, nên không lẫn.

| Port | Giao thức | Tầng 4 |
| --- | --- | --- |
| 20, 21 | FTP (dữ liệu, điều khiển) | TCP |
| 22 | SSH | TCP |
| 23 | Telnet | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | UDP và TCP |
| 67, 68 | DHCP (server, client) | UDP |
| 69 | TFTP | UDP |
| 80 | HTTP | TCP |
| 110 | POP3 | TCP |
| 143 | IMAP | TCP |
| 161, 162 | SNMP | UDP |
| 443 | HTTPS | TCP (UDP với HTTP/3) |

## Bắt tay ba bước

[![Bắt tay ba bước của TCP](/assets/img/diagrams/ccna15-bat-tay.svg)](/assets/img/diagrams/ccna15-bat-tay.svg)

| Bước | Ai gửi | Cờ | Nghĩa |
| --- | --- | --- | --- |
| 1 | Client → Server | SYN | "Tôi muốn nói chuyện, số bắt đầu của tôi là x" |
| 2 | Server → Client | SYN, ACK | "Được, tôi chờ x+1, số của tôi là y" |
| 3 | Client → Server | ACK | "Tôi chờ y+1" |

Sau đó dữ liệu mới chạy. Với HTTPS còn thêm bước bắt tay TLS trước khi gửi HTTP.

Trong khi truyền, bên nhận ACK những gì đã có; không thấy ACK thì bên gửi phát lại. **Window size** cho phép gửi nhiều mảnh trước khi chờ xác nhận, và thu nhỏ lại khi bên nhận đuối.

### Vì sao ba bước mà không phải hai?

Thử bỏ bước thứ ba. Một gói SYN cũ bị kẹt trên mạng, đến nơi khi client đã bỏ đi từ lâu. Server tưởng có khách, dành sẵn tài nguyên rồi ngồi chờ một người không tồn tại.

Bước ba buộc client xác nhận: "Đúng, tôi vừa gọi, và tôi nghe rõ số của anh." Với gói SYN cũ, client sẽ trả **RST** thay vì ACK, và chuyện dừng ở đó. Nói cách khác, sau ba bước **cả hai** đều biết bên kia nghe được mình.

### Mất một mảnh thì sao?

Client gửi ba mảnh, mỗi mảnh 100 byte, bắt đầu từ số 1:

| Gửi | Tới nơi? | Server trả |
| --- | --- | --- |
| Byte 1–100 | Có | ACK 101 |
| Byte 101–200 | **Mất** | |
| Byte 201–300 | Có | ACK 101 (lặp lại) |
| Gửi lại 101–200 | Có | ACK 301 |

ACK luôn mang nghĩa "tôi đang chờ byte này". Server nhận được mảnh ba nhưng vẫn đòi 101, và client hiểu ngay mảnh nào thiếu. Khi lỗ hổng được vá, một ACK 301 xác nhận cả hai mảnh cùng lúc.

## Đóng kết nối

[![Đóng kết nối TCP bằng bốn bước](/assets/img/diagrams/ccna15-dong-ket-noi.svg)](/assets/img/diagrams/ccna15-dong-ket-noi.svg)

Mỗi chiều đóng riêng, thường thành bốn bước: FIN → ACK, rồi FIN → ACK từ phía kia. Đóng có kiểm soát để dữ liệu còn trên đường không bị mất. Cờ **RST** thì cắt ngay, hay gặp khi bạn gõ vào port không có dịch vụ nào nghe.

## Tầng Application

| Dịch vụ | Giao thức | Ghi chú |
| --- | --- | --- |
| Tên miền | DNS | Đổi tên thành IP ([Buổi 16](/writeups/ccna-theory/buoi-16-dns-network-security-small-network/)) |
| Web | HTTP, HTTPS | HTTPS là HTTP bọc trong TLS |
| Gửi mail | SMTP | Client → server và server → server |
| Nhận mail | POP3, IMAP | POP3 thường tải về máy, IMAP đồng bộ, giữ trên server |
| Cấp IP | DHCP | |
| Truyền file | FTP, TFTP | TFTP đơn giản, hay dùng để nạp IOS |

Mô hình **client–server**: client hỏi, server phục vụ. **Peer-to-peer**: mỗi máy vừa hỏi vừa phục vụ.

Request web điển hình: `GET /index.html`, server trả mã trạng thái: `200` OK, `301` chuyển hướng, `404` không tìm thấy, `500` lỗi server.

## Thực hành

1. Gõ `netstat -ano` trên Windows, tìm kết nối đến port 443.
2. Wireshark, lọc `tcp.flags.syn == 1`, mở một trang web và chỉ ra ba bước bắt tay.
3. Packet Tracer: thêm Server, bật HTTP và DNS, mở web từ PC trong Simulation Mode, quan sát thứ tự DNS → TCP → HTTP.

## Kinh nghiệm thực tế

- Ping được mà dịch vụ không vào: thử đúng port, trên Windows dùng `Test-NetConnection <ip> -Port 443`.
- Bị **từ chối ngay** (RST) thường là tới được máy nhưng không có dịch vụ nghe. **Treo lâu rồi timeout** thường là firewall bỏ gói.
- Viết ACL mà nhầm TCP với UDP là lỗi rất hay gặp, nhất là DNS và TFTP.

## Tự kiểm tra

1. DHCP dùng TCP hay UDP, port nào?
2. Server trả SYN-ACK. Client gửi gì tiếp?
3. Hai tab cùng mở một website, server phân biệt bằng gì?
4. Vì sao thoại IP chọn UDP?

<details markdown="1">
<summary>Đáp án</summary>

1. UDP, 67 và 68.
2. ACK.
3. Port nguồn khác nhau (hoặc trên HTTP/2 là các stream trong cùng một kết nối).
4. Độ trễ quan trọng hơn việc nhận đủ; gói đến muộn không còn giá trị.

</details>

[← Buổi 14](/writeups/ccna-theory/buoi-14-icmp-ping-traceroute/) · [Buổi 16: DNS, bảo mật và mạng nhỏ →](/writeups/ccna-theory/buoi-16-dns-network-security-small-network/)
