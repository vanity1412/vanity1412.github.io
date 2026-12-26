---
layout: page-toc
title: "CCNP - IS-IS"
permalink: /writeups/ccnp/isis/
toc: true
---

Config và lệnh trong trang này **chưa được chạy trên thiết bị**; hãy thử trong lab trước. Ý nghĩa các ghi chú trong bảng tài nguyên nằm ở [trang lộ trình](/writeups/ccnp/lo-trinh/#quy-ước-đánh-dấu).

## Hiểu Nhanh Trước Khi Đọc

Hãy hình dung mỗi router là một người đang vẽ bản đồ khu phố. Ai cũng kể cho hàng xóm biết mình nối với những đâu, hàng xóm chuyền lời tiếp, cuối cùng mọi người có cùng một tấm bản đồ và tự tìm đường ngắn nhất. IS-IS làm đúng việc đó. OSPF cũng vậy, nên nếu đã biết OSPF thì bạn chỉ cần học những chỗ hai bên làm khác nhau.

## 1. IS-IS Là Gì

IS-IS là giao thức định tuyến **link-state**: mỗi router mô tả các liên kết của mình, phát tán cho cả vùng, rồi tự chạy SPF (Dijkstra) trên bản đồ chung. Nguyên lý giống OSPF, khác ở ba điểm lớn:

| | OSPF | IS-IS |
| --- | --- | --- |
| Đóng gói | Trên IP, protocol 89 | Trực tiếp trên Layer 2, không cần IP |
| Ranh giới area | Theo interface | Theo router: cả router thuộc một area |
| Dữ liệu trao đổi | Nhiều loại LSA | Một loại LSP, bên trong là các TLV |

Nhà mạng hay chọn IS-IS làm IGP của core vì thêm tính năng chỉ cần thêm TLV (IPv6, traffic engineering, Segment Routing), và giao thức không bị tấn công qua IP từ xa.

Thuật ngữ OSI hay gặp: **IS** là router, **ES** là host, **PDU** là gói tin, **LSP** (Link State PDU) tương đương LSA.

### Theo Chân Một Lần Chạy SPF

Bốn router, số trên link là metric:

```text
      10
 R1 ------ R2
  |       /  \
40|    10/    \30
  |     /      \
 R3 --+    10   R4
  +-------------+
```

R1 tính đường tới mọi nơi bằng cách luôn "chốt" nút gần nhất chưa chốt:

| Bước | Chốt | Ứng viên còn lại (tổng metric, đi qua) |
| --- | --- | --- |
| 1 | R1 (0) | R2 (10), R3 (40, đi thẳng) |
| 2 | R2 (10) | R3 (**20**, qua R2), R4 (40, qua R2) |
| 3 | R3 (20) | R4 (**30**, qua R2 và R3) |
| 4 | R4 (30) | Hết |

Hai lần số giảm xuống ở bước 2 và 3 chính là lúc thuật toán tìm ra đường vòng rẻ hơn đường thẳng. Mọi router trong area có cùng bản đồ, nên kết quả của chúng khớp nhau và không sinh loop.

### Có Phải Bật CLNP Không?

Không. IS-IS dùng kiểu địa chỉ của OSI để đặt tên router, nhưng nó chạy ngay trên Ethernet và chỉ chở thông tin IPv4, IPv6. Các lệnh `show clns ...` là dấu vết lịch sử. Vì IS-IS dùng frame 802.3 chứ không phải Ethernet II, bắt gói sẽ thấy trường độ dài thay cho EtherType.

## 2. Địa Chỉ NET

[![Cấu trúc địa chỉ NET của IS-IS](/assets/img/diagrams/isis-net.svg)](/assets/img/diagrams/isis-net.svg)

Router IS-IS được định danh bằng **NET** (địa chỉ kiểu CLNS):

```text
49.0001 . 0000.0000.0001 . 00
└──┬──┘   └──────┬─────┘   └┬┘
 area        system ID      SEL
```

| Phần | Độ dài | Ghi nhớ |
| --- | --- | --- |
| Area | 1 đến 13 byte | `49` là dải dùng nội bộ |
| System ID | 6 byte | Duy nhất trong miền, giống router ID |
| SEL | 1 byte | Luôn là `00` với router |

Cách đặt system ID hay dùng: viết loopback `10.0.0.1` thành `010.000.000.001` rồi ngắt nhóm 4 số được `0100.0000.0001`. Nhìn LSDB là biết router nào. Một router có thể có nhiều NET khác area, nhưng system ID phải giống nhau.

## 3. Level 1, Level 2 Và Area

[![IS-IS level 1, level 2 và router L1/L2](/assets/img/diagrams/isis-level.svg)](/assets/img/diagrams/isis-level.svg)

| Loại router | Làm gì | Gần giống trong OSPF |
| --- | --- | --- |
| L1 | Chỉ biết topology trong area của mình | Router trong totally NSSA |
| L2 | Định tuyến giữa các area | Router backbone |
| L1/L2 | Giữ cả hai database, nối area vào backbone | ABR |

Quy tắc adjacency:

- **L1:** hai router phải cùng area.
- **L2:** không cần cùng area.
- L1-only không kết bạn được với L2-only.
- Mặc định trên Cisco là `level-1-2`. Core phẳng thường đặt cả miền là `level-2-only` để giảm một nửa database.

Backbone của IS-IS là chuỗi router L2 liên tục, không phải một area số 0.

### Đường Ra Khỏi Area Và ATT Bit

Mặc định route L2 **không** đi xuống L1. Router L1/L2 nối được sang area khác sẽ bật **ATT bit** trong LSP, và router L1 cài default route về router L1/L2 gần nhất. Hệ quả: đường đi ra có thể không tối ưu, vì L1 chỉ biết khoảng cách tới router L1/L2, không biết khoảng cách từ đó tới đích. Đường về có thể đi lối khác, gọi là định tuyến bất đối xứng.

Ví dụ bằng số. R1 là router L1, có hai lối ra C1 và C2. Đích X2 nằm ở area khác:

```text
        10 ---- C1 ---- 100
 R1 ---<                    >--- X2
        20 ---- C2 ----- 10
```

R1 chỉ thấy hai default: qua C1 metric 10, qua C2 metric 20. Nó chọn C1, tổng đường thật là 110. Trong khi đi C2 chỉ mất 30. R1 không sai, nó chỉ không được cho biết phần phía sau.

### Route Leaking Và Up/Down Bit

Để L1 chọn đúng lối ra, ta **leak** một số prefix L2 xuống L1 (RFC 5302), thường là loopback của các PE. Prefix được leak bị đánh dấu **down bit**, để router L1/L2 khác không đẩy ngược nó lên L2 và tạo loop.

```text
! IOS XE, trên C1 và C2
ip prefix-list PE-LO permit 10.0.0.0/24 ge 32
route-map LEAK permit 10
 match ip address prefix-list PE-LO
router isis CORE
 redistribute isis ip level-2 into level-1 route-map LEAK
```

```text
! IOS XR
router isis CORE
 address-family ipv4 unicast
  propagate level 2 into level 1 route-policy LEAK
```

Sau khi leak, R1 thấy X2 qua C1 là 110 và qua C2 là 30, nên chọn đúng. Trên IOS XE các route này hiện là `i ia`.

Thứ tự ưu tiên khi cùng một prefix có nhiều nguồn: L1 bình thường, rồi L2, rồi mới tới L1 có down bit.

Liên area trong IS-IS và OSPF thực chất hoạt động kiểu distance-vector: router biên chỉ quảng bá prefix và metric tốt nhất, không quảng bá topology. Nhờ vậy mới lọc và summarize được ở ranh giới area. Route cùng level (trong area) được ưu tiên hơn route liên level dù metric lớn hơn.

### Summarize Để Lỗi Không Lan

Mặc định mọi prefix L1 được chép lên L2. Hậu quả là một cổng chập chờn trong area này làm mọi router L2 phải xử lý LSP mới. Gộp prefix tại router L1/L2 sẽ che được chuyện đó:

```text
! IOS XE
router isis CORE
 summary-address 172.16.0.0 255.255.252.0 level-2
```

**Đừng summarize loopback của PE** nếu core chạy MPLS. LDP cần đúng /32 để có LSP đi trọn tới PE, gộp lại là LSP đứt giữa đường và VPN chết trong khi ping loopback vẫn thông.

### Backbone Bị Đứt Đôi

L2 phải liền mạch. Nếu hai nhóm router L2 chỉ nối được với nhau qua một router L1, backbone đã bị tách làm hai, dù cáp vẫn cắm đủ. Khi thấy thiếu route của cả một khu vực, hãy kiểm tra mọi router trên đường nối có chạy L2 không.

## 4. PDU Và Cách Lên Adjacency

[![Three-way handshake của IS-IS point-to-point](/assets/img/diagrams/isis-adj.svg)](/assets/img/diagrams/isis-adj.svg)

| Nhóm | PDU | Việc |
| --- | --- | --- |
| Hello (IIH) | P2P hello, L1 LAN hello, L2 LAN hello | Tìm và giữ neighbor |
| LSP | L1 LSP, L2 LSP | Mang thông tin link-state |
| CSNP | L1, L2 | "Mục lục": liệt kê mọi LSP đang có |
| PSNP | L1, L2 | "Phiếu yêu cầu" LSP còn thiếu, và xác nhận trên link P2P |

Địa chỉ MAC đích: `0180.c200.0014` (mọi L1 IS), `0180.c200.0015` (mọi L2 IS), `0900.2b00.0005` (hello P2P trên Cisco).

Neighbor lên `UP` khi mỗi bên thấy chính mình được nhắc đến trong hello của bên kia. Trạng thái `INIT` nghĩa là mới nghe được một chiều.

**Timer không cần khớp.** Mỗi router gửi holding time của mình trong hello, bên kia đếm theo đúng giá trị đó. Mặc định IOS: hello 10 giây, holding 30 giây.

**Hello padding:** hello được đệm cho đủ MTU của interface. Nhờ vậy lệch MTU bị phát hiện ngay: đầu MTU thấp bỏ gói hello quá lớn và không thấy gì, đầu MTU cao kẹt ở `INIT`.

## 5. Điều Kiện Lên Adjacency

| Điều kiện | OSPF | IS-IS |
| --- | --- | --- |
| Subnet mask khớp | Có (trừ P2P) | Không |
| Địa chỉ neighbor cùng subnet | Có | Có |
| Hello và dead timer khớp | Có | Không |
| MTU khớp | Có (kẹt ExStart) | Có (qua hello padding) |
| Cùng area | Có | Chỉ với L1 |
| Cùng network type | Nên | Bắt buộc, P2P và broadcast dùng hello khác nhau |
| Authentication khớp | Có | Có |
| System ID hay router ID duy nhất | Có | Có |

ACL Layer 3 không ảnh hưởng IS-IS. ACL MAC (Layer 2) thì có: chặn hello làm kẹt `INIT`, còn chỉ chặn MAC `0015` trên link P2P thì neighbor vẫn `UP` nhưng LSDB không đồng bộ.

## 6. Broadcast, DIS Và Point-to-Point

Trên mạng nhiều router chung segment, mỗi level bầu một **DIS**:

1. Priority cao nhất thắng (0 đến 127, mặc định 64).
2. Bằng nhau thì SNPA (địa chỉ MAC) cao nhất thắng.
3. **Có preempt:** router mạnh hơn vào sau chiếm quyền ngay. Không có DIS dự phòng.

DIS tạo **pseudonode LSP** đại diện cho segment (giống LSA type 2 của OSPF) và gửi CSNP định kỳ, mặc định 10 giây. Mọi router trên LAN đều kết bạn đầy đủ với nhau, không có trạng thái 2-Way như OSPF.

Link Ethernet chỉ nối hai router nên đặt **point-to-point**: không phải bầu DIS, không sinh pseudonode LSP, có xác nhận bằng PSNP nên hồi phục nhanh hơn.

So với DR của OSPF, DIS **ít quan trọng hơn**. DIS mất thì pseudonode cũ vẫn còn trong database tới khi có DIS mới, nên traffic không gián đoạn. Cái mất đi là CSNP định kỳ: nếu đúng lúc đó có LSP bị rớt thì việc phát hiện sẽ chậm lại.

Nếu nhiều router chung một mạng LAN, đặt priority 127 cho router ổn định nhất. Để mặc định thì router có MAC cao nhất làm DIS, và đó thường là thiết bị mới lắp.

## 7. Đọc Link-State Database

```text
R1#show isis database
IS-IS Level-1 Link State Database:
LSPID            LSP Seq Num  LSP Checksum  LSP Holdtime/Rcvd  ATT/P/OL
R1.00-00       * 0x000002E2   0xBC5F            1139/*         0/0/0
R2.00-00         0x0000000A   0x8E66            1165/1199      0/0/0
R2.01-00         0x00000001   0x7CD6            1014/1199      0/0/0
```

LSP ID gồm `system-id . pseudonode . fragment`. `00` ở giữa là LSP của router, khác `00` là pseudonode do DIS sinh. `*` là LSP của chính router đang gõ lệnh.

| Cột | Ý nghĩa |
| --- | --- |
| Seq Num | Số lớn hơn là bản mới hơn |
| Holdtime | Đếm ngược, mặc định từ 1200 giây |
| ATT | Router này nối được sang area khác |
| P | Partition repair, hầu như không dùng |
| OL | Overload: đừng đi xuyên qua router này |

**Overload bit** dùng khi bảo trì hoặc khi router vừa khởi động (chờ BGP hội tụ): traffic vòng qua đường khác, nhưng vẫn tới được chính router đó.

### TLV Hay Gặp

| TLV | Nội dung |
| --- | --- |
| 1 | Area address |
| 2 / 22 | Neighbor (narrow / wide) |
| 128, 130 / 135 | Prefix IPv4 (narrow / wide) |
| 129 | Giao thức hỗ trợ |
| 132 | Địa chỉ IPv4 của interface |
| 137 | Hostname |
| 232, 236 | Địa chỉ và prefix IPv6 |

## 8. Metric

Mặc định mỗi interface có metric **10**, không tính theo băng thông. Link 100 Mbps và 100 Gbps ngang nhau nếu không chỉnh tay.

| Kiểu | Metric mỗi link | Ghi chú |
| --- | --- | --- |
| Narrow | 6 bit (1 đến 63) | Mặc định trên IOS |
| Wide | 24 bit (link), 32 bit (prefix) | Cần cho TE và SR |

Luôn đặt `metric-style wide` trên toàn miền. Hai đầu khác kiểu metric thì adjacency vẫn lên nhưng thiếu route. Tổng metric của narrow bị giới hạn 1023.

Chuyển đổi mạng đang chạy theo ba lượt, xong hết mọi router mới sang lượt sau:

1. `metric-style transition` trên tất cả: gửi cả hai kiểu.
2. Kiểm tra mọi LSP đã có TLV wide.
3. `metric-style wide` trên tất cả, rồi mới dùng metric lớn hơn 63.

## 9. IPv6 Và Multi-Topology

IS-IS mang IPv6 bằng TLV mới, không cần giao thức thứ hai. Mặc định IOS XE chạy **single topology**: IPv4 và IPv6 chung một cây SPF, nên mọi link phải bật cả hai, nếu không traffic IPv6 có thể bị hút vào link chỉ có IPv4 và rơi mất. **Multi-topology** tính hai cây riêng, dùng khi IPv6 chưa phủ hết mạng.

**Bẫy khi trộn XE với XR:** IOS XE mặc định single topology, IOS XR mặc định **multi-topology**. Hai bên vẫn lên neighbor, IPv4 vẫn chạy, chỉ route IPv6 biến mất, vì mỗi bên ghi prefix vào một loại TLV khác nhau. Sửa bằng cách cho cả hai giống nhau:

```text
! Cách 1: IOS XR về single
router isis CORE
 address-family ipv6 unicast
  single-topology
! Cách 2: IOS XE lên multi (cần wide metric)
router isis CORE
 metric-style wide
 address-family ipv6
  multi-topology
```

Khi chuyển dần từng router, dùng `multi-topology transition` để gửi cả hai kiểu trong thời gian chuyển.

Ở single topology, tắt IPv6 trên **một** router có thể làm rớt cả neighbor, kéo theo mất luôn IPv4.

## 10. Cấu Hình

IOS XE:

```text
router isis CORE
 net 49.0001.0100.0000.0001.00
 is-type level-2-only
 metric-style wide
 log-adjacency-changes
 passive-interface Loopback0
!
interface Loopback0
 ip address 10.0.0.1 255.255.255.255
 ip router isis CORE
!
interface GigabitEthernet1
 ip address 10.0.12.1 255.255.255.0
 ip router isis CORE
 isis network point-to-point
 isis metric 100
```

IOS XR đặt tính năng dưới `address-family`:

```text
router isis CORE
 is-type level-2-only
 net 49.0001.0100.0000.0001.00
 address-family ipv4 unicast
  metric-style wide
 !
 interface Loopback0
  passive
  address-family ipv4 unicast
 !
 interface GigabitEthernet0/0/0/0
  point-to-point
  address-family ipv4 unicast
   metric 100
```

### Xác Thực

IS-IS xác thực ở hai chỗ, và thiếu một trong hai sẽ ra hai triệu chứng khác nhau:

| Chỗ cấu hình | Bảo vệ | Nếu sai |
| --- | --- | --- |
| Interface | Hello | Neighbor không lên, hoặc một đầu kẹt `INIT` |
| `router isis`, level-1 | LSP, CSNP, PSNP của L1 | Neighbor `UP` nhưng thiếu LSP L1 |
| `router isis`, level-2 | LSP, CSNP, PSNP của L2 | Neighbor `UP` nhưng thiếu LSP L2 |

```text
! IOS XE
key chain ISIS-KEY
 key 1
  key-string <chuoi-bi-mat>
!
router isis CORE
 authentication mode md5 level-2
 authentication key-chain ISIS-KEY level-2
!
interface GigabitEthernet1
 isis authentication mode md5
 isis authentication key-chain ISIS-KEY
```

Trên IOS XR là `hello-password` dưới interface và `lsp-password` dưới `router isis`.

### Mấy Dòng Nên Có Trong Core

```text
router isis CORE
 set-overload-bit on-startup wait-for-bgp
!
interface GigabitEthernet1
 bfd interval 50 min_rx 50 multiplier 3
 isis bfd
```

Dòng đầu giải quyết một lỗi khó thấy: router vừa khởi động, IS-IS hội tụ trong vài giây nhưng BGP cần vài phút. Trong khoảng đó, router hút traffic về rồi bỏ vì chưa có route BGP. Overload bit bảo mọi người tạm đi vòng.

## 11. Xử Lý Sự Cố

| Lệnh | Xem gì |
| --- | --- |
| `show isis neighbors` | Trạng thái, level, holding time |
| `show clns interface` | Interface có bật IS-IS không, level, network type |
| `show isis database detail` | TLV, metric, ATT, OL, down bit |
| `show ip route isis` | `i L1`, `i L2`, `i ia` (liên level) |
| `debug isis adj-packets` | Lý do hello bị bỏ |

| Triệu chứng | Nguyên nhân cần kiểm tra |
| --- | --- |
| Không thấy neighbor ở cả hai đầu | Lệch circuit type, khác area khi L1, khác subnet, một bên P2P một bên broadcast, sai password |
| Một đầu `INIT`, đầu kia trống | Lệch MTU, hoặc ACL MAC chặn hello |
| Neighbor `UP` nhưng thiếu LSP | Lọc MAC của LSP và SNP, sai password LSP |
| Có LSP nhưng thiếu route | Lệch narrow và wide metric |
| L1 đi lối ra không tối ưu | Chỉ có default theo ATT bit, cần route leaking |

`no isis hello padding` làm adjacency lên khi lệch MTU, nhưng chỉ che lỗi: LSP lớn vẫn có thể bị rơi. Sửa MTU mới đúng.

## 12. Câu Hỏi Tự Kiểm Tra

1. Vì sao hai router khác area vẫn kết bạn được?
2. Router L1 biết đường ra ngoài area bằng cách nào?
3. `R3.02-00` là LSP gì?
4. Lệch hello timer có làm mất neighbor không?
5. Một đầu neighbor ở `INIT`, đầu kia không thấy gì. Nghi ngờ đầu tiên?
6. Down bit dùng để làm gì?
7. XE và XR lên neighbor bình thường, IPv4 đủ route, IPv6 trống. Nghi gì?
8. Vì sao không nên summarize loopback PE trong core MPLS?

<details markdown="1"><summary>Xem đáp án</summary>

1. Vì adjacency L2 không yêu cầu cùng area.
2. Router L1/L2 bật ATT bit, L1 cài default route về nó.
3. Pseudonode LSP số 02 do R3 sinh ra khi làm DIS.
4. Không. Mỗi bên dùng holding time mà bên kia gửi.
5. Lệch MTU. Đầu đang `INIT` là đầu MTU cao.
6. Đánh dấu prefix đã leak xuống L1 để không bị đẩy ngược lên L2.
7. Một bên single topology, một bên multi-topology.
8. LDP cần đúng /32 thì LSP mới đi trọn từ PE tới PE.

</details>

## Nguồn Tham Khảo

- CCNP SP Study Guide: [Troubleshooting IS-IS adjacencies](https://ccnp-sp.gitbook.io/studyguide/routing/isis/troubleshooting-isis-adjacencies), [Multitopology](https://ccnp-sp.gitbook.io/studyguide/routing/isis/multitopology), [Interarea routing is distance-vector](https://ccnp-sp.gitbook.io/studyguide/routing/isis/interarea-routing-is-distance-vector), [LSPDB](https://ccnp-sp.gitbook.io/studyguide/routing/isis/basic-isis-lspdb)
- [IS-IS Labs](https://isis.bgplabs.net/): multilevel, route leaking, summarization, metric, DIS và xác thực. Có lab chạy bằng phần mềm miễn phí
- Đọc thêm: [RFC 1195](https://www.rfc-editor.org/rfc/rfc1195), [RFC 5302](https://www.rfc-editor.org/rfc/rfc5302), [RFC 5305](https://www.rfc-editor.org/rfc/rfc5305)

## Tài nguyên

| Nhóm | Link | Hợp để | Lời giải | Lưu ý |
|---|---|---|---|---|
| Lý thuyết | [CCNP SP: IS-IS](https://ccnp-sp.gitbook.io/studyguide/routing/isis.md), [LSPDB](https://ccnp-sp.gitbook.io/studyguide/routing/isis/basic-isis-lspdb.md), [Multitopology](https://ccnp-sp.gitbook.io/studyguide/routing/isis/multitopology.md), [Inter-area là distance vector](https://ccnp-sp.gitbook.io/studyguide/routing/isis/interarea-routing-is-distance-vector.md) (đều theo mục lục) | Đọc nền theo SPCOR | Không áp dụng | Tài liệu không chính thức |
| Lý thuyết | [NetworkLessons IS-IS](https://networklessons.com/is-is) | Giải thích dễ hiểu, 9 bài | Config có trong bài | Chưa rõ bài nào miễn phí |
| Lý thuyết | [Cisco 8000 XR IS-IS](https://www.cisco.com/c/en/us/td/docs/iosxr/cisco8000/is-is/isis-config-guide-cisco8000.html) | Tra cứu XR | Không áp dụng | Trang mở được chỉ là mục lục |
| Lý thuyết | [RFC 5302](https://www.rfc-editor.org/rfc/rfc5302.html), [RFC 5304](https://www.rfc-editor.org/rfc/rfc5304.html), [RFC 5310](https://www.rfc-editor.org/info/rfc5310/) (chưa mở kiểm tra) | Route leaking và authentication | Không áp dụng | Khó đọc, dùng để tra |
| Video | [IS-IS Fundamentals](https://www.youtube.com/watch?v=o1k1TlxL5Dk), [IS-IS Basics For Humans](https://www.youtube.com/watch?v=jWdD8SCwzHk), [IS-IS For Beginners](https://www.youtube.com/watch?v=taF5IEihlDY), [IS-IS Overview](https://www.youtube.com/watch?v=G5kRCWFiOiA) (chưa mở kiểm tra) | Ôn nhanh | Không áp dụng | Chưa rõ kênh, độ dài, chất lượng |
| Video | [Tutorial 01](https://www.youtube.com/watch?v=-zqdEO9eHF0), [Tutorial 05](https://www.youtube.com/watch?v=yfB3K7qB34o) (chưa mở kiểm tra) | Series đánh số | Không áp dụng | Chưa tìm thấy playlist đầy đủ |
| Lab | [IS-IS labs](https://isis.bgplabs.net/): [P2P](https://isis.bgplabs.net/basic/3-p2p/), [metric](https://isis.bgplabs.net/basic/4-metric/), [DIS](https://isis.bgplabs.net/feature/2-dis/), [MD5](https://isis.bgplabs.net/feature/3-md5/), [multilevel](https://isis.bgplabs.net/advanced/1-multilevel/), [summarization](https://isis.bgplabs.net/advanced/3-summarization/) (trang con theo mục lục) | **Nguồn lab IS-IS tốt nhất**, từ cơ bản đến SR-MPLS | Trang mục lục không nói rõ | Nhiều image của hãng phải tự build |
| Lab | [Route leaking](https://isis.bgplabs.net/advanced/2-route-leak/) | Leak /32 từ L2 xuống L1, 5 router | Chỉ có output mong đợi, không có config | FRR không làm được bài này |
| Lab | [IS-IS lab challenge](https://ccnp-sp.gitbook.io/studyguide/labs/lab-challenges/isis.md) (theo mục lục) | Tự kiểm tra sau khi học | Chưa kiểm tra | Chưa rõ platform |

## Bài tự soạn

1. **Hai đường ra.** R1 là L1-only; R2 và R3 là L1/L2 cùng area với R1; R4 là L2 ở area khác. Trước khi gõ lệnh, dự đoán R1 chọn R2 hay R3 để ra ngoài, rồi đổi metric để đảo lựa chọn. Đạt khi giải thích được bằng ATT bit và metric.
2. **Lệch MTU.** Đặt một đầu link 1500, đầu kia 1400, giữ hello padding. Ghi dự đoán trước.

   <details markdown="1"><summary>Xem đáp án</summary>

   đầu 1500 thấy INIT, đầu 1400 không thấy neighbor.

   </details>
3. **Đếm LSP.** Nối ba router vào một LAN, tìm pseudonode LSP, đổi priority để chuyển DIS. Sau đó dùng hai router với P2P và chỉ ra LSP nào biến mất.

## Bài Liên Quan Trên Blog

- [IS-IS trên Junos](/writeups/learn-juniper/isis-user-guide/)
- [Lab IS-IS 3 router trên Junos](/writeups/learn-juniper/isis-3-router-export-policy-lab/)
