---
layout: page-toc
title: "CCNA 12 - Lý thuyết tổng hợp DHCP"
permalink: /writeups/ccna-packet-tracer-writeups/12-dhcp/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab DHCPv4.

## 1. Bốn Bước DORA

| Bước | Ai gửi | Ý nghĩa |
| --- | --- | --- |
| Discover | Client, broadcast | Có server nào không |
| Offer | Server | Đề nghị một địa chỉ |
| Request | Client, broadcast | Xin đúng địa chỉ đó |
| Acknowledge | Server | Xác nhận và cấp thời hạn |

Client dùng UDP port `68`, server dùng `67`.

## 2. Router Làm DHCP Server

```text
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp pool R1-LAN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.20.254
```

Đặt `excluded-address` trước khi tạo pool để không cấp trùng gateway hay server.

## 3. Relay

Router không chuyển broadcast. Nếu server nằm ở mạng khác, đặt trên **cổng LAN phía client**:

```text
interface g0/0
 ip helper-address 10.1.1.2
```

## 4. Router Làm Client

```text
interface g0/1
 ip address dhcp
 no shutdown
```

## 5. Kiểm Tra

| Lệnh | Cho biết |
| --- | --- |
| `show ip dhcp binding` | Địa chỉ đã cấp cho MAC nào |
| `show ip dhcp pool` | Pool còn bao nhiêu địa chỉ |
| `ipconfig /all` trên PC | IP, gateway, DNS, server đã cấp |

PC nhận `169.254.x.x` nghĩa là không có server nào trả lời.

## 6. Thời Hạn Cấp Và Lỗi Hay Gặp

Địa chỉ được **thuê** theo thời hạn (lease). Hết nửa thời hạn client xin gia hạn. Pool trên IOS mặc định cho thuê 1 ngày, đổi bằng `lease <ngày> <giờ> <phút>`.

| Triệu chứng | Kiểm tra |
| --- | --- |
| PC nhận `169.254.x.x` | Cổng LAN, VLAN, `ip helper-address`, pool có đúng subnet không |
| Nhận IP nhưng không ra ngoài được | `default-router` trong pool |
| Ping IP được, tên không được | `dns-server` trong pool |
| Trùng địa chỉ | `show ip dhcp conflict`, khai thêm `excluded-address` |

Relay điền địa chỉ cổng nhận gói (`giaddr`) vào request, server dựa vào đó chọn pool.

## 7. Tham Khảo

- Đề bài Packet Tracer 7.2.10 và 7.4.1 của Cisco Networking Academy.
- [RFC 2131 - Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
