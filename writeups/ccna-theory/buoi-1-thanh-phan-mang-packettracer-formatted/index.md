---
layout: page-toc
title: "Buổi 1: Thành phần mạng và Packet Tracer"
permalink: /writeups/ccna-theory/buoi-1-thanh-phan-mang-packettracer-formatted/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Bạn gửi một tin nhắn từ laptop, vài giây sau máy bên kia nhận được. Ở giữa có những gì? Buổi này trả lời câu đó, rồi cho bạn tự dựng một mạng nhỏ trong Cisco Packet Tracer để nhìn gói tin chạy từ máy này sang máy kia.

Bạn không cần biết gì về mạng từ trước, chỉ cần một máy đã cài Packet Tracer. Học xong, bạn sẽ:

- Kể được bốn thành phần của một mạng.
- Phân biệt được switch, hub và router.
- Hiểu khi nào thiết bị cần Default Gateway.
- Tự dựng được hai mạng nối qua một router và ping thông.

## Một mạng gồm những gì?

Hãy nghĩ đến chuyện gửi thư. Cần có người gửi và người nhận, có bưu cục phân loại thư, có đường để xe chạy, và hai bên phải viết theo cách bên kia đọc được. Mạng máy tính cũng có đủ bốn thứ đó.

| Thành phần | Trong chuyện gửi thư | Trong mạng | Ví dụ |
| --- | --- | --- | --- |
| Thiết bị đầu cuối (end device, host) | Người gửi, người nhận | Nơi dữ liệu bắt đầu hoặc kết thúc | PC, laptop, server, điện thoại, máy in |
| Thiết bị trung gian (intermediary device) | Bưu cục | Chuyển dữ liệu đi đúng hướng | Switch, router, hub, firewall |
| Môi trường truyền (network media) | Đường đi | Nơi tín hiệu chạy qua | Cáp đồng, cáp quang, Wi-Fi, 4G/5G |
| Giao thức (protocol) | Ngôn ngữ và quy cách ghi phong bì | Bộ luật để hai thiết bị hiểu nhau | TCP/IP, HTTP, DNS, ICMP |

Thiếu một trong bốn thì dữ liệu không tới nơi. Hai máy cắm chung một sợi cáp nhưng không dùng chung giao thức vẫn không nói chuyện được với nhau.

## Switch, hub và router khác nhau ở đâu?

[![So sánh hub, switch và router](/assets/img/diagrams/ccna01-hub-switch-router.svg)](/assets/img/diagrams/ccna01-hub-switch-router.svg)

Ba thiết bị này trông khá giống nhau, đều là hộp có nhiều cổng.

**Hub** làm việc đơn giản nhất: nhận tín hiệu ở một cổng rồi phát ra mọi cổng còn lại. Giống như gọi tên một người bằng loa phường, cả xóm đều nghe.

**Switch** nhớ địa chỉ MAC (địa chỉ phần cứng của card mạng) của máy nằm sau từng cổng. Khi đã biết máy đích ở cổng nào, nó chỉ gửi dữ liệu ra cổng đó. Nếu chưa biết, nó tạm gửi ra mọi cổng cho đến khi học được.

**Router** nối các mạng khác nhau lại. Nó nhìn địa chỉ IP đích, tra bảng định tuyến rồi quyết định đẩy gói tin sang mạng nào.

Nói ngắn gọn: switch chuyển dữ liệu bên trong một mạng, router chuyển giữa các mạng. Hub ngày nay gần như không còn dùng, nhưng đặt nó cạnh switch trong lab sẽ giúp bạn thấy rõ switch "khôn" hơn ở chỗ nào.

## Địa chỉ IP và Default Gateway

[![Hai mạng LAN nối với nhau qua router, mỗi mạng có default gateway riêng](/assets/img/diagrams/ccna01-hai-mang.svg)](/assets/img/diagrams/ccna01-hai-mang.svg)

