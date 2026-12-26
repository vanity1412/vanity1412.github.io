---
layout: page-toc
title: "Buổi 4: Wireshark và mô hình OSI"
permalink: /writeups/ccna-theory/buoi-4-wireshark-osi/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Trong buổi học, giảng viên mở một file ghi lại lưu lượng mạng, bấm vài cái, và lấy lại được nguyên tấm ảnh PNG mà ai đó đã tải qua HTTP. Tấm ảnh không biến mất sau khi truyền: nó đi qua dây dưới dạng nhiều mảnh nhỏ, và ai bắt được các mảnh đó thì ghép lại được. Công cụ làm việc này là **Wireshark**.

Học xong, bạn sẽ:

- Biết Wireshark làm gì và đọc được một file capture đơn giản.
- Nhớ bảy tầng OSI và đối chiếu được với TCP/IP.
- Hiểu đóng gói dữ liệu (encapsulation).
- Phân biệt địa chỉ IP và MAC khi gói tin đi qua router.

## Wireshark và file capture

Wireshark là công cụ phân tích giao thức: nó bắt, hiển thị và giải mã các frame đi qua card mạng, hoặc mở lại những gì đã ghi trong file `.pcap`, `.pcapng`.

Chưa muốn bắt trên mạng của mình thì dùng file mẫu. [PacketLife](https://packetlife.net/captures/) và [trang Sample Captures của Wireshark](https://wiki.wireshark.org/SampleCaptures) có sẵn nhiều file.

| Giao thức | Bạn quan sát được gì |
| --- | --- |
| HTTP | Client gửi GET hay POST gì, server trả lời gì, file nào được truyền |
| TCP | Bắt tay ba bước, sequence number, ACK, port nguồn và đích |
| DNS | Tên miền được hỏi và IP trả về |
| ARP | Ai hỏi MAC của IP nào, ai trả lời |
| ICMP | Echo Request và Echo Reply khi ping |

Cửa sổ Wireshark có ba phần: danh sách gói tin ở trên, cây phân tầng của gói đang chọn ở giữa, và byte thô ở dưới. Ô **display filter** giúp lọc: gõ `http`, `dns`, `arp`, `icmp`, `tcp.port == 80` hoặc `ip.addr == 192.168.1.2`.

Muốn lấy lại file đã truyền qua HTTP: **File → Export Objects → HTTP**, chọn file rồi Save. HTTPS đã mã hóa nên bạn không làm được như vậy nếu không có khóa giải mã.

Chỉ bắt gói tin trên mạng của bạn hoặc mạng bạn được phép. Nghe lén lưu lượng của người khác là vi phạm pháp luật.

## Bảy tầng OSI

| Tầng | Tên | Việc chính | Ví dụ |
| --- | --- | --- | --- |
| 7 | Application | Dịch vụ mạng cho ứng dụng | HTTP, HTTPS, DNS, SMTP, FTP |
| 6 | Presentation | Định dạng, mã hóa, nén | PNG, JPG, MP4, bảng mã ký tự, TLS (thường xếp ở đây) |
| 5 | Session | Mở, giữ, đóng phiên làm việc | Phiên giữa client và server |
| 4 | Transport | Chia nhỏ, vận chuyển, kiểm soát luồng | TCP, UDP, số port |
| 3 | Network | Địa chỉ logic và định tuyến | IPv4, IPv6, ICMP, router |
| 2 | Data Link | Đóng frame, địa chỉ MAC, truyền trong một đoạn mạng | Ethernet, Wi-Fi, switch, ARP |
| 1 | Physical | Truyền bit qua môi trường | Cáp đồng, cáp quang, sóng Wi-Fi, hub |

ARP nằm ở ranh giới giữa tầng 2 và 3; tài liệu khác nhau xếp nó khác nhau.

Mẹo nhớ từ dưới lên bằng tiếng Anh: *Please Do Not Throw Sausage Pizza Away*.

**Tầng 7** gần người dùng nhất. Lưu ý, nó không phải bản thân ứng dụng như Chrome, mà là giao thức ứng dụng đó dùng: web dùng HTTP/HTTPS, email dùng SMTP, POP3, IMAP, tên miền dùng DNS.

**Tầng 6** trả lời câu hỏi dữ liệu được biểu diễn thế nào: ảnh là `.png` hay `.jpg`, video là `.mp4` hay `.avi`, chữ dùng bảng mã gì, có nén hay mã hóa không.

**Tầng 5** giữ cho hai bên biết đang ở phiên nào.

Đối chiếu với TCP/IP:

| TCP/IP | OSI |
| --- | --- |
| Application | 5, 6, 7 |
| Transport | 4 |
| Internet | 3 |
| Network Access | 1, 2 |

## Encapsulation: gói lồng trong gói

[![Đóng gói dữ liệu qua từng tầng](/assets/img/diagrams/ccna04-encapsulation.svg)](/assets/img/diagrams/ccna04-encapsulation.svg)

Khi gửi, dữ liệu đi từ tầng trên xuống, mỗi tầng bọc thêm một lớp thông tin, giống thư bỏ vào phong bì, phong bì bỏ vào thùng, thùng dán phiếu vận chuyển.

| Tầng | Tên khối dữ liệu (PDU) | Được thêm vào |
| --- | --- | --- |
| Application | Data | |
| Transport | Segment (TCP) hoặc datagram (UDP) | Port nguồn, port đích |
| Internet | Packet | IP nguồn, IP đích |
| Data Link | Frame | MAC nguồn, MAC đích, và FCS ở cuối để phát hiện lỗi |
| Physical | Bit | Đổi thành tín hiệu |

Bên nhận làm ngược lại, mở từng lớp một. Việc đó gọi là **de-encapsulation**.

## Đời sống của một gói tin: IP và MAC

[![IP giữ nguyên từ đầu đến cuối, MAC đổi ở mỗi chặng](/assets/img/diagrams/ccna04-ip-va-mac.svg)](/assets/img/diagrams/ccna04-ip-va-mac.svg)

PC `192.168.1.2` gửi dữ liệu tới server `172.16.1.10`, giữa đường có một router.

1. PC thấy đích khác mạng, nên quyết định gửi qua default gateway `192.168.1.1`.
2. PC cần MAC của gateway. Nếu chưa có, nó gửi **ARP** hỏi.
3. PC đóng frame: MAC đích là của router, nhưng IP đích vẫn là của server.
4. Router mở frame, đọc IP đích, tra bảng định tuyến, rồi đóng frame **mới** với MAC nguồn là cổng ra của router, MAC đích là của server.
5. Server nhận, mở từng lớp đến tận dữ liệu.

| | Đoạn PC → router | Đoạn router → server |
| --- | --- | --- |
| IP nguồn / đích | PC / server | PC / server |
| MAC nguồn / đích | PC / router (cổng vào) | Router (cổng ra) / server |

Đây là ý quan trọng nhất của buổi: **địa chỉ IP giữ nguyên từ đầu đến cuối, địa chỉ MAC đổi ở mỗi chặng** (khi không có NAT). IP giống địa chỉ ghi trên bưu kiện, còn MAC giống chuyện "chặng này ai đang cầm, giao cho ai".

## Thực hành

**Wireshark:**

1. Chọn card mạng đang dùng rồi bấm Start.
2. Mở Command Prompt, gõ `ping 8.8.8.8`.
3. Lọc `icmp`. Mở một Echo Request và tìm MAC đích, IP đích.
4. So MAC đích với kết quả `arp -a`. Nó là MAC của router nhà bạn, không phải của máy `8.8.8.8`.

**Packet Tracer:** dựng PC, router, server như ví dụ trên, ping trong Simulation Mode và mở tab OSI Model ở từng chặng để thấy MAC thay đổi.

## Kinh nghiệm thực tế

- Đặt display filter trước rồi hãy đọc, nếu không bạn sẽ chìm trong hàng nghìn gói.
- Chuột phải vào một gói, chọn **Follow → TCP Stream** để xem trọn cuộc trao đổi.
- File capture có thể chứa mật khẩu và cookie. Đừng gửi lên diễn đàn khi chưa lọc.

## Tự kiểm tra

1. Router làm việc chủ yếu ở tầng mấy, switch ở tầng mấy?
2. Segment, packet, frame: cái nào chứa cái nào?
3. Gói tin qua ba router. IP đích có đổi không? MAC đích thì sao?
4. Vì sao Export Objects không lấy được ảnh từ một trang HTTPS?

<details markdown="1">
<summary>Đáp án</summary>

1. Router ở tầng 3, switch (Layer 2) ở tầng 2.
2. Frame chứa packet, packet chứa segment.
3. IP đích không đổi (khi không có NAT). MAC đích đổi ở mỗi chặng.
4. Dữ liệu đã được TLS mã hóa.

</details>

## Học thêm

Kênh Jeremy's IT Lab có các video về OSI Model và TCP/IP Suite, lab OSI Model, và bài "The Life of a Packet".

[← Buổi 3](/writeups/ccna-theory/buoi-3-giao-thuc-va-mo-hinh-mang/) · [Buổi 5: Tầng vật lý →](/writeups/ccna-theory/buoi-5-physical-layer/)
