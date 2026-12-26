---
layout: page-toc
title: "Buổi 18: Switching, VLAN và trunk"
permalink: /writeups/ccna-theory/buoi-18-switching-vlan-trunk/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Một công ty có phòng kế toán, phòng kỹ thuật và khách ghé thăm, tất cả cắm vào cùng một switch. Máy của khách nhìn thấy máy kế toán, và mỗi broadcast làm phiền cả ba nhóm. Mua ba switch thì tốn. **VLAN** chia một switch thành nhiều mạng riêng.

Học xong, bạn sẽ:

- Mô tả được switch nhận và chuyển frame.
- Phân biệt collision domain và broadcast domain.
- Tạo VLAN, gán access port, cấu hình trunk.

Nguồn bài giảng: [video Buổi 18 trên YouTube](https://www.youtube.com/watch?v=cJ03XmYIMQo).

## Ôn lại: switch chuyển frame

| Khái niệm | Nghĩa |
| --- | --- |
| Ingress | Hướng frame đi vào một cổng |
| Egress | Hướng frame đi ra |
| MAC/CAM table | Bảng MAC → cổng (CAM là loại bộ nhớ chứa bảng) |

Switch làm việc ở tầng 2, quyết định theo MAC, không theo IP. Nó **học MAC nguồn** cùng cổng vào, rồi **tra MAC đích**:

| Tình huống | Hành động |
| --- | --- |
| MAC nguồn chưa có | Thêm vào bảng |
| MAC đích đã có | Chuyển đúng một cổng (known unicast) |
| MAC đích chưa có | Flood ra mọi cổng cùng VLAN trừ cổng vào (unknown unicast) |
| Broadcast | Flood trong VLAN |

Frame không bao giờ được gửi ngược ra cổng nó vừa vào.

| | Store-and-forward | Cut-through |
| --- | --- | --- |
| Cách làm | Nhận hết, kiểm FCS rồi gửi | Đọc xong MAC đích là gửi |
| Ưu | Lọc frame lỗi | Trễ thấp |
| Nhược | Chậm hơn, cần bộ đệm | Chuyển cả frame lỗi |

## Collision domain và broadcast domain

| Miền | Nghĩa | Ai chia tách |
| --- | --- | --- |
| Collision | Vùng mà hai bên phát cùng lúc sẽ va chạm | Mỗi cổng switch là một miền. Hub gộp tất cả làm một |
| Broadcast | Vùng mà broadcast lan tới | Router (thiết bị tầng 3) và VLAN |

Switch thu nhỏ collision domain, nhưng chưa chia VLAN thì mọi cổng vẫn chung một broadcast domain.

## VLAN

[![VLAN trải trên hai switch nối bằng trunk](/assets/img/diagrams/ccna18-vlan-trunk.svg)](/assets/img/diagrams/ccna18-vlan-trunk.svg)

Mỗi **VLAN** là một broadcast domain riêng. Máy cùng VLAN liên lạc ở tầng 2, kể cả khi ở hai switch khác nhau. Máy khác VLAN thì bị tách dù cắm chung một switch; muốn liên lạc phải qua [thiết bị tầng 3](/writeups/ccna-theory/buoi-20-intervlan-routing/).

Lợi ích: ít broadcast, tổ chức theo phòng ban hay chức năng thay vì theo vị trí cắm dây, và kiểm soát truy cập dễ hơn.

| Ví dụ | Dành cho | Vì sao tách |
| --- | --- | --- |
| VLAN 10 | Kế toán | Dữ liệu nhạy cảm |
| VLAN 20 | Kỹ thuật | Lưu lượng thử nghiệm |
| VLAN 30 | Khách | Chỉ được ra Internet |
| VLAN 99 | Quản trị | Chỉ admin vào thiết bị |

Dải VLAN: **1–1005** là normal range (1002–1005 giữ cho công nghệ cũ), **1006–4094** là extended range. Cấu hình VLAN normal range lưu trong file `vlan.dat` ở flash, không nằm trong startup-config.

## Access port và trunk port

| | Access port | Trunk port |
| --- | --- | --- |
| Số VLAN | Một (cộng thêm voice VLAN nếu có) | Nhiều |
| Thường nối | PC, máy in, server | Switch, router, access point |
| Frame | Không tag | Có tag 802.1Q |

**Tag 802.1Q** dài 4 byte chèn vào frame, trong đó có **VLAN ID 12 bit**. Frame vào trunk được gắn tag, switch bên kia đọc tag để trả về đúng VLAN, và gỡ tag trước khi đưa ra access port. PC không hề biết đến tag.

### Đi theo một frame qua hai switch

PC-A ở VLAN 10 trên SW1 gửi cho PC-B cũng VLAN 10 trên SW2:

1. PC-A gửi frame bình thường vào `fa0/1`. Nó không biết VLAN là gì.
2. SW1 thấy `fa0/1` thuộc VLAN 10, nên chỉ tra MAC **trong VLAN 10**. PC-B nằm phía trunk.
3. SW1 dán tag `10` rồi đẩy ra trunk.
4. SW2 đọc tag, biết frame thuộc VLAN 10, tra bảng MAC của VLAN 10.
5. SW2 **gỡ tag** và đưa ra cổng của PC-B.

Nếu không có tag, ở bước 4 SW2 chỉ thấy một frame từ SW1 và không thể biết nó của kế toán hay của khách. Tag giống vòng tay màu ở khu vui chơi: người soát vé ở cổng khác nhìn vào là biết bạn được vào khu nào.

## Cấu hình

```text
configure terminal
vlan 10
 name KETOAN
vlan 20
 name KYTHUAT
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/11
 switchport mode access
 switchport access vlan 20
interface g0/1
 switchport mode trunk
end
```

Nhiều cổng một lúc: `interface range fa0/1 - 10`. Trên switch 3560 và một số dòng khác, phải thêm `switchport trunk encapsulation dot1q` trước `switchport mode trunk`.

```text
show vlan brief
show interfaces trunk
show interfaces fa0/1 switchport
show mac address-table
```

Lưu ý: cổng trunk **không** xuất hiện trong `show vlan brief`.

## Thực hành

1. Hai switch 2960, mỗi switch hai PC: một PC VLAN 10, một PC VLAN 20.
2. Đặt IP: VLAN 10 dùng `192.168.10.0/24`, VLAN 20 dùng `192.168.20.0/24`.
3. Tạo VLAN trên **cả hai** switch, cấu hình trunk giữa chúng.
4. PC cùng VLAN ping được qua hai switch; khác VLAN thì không.
5. Trong Simulation Mode, mở frame trên đường trunk để thấy tag.

## Gặp lỗi thì xem gì?

| Triệu chứng | Kiểm tra |
| --- | --- |
| Cùng VLAN khác switch không ping được | VLAN đã tạo ở cả hai chưa, link đã là trunk chưa, VLAN có được allowed không |
| Đèn cổng cam hoặc cổng không chuyển | STP chưa chạy xong (chờ 30 giây), hoặc VLAN của cổng đã bị xóa: xem `show vlan brief` |
| Xóa VLAN xong máy mất mạng | Cổng còn trỏ tới VLAN đã xóa, gán lại |

## Kinh nghiệm thực tế

- Đem switch cũ từ lab khác sang, nhớ `delete flash:vlan.dat` rồi `reload`. Chỉ `erase startup-config` thì VLAN cũ vẫn còn.
- Xóa VLAN trước, hãy chuyển các cổng của nó đi nơi khác.
- Đánh số VLAN theo quy ước gắn với subnet (VLAN 10 ↔ `192.168.10.0/24`) để nhìn là hiểu.

## Tự kiểm tra

1. Switch 24 cổng chia 3 VLAN có mấy broadcast domain?
2. Tag 802.1Q cho phép tối đa bao nhiêu VLAN ID?
3. Hai máy khác VLAN, cùng subnet, cùng switch. Có ping được không?

<details markdown="1">
<summary>Đáp án</summary>

1. 3.
2. 12 bit, 4096 giá trị, dùng được 1–4094.
3. Không. VLAN tách ở tầng 2, ARP không sang được.

</details>

[← Buổi 17](/writeups/ccna-theory/buoi-17-switching-basic-device-config/) · [Buổi 19: Native VLAN và DTP →](/writeups/ccna-theory/buoi-19-vlan-trunk-native-dtp/)
