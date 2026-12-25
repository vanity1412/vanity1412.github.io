---
layout: page-toc
title: "CCNA 06 - Lý thuyết tổng hợp VLAN, Trunk và DTP"
permalink: /writeups/ccna-packet-tracer-writeups/06-vlan-trunk-dtp/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab VLAN.

## 1. VLAN

Chia một switch thành nhiều broadcast domain. Máy khác VLAN muốn nói chuyện phải qua thiết bị lớp 3.

```text
vlan 10
 name Faculty
interface f0/11
 switchport mode access
 switchport access vlan 10
```

Xóa VLAN không trả cổng về VLAN 1, phải gán lại.

## 2. Trunk 802.1Q

Chở nhiều VLAN trên một link bằng cách gắn tag. Native VLAN không gắn tag, hai đầu phải giống nhau.

```text
interface g0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
```

## 3. DTP

| Hai đầu | Kết quả |
| --- | --- |
| trunk và auto, hoặc desirable | Thành trunk |
| desirable và auto | Thành trunk |
| auto và auto | Vẫn access |

`switchport nonegotiate` tắt DTP.

## 4. Kiểm Tra

| Lệnh | Cho biết |
| --- | --- |
| `show vlan brief` | VLAN và cổng access |
| `show interfaces trunk` | Trunk, native, VLAN được phép |
| `show interfaces f0/1 switchport` | Mode cấu hình và mode đang chạy |

## 5. Switch Hoạt Động Thế Nào

1. **Học:** ghi MAC nguồn và cổng nhận vào bảng MAC.
2. **Chuyển:** biết MAC đích thì gửi đúng một cổng.
3. **Flood:** broadcast, hoặc unicast chưa biết đích, thì gửi ra mọi cổng cùng VLAN trừ cổng vào.
4. **Hết hạn:** mục không còn thấy traffic bị xóa sau 300 giây.

Xem bằng `show mac address-table`.

## 6. Voice VLAN Và Thiết Bị Ở Biên

VLAN mặc định là 1, dải thường là 1 đến 1005. Cổng nối điện thoại IP kèm PC dùng hai VLAN:

```text
interface f0/5
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 150
```

| Thiết bị cắm vào | Cổng switch |
| --- | --- |
| PC, máy in, IoT | Access |
| AP ở local mode | Access |
| AP FlexConnect hoặc standalone nhiều SSID | Trunk |
| Máy chủ ảo hóa | Thường là trunk, nhiều link thì gộp LACP |

## 7. Tham Khảo

- Đề bài Packet Tracer 3.x của Cisco Networking Academy.
