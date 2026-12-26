---
layout: page-toc
title: "CCNP - Segment Routing và SRv6"
permalink: /writeups/ccnp/segment-routing/
toc: true
---

Config và lệnh trong trang này **chưa được chạy trên thiết bị**; hãy thử trong lab trước. Ý nghĩa các ghi chú trong bảng tài nguyên nằm ở [trang lộ trình](/writeups/ccnp/lo-trinh/#quy-ước-đánh-dấu).

## Hiểu Nhanh Trước Khi Đọc

Thay vì mỗi ngã tư phải nhớ từng chuyến xe đi đâu, tài xế được phát sẵn một tờ lộ trình: tới ngã tư A, rẽ vào đường B, rồi đi thẳng tới C. Router đầu gắn tờ lộ trình đó lên gói, các router giữa chỉ đọc dòng trên cùng.

## 1. Ý Tưởng

[![Segment Routing: đường đi nằm trong label stack của gói](/assets/img/diagrams/sr-label-stack.svg)](/assets/img/diagrams/sr-label-stack.svg)

Trong MPLS truyền thống, IGP quảng bá prefix rồi LDP quảng bá label cho đúng các prefix đó. Segment Routing bỏ sự trùng lặp: **IGP mang luôn label**. Hệ quả:

- Không cần LDP, không còn lỗi LDP-IGP sync.
- Traffic engineering không cần RSVP: router giữa không giữ state theo tunnel.
- Đường đi được mã hóa thành danh sách segment do router đầu gắn vào gói (**source routing**).

**Segment** là một chỉ dẫn chuyển tiếp, **SID** là định danh của nó: label trong SR-MPLS, địa chỉ IPv6 trong SRv6.

## 2. Các Loại SID

| SID | Phạm vi | Chỉ dẫn |
| --- | --- | --- |
| Prefix-SID | Toàn miền | Đi tới prefix này theo đường IGP ngắn nhất |
| Node-SID | Toàn miền | Prefix-SID của loopback một router |
| Adjacency-SID | Cục bộ | Đi ra đúng link này |
| Anycast-SID | Toàn miền | Đi tới router gần nhất trong nhóm |
| BGP Peering-SID | Cục bộ | Ra đúng BGP peer này |

## 3. SRGB Và Cách Tính Label

[![Label của prefix SID bằng gốc SRGB cộng index](/assets/img/diagrams/sr-srgb.svg)](/assets/img/diagrams/sr-srgb.svg)

**SRGB** là dải label dành cho SID toàn cục, mặc định trên Cisco là **16000 đến 23999**. Router quảng bá **index**, label là:

```text
label = SRGB base của next hop + index
```

Ví dụ base 16000, index 4 cho label 16004. Nên dùng cùng SRGB trên mọi router để một đích có cùng label ở mọi nơi.

Prefix-SID vẫn dùng PHP theo mặc định. Đi theo prefix-SID thì tận dụng được **ECMP**.

### Theo Chân Hai Gói

```text
        R3
       /  \
R1 - R2    R5 - R6
       \  /
        R4
```

SRGB mặc định, mỗi router lấy index bằng số của mình.

**Gói 1, đi bình thường tới R6.** R1 gắn `16006`. R2 thấy hai đường bằng nhau qua R3 và R4 nên chia tải. R3 hoặc R4 đổi `16006` thành `16006`. R5 đứng ngay trước R6 nên gỡ label. Số label không đổi suốt đường, nhìn traceroute là biết đích.

**Gói 2, bắt buộc qua R4 rồi đi đúng link R5-R6.** R1 gắn ba label, đọc từ trên xuống: `16004` (tới R4), `16005` (tới R5), `24012` (adjacency-SID của R5 cho link tới R6). Mỗi chặng xong thì label tương ứng mất đi. R2, R4, R5 không giữ thông tin gì về "đường hầm" này. Mọi thứ nằm trên gói.

**Khi SRGB khác nhau:** R3 dùng base 18000 thì R2 phải gửi `18006` cho R3, và R3 đổi lại thành `16006` khi gửi R5. Vẫn chạy, nhưng dò lỗi mệt hơn nhiều.

Adjacency-SID được cấp tự động, nằm ngoài SRGB, và thường đổi sau khi reload. Muốn dùng lâu dài trong segment list thì khai theo địa chỉ link, hoặc đặt SID tay.

## 4. Cấu Hình SR-MPLS

```text
! IOS XR, IS-IS
router isis CORE
 address-family ipv4 unicast
  metric-style wide
  segment-routing mpls
 !
 interface Loopback0
  address-family ipv4 unicast
   prefix-sid index 1
```

```text
! IOS XE, OSPF
segment-routing mpls
 connected-prefix-sid-map
  address-family ipv4
   10.0.0.1/32 index 1 range 1
router ospf 1
 segment-routing mpls
```

Kiểm tra: `show isis segment-routing label table`, `show mpls forwarding`, `show ospf database opaque-area`.

## 5. Sống Chung Và Chuyển Từ LDP

| Tình huống | Cách xử lý |
| --- | --- |
| Router có cả LDP và SR | Mặc định ưu tiên LDP; bật `sr-prefer` để dùng SR |
| Vùng chỉ LDP nối vùng chỉ SR | Cần **mapping server** cấp prefix-SID cho router chỉ có LDP |

Mapping server chỉ cần cho **một** hướng. Router chỉ có LDP đi tới router chỉ có SR thì chạy sẵn, vì router ở ranh giới tự đổi label. Chiều ngược lại, từ SR tới một router chỉ có LDP, thì đích không có prefix-SID, nên phải có ai đó quảng bá hộ. Mapping server làm việc đó. Nó giống route reflector: chỉ thuộc control plane, đặt ở đâu cũng được.

### Trình Tự Chuyển Từ LDP Sang SR

1. Bật SR trên mọi router, gán prefix-SID. Traffic **chưa** đổi, vì LDP được ưu tiên.
2. Kiểm tra mỗi loopback PE có đủ label `160xx` trong bảng label.
3. Bật `sr-prefer` trên từng PE một. Lệnh này chỉ đổi label gắn vào gói **IP mới vào**, không đụng tới gói đã có label, nên làm lần lượt vẫn an toàn.
4. Theo dõi vài ngày rồi mới gỡ LDP.

```text
! IOS XR, IS-IS
router isis CORE
 address-family ipv4 unicast
  segment-routing mpls sr-prefer
```

```text
! IOS XE
segment-routing mpls
 set-attributes
  address-family ipv4
   sr-label-preferred
```

Một router giữa đường bị tắt SR sẽ làm hỏng theo kiểu khó chịu: gói có một label vẫn đi được nhờ IP, gói VPN có hai label thì bị bỏ. Ping loopback tốt mà VPN chết là dấu hiệu của chuyện này.

Với IS-IS nhiều level, prefix-SID đi kèm khi prefix được leak. Nhớ leak loopback /32 của PE xuống L1, nếu không router L1 chỉ có default và không có label.

## 6. TI-LFA

[![TI-LFA tính sẵn đường dự phòng theo đường sau hội tụ](/assets/img/diagrams/sr-tilfa.svg)](/assets/img/diagrams/sr-tilfa.svg)

**TI-LFA** tính sẵn đường dự phòng cho link, node hoặc SRLG, và đường đó trùng với đường IGP sẽ chọn sau khi hội tụ. Khi có lỗi, router đẩy thêm vài label và chuyển ngay, mục tiêu dưới 50 ms.

| Khái niệm | Nghĩa |
| --- | --- |
| PLR | Router phát hiện lỗi và sửa tại chỗ |
| P space | Router PLR tới được mà không qua phần được bảo vệ |
| Q space | Router tới được đích mà không qua phần được bảo vệ |
| PQ node | Nằm trong cả hai, điểm "nhảy" tới |

Nếu không có PQ node, router dùng thêm adjacency-SID để ép qua đúng link từ P sang Q.

```text
router isis CORE
 interface GigabitEthernet0/0/0/0
  address-family ipv4 unicast
   fast-reroute per-prefix
   fast-reroute per-prefix ti-lfa
```

### Vì Sao Cần TI: Một Ví Dụ Số

```text
S --10-- E --10-- D
 \               /
  10            X
   \           /
    N --------+
```

S tới D qua E, tổng 20. Link S-E đứt, S muốn đẩy sang N. Có an toàn không? N phải tự đi tới D mà **không quay lại S**:

```text
khoảng cách N tới D  <  khoảng cách N tới S  +  khoảng cách S tới D
```

- **X = 25:** 25 < 10 + 20. Đúng. N là **LFA**, chỉ cần đẩy gói sang.
- **X = 40:** N thấy đi vòng qua S chỉ mất 30, nên sẽ trả gói về S. Loop cho tới khi N hội tụ. LFA thua.

**Remote LFA** gỡ được một số trường hợp bằng cách nhảy tới một PQ node ở xa. Ở ví dụ X = 40 không có PQ node nào, nên nó cũng thua. **TI-LFA** thì gắn adjacency-SID của link N-D: N không được quyền chọn đường nữa, cứ thế mà đẩy ra đúng link. Vì vậy nó phủ được mọi topology miễn là còn đường vật lý.

TI-LFA dùng được ngay cả khi mạng vẫn ưu tiên LDP, miễn là SR đã bật. Đây thường là lý do đầu tiên để nhà mạng bật SR.

### Bảo Vệ Cái Gì

| Kiểu | Bỏ gì khỏi bản đồ khi tính |
| --- | --- |
| Link (mặc định) | Link đang dùng |
| Node | Cả router kế tiếp |
| SRLG | Mọi link cùng chung số phận, ví dụ chung ống cáp |

Router phát hiện lỗi chỉ thấy link mất, không biết router bên kia còn sống không. Vì thế node và SRLG protection là phán đoán an toàn hơn, đổi lại đường dự phòng có thể dài hơn cần thiết.

## 7. SR-TE

[![Các phần của một SR-TE policy](/assets/img/diagrams/sr-te-policy.svg)](/assets/img/diagrams/sr-te-policy.svg)

**SR Policy** định danh bằng ba thứ: **headend, color, endpoint**. Policy có các **candidate path** (preference cao được dùng), mỗi path là một hoặc nhiều **segment list**.

| Cách lấy đường | Mô tả |
| --- | --- |
| Explicit | Liệt kê SID bằng tay |
| Dynamic | Router tự tính theo metric và ràng buộc |
| PCE | Bộ điều khiển tính, nói chuyện bằng **PCEP**, biết nhiều domain |

**Automated steering:** BGP route mang extended community **color** sẽ tự đi vào policy cùng color và next hop. **ODN** tự tạo policy khi thấy color đó.

### Cấu Hình ODN

PE **ra** gắn color lên route. PE **vào** chỉ cần một mẫu cho mỗi color:

```text
! IOS XR, trên PE vào
segment-routing
 traffic-eng
  on-demand color 20
   dynamic
    metric
     type latency
!
router isis CORE
 distribute link-state
```

`distribute link-state` nạp bản đồ IGP vào database của SR-TE. Quên dòng này thì policy cứ `down` vì router không biết topology.

Kiểm tra bằng `show segment-routing traffic-eng policy`. Policy tự sinh có tên dạng `srte_c_20_ep_<endpoint>`.

**Chữ "color" có hai nghĩa.** Color của policy là số để ghép với route BGP. Link affinity, cũng hay gọi là color, là nhãn gắn lên link để đưa vào hoặc loại khỏi đường đi.

**Binding SID** là một label đại diện cho cả policy. Router khác chỉ cần gắn đúng label đó, headend sẽ thay bằng toàn bộ segment list. Nhờ vậy ghép được policy qua nhiều miền mà chồng label không quá dài.

### Khi Nào Cần PCE

Headend tự tính được phần lớn trường hợp. Cần PCE khi không headend nào thấy đủ: đường đi qua nhiều miền IGP, hai đường từ hai headend phải tách rời nhau, hoặc phải tính tổng băng thông. PCE học topology của các miền qua **BGP-LS** và nói chuyện với router bằng **PCEP**.

## 8. Flex-Algo

Tạo thêm "mặt phẳng" định tuyến trên cùng mạng, số **128 đến 255**. Định nghĩa gồm loại metric (IGP, delay, TE) và ràng buộc affinity. Mỗi thuật toán có prefix-SID riêng. Không còn đường trong thuật toán đó thì traffic bị **drop**, không tự quay về đường mặc định.

```text
! IOS XR, IS-IS
router isis CORE
 flex-algo 128
  metric-type delay
  advertise-definition
 !
 interface Loopback0
  address-family ipv4 unicast
   prefix-sid index 1
   prefix-sid algorithm 128 index 101
```

So với SR policy: policy có thể cần ba, bốn label để ép đường. Flex-Algo chỉ cần **một**, vì mọi router đã cùng thống nhất cách tính. Đổi lại, mọi router tham gia đều phải được cấu hình.

## 9. SRv6

[![Cấu trúc SRv6 SID và header SRH](/assets/img/diagrams/sr-srv6.svg)](/assets/img/diagrams/sr-srv6.svg)

SID là địa chỉ IPv6 dạng **locator:function:argument**. Locator được định tuyến như prefix bình thường, nên router không hỗ trợ SRv6 vẫn chuyển được. Danh sách segment nằm trong **SRH**.

| Behavior | Việc |
| --- | --- |
| End | Prefix segment |
| End.X | Đi qua một adjacency |
| End.DT4, End.DT6 | Giải đóng gói, tra bảng VRF |

**uSID** nén nhiều SID vào một địa chỉ IPv6 để header nhỏ lại.

Ví dụ PE có locator `2001:db8:0:6::/64` và VRF của khách nhận SID `2001:db8:0:6:d4::`. PE vào chỉ cần gửi gói IPv6 tới địa chỉ đó. Mạng đưa gói tới đúng PE nhờ locator, PE đọc phần function và biết phải tra VRF nào. Không có label, không có LDP, không cần bảng nào khác trong core.

Cái giá là header: IPv6 bên ngoài 40 byte, SRH thêm 8 byte và 16 byte cho mỗi SID. Với uSID, một địa chỉ 128 bit thường chứa được tới sáu chỉ dẫn 16 bit, nên nhiều trường hợp không cần SRH.

## SRLB, Tree SID Và Cấu Hình SRv6

Cấu hình trong mục này **chưa được chạy trên thiết bị**.

### SRGB và SRLB

| Khối | Dùng cho | Phạm vi |
| --- | --- | --- |
| SRGB (mặc định Cisco 16000–23999) | Prefix SID, node SID | Toàn miền, nên giống nhau trên mọi router |
| SRLB (mặc định Cisco 15000–15999) | Adjacency SID, binding SID khai tay | Chỉ trên router đó |

### Tree SID

Cây multicast một-tới-nhiều do **PCE** tính và lập trình vào các router bằng PCEP, thay cho PIM hay mLDP trong core. Mỗi router trên cây chỉ cần biết SID của cây và chép gói ra các nhánh. Cây có thể khai tĩnh trên PCE (chỉ rõ gốc và lá) hoặc dựng động cho mVPN.

```text
pce
 segment-routing
  traffic-eng
   p2mp
    policy TREE1
     source ipv4 10.0.0.5
     color 100 endpoint-set LEAVES
     treesid mpls 17001
     candidate-paths
      preference 100
       dynamic
        metric
         type igp
```

### SRv6 cơ bản trên IOS XR

Mỗi router khai một **locator** rồi quảng bá bằng IS-IS. OSPFv3 chưa được dùng cho SRv6 trong tài liệu lab tham khảo.

```text
segment-routing
 srv6
  locators
   locator MAIN
    prefix 2001:db8:400:1::/64
!
router isis 1
 address-family ipv6 unicast
  segment-routing srv6
   locator MAIN
!
router bgp 100
 segment-routing srv6
  locator MAIN
 vrf CUSTOMER
  address-family ipv4 unicast
   segment-routing srv6
    alloc mode per-vrf
```

| Phần của SID | Ý nghĩa |
| --- | --- |
| Locator | Phần định tuyến được, đưa gói tới đúng router |
| Function | Router làm gì: `End`, `End.X`, `End.DT4`, `End.DT6`... |
| Argument | Tham số cho function, ít dùng |

- **Micro-segment (uSID):** nhét nhiều chỉ dẫn 16 bit vào một địa chỉ IPv6, giảm độ dài SRH.
- **H.Encaps:** headend bọc gói gốc trong header IPv6 mới, kèm SRH nếu cần.
- **Interworking gateway:** nối miền SRv6 với miền SR-MPLS, đổi SID SRv6 sang label và ngược lại ở biên, để chuyển đổi từng phần.

```text
show segment-routing srv6 locator
show segment-routing srv6 sid
show isis segment-routing srv6 locators
```

## 10. So Sánh

| | LDP | RSVP-TE | SR |
| --- | --- | --- | --- |
| Phân phối label | Giao thức riêng | Giao thức riêng | IGP |
| State ở router giữa | Theo prefix | Theo tunnel | Theo prefix và link |
| Traffic engineering | Không | Có | Có |
| ECMP | Có | Không trong một tunnel | Có |

## 11. Câu Hỏi Tự Kiểm Tra

1. SRGB base 16000, index 25: label là bao nhiêu?
2. Adjacency-SID khác prefix-SID thế nào?
3. PQ node là gì?
4. Ba thành phần định danh một SR Policy?
5. Router có cả LDP và SR label cho một prefix thì dùng cái nào?
6. N cách D 30, N cách S 10, S cách D 25. N có làm LFA cho S được không?
7. Mạng có R1 chỉ chạy LDP, R9 chỉ chạy SR, R5 ở giữa chạy cả hai. Chiều nào cần mapping server?
8. ODN đã cấu hình, route BGP có color đúng, policy vẫn `down`. Kiểm tra gì trước?

<details markdown="1"><summary>Xem đáp án</summary>

1. 16025.
2. Adjacency-SID chỉ có nghĩa trên router quảng bá và chỉ đúng một link.
3. Router nằm trong cả P space và Q space.
4. Headend, color, endpoint.
5. LDP, trừ khi cấu hình `sr-prefer`.
6. Được: 30 < 10 + 25.
7. Từ R9 tới R1, vì R1 không có prefix-SID.
8. `distribute link-state` dưới IGP, rồi endpoint có tới được không.

</details>

## Nguồn Tham Khảo

- CCNP SP Study Guide: [Theory](https://ccnp-sp.gitbook.io/studyguide/mpls/segment-routing/introduction-theory-pt.1), [LDP/SR interworking](https://ccnp-sp.gitbook.io/studyguide/mpls/segment-routing/ldp-sr-interworking), [Migrating LDP to SR](https://ccnp-sp.gitbook.io/studyguide/mpls/segment-routing/migrating-ldp-to-sr), [TI-LFA](https://ccnp-sp.gitbook.io/studyguide/mpls/segment-routing/ti-lfa-pt.-1-theory), [SR-TE policy](https://ccnp-sp.gitbook.io/studyguide/mpls/segment-routing/sr-te-pt.-2-creating-an-sr-te-policy), [ODN](https://ccnp-sp.gitbook.io/studyguide/mpls/segment-routing/sr-te-pt.-5-on-demand-nexthop), [Flex-Algo](https://ccnp-sp.gitbook.io/studyguide/mpls/segment-routing/sr-te-pt.-6-flex-algo)
- Đọc thêm: [RFC 8402](https://www.rfc-editor.org/rfc/rfc8402), [RFC 9256](https://www.rfc-editor.org/rfc/rfc9256), [RFC 8986](https://www.rfc-editor.org/rfc/rfc8986), [RFC 9350](https://www.rfc-editor.org/rfc/rfc9350)

## Tài nguyên

| Nhóm | Link | Hợp để | Lời giải | Lưu ý |
|---|---|---|---|---|
| Lý thuyết | [CCNP SP: SR](https://ccnp-sp.gitbook.io/studyguide/mpls/segment-routing/introduction-theory-pt.1.md), [LDP/SR interworking](https://ccnp-sp.gitbook.io/studyguide/mpls/segment-routing/ldp-sr-interworking.md), [TI-LFA lý thuyết](https://ccnp-sp.gitbook.io/studyguide/mpls/segment-routing/ti-lfa-pt.-1-theory.md), [triển khai](https://ccnp-sp.gitbook.io/studyguide/mpls/segment-routing/ti-lfa-pt.-2-implementation.md), [SR-TE](https://ccnp-sp.gitbook.io/studyguide/mpls/segment-routing/sr-te-pt.-1-overview.md), [Flex-Algo](https://ccnp-sp.gitbook.io/studyguide/mpls/segment-routing/sr-te-pt.-6-flex-algo.md) (theo mục lục) | Nền SR-MPLS | Không áp dụng | Mục lục không có trang SRv6 |
| Lý thuyết | [segment-routing.net](https://www.segment-routing.net/): [SR-MPLS](https://www.segment-routing.net/srmpls-tutorials), [SRv6](https://www.segment-routing.net/srv6-tutorials), [demo SRv6](https://www.segment-routing.net/srv6-demos) (trang con theo mục lục) | **Bù phần SRv6** | Không áp dụng | Góc nhìn của Cisco; sách trả phí |
| Lý thuyết | [IOS XE SR Guide](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/segment-routing/segment-routing-guide.pdf), [SRv6 trên Cisco 8000](https://www.cisco.com/c/en/us/td/docs/iosxr/cisco8000/segment-routing-v6/srv6-config-guide-cisco8000.html), [RFC 9252](https://www.rfc-editor.org/rfc/rfc9252) (chưa mở kiểm tra) | Tra cú pháp và chuẩn | Không áp dụng | Tài liệu dài |
| Video | [Segment Routing](https://www.youtube.com/watch?v=mlt1y_Bjg18), [L3VPN với SR trên Nexus 9000](https://www.youtube.com/watch?v=-t-5reBYMSY) (chưa mở kiểm tra) | Xem tổng quan | Không áp dụng | Video sau dùng NX-OS; **chưa tìm kiếm riêng về video SR** |
| Lab | [bosamart/sr-mpls-iosxr-eveng-lab](https://github.com/bosamart/sr-mpls-iosxr-eveng-lab) | **Lab SR nên làm đầu tiên nếu bạn dùng EVE-NG**: IS-IS, TI-LFA, SR-TE, L3VPN, SRv6, EVPN-VPWS | Có config cuối và output thật | Cần image XRv9000; config cộng dồn, không phải đề trống |
| Lab | [ipspace/SR-workshop](https://github.com/ipspace/SR-workshop) | Kịch bản nhập môn, mở được bằng Codespaces | Chưa rõ | Chưa rõ image cần dùng |
| Lab | [SR với IS-IS](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/sr/basic-sr-with-isis.md), [TI-LFA](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/sr/ti-lfa.md), [node protection](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/sr/ti-lfa-node-protection.md), [SRLG](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/sr/ti-lfa-srlg-protection.md), [Flex-Algo latency](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/sr/sr-te-flex-algo-w-latency.md), [Flex-Algo affinity](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/sr/sr-te-flex-algo-w-affinity.md) (theo mục lục) | Khoảng 58 lab SR | Chưa kiểm tra | Mức CCIE |
| Lab | [Basic SRv6](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/srv6/basic-srv6.md), [uSID TI-LFA](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/srv6/srv6-usid-w-ti-lfa.md), [uSID Flex-Algo](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/srv6/srv6-usid-w-flex-algo.md) (theo mục lục) | 13 lab SRv6 | Chưa kiểm tra | Mức CCIE |

## Bài tự soạn

1. **Tính label.** SRGB chung bắt đầu từ 16000, bốn node có index 1-4. Ghi label tới từng node. Sau đó đổi SRGB của node 3 thành base 20000 và tính label mà neighbor phải dùng khi gửi qua node 3 tới node 4.

   <details markdown="1"><summary>Xem đáp án</summary>

   16001-16004, sau đó 20004.

   </details>
2. **P và Q trên giấy.** Vòng năm router A-B-C-D-E-A, mọi link cost 10. A bảo vệ link A-B cho đích B.

   <details markdown="1"><summary>Xem đáp án</summary>

   P gồm A, D, E; Q gồm B, C, D; PQ node là D.

   </details>
3. **Hai mặt phẳng.** Dựng Flex-Algo 128 với delay trên một mạng có đường ngắn nhưng trễ cao. So đường thường với đường 128, rồi cắt đường duy nhất của thuật toán 128. Đạt khi thấy traffic bị drop đúng như RFC mô tả.

## Bài Liên Quan Trên Blog

- [Segment Routing: SR-MPLS và SRv6](/writeups/network-operations-portfolio/research-notes/segment-routing-sr-mpls-srv6/)