Địa chỉ IP là địa chỉ để thiết bị tìm nhau trong mạng, ví dụ `192.168.1.2`. Đi kèm nó là subnet mask, thứ cho biết phần nào của địa chỉ là "tên mạng". Với mask `255.255.255.0` (viết tắt là `/24`), ba số đầu là tên mạng:

- `192.168.1.2` và `192.168.1.3` cùng mạng `192.168.1.0/24`.
- `192.168.1.2` và `172.16.1.2` khác mạng.

Cùng mạng thì hai máy gửi thẳng cho nhau qua switch. Khác mạng thì máy gửi phải nhờ router, và địa chỉ router mà nó nhờ gọi là **Default Gateway**. Gateway luôn là một địa chỉ nằm cùng mạng với máy, thường chính là cổng router cắm vào mạng đó.

Người mới hay quên một chuyện: máy bên kia cũng cần gateway. Gói tin đi được nhưng câu trả lời không biết đường về thì bạn vẫn thấy ping thất bại.

## Thực hành: dựng hai mạng và cho chúng nói chuyện

Sơ đồ bạn sẽ dựng:

```text
PC0 ─────┐
         ├── Switch ──── Router 2911 ──── Hub ──── PC1
Laptop0 ─┘
      192.168.1.0/24                     172.16.1.0/24
```

### Bước 1: Bật tên cổng

Vào **Options → Preferences**, chọn hiện tên thiết bị (Show Device Name) và luôn hiện nhãn cổng (Always Show Port Labels). Việc này giúp bạn khỏi gõ cấu hình nhầm cổng.

### Bước 2: Kéo thiết bị và nối dây

Kéo vào vùng làm việc một PC0, một Laptop0, một switch 2960, một router 2911, một hub và một PC1. Trong mục **Connections**, chọn **Automatically Choose Connection Type** rồi nối theo sơ đồ.

Rê chuột vào hai sợi dây cắm vào router và ghi lại tên cổng. Phần dưới giả sử phía switch là `GigabitEthernet0/0`, phía hub là `GigabitEthernet0/1`. Nếu của bạn khác, hãy đổi theo.

### Bước 3: Đặt IP cho các máy

Bấm vào từng máy, mở **Desktop → IP Configuration** và điền:

| Máy | IP Address | Subnet Mask | Default Gateway |
| --- | --- | --- | --- |
| PC0 | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| Laptop0 | 192.168.1.3 | 255.255.255.0 | 192.168.1.1 |
| PC1 | 172.16.1.2 | 255.255.255.0 | 172.16.1.1 |

Thử ngay: mở **Desktop → Command Prompt** trên PC0 và gõ `ping 192.168.1.3`. Bạn sẽ thấy các dòng `Reply from 192.168.1.3`. Hai máy cùng mạng nên chưa cần router làm gì.

Giờ thử `ping 172.16.1.2`. Lần này ping thất bại, vì router chưa được cấu hình.

### Bước 4: Cấu hình router

Bấm vào router, mở tab **CLI**. Nếu router hỏi có muốn vào hộp thoại cấu hình ban đầu không, gõ `no` rồi Enter. Sau đó nhập:

```text
enable
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip address 172.16.1.1 255.255.255.0
 no shutdown
end
```

`no shutdown` nghĩa là bật cổng lên. Cổng router mặc định đang tắt, nên quên lệnh này thì cấu hình IP đúng đến đâu cũng không chạy.

Kiểm tra bằng lệnh:

```text
show ip interface brief
```

Hai cổng bạn vừa cấu hình phải có đúng IP, cột Status và Protocol đều là `up`.

### Bước 5: Ping sang mạng bên kia

Quay lại PC0, gõ lại `ping 172.16.1.2`. Lần đầu có thể mất một gói (`Request timed out`) vì các thiết bị còn đang hỏi địa chỉ MAC của nhau. Ping thêm lần nữa, bạn sẽ thấy `Reply from 172.16.1.2`.

### Bước 6: Xem gói tin đi

