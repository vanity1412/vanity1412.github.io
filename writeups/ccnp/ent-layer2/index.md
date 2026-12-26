---
layout: page-toc
title: "CCNP Enterprise - Layer 2: Trunk, EtherChannel, RSTP, MST"
permalink: /writeups/ccnp/ent-layer2/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Nền tảng: [STP (CCNA)](/writeups/ccna-theory/buoi-21-stp-spanning-tree-protocol/), [EtherChannel (CCNA)](/writeups/ccna-theory/buoi-22-stp-tuning-etherchannel/). Tương ứng mục 3.1 của đề ENCOR 350-401 v1.2.

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

Frame Ethernet không có TTL, nên một vòng lặp ở layer 2 quay mãi. STP cắt vòng bằng cách khóa cổng. EtherChannel gộp nhiều dây thành một cổng logic để STP không phải khóa. Trunk cho nhiều VLAN đi chung dây. CCNP không hỏi "là gì" mà hỏi **vì sao không lên, vì sao chọn cổng đó**.

## 1. Trunk: Tĩnh Và Động

| Chế độ | Hành vi DTP |
| --- | --- |
| `access` | Không bao giờ trunk |
| `trunk` | Luôn trunk, vẫn gửi DTP |
| `dynamic desirable` | Chủ động xin trunk |
| `dynamic auto` | Chờ đầu kia xin |
| `trunk` + `nonegotiate` | Trunk, không gửi DTP |

| Hai đầu | Kết quả |
| --- | --- |
| auto + auto | Access |
| auto + desirable | Trunk |
| trunk + auto | Trunk |
| trunk + access | Lỗi, mất kết nối một phần |

DTP còn thất bại khi **VTP domain khác nhau**. Trên mạng thật: đặt cứng `trunk` và `nonegotiate`.

```text
interface GigabitEthernet1/0/1
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20
```

`switchport trunk allowed vlan 30` **ghi đè** cả danh sách; muốn thêm phải dùng `add 30`. Native VLAN lệch nhau thì CDP báo mismatch và traffic nhảy VLAN.

### VTP

VTP đồng bộ danh sách VLAN. Switch có **revision cao hơn** cùng domain và mật khẩu sẽ ghi đè danh sách của mọi người, kể cả khi đang ở client mode. Trước khi gắn switch cũ vào mạng, đưa nó về `transparent` để reset revision. VTPv3 thêm vai trò primary server để giảm rủi ro này.

## 2. EtherChannel

[![Tổ hợp chế độ nào tạo được EtherChannel](/assets/img/diagrams/ent-etherchannel-mode.svg)](/assets/img/diagrams/ent-etherchannel-mode.svg)

| Giao thức | Chế độ lên được |
| --- | --- |
| LACP (IEEE 802.3ad) | active + active, active + passive |
| PAgP (Cisco) | desirable + desirable, desirable + auto |
| Tĩnh | on + on |

`on` không đàm phán. Một đầu `on`, đầu kia `active` thì không lên và có nguy cơ loop.

Các cổng thành viên phải giống nhau: speed, duplex, access/trunk, native VLAN, allowed VLAN, STP cost theo VLAN.

```text
interface range GigabitEthernet1/0/1 - 2
 channel-group 1 mode active
interface Port-channel1
 switchport mode trunk
port-channel load-balance src-dst-ip
lacp system-priority 100
```

| Cờ trong `show etherchannel summary` | Nghĩa |
| --- | --- |
| `SU` | Layer 2, đang dùng |
| `RU` | Layer 3, đang dùng |
| `SD` | Down |
| `P` | Cổng đã vào channel |
| `I` | Đứng một mình, không nhận LACP |
| `s` | Suspended do lệch cấu hình |
| `H` | Hot standby (LACP, quá 8 cổng) |

Cân bằng tải chia theo **luồng**, không theo gói, nên một luồng lớn chỉ dùng được một dây. LACP gộp tối đa 16 cổng, 8 cổng chạy. `lacp min-links` đặt số dây tối thiểu để channel được coi là up.

## 3. RSTP

[![Vai trò cổng RSTP trong tam giác ba switch](/assets/img/diagrams/ent-rstp-roles.svg)](/assets/img/diagrams/ent-rstp-roles.svg)

| Vai trò | Ý nghĩa |
| --- | --- |
| Root | Đường tốt nhất về root bridge |
| Designated | Cổng phục vụ segment |
| Alternate | Dự phòng cho root port |
| Backup | Dự phòng cho designated trên cùng segment |

Trạng thái: **discarding, learning, forwarding**.

So sánh BPDU theo thứ tự: root ID thấp nhất, cost tới root thấp nhất, bridge ID người gửi thấp nhất, port ID người gửi thấp nhất. Port ID được so là của **đầu bên kia**, chỗ này hay bẫy trong lab.

