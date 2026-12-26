---
layout: page-toc
title: "Buổi 8: Switch, bảng MAC, ARP và SSH"
permalink: /writeups/ccna-theory/buoi-8-switch-mac-arp-ssh/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Cắm PC vào hub, đèn xanh gần như ngay. Cắm cùng PC đó vào switch, đèn cứ màu cam một lúc lâu mới chịu xanh. Switch chậm hơn hub à? Không, nó đang làm một việc hub không làm: kiểm tra xem cổng này có tạo ra vòng lặp trong mạng không.

Đây là buổi review và giải đáp bài thực hành, gom lại những thứ bạn sẽ dùng liên tục: console, PortFast, bảng MAC, ARP, IP quản trị và SSH.

Học xong, bạn sẽ:

- Giải thích được vì sao đèn cổng switch chuyển xanh chậm và dùng PortFast đúng chỗ.
- Hiểu ARP nối địa chỉ IP với địa chỉ MAC.
- Đặt IP quản trị cho switch và bật SSH.

Nguồn bài giảng: [video Buổi 8 trên YouTube](https://www.youtube.com/watch?v=pcdoiG-n0Co).

## Hai công cụ để học

| Công cụ | Làm được gì | Khi nào dùng |
| --- | --- | --- |
| Cisco Packet Tracer | Giả lập thiết bị Cisco, cấu hình, xem trạng thái cổng và đường đi gói tin | Lab VLAN, routing, SSH, DHCP, ACL |
| Wireshark | Bắt và phân tích gói tin thật | Muốn xem header ARP, ICMP, TCP, DNS hoặc điều tra sự cố |

## Console trước, SSH sau

[![Các bước thiết lập một phiên SSH](/assets/img/diagrams/ccna08-ssh.svg)](/assets/img/diagrams/ccna08-ssh.svg)

Switch vừa lấy từ kho chưa có IP, nên bạn cắm cáp console từ laptop, mở Terminal để đặt hostname, IP quản trị, mật khẩu và bật SSH.

| | Console | SSH / Telnet |
| --- | --- | --- |
| Cần thiết bị có IP | Không | Có |
| Cần ở gần thiết bị | Có | Không |

## Vì sao đèn cam lâu vậy?

Hub chỉ lặp tín hiệu nên chạy ngay, và không biết máy nào ở cổng nào. Switch thì có hệ điều hành, có bảng MAC, và chạy **Spanning Tree Protocol (STP)** để chống vòng lặp. Nếu hai switch bị nối vòng, một broadcast sẽ chạy mãi và nhân lên (**broadcast storm**), mạng tê liệt.

Vì vậy cổng mới cắm phải đi qua các bước:

| Trạng thái | Thời gian mặc định | Đèn |
| --- | --- | --- |
| Listening | 15 giây | Cam |
| Learning (bắt đầu học MAC) | 15 giây | Cam |
| Forwarding (chuyển dữ liệu) | | Xanh |

Khoảng 30 giây. Đủ lâu để một PC xin DHCP không kịp và tự gán địa chỉ `169.254.x.x`.

## PortFast

Cổng chắc chắn chỉ cắm máy tính, máy in thì không thể tạo vòng lặp, nên cho nó bỏ qua hai bước chờ:

```text
configure terminal
interface fa0/1
 switchport mode access
 spanning-tree portfast
```

Hoặc bật cho mọi cổng access, kèm **BPDU Guard** để khóa cổng nếu có ai cắm switch vào:

```text
spanning-tree portfast default
spanning-tree portfast bpduguard default
```

Trên IOS mới, lệnh có thể viết là `spanning-tree portfast edge`. **Đừng** bật PortFast trên cổng nối switch với switch: bạn đang tắt chính lớp bảo vệ chống loop ở đó.

## ARP: biết IP, hỏi MAC

Máy muốn gửi cho `192.168.1.3` thì phải điền MAC đích vào frame, mà nó chỉ biết IP. **ARP** (Address Resolution Protocol) lo việc này:

1. PC tra **ARP cache**. Có sẵn thì dùng luôn.
2. Chưa có: gửi **ARP Request** dạng broadcast: "Ai là `192.168.1.3`?"
3. Mọi máy trong LAN nhận, chỉ máy đúng IP trả **ARP Reply** dạng unicast kèm MAC.
4. PC lưu vào cache rồi gửi frame.

Đích ở mạng khác thì PC hỏi MAC của **default gateway**, không hỏi MAC máy đích.

| | ARP table | MAC address table |
| --- | --- | --- |
| Nằm ở | PC, router, thiết bị có IP | Switch |
| Ánh xạ | IP → MAC | MAC → cổng |
| Lệnh xem | `arp -a`, `show ip arp` | `show mac address-table` |

Chi tiết hơn ở [Buổi 10](/writeups/ccna-theory/buoi-10-phan-giai-dia-chi-arp-ndp/).

## IP quản trị và SSH

Telnet gửi mọi thứ, cả mật khẩu, dưới dạng văn bản rõ (plaintext). SSH mã hóa. Cấu hình đầy đủ cho switch (mật khẩu chỉ để luyện lab):

```text
configure terminal
hostname SW1
ip domain-name lab.local
username admin secret Admin123!
crypto key generate rsa general-keys modulus 2048
ip ssh version 2

interface vlan 1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.1.1

line vty 0 15
 login local
 transport input ssh
end
copy running-config startup-config
```

Cách viết `general-keys modulus 2048` dùng được trong Packet Tracer; nhiều bản IOS thật nhận cả dạng ngắn `crypto key generate rsa modulus 2048`.

Cần đủ cả: hostname khác `Switch`, domain name (hai thứ này để đặt tên cho khóa RSA), tài khoản local, `login local` và `transport input ssh`. Không phải IOS image nào cũng hỗ trợ SSH; image có mã hóa thường có `k9` trong tên.

Kiểm tra và đăng nhập thử:

```text
show ip ssh
show ssh
```

Từ PC: `ssh -l admin 192.168.1.2`.

## Thực hành

1. PC1 nối console và thêm dây mạng vào switch, PC2 nối dây mạng.
2. Cấu hình như trên, đặt IP PC1, PC2 cùng mạng.
3. Ping, rồi xem `arp -a` trên PC và `show mac address-table` trên switch.
4. SSH từ PC2 vào switch. Thử Telnet, nó phải bị từ chối.
5. Bật PortFast cho cổng PC, rút cắm lại và đếm thời gian.

## Gặp lỗi thì xem gì?

| Triệu chứng | Kiểm tra |
| --- | --- |
| `crypto key` không chạy | Chưa đổi hostname hoặc chưa đặt domain name, hoặc image không hỗ trợ |
| SSH bị từ chối | `show ip ssh`, `transport input`, `login local` |
| SSH đúng mật khẩu vẫn không vào | Đã tạo đúng `username` chưa, lệnh trên PC có `-l <user>` chưa |
| Ping IP switch không được | `show ip interface brief`: `vlan 1` phải `up/up` |
| Máy nhận IP `169.254.x.x` | Không xin được DHCP, thử bật PortFast |

## Kinh nghiệm thực tế

- Cấu hình SSH xong hãy mở **phiên thứ hai** để thử trước khi đóng phiên đang dùng. Lỡ sai, bạn vẫn còn đường sửa.
- Thiết bị thật nên dùng VLAN quản trị riêng, không dùng VLAN 1.
- Ping lần đầu mất một gói thường là do đang chờ ARP, không phải lỗi.

## Tự kiểm tra

1. ARP Request gửi kiểu gì, ARP Reply gửi kiểu gì?
2. PC gửi gói ra Internet thì ARP hỏi MAC của ai?
3. Vì sao không bật PortFast trên cổng nối hai switch?

<details markdown="1">
<summary>Đáp án</summary>

1. Request broadcast, reply unicast.
2. Default gateway.
3. Có thể tạo vòng lặp trước khi STP kịp chặn.

</details>

[← Buổi 7](/writeups/ccna-theory/buoi-7-data-link-ethernet-switching-tai-lieu-hoc-tap/) · [Buổi 9: Network layer và routing →](/writeups/ccna-theory/buoi-9-network-layer-routing/)