Chuyển sang **Simulation Mode** ở góc dưới bên phải, ping lại và bấm nút chạy từng bước. Để ý hai chỗ:

- Ở hub, gói tin bị phát ra mọi cổng đang cắm.
- Ở switch, sau khi đã học địa chỉ MAC, gói tin chỉ đi ra đúng cổng cần đến.

Trong sơ đồ này hub chỉ nối router với PC1 nên khác biệt chưa rõ. Cắm thêm một PC2 vào hub rồi chạy lại, bạn sẽ thấy PC2 cũng nhận gói không phải của mình.

## Ping không thông thì xem gì?

Kiểm tra từ dưới lên, dây trước rồi mới đến IP.

| Triệu chứng | Nguyên nhân hay gặp | Cách kiểm tra |
| --- | --- | --- |
| Đèn ở đầu dây màu đỏ | Cổng router đang tắt hoặc dùng sai loại cáp | `show ip interface brief`, rồi thêm `no shutdown` |
| Cùng mạng mà không ping được | Gõ sai IP hoặc subnet mask | Gõ `ipconfig` trên máy |
| Cùng mạng được, khác mạng không được | Thiếu hoặc sai Default Gateway | Xem gateway ở cả hai máy |
| Vẫn không được sang mạng kia | Cổng router đặt nhầm IP | So IP từng cổng với sơ đồ |

Làm xong bạn có thể dùng công cụ **Note** ghi địa chỉ mạng và gateway lên sơ đồ, rồi lưu file lại.

## Kinh nghiệm thực tế

- Đặt tên thiết bị và ghi Note ngay khi dựng sơ đồ. Lúc có mười thiết bị, `Router0`, `Router1` rất dễ nhầm.
- Đèn cổng switch màu cam khoảng 30 giây sau khi cắm là bình thường, chờ xanh rồi hãy ping ([Buổi 8](/writeups/ccna-theory/buoi-8-switch-mac-arp-ssh/) giải thích vì sao).
- Lưu file `.pkt` và chạy `copy running-config startup-config` là hai việc khác nhau. Làm cả hai.

## Tự kiểm tra

Thử trả lời trước khi mở đáp án.

1. PC0 (`192.168.1.2/24`) gửi dữ liệu cho Laptop0 (`192.168.1.3/24`). Có cần router không?
2. Bạn xóa gateway của PC1 rồi ping từ PC0 sang PC1. Chuyện gì xảy ra?
3. Vì sao switch đỡ tốn băng thông hơn hub?

<details markdown="1">
<summary>Đáp án</summary>

1. Không. Hai máy cùng mạng nên gửi thẳng qua switch.
2. Ping thất bại. Gói tin tới được PC1 nhưng PC1 không biết gửi câu trả lời về mạng `192.168.1.0/24` qua đâu.
3. Switch chỉ gửi ra cổng của máy đích khi đã biết địa chỉ MAC, còn hub phát ra mọi cổng.

</details>

Muốn luyện thêm, hãy tự thêm một mạng thứ ba `10.0.0.0/24` vào cổng còn lại của router (`GigabitEthernet0/2`) mà không nhìn lại hướng dẫn.

## Thuật ngữ trong bài

| Thuật ngữ | Nghĩa |
| --- | --- |
| Topology | Sơ đồ các thiết bị và cách chúng nối với nhau |
| CLI | Giao diện gõ lệnh để cấu hình thiết bị |
| Interface | Cổng kết nối trên thiết bị, có thể là cổng thật hoặc cổng ảo |
| Frame, packet | Tên gọi khối dữ liệu ở lớp 2 (theo MAC) và lớp 3 (theo IP) |
| Default Gateway | Địa chỉ router mà máy gửi gói tin tới khi đích nằm ở mạng khác |

## Tham khảo

- CCNA 200-301 Official Cert Guide
- Cisco Networking Academy, tài liệu khóa CCNA

[Buổi 2: Cisco IOS →](/writeups/ccna-theory/buoi-2-cisco-ios/)
