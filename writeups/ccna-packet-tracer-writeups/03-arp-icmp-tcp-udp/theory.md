---
layout: page-toc
title: "CCNA 03 - Lý thuyết tổng hợp ARP, ICMP, TCP và UDP"
permalink: /writeups/ccna-packet-tracer-writeups/03-arp-icmp-tcp-udp/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab ARP, ICMP, TCP và UDP.

## 1. ARP

Tìm MAC ứng với một IP trong cùng mạng. Request là broadcast, reply là unicast. Đích ở mạng khác thì máy hỏi MAC của **default gateway**.

```text
arp -a
show ip arp
```

Ping đầu tiên hay mất một gói vì đang chờ ARP.

## 2. ICMP

`ping` dùng echo request và reply. `tracert` tăng dần TTL để từng router trả lời.

| Thông báo | Nghĩa |
| --- | --- |
| Request timed out | Không có gói trả về |
| Destination host unreachable | Một thiết bị trên đường báo không chuyển tiếp được |

## 3. TCP Và UDP

| | TCP | UDP |
| --- | --- | --- |
| Kết nối | Bắt tay ba bước SYN, SYN-ACK, ACK | Không |
| Đảm bảo | Đánh số, xác nhận, gửi lại | Không |
| Dùng cho | HTTP, FTP, SMTP, SSH, DNS (khi chuyển zone hoặc trả lời lớn) | DNS (truy vấn thường), DHCP, TFTP |

Port nguồn do máy trạm chọn ngẫu nhiên, port đích cho biết dịch vụ: `80` HTTP, `443` HTTPS, `20` và `21` FTP, `22` SSH, `23` Telnet, `25` SMTP, `53` DNS, `67`/`68` DHCP, `69` TFTP.

## 4. Xem Thông Số IP Trên Máy Trạm

| Hệ điều hành | Lệnh |
| --- | --- |
| Windows | `ipconfig /all`, `route print`, `nslookup` |
| macOS | `ifconfig`, `netstat -rn`, `scutil --dns` |
| Linux | `ip address`, `ip route`, `resolvectl status` |

## 5. Bản Ghi DNS

| Bản ghi | Trỏ gì |
| --- | --- |
| A | Tên đến IPv4 |
| AAAA | Tên đến IPv6 |
| CNAME | Bí danh đến một tên khác |
| MX | Server nhận mail của miền, số nhỏ được ưu tiên |
| NS | Name server chịu trách nhiệm cho miền |
| PTR | IP ngược về tên |

Ping được IP mà không ping được tên thì lỗi nằm ở DNS. Kiểm tra bằng `nslookup <tên>`.

## 6. Mô Hình OSI Và TCP/IP

| Lớp OSI | Tên | Đơn vị dữ liệu | Ví dụ | Lớp TCP/IP |
| --- | --- | --- | --- | --- |
| 7 | Application | Data | HTTP, DNS, SSH | Application |
| 6 | Presentation | Data | Mã hóa, định dạng | Application |
| 5 | Session | Data | Mở, giữ, đóng phiên | Application |
| 4 | Transport | Segment, datagram | TCP, UDP | Transport |
| 3 | Network | Packet | IP, ICMP, router | Internet |
| 2 | Data link | Frame | Ethernet, MAC, switch | Network access |
| 1 | Physical | Bit | Cáp, tín hiệu, hub | Network access |

Khi gửi, mỗi lớp thêm header của mình (encapsulation). Lớp 2 thêm cả trailer FCS. Qua mỗi router, MAC nguồn và đích thay đổi, còn IP nguồn và đích giữ nguyên (trừ khi có NAT).

## 7. Tham Khảo

- [RFC 826 - Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)
- [RFC 792 - Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)
