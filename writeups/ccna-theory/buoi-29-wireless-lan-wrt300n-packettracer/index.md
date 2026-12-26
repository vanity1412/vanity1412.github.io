---
layout: page-toc
title: "Buổi 29: Wireless LAN với WRT300N trên Packet Tracer"
permalink: /writeups/ccna-theory/buoi-29-wireless-lan-wrt300n-packettracer/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Cùng một chiếc WRT300N, cắm dây vào cổng này thì nó chỉ là "ăng-ten" cho mạng có sẵn, cắm vào cổng kia thì nó dựng hẳn một mạng riêng nằm sau NAT. Buổi này làm cả hai để thấy khác nhau chỗ nào.

Học xong, bạn sẽ:

- Cho laptop vào Wi-Fi trong Packet Tracer.
- Cấu hình WRT300N làm access point, rồi làm wireless router.
- Bật WPA2 và xử lý lỗi nhận sai IP.

Lý thuyết nền ở [Buổi 28](/writeups/ccna-theory/buoi-28-l2-mitigation-wireless-lan/).

## Chuẩn bị: gắn card Wi-Fi

Laptop, PC trong Packet Tracer mặc định chỉ có cổng dây.

1. Bấm vào máy, mở tab **Physical**.
2. **Tắt nguồn**.
3. Kéo module Ethernet ra khỏi khe (kéo vào khung danh sách module).
4. Gắn module wireless (`WPC300N` cho laptop, `WMP300N` cho PC).
5. Bật nguồn.

## Kịch bản 1: WRT300N làm access point

Laptop Wi-Fi và PC dây ở **chung một mạng**, server thật cấp DHCP cho tất cả.

```text
Server 192.168.1.10 ── Switch 2960 ──(cổng LAN)── WRT300N ~~~ Laptop
                          │
                          PC
```

| Việc | Lý do | Dễ sai |
| --- | --- | --- |
| Nối switch vào cổng **Ethernet (LAN)** của WRT300N | Để cùng mạng tầng 2 | Cắm nhầm cổng Internet |
| **Tắt** DHCP trên WRT300N | Tránh hai server cùng cấp | Laptop nhận `192.168.0.x` là còn bật |
| Cấu hình DHCP trên server | Một nơi cấp cho cả dây lẫn Wi-Fi | Quên bật Service |
| Xin lại IP trên client | Cập nhật địa chỉ | `ipconfig /renew` |

Trên server: đặt IP `192.168.1.10/24`, **Services → DHCP → On**, pool cho `192.168.1.0/24`, start IP ví dụ `192.168.1.100`.

Nên đổi IP LAN của WRT300N thành một địa chỉ trong dải, ví dụ `192.168.1.2`, để còn vào trang cấu hình sau này.

### Hai DHCP server thì hỏng kiểu gì?

Quên tắt DHCP trên WRT300N, và mạng trở nên lúc được lúc không. Client phát Discover, cả server thật lẫn WRT300N đều trả lời, và client thường nhận lời mời đến trước. Hôm nay laptop nhận `192.168.1.100` và chạy tốt. Lần sau nó nhận `192.168.0.100`, khác mạng với mọi thứ, và không in được.

Lỗi kiểu "khởi động lại thì hết, mai lại bị" rất dễ khiến bạn nghi nhầm máy tính. Nhìn ngay vào dải IP: hai máy cùng phòng mà khác dải thì gần như chắc chắn có hai nơi đang cấp.

## Bật WPA2

Ban đầu mạng để mở, ai trong vùng sóng cũng vào được.

| Bước | Thao tác | Kết quả |
| --- | --- | --- |
| 1 | Bấm WRT300N → **GUI** → tab **Wireless** | Mở cấu hình không dây |
| 2 | Đặt SSID, ví dụ `Cisco` | Laptop thấy tên mạng |
| 3 | **Wireless Security** → WPA2 Personal | Yêu cầu mật khẩu |
| 4 | Nhập passphrase (lab dùng `123456789`), **Save Settings** | Áp dụng |
| 5 | Laptop → **Desktop → PC Wireless → Connect**, chọn SSID, nhập key | Kết nối được |

Passphrase `123456789` chỉ để lab. Mạng thật cần chuỗi dài, khó đoán. Nhớ **kéo xuống bấm Save Settings** ở mỗi trang, không bấm là mất.

## Kịch bản 2: WRT300N làm wireless router

