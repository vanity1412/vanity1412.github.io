---
layout: page-toc
title: "CCNA 16 - Lý thuyết tổng hợp Bảo mật thiết bị và switch"
permalink: /writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab bảo mật thiết bị và switch.

## 1. Bảo Vệ Đường Quản Trị

- `enable secret` lưu dạng hash, dùng thay cho `enable password`.
- `service password-encryption` chỉ che mật khẩu cho khỏi đọc lướt, không phải mã hóa mạnh.
- SSH thay Telnet: cần hostname, `ip domain-name`, khóa RSA, user local, rồi `transport input ssh` và `login local` trên VTY.
- `login block-for` làm chậm việc dò mật khẩu.

## 2. Port Security

Giới hạn MAC trên cổng access.

| Violation mode | Bỏ gói lạ | Ghi log, đếm | Tắt cổng |
| --- | --- | --- | --- |
| `protect` | Có | Không | Không |
| `restrict` | Có | Có | Không |
| `shutdown` (mặc định) | Có | Có | Có |

Cổng bị tắt do vi phạm rơi vào trạng thái `err-disabled`. Gỡ thiết bị lạ rồi `shutdown`, `no shutdown` để mở lại.

`mac-address sticky` đưa MAC học được vào running-config. Muốn còn sau khi khởi động lại thì phải lưu cấu hình.

## 3. Cổng Không Dùng Và Trunk

- Tắt cổng trống và đưa vào một VLAN không dùng.
- Đặt trunk tĩnh, `switchport nonegotiate`, đổi native VLAN khỏi VLAN 1.

## 4. DHCP Snooping

Chặn DHCP server giả. Chỉ cổng `trusted` (uplink về server thật) được gửi Offer. Cổng còn lại mặc định là untrusted. Giới hạn số gói DHCP trên các cổng này phải cấu hình riêng:

```text
ip dhcp snooping
ip dhcp snooping vlan 10
interface g0/1
 ip dhcp snooping trust
interface f0/1
 ip dhcp snooping limit rate 6
```

## 5. PortFast Và BPDU Guard

PortFast cho cổng nối máy trạm lên ngay. BPDU Guard tắt cổng nếu nó nhận BPDU, tức có người cắm switch vào.

## 6. Kiểm Tra

| Lệnh | Cho biết |
| --- | --- |
| `show port-security interface f0/1` | Trạng thái, số vi phạm |
| `show ip dhcp snooping` | VLAN được bật, cổng tin cậy |
| `show ip ssh` | Phiên bản SSH |
| `show interfaces trunk` | Native VLAN |

## 7. Khái Niệm Bảo Mật

| Từ | Nghĩa |
| --- | --- |
| Vulnerability | Điểm yếu |
| Exploit | Cách khai thác điểm yếu |
| Threat | Khả năng điểm yếu bị khai thác gây hại |
| Mitigation | Biện pháp giảm rủi ro |

Chương trình bảo mật gồm nâng cao nhận thức, đào tạo người dùng và kiểm soát ra vào. Mật khẩu nên dài, không dùng lại, lưu trong trình quản lý. Mạnh hơn mật khẩu là xác thực nhiều yếu tố, chứng chỉ số, sinh trắc.

## 8. AAA

**Authentication** là bạn là ai, **authorization** là được làm gì, **accounting** là đã làm gì.

| | TACACS+ | RADIUS |
| --- | --- | --- |
| Giao thức | TCP 49 | UDP 1812, 1813 |
| Mã hóa | Toàn bộ nội dung | Chỉ mật khẩu |
| Tách ba chữ A | Có | Gộp authentication và authorization |
| Hay dùng cho | Quản trị thiết bị | Người dùng vào mạng, Wi-Fi |

```text
aaa new-model
tacacs server TAC1
 address ipv4 192.168.1.10
 key <khóa>
aaa authentication login default group tacacs+ local
```

Giữ `local` ở cuối để còn đăng nhập được khi server chết.

## 9. VPN IPsec

- **Site-to-site:** hai router hoặc firewall nối hai mạng, máy trạm không cần biết.
- **Remote access:** từng máy chạy phần mềm client nối về công ty.
- **IKE** thương lượng khóa. **ESP** mã hóa và xác thực, **AH** chỉ xác thực.
- **Tunnel mode** bọc cả gói IP gốc, dùng cho site-to-site. **Transport mode** chỉ bảo vệ phần dữ liệu, dùng giữa hai máy hoặc kết hợp với GRE.

## 10. Dynamic ARP Inspection

Chặn ARP giả bằng cách so với bảng của DHCP snooping.

```text
ip arp inspection vlan 10
interface g0/1
 ip arp inspection trust
```

## 11. Storm Control Và RA Guard

Storm control chặn bão broadcast. RA guard chặn máy lạ gửi Router Advertisement giả.

```text
interface f0/1
 storm-control broadcast level 5.00
 storm-control action shutdown

ipv6 nd raguard policy HOSTS
 device-role host
interface f0/2
 ipv6 nd raguard attach-policy HOSTS
```

## 12. Cấu Hình SSH

```text
hostname R1
ip domain-name lab.local
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
username admin secret <mật khẩu>
line vty 0 4
 transport input ssh
 login local
```

Thứ tự quan trọng: phải có hostname (khác `Router`) và domain name trước khi tạo khóa. Kiểm tra bằng `show ip ssh` và `show ssh`. Từ máy khác đăng nhập bằng `ssh -l admin <IP>`.

## 13. Tham Khảo

- Đề bài Packet Tracer 1.3.6, 11.1.10, 11.6.1 và 16.x của Cisco Networking Academy.
