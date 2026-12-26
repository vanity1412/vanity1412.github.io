---
layout: page-toc
title: "Buổi 22: Tinh chỉnh STP và EtherChannel"
permalink: /writeups/ccna-theory/buoi-22-stp-tuning-etherchannel/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Hai switch nối nhau bằng bốn sợi dây mà chỉ một sợi chạy, ba sợi còn lại bị STP chặn. Phí quá. **EtherChannel** gộp cả bốn thành một đường logic. Nhưng trước đó, hãy học cách bảo STP chọn đúng đường bạn muốn.

Học xong, bạn sẽ:

- Điều khiển root bridge và cổng được chọn.
- Chuyển sang Rapid PVST+.
- Gộp link bằng LACP hoặc PAgP và kiểm tra.

Nguồn bài giảng: [video Buổi 22 trên YouTube](https://www.youtube.com/watch?v=fcs-i3QASEA). Nên đọc [Buổi 21](/writeups/ccna-theory/buoi-21-stp-spanning-tree-protocol/) trước.

## STP chọn đường theo thứ tự nào?

1. Root path cost thấp nhất.
2. Bridge ID của switch gửi BPDU thấp nhất.
3. Port priority của cổng gửi thấp nhất (mặc định 128).
4. Số cổng gửi nhỏ nhất (Fa0/1 thắng Fa0/2).

Chú ý: port ID được so là của **switch bên kia**.

## Các phiên bản STP

| Phiên bản | Đặc điểm |
| --- | --- |
| STP (802.1D) | Bản gốc, hội tụ chậm |
| PVST+ | Của Cisco, mỗi VLAN một cây. Mặc định trên 2960 |
| RSTP (802.1w) | Hội tụ nhanh |
| Rapid PVST+ | RSTP chạy theo từng VLAN |
| MSTP (802.1s) | Gộp nhiều VLAN vào ít cây |

RSTP chỉ còn ba trạng thái: **discarding, learning, forwarding**, và thêm vai trò **alternate** (dự phòng cho root port), **backup**.

### Vì sao RSTP nhanh hơn hẳn?

STP cũ giống người qua đường nhắm mắt đếm đến 30 rồi mới bước: không biết có xe hay không nên cứ chờ cho chắc. RSTP thì **hỏi thẳng** hàng xóm.

1. S1 gửi *proposal*: "Tôi gần root hơn, để tôi làm designated trên link này nhé?"
2. S2 tạm chặn các cổng khác đang nối tới switch, để chắc chắn không có vòng nào.
3. S2 trả *agreement*: "Được, mở đi."
4. S1 mở cổng ngay. S2 lặp lại cuộc hỏi đáp đó với các switch phía sau nó.

Nhờ vậy cây được dựng lan dần từ root ra ngoài mà không phải ngồi đếm giây. Có hai điều kiện: link phải **full duplex** (RSTP coi là point-to-point), và cổng nối PC phải bật PortFast để được coi là **edge port**, khỏi tham gia hỏi đáp. Một switch cũ chỉ biết STP nằm ở đầu bên kia thì link đó quay lại cách chờ chậm.

## Tinh chỉnh

Đặt root bridge:

```text
spanning-tree vlan 1 priority 4096
```

Hoặc để switch tự tính:

```text
spanning-tree vlan 1 root primary
spanning-tree vlan 1 root secondary      (trên switch dự phòng)
```

Điều khiển cổng:

```text
interface fa0/2
 spanning-tree vlan 1 cost 10             (trên switch muốn đổi root port)
 spanning-tree vlan 1 port-priority 112   (trên switch phía gần root)
```

Bật Rapid PVST+ (trên **mọi** switch):

```text
spanning-tree mode rapid-pvst
```

Nhờ mỗi VLAN một cây, bạn có thể cho S1 làm root của VLAN 10, S2 làm root của VLAN 20 để cả hai đường đều được dùng.

## EtherChannel

[![EtherChannel gộp nhiều link vật lý thành một link logic](/assets/img/diagrams/ccna22-etherchannel.svg)](/assets/img/diagrams/ccna22-etherchannel.svg)

[![Các mode EtherChannel: tổ hợp nào lên được](/assets/img/diagrams/ccna22-lacp-pagp.svg)](/assets/img/diagrams/ccna22-lacp-pagp.svg)

Gộp 2 đến 8 link vật lý thành một **Port-Channel**. STP coi nó là một link, nên không chặn từng sợi. Được thêm băng thông và dự phòng: đứt một sợi, các sợi còn lại vẫn chạy.

Hiểu nhầm phổ biến nhất: gộp bốn sợi 1 Gbps thì chép file sẽ nhanh 4 Gbps. **Không.** Hãy nghĩ đến bốn quầy thu ngân: siêu thị phục vụ được nhiều khách hơn, nhưng riêng bạn vẫn chỉ đứng ở một quầy.

Switch tính một giá trị băm từ địa chỉ MAC hoặc IP để chọn sợi dây. Cùng một cặp địa chỉ luôn ra cùng một kết quả, nên cả luồng đi trên **một sợi**. Làm vậy để các frame không đến lộn thứ tự.

Hệ quả hay gặp: băm theo MAC nguồn, mà mọi gói đều đến từ một router (một MAC duy nhất), thì tất cả dồn vào một sợi còn ba sợi kia rảnh. Đổi cách băm bằng `port-channel load-balance src-dst-ip` và xem bằng `show etherchannel load-balance`.

### Thương lượng

| Giao thức | Chủ động | Bị động |
| --- | --- | --- |
| LACP (chuẩn IEEE 802.3ad, nay là 802.1AX) | `active` | `passive` |
| PAgP (Cisco) | `desirable` | `auto` |
| Không thương lượng | `on` | `on` |

| Đầu A | Đầu B | Lên không |
| --- | --- | --- |
| active | active hoặc passive | Có |
| passive | passive | Không |
| desirable | desirable hoặc auto | Có |
| auto | auto | Không |
| on | on | Có |
| on | bất kỳ chế độ thương lượng | Không |

### Cấu hình

Các cổng thành viên phải **giống nhau**: speed, duplex, access hay trunk, VLAN, native VLAN, allowed VLAN.

```text
interface range fa0/1 - 4
 shutdown
 channel-group 1 mode active
 no shutdown
interface port-channel 1
 switchport mode trunk
```

Cấu hình trunk trên `port-channel`, các cổng thành viên sẽ theo.

### Kiểm tra

```text
show etherchannel summary
show interfaces port-channel 1
show spanning-tree
show interfaces trunk
```

Đọc cờ trong `show etherchannel summary`: `Po1(SU)` là Layer 2, đang dùng. Cổng thành viên ghi `(P)` là đã vào nhóm, `(I)` đứng một mình, `(s)` bị treo do lệch cấu hình.

### EtherChannel Layer 3

Hai switch Layer 3 nối với nhau có thể bỏ hẳn VLAN trên đường nối, biến cả bó dây thành một **cổng định tuyến** có IP:

```text
interface range g1/0/1 - 2
 no switchport
 channel-group 1 mode active
interface port-channel 1
 no switchport
 ip address 10.0.12.1 255.255.255.252
```

IP đặt trên `port-channel`, **không** đặt trên cổng thành viên. Trong `show etherchannel summary`, cờ đổi từ `SU` (Layer 2) thành `RU` (Layer 3, đang dùng). Một đầu Layer 2, đầu kia Layer 3 thì không chạy đúng được.

Đường nối kiểu này không còn VLAN nên STP cũng không chặn nó. OSPF thấy đây là một link duy nhất.

## Thực hành

**Lab STP:** dựng vài switch có đường dự phòng, xem root mặc định, đổi priority cho switch bạn muốn, quan sát cổng nào đổi trạng thái, gửi PDU giữa hai PC trong Simulation Mode để thấy đường đi.

**Lab EtherChannel:** nối hai switch bằng Fa0/1 đến Fa0/4, gộp bằng `mode active`, đặt trunk trên Port-Channel, `show etherchannel summary`, rút một dây rồi ping tiếp.

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Port-Channel không lên | Passive + passive, hoặc auto + auto, hoặc trộn LACP với PAgP |
| Cổng `(s)` | Lệch speed, trunk hay VLAN |
| Đèn nháy loạn khi đang cấu hình | Một đầu đã gộp, đầu kia chưa (nhất là `mode on`) |

## Kinh nghiệm thực tế

- `shutdown` các cổng ở cả hai đầu trước khi gộp, cấu hình xong mới mở. Tránh được loop tạm thời.
- Ưu tiên LACP hơn `on`: LACP phát hiện nối nhầm dây, `on` thì không.
- Đặt root primary và secondary có chủ đích, trùng với nơi đặt gateway HSRP để đường đi không vòng vèo.

## Tự kiểm tra

1. LACP passive nối passive có lên không?
2. Lệnh nào xem trạng thái EtherChannel?
3. Muốn S1 làm root của VLAN 10, gõ gì?
4. Port priority mặc định?

<details markdown="1">
<summary>Đáp án</summary>

1. Không.
2. `show etherchannel summary`.
3. `spanning-tree vlan 10 root primary` hoặc đặt priority thấp.
4. 128.

</details>

[← Buổi 21](/writeups/ccna-theory/buoi-21-stp-spanning-tree-protocol/) · [Buổi 23: DHCPv4 →](/writeups/ccna-theory/buoi-23-dhcpv4-router-pool-relay/)
