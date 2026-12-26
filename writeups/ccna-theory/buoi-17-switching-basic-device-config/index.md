---
layout: page-toc
title: "Buổi 17: Cấu hình cơ bản cho switch"
permalink: /writeups/ccna-theory/buoi-17-switching-basic-device-config/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Từ buổi này bắt đầu kỳ 2: **Switching, Routing và Wireless**. Nhân vật đầu tiên là con switch trong tủ mạng. Cắm điện nó làm gì, đèn nhấp nháy nói lên điều gì, và làm sao quản trị nó mà không phải ôm laptop đến tận nơi?

Học xong, bạn sẽ:

- Kể được chuỗi khởi động của switch Cisco.
- Đọc được đèn LED và biết PoE là gì.
- Đặt management VLAN, truy cập từ xa bằng SSH.
- Chỉnh duplex, speed, Auto-MDIX và dùng DHCP relay.

Nguồn bài giảng: [video Buổi 17 trên YouTube](https://www.youtube.com/watch?v=JjLPMA3W97E).

## Kỳ 2 học gì?

| Mảng | Trọng tâm | Để làm gì |
| --- | --- | --- |
| Switching | Switch, VLAN, cổng, quản trị từ xa | Xây LAN cho phòng máy, văn phòng |
| Routing | Định tuyến, giai đoạn đầu là tĩnh | Cho các subnet nói chuyện với nhau |
| Wireless | Access point, SSID, sự cố Wi-Fi | Phủ sóng lớp học, tòa nhà |

## Switch khởi động thế nào?

1. **POST** (Power-On Self-Test), nằm trong ROM, kiểm tra CPU, RAM, flash.
2. **Boot loader**, chương trình nhỏ trong ROM, khởi tạo phần cứng và hệ thống file flash.
3. Tìm và nạp **IOS** (thường nằm trong flash) vào RAM.
4. IOS nạp **startup-config**. Trên switch, file này lưu trong flash với tên `config.text`. Không có file thì switch chạy cấu hình mặc định.

Chỉ định file IOS để khởi động bằng `boot system`, và xem bằng `show boot`. Khi IOS hỏng hoặc mất mật khẩu, giữ nút **Mode** lúc cấp nguồn để vào boot loader.

## Đèn LED

| Đèn | Cho biết |
| --- | --- |
| SYST | Có nguồn và hệ thống ổn chưa (xanh là tốt, hổ phách là lỗi) |
| STAT | Trạng thái từng cổng: link, có traffic, bị chặn |
| DUPLX | Cổng chạy full hay half duplex |
| SPEED | 10, 100 hay 1000 Mbps |
| PoE | Cổng đang cấp nguồn |

Nút Mode đổi ý nghĩa của đèn trên cổng giữa STAT, DUPLX, SPEED, PoE. Màu và cách nháy khác nhau theo dòng máy, hãy xem tài liệu đúng model.

**PoE** (Power over Ethernet) cấp điện qua chính sợi cáp mạng cho access point, IP phone, camera, khỏi phải kéo thêm ổ điện.

## Management VLAN và SVI

[![Management VLAN, SVI và default gateway của switch](/assets/img/diagrams/ccna17-svi.svg)](/assets/img/diagrams/ccna17-svi.svg)

| Khái niệm | Vai trò | Lưu ý |
| --- | --- | --- |
| Console | Cấu hình trực tiếp | Không cần IP |
| VLAN 1 | VLAN mặc định, mọi cổng nằm sẵn ở đây | Không nên dùng để quản trị ngoài đời |
| Management VLAN | VLAN riêng cho quản trị | Ví dụ VLAN 99 |
| SVI (`interface vlan`) | Interface logic để gắn IP cho switch | |

```text
configure terminal
vlan 99
 name MANAGEMENT
interface vlan 99
 ip address 192.168.99.2 255.255.255.0
 no shutdown
interface fa0/1
 switchport mode access
 switchport access vlan 99
exit
ip default-gateway 192.168.99.1
```

SVI chỉ `up/up` khi VLAN đó **tồn tại** và có ít nhất một cổng trong VLAN đang hoạt động (hoặc trunk cho VLAN đó đi qua).

### Switch cần IP và gateway để làm gì?

Câu này gây nhầm nhiều. Switch layer 2 chuyển frame theo MAC, **không cần IP** để làm việc đó. Tháo sạch IP ra, máy trong LAN vẫn nói chuyện bình thường.

IP là để *bạn* nói chuyện với switch: SSH vào, ping thử, nhận log. Khi trả lời SSH, switch cư xử như một PC. Nó cũng cần gateway nếu bạn ngồi ở mạng khác. Vì vậy có một triệu chứng rất đặc trưng: SSH từ máy cùng VLAN 99 thì được, từ phòng khác thì không, mà mạng của mọi người vẫn chạy tốt. Hãy nghĩ ngay tới `ip default-gateway`.

## Quản trị từ xa: SSH thay Telnet

Telnet gửi mật khẩu dạng chữ, SSH mã hóa.

```text
hostname S1
ip domain-name lab.local
username admin secret Lab-Admin-2026
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
line vty 0 15
 login local
 transport input ssh
```

Kiểm tra: `show ip ssh`, rồi từ PC gõ `ssh -l admin 192.168.99.2`. Giải thích đầy đủ ở [Buổi 8](/writeups/ccna-theory/buoi-8-switch-mac-arp-ssh/).

## Duplex, speed, Auto-MDIX

```text
interface fa0/1
 duplex auto
 speed auto
 mdix auto
```

Mặc định là `auto`, và thường nên để vậy. Cần đặt tay thì gõ `speed 100` rồi `duplex full`, và làm giống nhau ở **cả hai đầu**. Đặt tay một đầu mà đầu kia auto dễ gây **lệch duplex**: link vẫn lên nhưng rất chậm. **Auto-MDIX** cho cổng tự đổi chiều phát và thu, nên cáp thẳng hay chéo đều chạy. Trên switch Cisco, muốn Auto-MDIX hoạt động thì `speed` và `duplex` phải để `auto`.

## DHCP relay: `ip helper-address`

DHCP Discover là broadcast, router không chuyển broadcast. Vì vậy máy ở `172.16.1.0/24` không tự xin được địa chỉ từ DHCP server ở `192.168.1.0/24`. Giải pháp là cấu hình trên **cổng router phía client**:

```text
interface g0/1
 ip helper-address 192.168.1.254
```

`192.168.1.254` là DHCP server. Router nhận broadcast, gói thành unicast, gửi tới server, kèm địa chỉ cổng nhận để server biết cấp địa chỉ từ pool nào. Server cũng phải có đường về mạng `172.16.1.0/24`. Chi tiết ở [Buổi 23](/writeups/ccna-theory/buoi-23-dhcpv4-router-pool-relay/).

## Lệnh kiểm tra

| Lệnh | Cho biết |
| --- | --- |
| `show version` | IOS, uptime, model |
| `show boot` | File khởi động |
| `show interfaces status` | Cổng nào lên, VLAN, duplex, speed |
| `show ip interface brief` | IP và trạng thái |
| `show interfaces fa0/1` | Lỗi CRC, collision |

## Kinh nghiệm thực tế

- Đặt mô tả cho cổng (`description PC-KeToan-01`). Sáu tháng sau bạn sẽ cảm ơn mình.
- Trước khi cấp nguồn thiết bị PoE, cộng tổng công suất với ngân sách PoE của switch (`show power inline`).
- Đổi IP quản trị qua chính đường SSH đang dùng là tự cắt chân mình. Làm qua console, hoặc hẹn `reload in` phòng hờ.

## Tự kiểm tra

1. Startup-config của switch nằm ở đâu, tên gì?
2. `ip helper-address` đặt trên cổng phía client hay phía server?
3. SVI `vlan 99` báo `down`. Kể hai nguyên nhân.

<details markdown="1">
<summary>Đáp án</summary>

1. Trong flash, file `config.text`.
2. Phía client.
3. Chưa tạo VLAN 99; không có cổng hay trunk nào của VLAN 99 đang hoạt động; hoặc chưa `no shutdown`.

</details>

[← Buổi 16](/writeups/ccna-theory/buoi-16-dns-network-security-small-network/) · [Buổi 18: VLAN và trunk →](/writeups/ccna-theory/buoi-18-switching-vlan-trunk/)
