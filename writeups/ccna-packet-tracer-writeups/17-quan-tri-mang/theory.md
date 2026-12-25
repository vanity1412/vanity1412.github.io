---
layout: page-toc
title: "CCNA 17 - Lý thuyết tổng hợp Quản trị mạng"
permalink: /writeups/ccna-packet-tracer-writeups/17-quan-tri-mang/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab quản trị mạng.

## 1. CDP Và LLDP

Cả hai giúp thiết bị biết hàng xóm cắm trực tiếp là ai, ở cổng nào. Dùng để vẽ lại sơ đồ khi không có tài liệu.

| | CDP | LLDP |
| --- | --- | --- |
| Của ai | Cisco | IEEE 802.1AB |
| Bật sẵn trên Cisco | Thường có | Thường không |
| Bật toàn cục | `cdp run` | `lldp run` |
| Trên cổng | `cdp enable` | `lldp transmit`, `lldp receive` |
| Xem | `show cdp neighbors detail` | `show lldp neighbors detail` |

Tắt ở cổng nối ra ngoài vì chúng lộ model và phiên bản IOS.

## 2. NTP

Đồng bộ đồng hồ để log giữa các thiết bị khớp nhau. Stratum càng nhỏ càng gần nguồn chuẩn.

```text
ntp server 209.165.200.225
show ntp status
show ntp associations
```

## 3. Sao Lưu Và Nâng Cấp Qua TFTP

```text
copy running-config tftp:
copy tftp: flash:
boot system flash <tên file IOS>
show flash:
```

Trước khi chép image mới, kiểm tra flash còn đủ chỗ. TFTP không có xác thực, chỉ dùng trong mạng tin cậy.

## 4. Thứ Tự Khởi Động

1. Tự kiểm tra phần cứng (POST) và chạy bootstrap trong ROM.
2. Tìm IOS: theo lệnh `boot system` ghi trong `startup-config`, không có thì lấy image đầu tiên trong flash.
3. Nạp IOS xong mới áp dụng `startup-config` từ NVRAM.

## 5. NTP Server

```text
ntp master 3
```

Router này phát giờ cho thiết bị khác, số sau lệnh là stratum. Client vẫn dùng `ntp server <IP>`.

## 6. Syslog

Bản tin có dạng `%FACILITY-SEVERITY-MNEMONIC: nội dung`, ví dụ `%LINK-5-CHANGED`.

| Mức | Tên |
| --- | --- |
| 0 | Emergency |
| 1 | Alert |
| 2 | Critical |
| 3 | Error |
| 4 | Warning |
| 5 | Notification |
| 6 | Informational |
| 7 | Debugging |

Số càng nhỏ càng nghiêm trọng. `logging trap 4` gửi các mức từ 0 đến 4. Facility mặc định của thiết bị Cisco khi gửi đi là `local7`.

```text
service timestamps log datetime msec
logging host 192.168.1.20
logging trap warnings
show logging
```

## 7. SNMP

**Manager** thu thập, **agent** chạy trên thiết bị, **MIB** là cây biến được đánh số bằng **OID**. Manager dùng `get` và `set` (UDP 161), agent chủ động gửi `trap` hoặc `inform` (UDP 162). `inform` có xác nhận. SNMPv2c dùng community string gửi rõ, SNMPv3 có xác thực và mã hóa.

```text
snmp-server community <chuỗi> ro
snmp-server host 192.168.1.20 version 2c <chuỗi>
```

## 8. QoS

| Bước | Ý nghĩa |
| --- | --- |
| Classification | Phân loại traffic |
| Marking | Đánh dấu: CoS ở lớp 2, DSCP ở lớp 3 |
| Queuing | Xếp hàng ưu tiên, LLQ cho thoại |
| Congestion avoidance | Bỏ sớm một số gói trước khi hàng đầy (WRED) |
| Policing | Vượt tốc độ thì bỏ hoặc đánh dấu lại |
| Shaping | Vượt tốc độ thì giữ lại trong buffer, gửi sau |

Mỗi router, switch tự xử lý gói theo dấu đã đánh, gọi là per-hop behavior (PHB). Thoại thường đánh `EF`.

## 9. Truyền File

| Giao thức | Xác thực | Mã hóa |
| --- | --- | --- |
| TFTP (UDP 69) | Không | Không |
| FTP (TCP 20, 21) | Có | Không |
| SFTP, SCP (qua SSH, TCP 22) | Có | Có |

```text
ip scp server enable
copy scp: flash:
```

SCP server trên router cần SSH đã cấu hình và tài khoản đủ quyền.

## 10. Tham Khảo

- Đề bài Packet Tracer 10.1 đến 10.8 của Cisco Networking Academy.
- [RFC 5905 - Network Time Protocol Version 4](https://www.rfc-editor.org/rfc/rfc5905)
