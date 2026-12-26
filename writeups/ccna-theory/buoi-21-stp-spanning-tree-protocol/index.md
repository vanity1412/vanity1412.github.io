---
layout: page-toc
title: "Buổi 21: Spanning Tree Protocol"
permalink: /writeups/ccna-theory/buoi-21-stp-spanning-tree-protocol/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Để một dây đứt mà mạng vẫn chạy, bạn nối ba switch thành hình tam giác. Nếu switch không có cơ chế chống loop, chỉ một gói ARP cũng đủ để đèn mọi cổng nhấp nháy điên cuồng và cả mạng đứng. Đó là **vòng lặp tầng 2**. Switch Cisco bật sẵn STP nên bạn thường không thấy cảnh đó, và buổi này giải thích STP đã âm thầm cứu bạn thế nào.

Học xong, bạn sẽ:

- Giải thích được broadcast storm xảy ra thế nào.
- Tự tính được root bridge, root port, designated port và cổng bị chặn.
- Dùng PortFast và BPDU Guard đúng chỗ.

Nguồn bài giảng: [video Buổi 21 trên YouTube](https://www.youtube.com/watch?v=j5tqelbUxZw).

## Dự phòng và cái giá của nó

| Mạng đáng tin cần | STP liên quan thế nào |
| --- | --- |
| Dự phòng | Có đường thay thế khi một link hỏng, mà không loop |
| Mở rộng | Càng nhiều switch càng cần kiểm soát loop |
| An toàn | Loop có thể làm sập cả mạng |
| Hiệu năng | Broadcast storm làm nghẽn mọi thứ |

## Vòng lặp tầng 2

[![Broadcast quay vòng khi ba switch nối thành tam giác](/assets/img/diagrams/ccna21-loop.svg)](/assets/img/diagrams/ccna21-loop.svg)

IP có TTL để gói lạc tự chết. **Ethernet frame không có TTL**, nên nó quay mãi. Switch flood broadcast và unknown unicast ra mọi cổng trừ cổng vào; nếu các switch tạo vòng thì frame quay về, lại bị flood tiếp. Hậu quả:

- **Broadcast storm**: frame nhân lên đến khi nghẽn hết. Trong tam giác S1–S2–S3, một ARP từ PC ở S1 được flood sang cả S2 và S3; S2 chuyển sang S3, S3 chuyển sang S2, rồi cả hai bản quay về S1 và S1 lại flood tiếp. PC chỉ gửi **một** gói, còn mạng thì không bao giờ xong việc với nó.
- **Bảng MAC nhảy loạn**: cùng một MAC lúc thấy ở cổng này, lúc cổng kia.
- Máy đích nhận trùng nhiều bản.

## STP làm gì?

STP (IEEE 802.1D) không rút dây, nó chỉ **chặn logic** một số cổng để mạng thành hình cây, không còn vòng. Link chính hỏng thì cổng bị chặn mở ra.

Các switch trao đổi **BPDU** (mỗi 2 giây) để thống nhất.

## Bước 1: Bầu Root Bridge

Ban đầu switch nào cũng tự nhận mình là root. So **Bridge ID**, **thấp nhất thắng**:

| Thành phần Bridge ID | Ghi chú |
| --- | --- |
| Priority | Mặc định 32768, chỉ đổi được theo bước 4096 |
| Extended System ID | VLAN ID, dùng khi STP chạy theo từng VLAN |
| MAC address | So khi priority bằng nhau, thấp hơn thắng |

Ví dụ VLAN 1: priority hiện ra là `32769` (32768 + 1). MAC dùng để so là MAC của cả switch, xem ở dòng `Address` dưới `Bridge ID` trong `show spanning-tree`. Đừng lấy MAC của từng cổng.

## Bước 2: Root Port

Mỗi switch **không phải root** chọn đúng một cổng tốt nhất về root, theo tổng **cost**:

| Tốc độ link | Cost |
| --- | --- |
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

Bằng nhau thì xét lần lượt: Bridge ID của switch hàng xóm → port ID của hàng xóm (priority, rồi số cổng), đều lấy thấp hơn.

## Bước 3: Designated Port và cổng bị chặn

Mỗi đoạn link có đúng một **designated port**, là cổng ở phía switch gần root hơn (bằng nhau thì Bridge ID thấp hơn). Mọi cổng trên root bridge đều là designated. Cổng không phải root port cũng không phải designated thì bị **block** (alternate).

| Vai trò | Ý nghĩa |
| --- | --- |
| Root Bridge | Gốc của cây |
| Root Port | Đường tốt nhất về root |
| Designated Port | Đại diện forward cho một segment |
| Alternate / Blocking | Đường dự phòng đang bị chặn |

### Ví dụ tam giác

[![Vai trò cổng STP trong tam giác ba switch](/assets/img/diagrams/ccna21-ket-qua-stp.svg)](/assets/img/diagrams/ccna21-ket-qua-stp.svg)

S1, S2, S3 nối đôi một bằng link FastEthernet, priority mặc định, MAC: S1 < S2 < S3.

1. S1 là root (MAC thấp nhất).
2. Root port của S2 là cổng nối S1 (cost 19, so với 38 nếu đi vòng qua S3). S3 cũng vậy.
3. Link S2–S3: cost về root bằng nhau (19), S2 có Bridge ID thấp hơn nên cổng S2 là designated, **cổng S3 bị chặn**.

## Trạng thái cổng

[![Các trạng thái cổng STP và thời gian chuyển](/assets/img/diagrams/ccna21-trang-thai-cong.svg)](/assets/img/diagrams/ccna21-trang-thai-cong.svg)

| Trạng thái | Chuyển dữ liệu | Học MAC | Thời gian |
| --- | --- | --- | --- |
| Blocking | Không | Không | Đến 20 giây (max age) |
| Listening | Không | Không | 15 giây |
| Learning | Không | Có | 15 giây |
| Forwarding | Có | Có | |
| Disabled | Không | Không | Cổng bị tắt |

Vì vậy STP cổ điển hội tụ mất 30 đến 50 giây. [Rapid STP](/writeups/ccna-theory/buoi-22-stp-tuning-etherchannel/) nhanh hơn nhiều.

## PortFast và BPDU Guard

PC cắm vào switch mà phải chờ đèn xanh là vì các bước trên.

| Tính năng | Dùng ở đâu | Làm gì |
| --- | --- | --- |
| PortFast | Cổng access nối PC, máy in, server | Vào forwarding ngay |
| BPDU Guard | Cổng không được phép có switch | Nhận BPDU thì đưa cổng vào `err-disabled` |

```text
interface range fa0/1 - 20
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
```

Không bật PortFast trên link giữa các switch.

Mở lại cổng `err-disabled`: gỡ switch lạ ra, rồi `shutdown` và `no shutdown`.

## Lệnh kiểm tra

```text
show spanning-tree
show spanning-tree vlan 1
show spanning-tree summary
show interfaces status err-disabled
```

Trong `show spanning-tree`: phần **Root ID** là root của VLAN đó, **Bridge ID** là switch bạn đang đứng. Thấy `This bridge is the root` là biết mình đang ở root.

## Thực hành

1. Nối ba switch thành tam giác, chờ hội tụ.
2. Dùng `show spanning-tree` trên cả ba, đoán trước cổng bị chặn rồi đối chiếu.
3. `shutdown` một link đang forward và đếm thời gian cổng dự phòng mở.

## Kinh nghiệm thực tế

- Đừng để root được chọn theo MAC: switch **cũ nhất** thường có MAC thấp nhất và sẽ thành root. Hãy đặt priority cho switch lõi.
- Mạng đột nhiên chậm, đèn nháy đồng loạt, CPU switch cao: nghi loop. Rút bớt dây dự phòng để cắt trước, điều tra sau.
- Đừng tắt STP "cho nhanh". Một người cắm nhầm hai đầu dây vào cùng switch là đủ làm sập tầng.

## Tự kiểm tra

1. Priority bằng nhau thì root được chọn theo gì?
2. Cost của link 1 Gbps?
3. Cổng Learning có chuyển dữ liệu không?
4. BPDU Guard làm gì khi nhận BPDU?

<details markdown="1">
<summary>Đáp án</summary>

1. MAC thấp nhất.
2. 4.
3. Không, chỉ học MAC.
4. Đưa cổng vào err-disabled.

</details>

[← Buổi 20](/writeups/ccna-theory/buoi-20-intervlan-routing/) · [Buổi 22: Tinh chỉnh STP và EtherChannel →](/writeups/ccna-theory/buoi-22-stp-tuning-etherchannel/)
