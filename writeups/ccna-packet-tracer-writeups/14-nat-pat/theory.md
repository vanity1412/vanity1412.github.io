---
layout: page-toc
title: "CCNA 14 - Lý thuyết tổng hợp NAT và PAT"
permalink: /writeups/ccna-packet-tracer-writeups/14-nat-pat/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab NAT trong track.

## 1. NAT Làm Gì

NAT đổi địa chỉ IP trong header khi gói đi qua router biên, thường là đổi địa chỉ private (`10/8`, `172.16/12`, `192.168/16`) thành địa chỉ public để ra Internet.

## 2. Bốn Tên Địa Chỉ

| Tên | Là địa chỉ của | Nhìn từ |
| --- | --- | --- |
| Inside local | Máy bên trong | Mạng trong (thường là private) |
| Inside global | Máy bên trong | Mạng ngoài (địa chỉ sau khi dịch) |
| Outside global | Máy bên ngoài | Mạng ngoài |
| Outside local | Máy bên ngoài | Mạng trong |

Mẹo: **inside/outside** là máy đó ở đâu, **local/global** là đang nhìn từ đâu.

## 3. Ba Kiểu NAT

| Kiểu | Ánh xạ | Dùng khi |
| --- | --- | --- |
| Static | Một - một, cố định | Server cần được truy cập từ ngoài vào |
| Dynamic | Một - một, lấy từ pool | Có nhiều IP public. Hết pool thì máy sau không ra được |
| PAT (overload) | Nhiều - một, phân biệt bằng port | Mạng gia đình và văn phòng |

## 4. Cấu Hình

Bước nào cũng cần đánh dấu cổng trong và ngoài:

```text
interface g0/0
 ip nat inside
interface s0/0/0
 ip nat outside
```

Static:

```text
ip nat inside source static 172.16.16.1 64.100.50.1
```

Dynamic (ACL chỉ dùng để **chọn** địa chỉ nào được dịch):

```text
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat pool MYPOOL 209.165.76.196 209.165.76.199 netmask 255.255.255.252
ip nat inside source list 1 pool MYPOOL
```

PAT, dùng pool hoặc IP của cổng ra:

```text
ip nat inside source list 1 pool MYPOOL overload
ip nat inside source list 1 interface s0/0/0 overload
```

## 5. Kiểm Tra

| Lệnh | Cho biết |
| --- | --- |
| `show ip nat translations` | Bảng dịch hiện tại |
| `show ip nat statistics` | Số lần dịch, cổng inside/outside, pool |
| `clear ip nat translation *` | Xóa các mục dynamic |

Bảng dynamic chỉ có dòng khi đã có traffic. Muốn xem thì ping trước.

## 6. Lỗi Hay Gặp

1. Thiếu hoặc đặt ngược `ip nat inside` / `ip nat outside`.
2. ACL chọn thiếu subnet.
3. Pool cạn khi dùng dynamic NAT không overload.
4. Mạng ngoài không có route về dải địa chỉ global.

## 7. Tham Khảo

- Đề bài Packet Tracer 6.2 – 6.8 của Cisco Networking Academy.
- [RFC 3022 - Traditional IP Network Address Translator](https://www.rfc-editor.org/rfc/rfc3022)
