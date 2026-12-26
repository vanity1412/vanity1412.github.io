---
layout: page-toc
title: "CCNP - Multicast và PIM"
permalink: /writeups/ccnp/multicast/
toc: true
---

Config và lệnh trong trang này **chưa được chạy trên thiết bị**; hãy thử trong lab trước. Ý nghĩa các ghi chú trong bảng tài nguyên nằm ở [trang lộ trình](/writeups/ccnp/lo-trinh/#quy-ước-đánh-dấu).

## Hiểu Nhanh Trước Khi Đọc

Unicast là gọi điện cho từng người. Broadcast là bắc loa cả xóm. Multicast là một kênh mà ai muốn nghe thì đăng ký, và mạng chỉ dẫn tín hiệu tới những nhánh có người đăng ký.

## 1. Vì Sao Cần Multicast

[![Nguồn gửi một bản, router nhân bản ở chỗ rẽ nhánh](/assets/img/diagrams/mc-so-sanh.svg)](/assets/img/diagrams/mc-so-sanh.svg)

Gửi một luồng video tới 1000 người bằng unicast là 1000 bản sao. Multicast cho nguồn gửi **một** bản, router chỉ nhân bản tại chỗ đường đi tách nhánh.

| Thuật ngữ | Nghĩa |
| --- | --- |
| Source, receiver | Nguồn phát và người nhận |
| FHR | Router đầu tiên, cạnh nguồn |
| LHR | Router cuối, cạnh receiver |
| RP | Điểm hẹn trong PIM sparse mode |
| (\*,G) | Cây chung cho group G, gốc tại RP |
| (S,G) | Cây riêng từ nguồn S |
| IIF, OIL | Interface vào và danh sách interface ra |

## 2. Địa Chỉ

| Dải IPv4 | Dùng cho |
| --- | --- |
| `224.0.0.0/24` | Giao thức trong một link (OSPF, PIM `224.0.0.13`) |
| `232.0.0.0/8` | SSM |
| `239.0.0.0/8` | Dùng nội bộ |

MAC multicast bắt đầu bằng `01:00:5e`, lấy 23 bit cuối của IP. Vì IP multicast có 28 bit biến đổi nên **32 địa chỉ IP dùng chung một MAC**.

Ví dụ: `224.1.1.5` và `239.129.1.5` cho cùng một MAC `0100.5e01.0105`, vì hai địa chỉ chỉ khác nhau ở các bit bị bỏ. Máy nhận nhầm sẽ tự bỏ gói sau khi đọc IP, nên thực tế ít gây hại. Dù vậy, khi tự chọn group thì nên tránh những địa chỉ trùng MAC với `224.0.0.x`: nhiều switch luôn flood dải đó.

IPv6 đơn giản hơn: dải `FF00::/8`, chữ số thứ tư chỉ phạm vi (`FF02` là trong link, `FF05` là trong site, `FF0E` là toàn cầu), MAC là `33:33` cộng 32 bit cuối.

## 3. IGMP

Host báo cho router biết muốn nhận group nào.

| Phiên bản | Điểm chính |
| --- | --- |
| v1 | Join, không có leave |
| v2 | Thêm Leave và querier election |
| v3 | Chọn được **nguồn**, bắt buộc cho SSM |

Switch dùng **IGMP snooping** để chỉ đẩy multicast ra cổng có receiver.

Diễn biến trên một LAN:

1. Router (querier) hỏi mỗi 60 giây: "có ai còn nghe group nào không?" Hai router chung LAN thì router có **IP thấp nhất** làm querier.
2. Mỗi host chờ ngẫu nhiên trong 10 giây rồi mới trả lời. Với IGMPv2, host nghe thấy người khác đã trả lời cho cùng group thì im luôn, vì router chỉ cần biết có **ít nhất một** người nghe.
3. Host rời đi gửi Leave. Router hỏi lại riêng group đó, chờ khoảng một giây mỗi lần hỏi, không ai đáp thì ngừng gửi.
4. Host mất điện, không kịp Leave: router tự xóa sau khoảng ba lần hỏi không có trả lời.

Với IPv6, việc này do **MLD** làm: MLDv1 tương đương IGMPv2, MLDv2 tương đương IGMPv3.

## 4. RPF

[![Kiểm tra RPF chống loop](/assets/img/diagrams/mc-rpf.svg)](/assets/img/diagrams/mc-rpf.svg)

Unicast hỏi "đích ở đâu". Multicast hỏi "gói có đến đúng hướng không". Router chỉ nhận gói multicast nếu nó đến từ interface mà router sẽ dùng để đi **về phía nguồn** (hoặc về RP với cây chung). Sai thì bỏ, gọi là **RPF failure**. Đây là cơ chế chống loop.

RPF dựa trên bảng unicast, nên đổi IGP cũng đổi cây multicast. Nếu đường unicast đi qua link không bật PIM, multicast đứt.

Nhớ hai câu này là đọc được mọi bảng mroute:

- Với `(S,G)`, interface vào luôn hướng về **nguồn**.
- Với `(*,G)`, interface vào luôn hướng về **RP**.

## 5. PIM Dense Và Sparse

| | Dense mode | Sparse mode |
| --- | --- | --- |
| Cách làm | Đẩy khắp nơi rồi prune | Chỉ gửi khi có join |
| RP | Không | Cần |
| Dùng khi | Gần như không còn dùng | Chuẩn hiện tại |

## 6. PIM-SM Từng Bước

[![PIM sparse mode: shared tree qua RP rồi chuyển sang SPT](/assets/img/diagrams/mc-pim-sm.svg)](/assets/img/diagrams/mc-pim-sm.svg)

1. Receiver gửi IGMP join group `239.1.1.1`.
2. LHR tạo `(*,G)` và gửi PIM Join về phía RP. Mỗi router trên đường thêm interface vào OIL. Đó là **shared tree**.
3. Nguồn bắt đầu phát. FHR bọc gói trong **Register** unicast gửi tới RP.
4. RP chuyển xuống shared tree, rồi join `(S,G)` ngược về nguồn.
5. Khi RP nhận được multicast gốc, nó gửi **Register-Stop**.
6. LHR thấy gói đầu tiên, biết địa chỉ nguồn, join thẳng `(S,G)` và prune nguồn đó khỏi shared tree. Đây là **SPT switchover**.

Mặc định ngưỡng switchover là 0, tức chuyển ngay. `ip pim spt-threshold infinity` giữ traffic đi qua RP. Join được làm mới mỗi 60 giây, state hết hạn sau khoảng 3 phút.

### Đọc Bảng mroute

Trên LHR sau khi đã chuyển sang SPT (minh họa):

```text
(*, 239.1.1.1), RP 10.0.0.6, flags: SJC
  Incoming interface: Gi3, RPF nbr 10.4.5.4
  Outgoing interface list:
    Gi2, Forward/Sparse
(10.10.10.10, 239.1.1.1), flags: JT
  Incoming interface: Gi1, RPF nbr 10.1.5.1
  Outgoing interface list:
    Gi2, Forward/Sparse
```

Hai dòng có hai interface vào khác nhau: cây chung đi qua Gi3 về RP, cây riêng đi qua Gi1 về nguồn. Vì khác nhau nên router phải gửi Prune riêng cho nguồn này về phía RP, nếu không sẽ nhận hai bản.

| Cờ | Nghĩa |
| --- | --- |
| `S`, `D`, `s`, `B` | Sparse, dense, SSM, bidir |
| `C` | Có receiver nối trực tiếp |
| `T` | Traffic đang chạy trên cây `(S,G)` |
| `F` | Router này đang gửi Register |
| `P` | Pruned, không có ai cần |

`Incoming interface: Null` là bình thường **trên RP** với `(*,G)`. Thấy nó ở router khác nghĩa là router chưa biết RP.

### DR Và Assert

**DR** trên LAN lo việc Register và join thay host (priority cao nhất, hòa thì IP cao nhất). Khi hai router cùng đẩy một luồng vào một LAN, **Assert** chọn một router: AD thấp, rồi metric thấp, rồi IP cao.

DR hỏng thì router còn lại chỉ tiếp quản khi neighbor hết hạn, mặc định 105 giây (3,5 lần hello 30 giây). Muốn nhanh hơn phải giảm hello PIM hoặc dùng BFD.

PIM hello không nói "tôi có thấy anh", nên một bên có thể thấy neighbor còn bên kia thì không. Hãy luôn xem `show ip pim neighbor` ở **cả hai đầu**.

## 7. Tìm RP

| Cách | Đặc điểm |
| --- | --- |
| Static | Khai tay trên mọi router |
| Auto-RP | Của Cisco, dùng `224.0.1.39` và `.40` |
| BSR | Chuẩn mở, thông tin đi hop theo hop |
| Anycast RP | Nhiều RP chung một địa chỉ, đồng bộ nguồn bằng **MSDP** |

Mọi router phải thống nhất RP cho một group.

| | Auto-RP | BSR |
| --- | --- | --- |
| Ai tổng hợp danh sách RP | Mapping agent | BSR được bầu |
| Ứng viên RP báo qua | Multicast `224.0.1.39` | Unicast tới BSR |
| Router nhận được | Chỉ RP tốt nhất | Toàn bộ danh sách RP |
| Chia tải giữa nhiều RP | Không | Có, bằng hash |

Auto-RP vướng bài toán con gà và quả trứng: cần multicast để biết RP, mà cần RP để chạy multicast. `ip pim autorp listener` cho riêng hai group đó chạy kiểu dense. BSR nằm ngay trong bản tin PIM nên không gặp chuyện này.

Một bẫy nhỏ: priority của BSR **cao** thì thắng, còn priority của RP **thấp** thì thắng.

## 8. SSM, BiDir Và Liên Miền

- **SSM:** receiver nói luôn muốn `(S,G)` nào bằng IGMPv3. Không cần RP, không có shared tree. Dải `232.0.0.0/8`.
- **BiDir:** chỉ có `(*,G)`, traffic đi cả hai chiều trên cây. Hợp khi rất nhiều nguồn.
- **Liên miền:** MSDP báo nguồn giữa các RP, MP-BGP địa chỉ family multicast mang thông tin cho RPF.

**BiDir** cho traffic đi ngược lên cây chung, tức là bỏ phép kiểm tra RPF thông thường. Để không loop, mỗi link bầu một **DF** (designated forwarder): router gần RP nhất. Chỉ DF được đưa traffic từ link đó lên cây.

**MSDP** cho RP của hai miền nói với nhau "bên tôi có nguồn này" bằng bản tin Source Active trên TCP 639. Khi nối hai miền, đừng quên hai việc:

- Hai router biên phải chạy **PIM với nhau**, chỉ có BGP là chưa đủ.
- Đặt `ip pim bsr-border` trên link đó. Thiếu nó, thông tin RP rò sang nhau và router có thể chọn nhầm RP của miền kia.

Nếu ứng dụng hỗ trợ, SSM liên miền đơn giản hơn nhiều: không RP, không MSDP, chỉ cần có route về nguồn. IPv6 không có MSDP nên cũng đi theo hướng này.

## 9. Cấu Hình

```text
! IOS XE
ip multicast-routing distributed
ip pim rp-address 10.0.0.6
ip pim ssm default
interface GigabitEthernet1
 ip pim sparse-mode
interface GigabitEthernet2
 ip pim sparse-mode
 ip igmp version 3
```

```text
! IOS XR: không có "ip pim" trên interface
multicast-routing
 address-family ipv4
  interface all enable
!
router pim
 address-family ipv4
  rp-address 10.0.0.6
```

## 10. Xử Lý Sự Cố

| Lệnh | Xem gì |
| --- | --- |
| `show ip igmp groups` | Receiver đã join chưa |
| `show ip pim neighbor` | PIM có lên trên từng link không |
| `show ip pim rp mapping` | RP nào cho group nào |
| `show ip mroute <group>` | IIF, OIL, cờ |
| `show ip rpf <nguồn>` | RPF interface và neighbor |

Đi từ receiver ngược lên: IGMP, rồi `(*,G)` tới RP, rồi Register ở FHR, rồi `(S,G)`. Nguồn để TTL quá thấp sẽ mất traffic sau vài hop.

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Có `(*,G)`, không bao giờ có `(S,G)` | Nguồn chưa phát, hoặc Register không tới RP |
| `(S,G)` có, bộ đếm RPF failed tăng | Đường unicast về nguồn đi qua link không bật PIM |
| Chạy vài giây rồi ngưng | RP gửi Register-Stop nhưng cây `(S,G)` về nguồn bị đứt |
| Mọi cổng switch đều nhận | IGMP snooping tắt, hoặc VLAN không có querier |
| SSM không chạy | Host hoặc interface vẫn dùng IGMPv2, thiếu `ip pim ssm default` trên IOS XE |

Cách thử nhanh trong lab: `ip igmp join-group 239.1.1.1` trên một router đóng vai receiver, rồi ping group đó từ nguồn.

## RP Dự Phòng Và BiDir

Cấu hình trong mục này **chưa được chạy trên thiết bị**.

### Anycast RP

Hai router cùng mang một địa chỉ RP trên loopback, IGP đưa mỗi router đến RP **gần nhất**. Hai RP trao đổi nguồn đang phát bằng MSDP, dùng địa chỉ **riêng** của từng router.

```text
! trên R1 (R2 tương tự, đảo địa chỉ MSDP)
interface Loopback0
 ip address 10.0.0.1 255.255.255.255
interface Loopback1
 ip address 10.0.0.100 255.255.255.255
 ip pim sparse-mode
ip pim rp-address 10.0.0.100
ip msdp peer 10.0.0.2 connect-source Loopback0
ip msdp originator-id Loopback0
```

Kiểm tra bằng `show ip msdp summary` và `show ip msdp sa-cache`.

### BIDIR

```text
ip multicast-routing
ip pim bidir-enable
ip pim rp-address 192.168.100.1 bidir
```

Mọi router trong miền đều phải bật `bidir-enable`, nếu không dễ tạo loop.

### Phantom RP

BIDIR không có PIM Register, nên địa chỉ RP không cần thuộc về router nào, chỉ cần nằm trong một subnet được định tuyến. Muốn dự phòng, hai router quảng bá subnet đó với **độ dài mask khác nhau**; longest match chọn router chính.

```text
! RP chính
interface Loopback1
 ip address 192.168.100.2 255.255.255.252
 ip ospf network point-to-point
 ip pim sparse-mode
! RP dự phòng: cùng địa chỉ, mask ngắn hơn
interface Loopback1
 ip address 192.168.100.2 255.255.255.248
 ip ospf network point-to-point
 ip pim sparse-mode
```

`ip ospf network point-to-point` để OSPF quảng bá đúng mask thay vì /32. Cách này **không dùng được cho PIM-SM**, vì RP của PIM-SM phải thật sự nhận gói Register.

## 11. Câu Hỏi Tự Kiểm Tra

1. RPF check so cái gì?
2. Ai gửi Register và gửi cho ai?
3. SSM bỏ được thành phần nào?
4. Vì sao 32 địa chỉ group dùng chung một MAC?
5. `(*,G)` có IIF hướng về đâu?
6. `Incoming interface: Null` trên RP có phải lỗi không? Còn trên LHR?
7. Hai miền đã có BGP và MSDP nhưng receiver ở miền kia không nhận được gì. Kiểm tra gì ở biên?

<details markdown="1"><summary>Xem đáp án</summary>

1. Interface nhận gói với interface unicast dùng để đi về nguồn.
2. FHR (DR phía nguồn) gửi cho RP.
3. RP và shared tree.
4. Chỉ 23 trong 28 bit được ánh xạ.
5. Về phía RP.
6. Trên RP với `(*,G)` là bình thường. Trên LHR là chưa biết RP hoặc không có đường tới RP.
7. PIM giữa hai router biên.

</details>

## Nguồn Tham Khảo

- CCNP SP Study Guide: [IGMP](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/igmp), [PIM-SM](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/pim-sm-sparse-mode), [SPT switchover](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/pim-sm-spt-switchover), [RP discovery](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/pim-sm-rp-discovery), [PIM-BiDir](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/pim-bidir), [Interdomain multicast](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/interdomain-multicast-pim-sm)
- Đọc thêm: [RFC 7761](https://www.rfc-editor.org/rfc/rfc7761), [RFC 4607](https://www.rfc-editor.org/rfc/rfc4607), [RFC 3376](https://www.rfc-editor.org/rfc/rfc3376)

## Tài nguyên

| Nhóm | Link | Hợp để | Lời giải | Lưu ý |
|---|---|---|---|---|
| Lý thuyết | [CCNP SP: Multicast](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/introduction.md), [IGMP](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/igmp.md), [PIM-SM](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/pim-sm-sparse-mode.md), [SPT switchover](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/pim-sm-spt-switchover.md), [DR và Assert](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/pim-dr-and-the-assert-message.md), [RP discovery](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/pim-sm-rp-discovery.md), [BiDir](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/pim-bidir.md), [SSM](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/pim-ssm-source-specific-multicast.md), [Interdomain](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/interdomain-multicast-pim-sm.md), [trên XR](https://ccnp-sp.gitbook.io/studyguide/routing/multicast/multicast-routing-on-ios-xr.md) (theo mục lục) | Đọc lần lượt | Không áp dụng | Tài liệu không chính thức |
| Lý thuyết | [Troubleshoot IP Multicast](https://cisco.com/c/en/us/support/docs/ip/ip-multicast/16450-mcastguide0.html) | **Tài liệu troubleshoot nên giữ bên mình** | Có tình huống và cách sửa | Tập trung IOS |
| Video | Bài giảng đánh số: [6 Dense Mode](https://www.youtube.com/watch?v=9sNOiLjyPnk), [7 Sparse Mode](https://www.youtube.com/watch?v=QaNFiRJiTNM), [8](https://www.youtube.com/watch?v=WQvbTxDmXMc), [9](https://www.youtube.com/watch?v=bMVbDiwN7UY), [10 Deep Dive](https://www.youtube.com/watch?v=SCVDPlmsl4g) (chưa mở kiểm tra) | Học PIM-SM sâu dần | Không áp dụng | Chưa rõ tác giả; **chưa tìm kiếm riêng về video multicast** |
| Lab | [Basic PIM-SSM](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/multicast/basic-pim-ssm.md) (theo mục lục) | Bài đầu trong 31 lab, có cả PIM-SM, MSDP | Chưa kiểm tra | Mức CCIE |
| Lab | [CML-STUDY-VAULT](https://github.com/James-Noe/CML-STUDY-VAULT) | PIM và MSDP theo ENCOR | **Có** | Cần CML; ít bài multicast hơn OSPF |

## Bài tự soạn

1. **Vẽ hai cây.** Nguồn, FHR, RP, LHR và receiver, trong đó có đường ngắn từ LHR tới nguồn không qua RP. Vẽ (*,G) và (S,G) trước/sau switchover, bắt gói Register. Sau đó đặt `infinity` trên LHR và so sánh.
2. **Phá RPF.** Đổi metric unicast để đường tới nguồn đi qua một link chưa bật PIM. Tìm lỗi chỉ bằng `show ip rpf` và `show ip mroute`.
3. **Lệch RP.** Khai RP khác nhau trên hai router. Dự đoán receiver nào mất traffic trước khi kiểm tra.
4. **Bỏ RP.** Chuyển cùng topology sang SSM 232.1.1.1 với IGMPv3. Đạt khi gỡ cấu hình RP mà traffic vẫn chạy.
