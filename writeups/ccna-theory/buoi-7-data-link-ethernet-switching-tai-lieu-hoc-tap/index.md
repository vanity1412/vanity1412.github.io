---
layout: page-toc
title: "Buổi 7: Data Link và Ethernet switching"
permalink: /writeups/ccna-theory/buoi-7-data-link-ethernet-switching-tai-lieu-hoc-tap/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

[Tầng vật lý](/writeups/ccna-theory/buoi-5-physical-layer/) đẩy được bit qua dây. Nhưng một dòng bit dài dằng dặc thì bên nhận biết đâu là đầu, đâu là cuối, gửi cho ai, có bị hỏng dọc đường không? Tầng **Data Link** (tầng 2) giải quyết những câu đó bằng cách đóng bit thành **frame**.

Học xong, bạn sẽ:

- Hiểu Data Link làm gì và hai phân lớp LLC, MAC.
- Đọc được cấu trúc một Ethernet frame và địa chỉ MAC.
- Biết switch học bảng MAC và chuyển frame thế nào.
- Phân biệt physical và logical topology, point-to-point và multiaccess.

Nguồn bài giảng: [video Buổi 7 trên YouTube](https://www.youtube.com/watch?v=EYgbBHJ6HmI).

## Data Link làm gì?

Tầng này lo việc trao đổi dữ liệu giữa các card mạng (NIC) **trên cùng một liên kết**:

- Nhận packet từ tầng Network và bọc thành frame.
- Đánh địa chỉ MAC nguồn và đích.
- Quyết định khi nào được phép phát lên đường truyền.
- Kiểm tra lỗi. Frame hỏng bị **loại bỏ**, Ethernet không tự gửi lại (việc đó thuộc tầng trên, ví dụ TCP).

Ethernet, Wi-Fi, PPP, HDLC mỗi loại có khuôn frame riêng. Giống như driver trên máy tính: có phần cứng chưa đủ, phải có lớp điều khiển biết cách dùng đúng phần cứng đó.

Ba tầng dưới phối hợp như sau: tầng 3 tạo packet, tầng 2 đóng packet vào frame, tầng 1 truyền frame dưới dạng bit.

## Hai phân lớp: LLC và MAC

| | LLC (Logical Link Control) | MAC (Media Access Control) |
| --- | --- | --- |
| Nói chuyện với | Tầng Network phía trên | Tầng Physical phía dưới |
| Việc chính | Cho biết frame đang chở giao thức nào | Địa chỉ MAC, khuôn frame, FCS, truy cập đường truyền |
| Chuẩn | IEEE 802.2 | 802.3 (Ethernet), 802.11 (WLAN), 802.15 (PAN, Bluetooth) |

Học switching thì tập trung vào phân lớp MAC, vì switch lớp 2 quyết định dựa trên địa chỉ MAC.

## Cấu trúc Ethernet frame

[![Cấu trúc Ethernet II frame và 802.1Q](/assets/img/diagrams/ccna07-ethernet-frame.svg)](/assets/img/diagrams/ccna07-ethernet-frame.svg)

| Trường | Độ dài | Ý nghĩa |
| --- | --- | --- |
| Preamble + SFD | 7 + 1 byte | Đồng bộ và báo bắt đầu frame, không tính vào kích thước frame |
| Destination MAC | 6 byte | Gửi cho ai |
| Source MAC | 6 byte | Ai gửi |
| EtherType / Length | 2 byte | `0x0800` IPv4, `0x0806` ARP, `0x86DD` IPv6 |
| Data | 46–1500 byte | Packet, thiếu 46 byte thì đệm thêm (padding) |
| FCS | 4 byte | Mã CRC để phát hiện lỗi |

Kích thước hợp lệ của frame chuẩn là **64 đến 1518 byte** (thêm thẻ VLAN 802.1Q thì tối đa 1522). Nhỏ hơn 64 gọi là **runt**, lớn hơn mức tối đa gọi là **giant**. 1500 byte dữ liệu chính là **MTU** quen thuộc của Ethernet.

### Vì sao tối thiểu 64 byte?

Con số này trông tùy tiện, nhưng có lý do từ thời nhiều máy dùng chung một sợi cáp.

Máy A bắt đầu phát. Ở đầu kia, máy B cũng phát ngay trước khi tín hiệu của A tới nơi, và hai bên va chạm. Dấu hiệu va chạm cần thời gian để dội về A. Nếu frame quá ngắn, A đã phát xong, tưởng mọi thứ ổn và không gửi lại. Quy định frame đủ dài giữ cho A **vẫn đang phát** khi tin xấu quay về. Với Ethernet 10 Mbps và độ dài mạng tối đa, "đủ dài" là 512 bit, tức 64 byte.

Mạng switch full duplex ngày nay không còn va chạm, nhưng con số 64 vẫn được giữ để tương thích. Đó cũng là lý do dữ liệu ít hơn 46 byte phải đệm thêm.

## Địa chỉ MAC

48 bit, viết bằng 12 chữ số hex, ví dụ `00:1A:2B:3C:4D:5E` (Cisco viết `001a.2b3c.4d5e`). Sáu chữ số đầu là **OUI**, mã của hãng sản xuất. Sáu chữ số sau do hãng tự đánh.

| Loại | Nhận diện | Ai nhận |
| --- | --- | --- |
| Unicast | Địa chỉ của một card | Một máy |
| Broadcast | `FF:FF:FF:FF:FF:FF` | Mọi máy trong LAN |
| Multicast | Bit thấp nhất của byte đầu bằng 1, ví dụ `01:00:5E:…` (IPv4), `33:33:…` (IPv6) | Một nhóm |

Xem MAC máy bạn: `ipconfig /all` trên Windows, `ip link` trên Linux.

## Switch học và chuyển frame

[![Switch học địa chỉ MAC rồi flood hoặc chuyển đúng cổng](/assets/img/diagrams/ccna07-switch-hoc-mac.svg)](/assets/img/diagrams/ccna07-switch-hoc-mac.svg)

Switch có một **MAC address table** ghi "MAC này nằm sau cổng nào". Khi một frame đến:

1. **Học**: ghi MAC **nguồn** và cổng vào.
2. **Tra** MAC **đích**:
   - Có trong bảng: chuyển ra đúng cổng đó (forward).
   - Không có (unknown unicast), hoặc là broadcast: phát ra mọi cổng cùng VLAN trừ cổng vào (flood).
   - Đích nằm ngay cổng vào: bỏ (filter).

Câu dễ nhớ: **học theo nguồn, chuyển theo đích**. Một dòng không được làm mới sẽ bị xóa sau **300 giây** theo mặc định trên switch Cisco.

```text
show mac address-table
clear mac address-table dynamic
```

### Ba kiểu chuyển mạch

| Kiểu | Đọc đến đâu rồi chuyển | Ưu và nhược |
| --- | --- | --- |
| Store-and-forward | Nhận trọn frame, kiểm FCS | Chậm hơn chút, loại được frame lỗi |
| Cut-through (fast-forward) | Vừa thấy MAC đích | Nhanh, chuyển cả frame lỗi |
| Fragment-free | 64 byte đầu | Ở giữa: lọc được mảnh do va chạm |

### Half duplex, full duplex

Half duplex là bộ đàm: phát thì không nghe được, có thể va chạm và cần **CSMA/CD**. Full duplex là điện thoại: nói nghe cùng lúc, không có va chạm. Wi-Fi dùng **CSMA/CA** (tránh va chạm thay vì phát hiện).

Mỗi cổng switch là một **collision domain** riêng. Cả switch (khi chưa chia VLAN) là một **broadcast domain**. Router mới chặn được broadcast.

## Physical topology và logical topology

| | Physical topology | Logical topology |
| --- | --- | --- |
| Trả lời | Thiết bị đặt ở đâu, dây cắm cổng nào | Mạng chia IP, VLAN ra sao, dữ liệu đi đường nào |
| Dùng khi | Tìm dây, thay thiết bị | Cấu hình, phân tích đường đi |

Vào làm quản trị mạng ở một công ty, hãy xin cả hai sơ đồ. Thiếu sơ đồ vật lý thì không biết dây nào là dây nào; thiếu sơ đồ logic thì không hiểu vì sao gói tin đi vòng.

## Point-to-point, multiaccess và peer-to-peer

- **Point-to-point**: liên kết riêng giữa đúng hai node, ví dụ hai router nối cáp serial chạy PPP hoặc HDLC.
- **Multiaccess**: nhiều node chung một môi trường và phải dùng địa chỉ để phân biệt. Ethernet thuộc loại này.
- **Peer-to-peer**: mô hình trao đổi ngang hàng giữa các máy, không liên quan đến kiểu liên kết.

Chỗ hay nhầm: hai router nối trực tiếp bằng cổng Gigabit vẫn đang dùng công nghệ multiaccess, dù chỉ có hai thiết bị. Điều này sẽ quay lại khi học [OSPF](/writeups/ccna-theory/buoi-34-ospf-advanced-pointtopoint-passive-drbdr/): trên link Ethernet, OSPF vẫn bầu DR/BDR trừ khi bạn khai báo point-to-point.

## Thực hành

1. Dựng ba PC nối một switch 2960, đặt IP cùng mạng.
2. `show mac address-table` ngay lúc đầu: bảng thường trống.
3. Ping PC1 → PC2 trong Simulation Mode, xem frame ARP bị flood còn ICMP thì đi đúng cổng.
4. Xem lại bảng MAC, đối chiếu với `ipconfig /all` trên từng PC.

## Kinh nghiệm thực tế

- Cần tìm một máy đang cắm cổng nào: lấy MAC của nó rồi `show mac address-table address <mac>`. Nhanh hơn lần theo dây.
- Một cổng hiện rất nhiều MAC thường là phía sau có switch khác hoặc access point, không phải lỗi.
- **Lệch duplex** là lỗi khó chịu vì link vẫn `up`: mạng chỉ chậm. Dấu hiệu trong `show interfaces` là late collision tăng ở đầu half, CRC error ở đầu full. Để cả hai đầu cùng `auto`, hoặc cùng đặt tay giống nhau.
- CRC error tăng đều thì nghi dây hoặc đầu nối trước, đổi dây thử rồi mới đi sửa cấu hình.

## Tự kiểm tra

1. Switch học địa chỉ từ MAC nguồn hay MAC đích?
2. Frame 40 byte được gọi là gì?
3. Switch 24 cổng, chưa chia VLAN, có mấy collision domain và mấy broadcast domain?
4. EtherType của ARP là gì?

<details markdown="1">
<summary>Đáp án</summary>

1. MAC nguồn.
2. Runt.
3. 24 collision domain (khi cả 24 cổng đang dùng), 1 broadcast domain.
4. `0x0806`.

</details>

[← Buổi 6](/writeups/ccna-theory/buoi-6-he-co-so-packet-tracer-va-wireshark-icmp/) · [Buổi 8: Switch, ARP và SSH →](/writeups/ccna-theory/buoi-8-switch-mac-arp-ssh/)
