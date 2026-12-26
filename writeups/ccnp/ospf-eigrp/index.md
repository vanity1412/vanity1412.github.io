---
layout: page-toc
title: "CCNP - OSPF và EIGRP"
permalink: /writeups/ccnp/ospf-eigrp/
toc: true
---

Config và lệnh trong trang này **chưa được chạy trên thiết bị**; hãy thử trong lab trước. Ý nghĩa các ghi chú trong bảng tài nguyên nằm ở [trang lộ trình](/writeups/ccnp/lo-trinh/#quy-ước-đánh-dấu).

Phần EIGRP đầy đủ nằm ở [trang EIGRP](/writeups/ccnp/eigrp/) và [lab EIGRP](/writeups/ccnp/eigrp-lab/).

## Hiểu Nhanh Trước Khi Đọc

Hai giao thức này cùng trả lời câu hỏi "đi đường nào trong mạng của mình". OSPF cho mỗi router cả tấm bản đồ rồi tự tính. EIGRP thì hỏi hàng xóm "từ chỗ bạn tới đó bao xa" và giữ sẵn một đường dự phòng nếu chứng minh được nó không bị loop.

## 1. OSPF Hoạt Động Thế Nào

OSPF là IGP **link-state**, chạy trực tiếp trên IP (protocol 89). Router lập neighbor, đồng bộ **LSDB** trong area, rồi chạy SPF để tính đường. OSPFv2 dành cho IPv4, OSPFv3 cho IPv6 (và cả IPv4 bằng address family).

| Gói | Việc | Gửi tới |
| --- | --- | --- |
| Hello | Tìm và giữ neighbor | Multicast `224.0.0.5` |
| DBD | Mô tả LSDB bằng header LSA | Unicast (point-to-point: `224.0.0.5`) |
| LSR | Xin LSA còn thiếu | Unicast (point-to-point: `224.0.0.5`) |
| LSU | Gửi nội dung LSA | Multicast hoặc unicast |
| LSAck | Xác nhận | Multicast hoặc unicast |

`224.0.0.6` là địa chỉ DR và BDR nghe.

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

## 2. Các Trạng Thái Neighbor

| State | Chuyện đang xảy ra |
| --- | --- |
| Down | Chưa nghe gì, hoặc dead timer hết |
| Init | Nhận hello nhưng chưa thấy router ID của mình trong đó |
| 2-Way | Đã thấy nhau. Trên broadcast, hai DROther dừng ở đây là bình thường |
| ExStart | Chọn master và slave (router ID cao làm master), MTU được kiểm tra ở gói DBD |
| Exchange | Trao đổi header LSA |
| Loading | Xin và nhận LSA còn thiếu |
| Full | LSDB đã đồng bộ |

Muốn thấy DROther dừng ở 2-Way cần ít nhất bốn router chung segment.

## 3. Điều Kiện Lên Neighbor

Phải khớp: area, authentication, subnet và mask (trừ point-to-point), hello và dead interval, loại area (stub, NSSA). Router ID phải **khác nhau**.

Cờ trong hello cho biết loại area: `E=1` là area thường, `E=0` là stub, `N=1` là NSSA. Phần "totally" không được báo trong hello, nên chỉ ABR cần `no-summary`.

| Lỗi | Triệu chứng |
| --- | --- |
| Lệch area, timer, mask, stub flag, password, trùng router ID | Không thấy neighbor |
| ACL chặn protocol 89 chiều vào ở một đầu | Đầu không có ACL kẹt `INIT`, đầu kia trống |
| Lệch MTU | Kẹt `EXSTART` hoặc `EXCHANGE`, rồi rớt vì truyền lại quá nhiều |
| Multicast qua được, unicast bị chặn | Cũng kẹt `EXSTART`/`EXCHANGE` |
| Một đầu broadcast, một đầu point-to-point | **Vẫn lên Full**, nhưng log `NET_TYPE_MISMATCH` và route có thể không được cài |

ACL chiều **ra** không chặn được gói do chính router sinh ra. `ip ospf mtu-ignore` làm neighbor lên khi lệch MTU, nhưng nên sửa MTU.

### Tìm Lỗi Neighbor Theo Thứ Tự

Đừng nhớ từng dòng trong bảng trên. Hãy hỏi neighbor đang dừng ở đâu:

1. **Trống trơn.** Router chưa chấp nhận hello nào. Xem `show ip ospf interface`: có dòng `No Hellos (Passive interface)` không, area đúng không, timer bao nhiêu. Rồi `debug ip ospf hello`, thông báo `Mismatched hello parameters` in kèm hai cột, `R` là giá trị nhận được và `C` là giá trị của mình.
2. **`INIT`.** Mình nghe được họ, họ không nghe được mình. Lỗi nằm ở **đầu kia**: ACL chiều vào chỉ cho TCP, UDP, ICMP mà quên `permit ospf any any`.
3. **`EXSTART` hoặc `EXCHANGE`.** Multicast qua, gói DBD (unicast trên mạng broadcast) thì không. So `show interface | include MTU` hai đầu, rồi ping với `size 1500 df-bit`.
4. **`2WAY`.** Bình thường giữa hai DROther.
5. **`FULL` mà thiếu route.** Neighbor không còn là vấn đề. Xem loại area, bộ lọc, network type.

## 4. Network Type, DR Và BDR

| Network type | DR/BDR | Hello / dead | Hay gặp ở |
| --- | --- | --- | --- |
| Broadcast | Có | 10 / 40 | Ethernet (mặc định) |
| Point-to-point | Không | 10 / 40 | Serial, Ethernet nối hai router |
| Non-broadcast | Có, khai neighbor tay | 30 / 120 | Frame Relay cũ |
| Point-to-multipoint | Không | 30 / 120 | Hub and spoke |

Bầu DR: priority cao nhất (mặc định 1, bằng 0 là không tham gia), hòa thì router ID cao nhất. **Không preempt**: router mạnh hơn vào sau phải chờ DR và BDR hiện tại mất.

Link Ethernet giữa hai router nên đặt point-to-point: lên nhanh hơn vì khỏi chờ bầu DR.

## 5. Area Và Các Loại LSA

[![Phạm vi của các loại LSA trong OSPF nhiều area](/assets/img/diagrams/ospf-lsa.svg)](/assets/img/diagrams/ospf-lsa.svg)

[![Các loại area đặc biệt và LSA được phép](/assets/img/diagrams/ospf-area-types.svg)](/assets/img/diagrams/ospf-area-types.svg)

Mọi area phải nối vào **area 0**. **ABR** nằm giữa các area, **ASBR** đưa route ngoài vào OSPF.

| LSA | Ai sinh | Nội dung | Phạm vi |
| --- | --- | --- | --- |
| 1 Router | Mọi router | Link và cost của router | Trong area |
| 2 Network | DR | Các router trên segment | Trong area |
| 3 Summary | ABR | Prefix của area khác | Sang area khác |
| 4 ASBR summary | ABR | Đường tới ASBR | Sang area khác |
| 5 External | ASBR | Route ngoài | Toàn miền (trừ stub, NSSA) |
| 7 NSSA external | ASBR trong NSSA | Route ngoài | Trong NSSA, ABR đổi thành type 5 |

| Loại area | Chặn | Được redistribute trong area |
| --- | --- | --- |
| Thường | Không | Có |
| Stub | Type 4, 5 (nhận default) | Không |
| Totally stubby | Type 3, 4, 5 (trừ default) | Không |
| NSSA | Type 4, 5 | Có, bằng type 7 |
| Totally NSSA | Type 3, 4, 5 | Có, bằng type 7 |

NSSA thường **không tự có default route**. Muốn có thì khai `area 2 nssa default-information-originate` trên ABR. Totally NSSA (`area 2 nssa no-summary`) thì ABR tự đẩy default xuống.

Area không chạm được vào area 0 có thể nối tạm bằng **virtual link** xuyên qua một area thường. Đó là miếng vá, không phải thiết kế.

Cách dễ nhớ các LSA: type 1 và 2 vẽ **bản đồ** trong area. Type 3 chỉ là **lời kể** của ABR: "tôi tới được prefix này với giá này". Vì vậy OSPF chỉ là link-state bên trong area, còn giữa các area nó cư xử như distance-vector. Cũng vì vậy chỉ summarize và lọc được ở ranh giới area.

### NSSA Đổi Type 7 Thành Type 5 Thế Nào

NSSA có hai ABR thì chỉ **một** ABR làm việc đổi, là router có router ID cao nhất. Nhưng traffic không nhất thiết đi qua nó. LSA type 5 mang theo **forwarding address**, tức địa chỉ của ASBR, và mọi router tự tính đường ngắn nhất tới địa chỉ đó.

Hệ quả bất ngờ: nếu bạn lọc mất prefix chứa forwarding address ở ABR, route ngoài cũng biến mất theo, dù LSA type 5 vẫn nằm trong database.

Thứ tự ưu tiên route: intra-area `O`, inter-area `O IA`, external type 1 `E1`, external type 2 `E2`. `E2` (mặc định) giữ nguyên metric gán lúc redistribute, `E1` cộng thêm cost nội bộ.

**Cost** bằng băng thông tham chiếu chia băng thông interface. Mặc định tham chiếu 100 Mbps nên mọi link từ 100 Mbps trở lên đều cost 1. Đặt `auto-cost reference-bandwidth` giống nhau trên mọi router.

### OSPFv3 Khác Gì

OSPFv3 tách **bản đồ** khỏi **địa chỉ**, giống cách IS-IS làm:

| LSA | OSPFv2 | OSPFv3 |
| --- | --- | --- |
| Type 1, 2 | Có cả topology lẫn prefix | Chỉ còn topology |
| Type 3 | Summary | Đổi tên thành Inter-area prefix |
| Type 8 (Link) | Không có | Địa chỉ link-local, chỉ gửi trên link đó |
| Type 9 (Intra-area prefix) | Không có | Prefix của router và segment |

Lợi ích: đổi địa chỉ IP không còn buộc cả area chạy lại SPF đầy đủ. Next hop của route OSPFv3 là địa chỉ link-local, lấy từ LSA type 8. Router ID vẫn là số 32 bit và phải đặt tay nếu router không có địa chỉ IPv4 nào.

### Xác Thực

| Type | Cách làm |
| --- | --- |
| 0 | Không xác thực |
| 1 | Mật khẩu dạng chữ thường, bắt gói là đọc được |
| 2 | MD5 hoặc HMAC-SHA |

Dữ liệu OSPF **không được mã hóa** ở cả ba loại. HMAC-SHA phải dùng key chain, và key chain còn cho phép đổi khóa mà không rớt neighbor:

```text
key chain OSPF-KEY
 key 1
  key-string <chuoi-bi-mat>
  cryptographic-algorithm hmac-sha-256
!
interface GigabitEthernet1
 ip ospf authentication key-chain OSPF-KEY
```

## 6. Cấu Hình OSPF

```text
! IOS XE
router ospf 1
 router-id 1.1.1.1
 auto-cost reference-bandwidth 100000
 passive-interface default
 no passive-interface GigabitEthernet1
!
interface GigabitEthernet1
 ip ospf 1 area 0
 ip ospf network point-to-point
!
! area đặc biệt
router ospf 1
 area 1 stub
 area 2 nssa no-summary
 area 3 range 10.3.0.0 255.255.0.0
```

```text
! IOS XR
router ospf 1
 router-id 1.1.1.1
 area 0
  interface Loopback0
   passive enable
  !
  interface GigabitEthernet0/0/0/0
   network point-to-point
```

Kiểm tra: `show ip ospf neighbor`, `show ip ospf interface brief`, `show ip ospf database`, `show ip route ospf`. Tìm nguyên nhân: `debug ip ospf adj`, `debug ip ospf hello`.

Một bẫy của SP: khi bật LDP-IGP sync mà không tìm thấy LDP neighbor, IOS XE có thể **không gửi hello OSPF**, interface hiện `waiting for LDP`. Đặt `mpls ldp igp sync holddown` để sau một thời gian vẫn lên adjacency.

## 7. EIGRP: Ý Tưởng Chính

[![Successor và feasible successor](/assets/img/diagrams/eigrp-fs.svg)](/assets/img/diagrams/eigrp-fs.svg)

EIGRP là distance-vector nâng cao, chạy trên IP protocol 88, multicast `224.0.0.10`. Nó chỉ gửi cập nhật khi có thay đổi và dùng thuật toán **DUAL** để đổi đường không loop.

| Thuật ngữ | Nghĩa |
| --- | --- |
| Reported distance (RD) | Metric tới đích theo neighbor báo |
| Feasible distance (FD) | Metric tốt nhất của mình |
| Successor | Neighbor cho đường tốt nhất |
| Feasible successor | Đường dự phòng đã chứng minh không loop |
| Feasibility condition | **RD của đường dự phòng < FD** |
| Active | Mất đường, không có feasible successor, đang gửi query |
| SIA | Query quá khoảng 3 phút không được trả lời |

Muốn lên neighbor: cùng số AS, K-value khớp (mặc định K1=K3=1), cùng subnet, authentication khớp. Hello và hold **không** cần khớp (5 và 15 giây trên LAN).

Metric mặc định tính từ băng thông nhỏ nhất trên đường và tổng delay. AD là 90 cho route nội bộ, 170 cho external.

### Tập Xét Feasible Successor

R1 có ba neighbor cùng biết đường tới `10.9.9.0/24`:

| Qua | RD (neighbor báo) | Metric tổng từ R1 |
| --- | --- | --- |
| R2 | 1000 | **2000** |
| R3 | 1500 | 3000 |
| R4 | 2500 | 2800 |

- **Successor** là R2, FD bằng 2000.
- **R3** có RD 1500 < 2000, nên là feasible successor. R2 mất là chuyển sang ngay, không cần hỏi ai.
- **R4** có tổng nhỏ hơn R3, nhưng RD 2500 không nhỏ hơn 2000. Nó bị loại, vì đường của R4 **có thể** đi vòng qua chính R1.

Điều kiện này an toàn nhưng khắt khe: nó loại cả những đường thật ra không loop. Khi không còn feasible successor nào, R1 chuyển route sang Active và hỏi mọi neighbor.

Với `variance 2`, giới hạn là 4000. R3 được dùng chung với R2. R4 vẫn không, dù 2800 < 4000.

### Unequal-Cost Load Balancing

`variance N` cho phép dùng thêm đường có metric nhỏ hơn `N × FD`, **và** đường đó vẫn phải đạt feasibility condition.

### Thu Hẹp Phạm Vi Query

SIA thường do query lan quá rộng. Có hai cách chặn hay dùng:

- **`eigrp stub`** trên router chi nhánh. Hub biết chi nhánh không phải đường đi tiếp nên không hỏi.
- **Summary** ở biên. Router chỉ biết route gộp sẽ trả lời ngay là không có đường, không hỏi tiếp.

Router chi nhánh nối hai hub mà không đặt stub rất nguy hiểm: khi link giữa hai hub đứt, chi nhánh trở thành đường trung chuyển.

## 8. Cấu Hình EIGRP (Named Mode)

```text
router eigrp CORE
 address-family ipv4 unicast autonomous-system 100
  network 10.0.0.0
  eigrp router-id 1.1.1.1
  af-interface default
   passive-interface
  exit-af-interface
  af-interface GigabitEthernet1
   no passive-interface
   summary-address 10.1.0.0 255.255.0.0
  exit-af-interface
  topology base
   variance 2
  exit-af-topology
```

Kiểm tra: `show ip eigrp neighbors`, `show ip eigrp topology all-links`, `show ip eigrp topology active`.

## 9. OSPF, EIGRP Hay IS-IS?

| | OSPF | EIGRP | IS-IS |
| --- | --- | --- | --- |
| Kiểu | Link-state | Distance-vector nâng cao | Link-state |
| Chạy trên | IP 89 | IP 88 | Layer 2 |
| Đường dự phòng tính sẵn | LFA | Feasible successor | LFA, TI-LFA |
| Hợp với | Doanh nghiệp, nhà mạng | Doanh nghiệp dùng Cisco | Core nhà mạng |
| MPLS TE, Segment Routing | Có | Không | Có |

Dòng cuối là lý do EIGRP không có mặt trong core nhà mạng. Nó vẫn được dùng làm giao thức giữa PE và CE.

## OSPF: Phần Cấu Hình Theo Đề ENARSI

Cấu hình trong mục này **chưa được chạy trên thiết bị**. Thực hành ở [lab OSPF](/writeups/ccnp/ospf-lab/).

### Network type

| Type | DR/BDR | Neighbor | Hello / Dead |
| --- | --- | --- | --- |
| Broadcast | Có | Tự tìm | 10 / 40 |
| Point-to-point | Không | Tự tìm | 10 / 40 |
| Non-broadcast | Có | Khai `neighbor` | 30 / 120 |
| Point-to-multipoint | Không | Tự tìm | 30 / 120 |
| Point-to-multipoint non-broadcast | Không | Khai `neighbor` | 30 / 120 |

Trên mạng hub-and-spoke dùng broadcast hoặc non-broadcast, **hub phải là DR**: đặt `ip ospf priority 0` ở các spoke.

### Summarization

```text
router ospf 1
 area 1 range 10.1.0.0 255.255.252.0
 summary-address 172.16.0.0 255.255.252.0
```

`area range` dùng ở **ABR** cho route liên area; `summary-address` dùng ở **ASBR** cho route ngoài. Cả hai cài route về Null0.

### Virtual link, default, xác thực

```text
router ospf 1
 area 1 virtual-link 2.2.2.2
 default-information originate always
 area 0 authentication message-digest
!
interface GigabitEthernet0/0
 ip ospf message-digest-key 1 md5 <chuoi-bi-mat>
```

- Virtual link khai ở **hai ABR**, dùng **router ID** của đầu kia, đi xuyên một area không phải stub.
- Không có `always` thì router chỉ phát default khi nó đang có default trong bảng.
- Virtual link thuộc area 0, nên bật xác thực area 0 thì virtual link cũng phải có.

### OSPFv3 với address family

```text
router ospfv3 1
 address-family ipv4 unicast
  router-id 1.1.1.1
 address-family ipv6 unicast
  router-id 1.1.1.1
!
interface GigabitEthernet0/0
 ospfv3 1 ipv4 area 0
 ospfv3 1 ipv6 area 0
```

OSPFv3 chạy trên địa chỉ **link-local**, nên cổng phải bật IPv6 kể cả khi chở IPv4. Router ID vẫn là số 32 bit.

## 10. Câu Hỏi Tự Kiểm Tra

1. Neighbor kẹt ở `EXSTART`. Hai nguyên nhân hay gặp?
2. Hai DROther hiện `2WAY` với nhau. Có lỗi không?
3. NSSA khác stub ở điểm nào?
4. `E1` và `E2` khác nhau ra sao?
5. Đường dự phòng EIGRP có RD bằng FD. Có được làm feasible successor không?
6. Lệch hello timer: OSPF và EIGRP xử lý khác nhau thế nào?
7. R1 thấy R2 ở `INIT`, R2 không thấy R1. Xem ACL trên router nào?
8. NSSA có hai ABR. Mấy ABR đổi type 7 thành type 5, và traffic có bắt buộc đi qua nó không?

<details markdown="1"><summary>Xem đáp án</summary>

1. Lệch MTU, hoặc unicast giữa hai router bị chặn.
2. Không, đó là hành vi đúng.
3. NSSA cho phép redistribute route ngoài bằng LSA type 7.
4. E1 cộng cost nội bộ tới ASBR, E2 thì không.
5. Không. RD phải nhỏ hơn hẳn FD.
6. OSPF không lên neighbor, EIGRP vẫn lên.
7. Trên R2, chiều vào. R2 không nhận được hello của R1.
8. Một, router có router ID cao nhất. Không bắt buộc: các router tính đường theo forwarding address.

</details>

## Nguồn Tham Khảo

- CCNP SP Study Guide: [Troubleshooting OSPF adjacencies](https://ccnp-sp.gitbook.io/studyguide/routing/ospf/troubleshooting-ospf-adjacencies), [OSPFv3 LSA types](https://ccnp-sp.gitbook.io/studyguide/routing/ospf/ospfv3-lsa-types), [Type 7 to Type 5](https://ccnp-sp.gitbook.io/studyguide/routing/ospf/type-7-to-type-5-translation)
- khanhvc blog: [các bài lab OSPF](https://khanhvc.blogspot.com/search/label/OSPF) và [EIGRP làm PE-CE](https://khanhvc.blogspot.com/2019/11/bai-5-mpls-layer-3-vpn-pece-bgpeigrp.html)
- Đọc thêm: [RFC 2328](https://www.rfc-editor.org/rfc/rfc2328), [RFC 5340](https://www.rfc-editor.org/rfc/rfc5340), [RFC 7868](https://www.rfc-editor.org/rfc/rfc7868)

## Tài nguyên

| Nhóm | Link | Hợp để | Lời giải | Lưu ý |
|---|---|---|---|---|
| Lý thuyết | [CCNP SP: OSPF](https://ccnp-sp.gitbook.io/studyguide/routing/ospf.md), [lỗi adjacency](https://ccnp-sp.gitbook.io/studyguide/routing/ospf/troubleshooting-ospf-adjacencies.md), [type 7 sang 5](https://ccnp-sp.gitbook.io/studyguide/routing/ospf/type-7-to-type-5-translation.md), [OSPFv3 LSA](https://ccnp-sp.gitbook.io/studyguide/routing/ospf/ospfv3-lsa-types.md) (theo mục lục) | Bù phần NSSA và OSPFv3 | Không áp dụng | Tài liệu không chính thức |
| Lý thuyết | [Cisco: EIGRP common issues](https://www.cisco.com/c/en/us/support/docs/ip/enhanced-interior-gateway-routing-protocol-eigrp/118974-technote-eigrp-00.html), [RFC 7868](https://www.rfc-editor.org/rfc/rfc7868.html) (RFC chưa mở kiểm tra) | Troubleshoot EIGRP | Có cách xử lý từng lỗi | Không phải bài nhập môn |
| Video | [Practical OSPF](https://www.youtube.com/playlist?list=PLIFyRwBY_4bSkwy0-im5ERL-_CeBxEdx3), kênh Practical Networking (chỉ xác nhận tên và kênh) | Học OSPF theo series | Không áp dụng | Chưa rõ số video |
| Video | [OSPF trên IOS XR](https://m.youtube.com/watch?v=3cHu6JiNNUU), [EIGRP Stub Routing](https://www.youtube.com/watch?v=m5nE0FuORj4), [EIGRP Named Mode](https://www.youtube.com/watch?v=otkflxpy9yw), [Redistribution và routing loop](https://www.youtube.com/watch?v=NdXxPyIZ6Dc) (chưa mở kiểm tra) | Xem từng chủ đề | Không áp dụng | Chưa rõ chất lượng |
| Lab | [Inter-area OSPF](https://ccnp-sp.gitbook.io/studyguide/labs/lab-challenges/inter-area-ospf.md), [cách dùng lab](https://ccnp-sp.gitbook.io/studyguide/labs/lab-challenges/how-to-use-these-labs.md) (theo mục lục) | Lab dạng thử thách | Chưa kiểm tra | Chưa rõ platform |
| Lab | [containerlab-free-labs](https://github.com/ciscoittech/containerlab-free-labs) | 6 lab nhập môn, có OSPF và eBGP | Không có file giải; `validate.sh` tự chấm | FRR/VyOS, không phải CLI Cisco |
| Lab | [CML-STUDY-VAULT](https://github.com/James-Noe/CML-STUDY-VAULT) | OSPF theo ENCOR v1.2, rất nhiều bài | **Có**, 83 file SOLUTION.md | Cần Cisco Modeling Labs |
| Lab | [benpiper/ccnp-enterprise](https://github.com/benpiper/ccnp-enterprise) | OSPF, EIGRP, BGP, redistribution | Config trước/sau, không có giải thích | Đi kèm khóa video trả phí; nội dung trước ENCOR v1.2 |
| Lab | [WWT EIGRP cơ bản](https://www.wwt.com/lab/enhanced-interior-gateway-routing-protocol-eigrp-fundamentals-lab), [trung cấp](https://www.wwt.com/lab/enhanced-interior-gateway-routing-protocol-eigrp-intermediate-lab), [EVE-NG EIGRP](https://www.eve-ng.net/index.php/lab-library/eigrp-labs/) (chưa mở kiểm tra) | Lab EIGRP | Chưa rõ | Chưa rõ điều kiện đăng nhập, image |

## Bài tự soạn

1. **Đếm Full.** Bốn router OSPF trên một LAN tạo sáu cặp. Dự đoán state của từng cặp.

   <details markdown="1"><summary>Xem đáp án</summary>

   năm cặp Full, một cặp DROther-DROther ở 2-Way.

   </details>
2. **Ai từ chối?** Đặt MTU 1500 và 1400 ở hai đầu link OSPF. Theo RFC, phía 1400 từ chối DBD. Sửa bằng cách thống nhất MTU, không dùng `mtu-ignore`.
3. **Feasible successor trên giấy.** Router có ba đường tới cùng đích: qua A (reported 20, tổng 30), qua B (reported 25, tổng 40), qua C (reported 30, tổng 35). Đặt `variance 2`.

   <details markdown="1"><summary>Xem đáp án</summary>

   A là successor, B được dùng vì 25 < 30, C bị loại vì 30 không nhỏ hơn 30, dù tổng của C tốt hơn B.

   </details>
