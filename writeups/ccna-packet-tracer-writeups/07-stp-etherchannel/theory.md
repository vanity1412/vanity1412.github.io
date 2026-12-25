---
layout: page-toc
title: "CCNA 07 - Lý thuyết tổng hợp STP và EtherChannel"
permalink: /writeups/ccna-packet-tracer-writeups/07-stp-etherchannel/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab STP và EtherChannel.

## 1. Vì Sao Cần STP

Nối dư đường giữa switch để dự phòng sẽ tạo vòng lặp lớp 2. Frame broadcast không có TTL nên chạy mãi, làm nghẽn mạng và làm bảng MAC nhảy liên tục. STP khóa bớt cổng để chỉ còn một đường logic, khi đường chính đứt thì mở cổng đang khóa.

## 2. Cách STP Chọn

1. **Root bridge:** Bridge ID nhỏ nhất (priority rồi đến MAC). Priority mặc định `32768` cộng VLAN ID.
2. **Root port:** trên mỗi switch còn lại, cổng có cost về root thấp nhất.
3. **Designated port:** mỗi đoạn mạng một cổng.
4. Cổng còn lại bị khóa (alternate).

Khi cost bằng nhau, switch so lần lượt: Bridge ID của hàng xóm, port priority của hàng xóm, rồi số cổng của hàng xóm. Giá trị nhỏ hơn thắng.

| Tốc độ | Cost |
| --- | --- |
| 100 Mb/s | 19 |
| 1 Gb/s | 4 |
| 10 Gb/s | 2 |

802.1D đi qua listening, learning rồi mới forwarding, mất khoảng 30 đến 50 giây. Rapid PVST+ hội tụ nhanh hơn nhiều.

## 3. EtherChannel

Gộp tối đa 8 link vật lý thành một link logic `Port-channel`. STP coi cả nhóm là một cổng nên không khóa link thành viên.

| Giao thức | Mode | Cặp lên được |
| --- | --- | --- |
| PAgP (Cisco) | `desirable`, `auto` | desirable với desirable hoặc auto |
| LACP (802.3ad) | `active`, `passive` | active với active hoặc passive |
| Tĩnh | `on` | on với on |

Các cổng thành viên phải cùng tốc độ, duplex, mode (access hoặc trunk), native VLAN và danh sách VLAN.

```text
interface range g0/1 - 2
 shutdown
 channel-group 2 mode active
 no shutdown
interface port-channel 2
 switchport mode trunk
```

## 4. Lệnh Kiểm Tra

| Lệnh | Cho biết |
| --- | --- |
| `show spanning-tree vlan 1` | Root, vai trò và trạng thái cổng |
| `spanning-tree vlan 1 root primary` | Ép switch làm root |
| `show etherchannel summary` | `SU` là nhóm đang chạy, `P` là cổng đã gộp, `I` là đứng riêng |
| `show interfaces trunk` | Trunk và native VLAN |

## 5. Rapid PVST+

```text
spanning-tree mode rapid-pvst
spanning-tree vlan 10 root primary
spanning-tree vlan 20 root secondary
```

| Trạng thái | Chuyển frame | Học MAC |
| --- | --- | --- |
| Discarding | Không | Không |
| Learning | Không | Có |
| Forwarding | Có | Có |

| Vai trò | Ý nghĩa |
| --- | --- |
| Root | Đường tốt nhất về root bridge |
| Designated | Cổng chuyển tiếp của một đoạn mạng |
| Alternate | Đường dự phòng về root |
| Backup | Dự phòng cho designated trên cùng một đoạn mạng |

## 6. Các Tính Năng Bảo Vệ STP

| Tính năng | Lệnh trên cổng | Tác dụng |
| --- | --- | --- |
| PortFast | `spanning-tree portfast` | Cổng nối máy trạm lên forwarding ngay |
| BPDU guard | `spanning-tree bpduguard enable` | Nhận BPDU thì đưa cổng vào err-disabled |
| BPDU filter | `spanning-tree bpdufilter enable` | Ngừng gửi và nhận BPDU, dùng sai dễ gây loop |
| Root guard | `spanning-tree guard root` | Không cho thiết bị phía sau cổng làm root |
| Loop guard | `spanning-tree guard loop` | Mất BPDU thì giữ cổng khóa, không cho forwarding |

## 7. EtherChannel Layer 3

```text
interface range g0/1 - 2
 no switchport
 channel-group 1 mode active
interface port-channel 1
 ip address 10.0.0.1 255.255.255.252
```

## 8. Tham Khảo

- Đề bài Packet Tracer 5.1 và 6.2 đến 6.4 của Cisco Networking Academy.
