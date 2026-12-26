---
layout: page-toc
title: "Buổi 27: Tấn công Layer 2 và port security"
permalink: /writeups/ccna-theory/buoi-27-layer2-attacks-port-security/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Firewall đặt ở biên mạng không thấy gì khi ai đó cắm một chiếc laptop vào ổ mạng trong phòng họp. Từ đó họ đã ở **trong** mạng, ở tầng 2, nơi các giao thức tin nhau gần như vô điều kiện.

Học xong, bạn sẽ:

- Mô tả được MAC flooding, VLAN hopping, tấn công DHCP và ARP.
- Cấu hình port security và chọn chế độ vi phạm.
- Đưa cổng `err-disabled` hoạt động lại.

Nguồn bài giảng: [video Buổi 27 trên YouTube](https://www.youtube.com/watch?v=WhEmG4b9BIc). Các kỹ thuật dưới đây chỉ để hiểu cách phòng, chỉ thử trong lab của bạn.

## Vì sao phải lo tầng 2?

Switch làm việc chủ yếu ở tầng 2. Cắm vào chạy được mới là "kết nối được", chưa phải an toàn. Tầng dưới bị chiếm thì mã hóa và tường lửa ở trên mất nhiều ý nghĩa.

## MAC address table flooding (CAM overflow)

Bảng MAC có số dòng giới hạn, và switch tin mọi MAC nguồn nó thấy. Đó là hai điểm yếu ghép lại thành một đòn:

1. Kẻ tấn công gửi hàng nghìn frame, mỗi frame một MAC nguồn bịa ra.
2. Switch ngoan ngoãn ghi từng cái một cho đến khi bảng đầy.
3. Dòng của máy thật hết hạn và không còn chỗ để học lại.
4. Frame gửi cho máy thật giờ là unknown unicast, nên switch **flood** ra mọi cổng cùng VLAN, trong đó có cổng của kẻ tấn công.

Không có mật khẩu nào bị phá. Switch chỉ làm đúng thiết kế của nó, và thế là trở thành hub.

| | |
| --- | --- |
| Dấu hiệu | Flood bất thường, rất nhiều MAC lạ xuất hiện nhanh trên một cổng |
| Rủi ro | Nghẽn, lộ dữ liệu, switch chậm |
| Giảm thiểu | Port security, tắt cổng không dùng, theo dõi bảng MAC |

## VLAN hopping

[![Tấn công double tagging](/assets/img/diagrams/ccna27-vlan-hopping.svg)](/assets/img/diagrams/ccna27-vlan-hopping.svg)

Đưa traffic sang VLAN khác mà không qua router.

| Dạng | Cách làm |
| --- | --- |
| DTP spoofing | Máy giả làm switch, lợi dụng cổng `dynamic` để lập trunk, từ đó thấy mọi VLAN |
| Double tagging | Frame có hai tag. Tag ngoài trùng native VLAN bị switch đầu gỡ, tag trong đưa frame sang VLAN đích. Chỉ đi một chiều |

Phòng: cổng người dùng đặt `mode access`, trunk cấu hình tay kèm `nonegotiate`, native VLAN là VLAN không dùng, không cho người dùng ở VLAN 1.

## Tấn công DHCP

[![DHCP server giả mạo trên mạng LAN](/assets/img/diagrams/ccna27-rogue-dhcp.svg)](/assets/img/diagrams/ccna27-rogue-dhcp.svg)

| Tấn công | Cách làm |
| --- | --- |
| Starvation | Giả nhiều MAC để xin cạn pool, máy thật không còn địa chỉ |
| Spoofing | Dựng DHCP server giả, phát gateway và DNS sai để dẫn traffic qua máy mình |

Hai cái thường đi đôi: làm cạn server thật rồi tự đứng ra cấp. Port security chặn được kiểu giả nhiều MAC nguồn. Nhưng công cụ tinh hơn giữ nguyên MAC nguồn của frame và chỉ đổi địa chỉ MAC **bên trong** bản tin DHCP, nên cần thêm **DHCP snooping** ([Buổi 28](/writeups/ccna-theory/buoi-28-l2-mitigation-wireless-lan/)).

## ARP poisoning

[ARP](/writeups/ccna-theory/buoi-10-phan-giai-dia-chi-arp-ndp/) không xác thực. Kẻ tấn công gửi ARP Reply giả: "gateway là MAC của tôi". Nạn nhân gửi dữ liệu nhầm chỗ, kẻ tấn công đọc rồi chuyển tiếp nên không ai thấy đứt mạng. Đòn này đánh vào máy đầu cuối hơn là switch, cần nhiều lớp: Dynamic ARP Inspection, DHCP snooping, mã hóa đầu cuối.

Ngoài ra còn tấn công STP (gửi BPDU để giành làm root) và giả mạo MAC, giả mạo CDP để do thám.

## Nhìn lại: vì sao tầng 2 dễ bị lừa?

| Giao thức | Nó tin điều gì mà không kiểm tra |
| --- | --- |
| Học MAC | MAC nguồn trong frame là thật |
| ARP | Ai trả lời cũng là chủ của IP đó |
| DHCP | Ai mời địa chỉ cũng là server thật |
| DTP | Đầu bên kia đúng là switch |
| STP | Ai gửi BPDU tốt hơn cũng xứng đáng làm root |

Các giao thức này ra đời khi mọi người trong LAN đều quen nhau. Mỗi biện pháp phòng thủ bạn học ở đây và ở Buổi 28 chính là thêm một câu "chứng minh đi" vào một dòng trong bảng.

## Port security

[![Ba chế độ vi phạm của port security](/assets/img/diagrams/ccna27-violation.svg)](/assets/img/diagrams/ccna27-violation.svg)

| Khái niệm | Nghĩa |
| --- | --- |
| Access port | Nơi nên bật port security |
| Secure MAC | MAC được phép |
| Maximum | Số MAC tối đa, mặc định **1** |
| Violation | Làm gì khi vượt hoặc gặp MAC lạ |
| Sticky | Switch tự học MAC rồi ghi vào running-config |

| Chế độ | Bỏ frame vi phạm | Báo log, đếm | Tắt cổng |
| --- | --- | --- | --- |
| `protect` | Có | Không | Không |
| `restrict` | Có | Có | Không |
| `shutdown` (mặc định) | Có | Có | Có (`err-disabled`) |

### Cấu hình

```text
interface fa0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
```

Port security **không** bật được trên cổng còn để `dynamic`. Dòng `switchport port-security` không tham số mới là lệnh bật; thiếu nó thì các dòng còn lại không có tác dụng. Đăng ký tay một MAC: `switchport port-security mac-address 0011.2233.4455`. Sticky muốn giữ sau khi khởi động lại thì `copy running-config startup-config`.

### Kiểm tra

```text
show port-security
show port-security interface fa0/1
show port-security address
show interfaces status err-disabled
```

### Mở lại cổng err-disabled

Rút thiết bị lạ, rồi:

```text
interface fa0/1
 shutdown
 no shutdown
```

Hoặc cho tự phục hồi:

```text
errdisable recovery cause psecure-violation
errdisable recovery interval 300
```

## Thực hành

1. Nối PC1 vào `fa0/1`, bật port security `maximum 1`, sticky, violation `shutdown`.
2. Ping để switch học MAC, xem `show port-security address`.
3. Rút PC1, cắm PC2 vào cùng cổng rồi ping. Cổng phải tắt.
4. Cắm lại PC1 và khôi phục cổng.
5. Làm lại với `restrict`, xem bộ đếm vi phạm tăng.

## Kinh nghiệm thực tế

- Cổng có IP phone thì `maximum 1` sẽ tắt ngay. Cần tính cả điện thoại lẫn PC, thường là 2 hoặc 3.
- Người dùng đổi laptop là sticky thành rắc rối. Có quy trình xóa: `clear port-security sticky`.
- Port security đếm MAC, không xác thực người. MAC giả được, cần chắc hơn thì dùng [802.1X](/writeups/ccna-theory/buoi-26-lan-security-aaa-radius-8021x/).

## Tự kiểm tra

1. Chế độ nào bỏ frame nhưng không ghi log?
2. Double tagging dựa vào VLAN nào?
3. Maximum mặc định?

<details markdown="1">
<summary>Đáp án</summary>

1. `protect`.
2. Native VLAN.
3. 1.

</details>

[← Buổi 26](/writeups/ccna-theory/buoi-26-lan-security-aaa-radius-8021x/) · [Buổi 28: Phòng chống tấn công L2 và wireless →](/writeups/ccna-theory/buoi-28-l2-mitigation-wireless-lan/)