[![WRT300N làm wireless router có NAT và DHCP](/assets/img/diagrams/ccna29-wireless-router.svg)](/assets/img/diagrams/ccna29-wireless-router.svg)

WRT300N định tuyến và NAT, tạo mạng Wi-Fi riêng.

```text
Server ── Switch ──(cổng Internet)── WRT300N ~~~ Laptop
192.168.1.0/24                        192.168.0.0/24
```

1. Chuyển dây từ switch sang cổng **Internet** của WRT300N.
2. **Setup → Internet Connection Type**: DHCP (hoặc Static).
3. **Network Setup**: IP LAN `192.168.0.1`, khác dải với mạng ngoài.
4. **Bật** DHCP Server, Save Settings.
5. Trên laptop `ipconfig /renew`, nhận `192.168.0.x`.

| | Chế độ AP | Chế độ router/NAT |
| --- | --- | --- |
| Cổng nối ra ngoài | LAN | Internet |
| DHCP trên WRT300N | Tắt | Bật |
| Quan hệ | Cùng một subnet | Hai mạng khác nhau |
| Ping từ Wi-Fi ra ngoài | Được | Được nhờ NAT |
| Ping từ ngoài vào laptop | Được | Không, địa chỉ trong bị ẩn |

### Vì sao từ ngoài không ping được vào laptop?

Laptop gửi ra thì WRT300N ghi lại: "gói này của `192.168.0.100`", đổi địa chỉ nguồn thành địa chỉ cổng Internet, rồi gửi. Câu trả lời về tới, nó tra sổ và giao đúng người.

Gói tự ý đến từ ngoài thì trong sổ không có dòng nào. WRT300N không biết giao cho ai nên bỏ. Muốn cho người ngoài vào một dịch vụ bên trong, bạn phải ghi sẵn một dòng vào sổ, gọi là **port forwarding**. Phần này học kỹ ở [Buổi 36](/writeups/ccna-theory/buoi-36-nat-ipv4-static-dynamic-pat/).

Tác dụng phụ là người lạ khó chạm tới máy bên trong. Nhưng đừng coi NAT là firewall: nó không ngăn được máy bên trong tự tải mã độc về.

## Bảng thao tác

| Mục tiêu | Thao tác |
| --- | --- |
| Xem IP | `ipconfig` |
| Xin lại IP | `ipconfig /release`, `ipconfig /renew` (có dấu cách trước `/`) |
| Kết nối Wi-Fi | Desktop → PC Wireless → Connect |
| Tắt/bật DHCP trên WRT | GUI → Setup → DHCP Server → Save Settings |
| Cấu hình WPA2 | GUI → Wireless → Wireless Security |

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Không thấy SSID | Chưa gắn card wireless, hoặc tắt SSID broadcast |
| Thấy SSID mà không kết nối được | Sai passphrase, hoặc hai bên chọn khác kiểu bảo mật |
| Kết nối rồi mà không có IP | DHCP tắt ở cả hai nơi, hoặc client đang đặt IP tĩnh |
| IP `192.168.0.x` trong chế độ AP | DHCP của WRT300N còn bật |
| Ping ra ngoài không được ở chế độ router | Cắm nhầm cổng, cổng Internet chưa có IP |

## Kinh nghiệm thực tế

- Router Wi-Fi nhà bạn đang chạy đúng kịch bản 2. Nối thêm một router để mở rộng sóng thì dùng kịch bản 1, không thì thành hai lớp NAT.
- Đổi mật khẩu quản trị mặc định của router ngay, nó khác mật khẩu Wi-Fi.
- Đổi cấu hình xong mà client vẫn giữ địa chỉ cũ: release và renew trước khi nghi cấu hình sai.

## Tự kiểm tra

1. Muốn laptop và PC dây cùng subnet, cắm switch vào cổng nào của WRT300N?
2. Vì sao phải tắt DHCP ở chế độ AP?
3. PC ngoài có ping được laptop sau NAT không?

<details markdown="1">
<summary>Đáp án</summary>

1. Cổng Ethernet (LAN).
2. Tránh hai DHCP server phát hai dải khác nhau.
3. Mặc định không.

</details>

[← Buổi 28](/writeups/ccna-theory/buoi-28-l2-mitigation-wireless-lan/) · [Buổi 31: Static route →](/writeups/ccna-theory/buoi-31-routing-static-route-ipv4-ipv6/)
