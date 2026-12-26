---
layout: page-toc
title: "Buổi 3: Giao thức và mô hình mạng"
permalink: /writeups/ccna-theory/buoi-3-giao-thuc-va-mo-hinh-mang/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Hai người gặp nhau, một người chỉ nói tiếng Việt, người kia chỉ nói tiếng Nhật. Cả hai đều nói được, đều nghe được, mà vẫn không hiểu nhau. Máy tính cũng vậy: cắm dây xong chưa đủ, hai bên còn phải theo cùng một bộ luật. Bộ luật đó gọi là **giao thức**, và buổi này nói về chúng.

Học xong, bạn sẽ:

- Ôn lại được cách vào thiết bị, chuyển chế độ lệnh và lưu cấu hình.
- Hiểu vai trò của IP, subnet mask và default gateway.
- Phân biệt được port và interface.
- Biết giao thức quy định những gì, và vì sao người ta chia việc truyền tin thành các tầng.

Nguồn bài giảng: [video Buổi 3 trên YouTube](https://www.youtube.com/watch?v=e-KLYN1UD1U).

## Ôn nhanh Cisco IOS

Cisco IOS là hệ điều hành trên router và switch, bạn làm việc với nó chủ yếu qua CLI. Switch mới mua về thường chưa có giao diện web như thiết bị dân dụng, nên bạn cắm cáp console, mở terminal rồi đặt các thông số đầu tiên: hostname, mật khẩu, IP quản trị.

| Chế độ | Dấu nhắc | Mục đích | Lệnh vào |
| --- | --- | --- | --- |
| User EXEC | `Router>` | Xem cơ bản | Mặc định |
| Privileged EXEC | `Router#` | Xem đầy đủ, quản trị | `enable` |
| Global Configuration | `Router(config)#` | Cấu hình chung | `configure terminal` |
| Line Configuration | `Router(config-line)#` | Console, VTY | `line console 0` |
| Interface Configuration | `Router(config-if)#` | Từng cổng | `interface g0/0` |

Một lệnh gồm command, keyword và argument. Cấu hình xong nhớ lưu:

```text
copy running-config startup-config
```

Lệnh này giống nút Save trong Word: không bấm thì tắt máy là mất. Chi tiết hơn ở [Buổi 2](/writeups/ccna-theory/buoi-2-cisco-ios/).

## IPv4, subnet mask và default gateway

**Địa chỉ IPv4** dài 32 bit, viết thành bốn số thập phân từ 0 đến 255, ví dụ `192.168.1.2`.

**Subnet mask** cũng dài 32 bit, cho biết phần nào là mạng (network), phần nào là máy (host). Bit 1 đánh dấu phần mạng, bit 0 đánh dấu phần máy. `255.255.255.0` viết gọn là `/24`.

**Default gateway** là địa chỉ của router trong cùng mạng. PC0 có IP `192.168.1.2/24` muốn ra khỏi mạng `192.168.1.0/24` thì gửi gói tin cho gateway, ví dụ `192.168.1.1`.

Trước khi gửi, máy lấy IP đích so với mask của mình. Cùng mạng thì gửi thẳng, khác mạng thì đưa cho gateway.

## Port và interface

Hai từ này hay bị dùng lẫn.

| | Port | Interface |
| --- | --- | --- |
| Là gì | Lỗ cắm dây trên thiết bị | Đối tượng để cấu hình, truyền dữ liệu |
| Vật lý hay logic | Vật lý | Cả hai |
| Ví dụ | Lỗ FastEthernet0/1 trên vỏ switch | `interface fa0/1`, `interface vlan 1`, sub-interface `g0/0.10` |

Mọi port khi vào cấu hình đều là interface, nhưng interface logic như `vlan 1` không có lỗ cắm nào cả. Lưu ý thêm: ở tầng Transport, "port" còn có nghĩa hoàn toàn khác là số cổng của ứng dụng (ví dụ HTTP dùng port 80).

## Giao thức quy định những gì?

Khi bạn mở một trang web, trình duyệt và web server phải thống nhất với nhau về rất nhiều thứ. So với chuyện nói chuyện giữa người với người:

| Quy tắc | Ngoài đời | Trong mạng |
| --- | --- | --- |
| Mã hóa (encoding) | Nói bằng tiếng, hay viết bằng chữ | Đổi bit thành tín hiệu điện, ánh sáng, sóng vô tuyến |
| Định dạng và đóng gói | Thư phải ghi người gửi, người nhận đúng chỗ | Mỗi giao thức có header với các trường cố định |
| Kích thước | Câu dài quá thì ngắt ra | Dữ liệu lớn bị chia nhỏ. Khung Ethernet chuẩn dài 64 đến 1518 byte |
| Thời gian | Nói quá nhanh thì không kịp nghe, hỏi mãi không trả lời thì bỏ đi | Flow control, response timeout, phương thức truy cập đường truyền |
| Kiểu gửi | Nói với một người, một nhóm, hay cả phòng | Unicast, multicast, broadcast (IPv6 không có broadcast) |

Ngoài ra còn các giao thức cần phối hợp. Lướt web là HTTP hoặc HTTPS chạy trên TCP (hoặc QUIC chạy trên UDP), TCP chạy trên IP, IP chạy trên Ethernet hoặc Wi-Fi.

## Vì sao chia thành tầng?

[![Đối chiếu mô hình OSI với mô hình TCP/IP](/assets/img/diagrams/ccna03-osi-tcpip.svg)](/assets/img/diagrams/ccna03-osi-tcpip.svg)

Gửi một kiện hàng đi xa qua nhiều công đoạn: người bán gói hàng, bưu cục phân loại, xe tải chở đi. Người lái xe không cần biết trong hộp có gì. Mạng cũng chia việc như thế, mỗi tầng lo một phần và chỉ cần làm đúng giao diện với tầng trên, tầng dưới.

Lợi ích:

- Đổi cáp đồng sang Wi-Fi mà trình duyệt không phải sửa gì.
- Thiết bị của nhiều hãng làm việc được với nhau.
- Khi có lỗi, khoanh vùng được theo từng tầng.
- Dễ học hơn là nhớ một khối khổng lồ.

Có hai mô hình bạn cần biết:

| OSI (7 tầng) | TCP/IP (4 tầng) | Ví dụ |
| --- | --- | --- |
| 7 Application | Application | HTTP, DNS, DHCP, SMTP |
| 6 Presentation | Application | Mã hóa, nén, định dạng |
| 5 Session | Application | Quản lý phiên |
| 4 Transport | Transport | TCP, UDP |
| 3 Network | Internet | IPv4, IPv6, ICMP |
| 2 Data Link | Network Access | Ethernet, Wi-Fi |
| 1 Physical | Network Access | Cáp, sóng, tín hiệu |

**TCP/IP** là bộ giao thức Internet thật sự dùng. **OSI** là mô hình tham chiếu, được dùng làm ngôn ngữ chung khi mô tả và tìm lỗi. Khi ai đó nói "lỗi Layer 2", họ đang đếm theo OSI.

Các chuẩn này không do một hãng đặt ra. IETF ban hành các RFC cho TCP/IP, IEEE lo Ethernet (802.3) và Wi-Fi (802.11), ISO công bố mô hình OSI.

## Một lần mở web, nhìn qua các tầng

Bạn gõ địa chỉ một trang web rồi nhấn Enter. Bên trong máy:

1. **Application** viết yêu cầu: "cho tôi trang chủ". Nó không biết máy bạn dùng Wi-Fi hay dây.
2. **Transport** ghi số port, để câu trả lời quay về đúng trình duyệt chứ không lạc sang ứng dụng nhạc.
3. **Internet** ghi IP nguồn và đích, để các router biết đường.
4. **Network Access** ghi MAC của chặng kế tiếp rồi đẩy tín hiệu ra ngoài.

Router giữa đường chỉ mở đến lớp IP, xem địa chỉ rồi gửi tiếp. Nó không cần đọc yêu cầu bên trong. Vì mỗi nơi chỉ xử lý phần của mình, người ta có thể đổi sang chuẩn Wi-Fi mới mà không ai phải viết lại website.

## Thực hành

1. Trong Packet Tracer, dựng hai PC nối qua một switch, đặt IP `192.168.1.2/24` và `192.168.1.3/24`.
2. Trên switch, đặt hostname, mật khẩu console, rồi lưu cấu hình.
3. Chuyển sang Simulation Mode, ping từ PC này sang PC kia.
4. Bấm vào gói tin ICMP, mở tab **OSI Model** để xem mỗi tầng đã làm gì.

Bạn sẽ thấy ở switch chỉ có tầng 1 và 2 sáng lên, còn ở PC thì lên tới tầng 3. Nếu trước ICMP có gói ARP, đó là máy đang hỏi địa chỉ MAC của máy kia.

## Kinh nghiệm thực tế

- Khi báo lỗi cho người khác, nói rõ tầng: "link up nhưng không ping được gateway" hữu ích hơn nhiều so với "mạng hỏng".
- Trước khi nghi giao thức, kiểm tra IP, mask, gateway. Phần lớn lỗi trong lab nằm ở ba ô đó.

## Tự kiểm tra

1. `/24` tương ứng subnet mask nào?
2. `interface vlan 1` là port hay chỉ là interface?
3. Đổi từ mạng dây sang Wi-Fi có phải viết lại trình duyệt không? Vì sao?
4. Kể tên bốn tầng của mô hình TCP/IP.

<details markdown="1">
<summary>Đáp án</summary>

1. `255.255.255.0`.
2. Chỉ là interface logic, không có lỗ cắm.
3. Không. Thay đổi nằm ở tầng Network Access, tầng Application không bị ảnh hưởng.
4. Application, Transport, Internet, Network Access.

</details>

## Thuật ngữ trong bài

| Thuật ngữ | Nghĩa |
| --- | --- |
| Protocol | Bộ quy tắc truyền, nhận, định dạng, kiểm tra và xử lý dữ liệu |
| Communication model | Mô hình mô tả dữ liệu đi qua các tầng thế nào |
| Unicast / multicast / broadcast | Gửi cho một / một nhóm / tất cả |
| Header | Phần thông tin điều khiển gắn trước dữ liệu |

[← Buổi 2](/writeups/ccna-theory/buoi-2-cisco-ios/) · [Buổi 4: Wireshark và mô hình OSI →](/writeups/ccna-theory/buoi-4-wireshark-osi/)