Hội tụ nhanh nhờ cơ chế **proposal / agreement** trên link point-to-point (full duplex), và cổng **edge** đi thẳng vào forwarding. Link half duplex bị coi là shared và quay về timer chậm.

| Cost mặc định | Short | Long |
| --- | --- | --- |
| 100 Mbps | 19 | 200000 |
| 1 Gbps | 4 | 20000 |
| 10 Gbps | 2 | 2000 |

```text
spanning-tree mode rapid-pvst
spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 8192
interface GigabitEthernet1/0/5
 spanning-tree vlan 10 cost 100
 spanning-tree vlan 10 port-priority 64
```

Priority là bội số của 4096. **Cost** đặt trên cổng phía nhận (ảnh hưởng chọn root port của chính switch đó). **Port priority** đặt trên switch phía gửi (ảnh hưởng lựa chọn của switch bên dưới).

## 4. MST

[![Một MST region trông như một switch với bên ngoài](/assets/img/diagrams/ent-mst.svg)](/assets/img/diagrams/ent-mst.svg)

PVST+ chạy một cây cho mỗi VLAN, tốn CPU khi nhiều VLAN. MST gộp nhiều VLAN vào một **instance**.

Cùng **region** khi trùng cả ba: **tên, revision, bảng ánh xạ VLAN vào instance**.

```text
spanning-tree mode mst
spanning-tree mst configuration
 name CAMPUS
 revision 1
 instance 1 vlan 10,30
 instance 2 vlan 20,40
spanning-tree mst 1 priority 4096
spanning-tree mst 2 priority 8192
```

- **IST (instance 0)** chứa mọi VLAN chưa gán, là instance duy nhất gửi BPDU ra ngoài.
- Với bên ngoài, cả region trông như **một switch**.
- Khi chạy chung với PVST+ (PVST simulation), root của VLAN 1 phía PVST+ và các VLAN khác phải nhất quán, nếu không cổng bị đưa vào **inconsistent**. Cách dễ nhất: để MST region làm root cho tất cả.

Cắt một VLAN khỏi allowed list trên trunk có thể làm VLAN đó mất đường, vì MST khóa cổng theo instance chứ không theo VLAN.

## 5. Bảo Vệ Cây

| Tính năng | Đặt ở đâu | Phản ứng |
| --- | --- | --- |
| PortFast | Cổng host | Forwarding ngay |
| BPDU Guard | Cổng host | Nhận BPDU thì err-disable |
| BPDU Filter | Theo cổng: ngừng gửi và nhận | Dễ gây loop, hạn chế dùng |
| Root Guard | Cổng hướng xuống | Nhận BPDU tốt hơn thì `root-inconsistent` |
| Loop Guard | Root và alternate port | Mất BPDU thì `loop-inconsistent` thay vì forwarding |
| UDLD | Cáp quang | Phát hiện link một chiều |

BPDU Filter **toàn cục** (`spanning-tree portfast bpdufilter default`) khác theo cổng: cổng nhận BPDU sẽ mất trạng thái PortFast và chạy STP bình thường.

```text
spanning-tree portfast default
spanning-tree portfast bpduguard default
errdisable recovery cause bpduguard
errdisable recovery interval 300
interface GigabitEthernet1/0/24
 spanning-tree guard root
```

## 6. Kiểm Tra

```text
show interfaces trunk
show etherchannel summary
show lacp neighbor
show spanning-tree vlan 10
show spanning-tree inconsistentports
show spanning-tree mst configuration
show errdisable recovery
```

## 7. Bài Tập

**1.** SW1 priority 32768 MAC ...0001, SW2 priority 32768 MAC ...0002, SW3 priority 61440. Ai là root? SW3 nối cả SW1 và SW2 bằng link cost bằng nhau, cổng nào là root port?

**2.** Hai switch nối hai dây Gi1/0/1-2, không có EtherChannel, cost bằng nhau. Switch không phải root khóa cổng nào?

**3.** Hai switch cùng tên MST và cùng ánh xạ nhưng revision 1 và 2. Chuyện gì xảy ra?

**4.** Muốn SW3 ưu tiên đi qua Gi1/0/2 thay vì Gi1/0/1 (hai dây song song tới root), chỉ được cấu hình trên root. Làm thế nào?

<details markdown="1">
<summary>Đáp án</summary>

1. SW1 (MAC thấp hơn). Root port là cổng nối thẳng SW1.
2. Gi1/0/2: port ID của bên gửi lớn hơn.
3. Chúng thuộc hai region khác nhau; link giữa chúng là biên region và chạy theo CST.
4. Trên root, hạ `port-priority` của cổng nối với Gi1/0/2 của SW3.

</details>

## Nguồn Tham Khảo

- IEEE 802.1Q (RSTP, MSTP), IEEE 802.1AX (LACP)
- [Đề cương ENCOR 350-401 v1.2](https://learningcontent.cisco.com/documents/marketing/exam-topics/350-401-ENCORE-v1.2.pdf)
