---
layout: page-toc
title: "CCNP - EVPN và L2VPN"
permalink: /writeups/ccnp/evpn-l2vpn/
toc: true
---

Config và lệnh trong trang này **chưa được chạy trên thiết bị**; hãy thử trong lab trước. Ý nghĩa các ghi chú trong bảng tài nguyên nằm ở [trang lộ trình](/writeups/ccnp/lo-trinh/#quy-ước-đánh-dấu).

## Hiểu Nhanh Trước Khi Đọc

Với L3VPN, nhà mạng làm router cho khách. Với L2VPN, nhà mạng chỉ giả làm **sợi dây** hoặc **cái switch**.

- **VPWS (E-Line):** một sợi dây dài nối hai văn phòng. Cho frame gì vào đầu này thì ra đầu kia y như thế.
- **VPLS (E-LAN):** một cái switch khổng lồ, mỗi văn phòng cắm một cổng.
- **EVPN:** vẫn cái switch đó, nhưng các đầu báo cho nhau biết MAC nào nằm ở đâu, thay vì hét lên khắp nơi rồi nghe ai trả lời.

Nên đọc [MPLS và LDP](/writeups/ccnp/mpls/) trước. Phần cuối bài có thêm Carrier Ethernet: Q-in-Q, CFM, REP và G.8032.

## 1. Khi Nào Khách Chọn L2 Thay Vì L3

| | L3VPN | L2VPN |
| --- | --- | --- |
| Nhà mạng thấy gì | Route của khách | Chỉ thấy frame |
| CE nói chuyện định tuyến với | PE | CE bên kia |
| Khách đổi giao thức định tuyến | Phải phối hợp với nhà mạng | Tự làm, nhà mạng không cần biết |
| Chạy được giao thức ngoài IP | Không | Có |
| Ai lo khi route sai | Cả hai | Khách |

Khách có đội mạng mạnh, muốn tự kiểm soát định tuyến, hoặc cần kéo dài một VLAN giữa hai data center thì chọn L2.

Tên gọi trong tài liệu có hai bộ, chỉ cùng một thứ. MEF (tổ chức chuẩn hóa Carrier Ethernet) dùng tên dịch vụ:

| MEF | Hình dạng | Làm bằng |
| --- | --- | --- |
| **E-Line** | Điểm tới điểm | VPWS, EVPN-VPWS |
| **E-LAN** | Nhiều điểm, ai cũng thấy ai | VPLS, EVPN |
| **E-Tree** | Gốc và lá, lá không thấy lá | VPLS thiếu mesh, EVPN |
| **E-Access** | E-Line chạy qua hai nhà mạng | Hai E-Line nối ở NNI bằng Q-in-Q |

Nếu tên bắt đầu bằng EP (EPL, EP-LAN) thì dịch vụ chiếm nguyên cổng. Nếu bắt đầu bằng EV (EVPL) thì chia theo VLAN, một cổng có nhiều dịch vụ.

## 2. Pseudowire: Sợi Dây Giả

[![Pseudowire nối hai site qua lõi MPLS](/assets/img/diagrams/l2vpn-pw.svg)](/assets/img/diagrams/l2vpn-pw.svg)

```text
CE1 --AC-- PE1 ===== mạng MPLS ===== PE2 --AC-- CE2
             |<---- pseudowire ---->|
```

- **AC (attachment circuit):** cổng hoặc VLAN nối với khách.
- **Pseudowire (PW):** đường nối giữa hai AC qua core, gồm hai LSP một chiều.

Khi CE1 gửi một frame, PE1 lấy **nguyên cả frame**, bỏ FCS, gắn hai label rồi chuyển đi:

```text
| Eth core | Label transport | Label VC | Control word | Eth của khách | Dữ liệu |
             tới PE2           PW nào     tùy chọn
```

Label transport do LDP, RSVP-TE hoặc Segment Routing cấp như thường. Label VC thì PE1 và PE2 phải báo cho nhau, và vì chúng không kề nhau nên dùng **targeted LDP**.

So với L3VPN: label VC đóng vai của VPN label, targeted LDP đóng vai của MP-BGP, còn **VC ID** đóng vai gần giống RT, giúp hai bên biết đang nói về cùng một dây. VC ID **không phải label** và phải giống nhau ở hai đầu.

### Cấu hình E-Line

```text
! IOS XE, trên PE1 (PE2 làm ngược lại, trỏ về 10.0.0.1)
interface GigabitEthernet2
 service instance 100 ethernet
  encapsulation dot1q 100
  xconnect 10.0.0.2 100 encapsulation mpls
```

```text
! IOS XR
interface GigabitEthernet0/0/0/2.100 l2transport
 encapsulation dot1q 100
!
l2vpn
 xconnect group KHACH-A
  p2p HN-DN
   interface GigabitEthernet0/0/0/2.100
   neighbor ipv4 10.0.0.1 pw-id 100
```

Phiên LDP targeted tự lên khi có cấu hình này, không cần `mpls ip` trên cổng khách.

Khi AC của PE2 rớt, PE2 rút label qua LDP. PE1 lập tức thấy đầu kia down, nên biết báo cho khách thay vì nuốt frame trong im lặng.

### Service instance là gì

Trên IOS XE, **subinterface** là cổng định tuyến, còn **service instance** (hay EFP) là cổng L2. Trong service instance, `encapsulation dot1q 100` là **điều kiện để khớp**, không phải lệnh gắn tag. Muốn sửa tag thì dùng `rewrite`:

| Lệnh | Tác dụng |
| --- | --- |
| `encapsulation default` | Khớp mọi frame còn lại |
| `encapsulation untagged` | Chỉ khớp frame không tag |
| `rewrite ingress tag pop 1 symmetric` | Vào thì gỡ tag ngoài, ra thì gắn lại |
| `rewrite ingress tag push dot1q 200 symmetric` | Vào thì gắn thêm 200, ra thì gỡ |
| `rewrite ingress tag translate 1-to-1 dot1q 200 symmetric` | Đổi tag |

Lỗi hay gặp khi nối hai đầu khác VLAN: cả hai phải `pop 1 symmetric`, nếu không frame tới nơi vẫn mang VLAN của đầu gửi và bị bỏ.

### MTU: lỗi số một của pseudowire

MTU của hai AC được trao đổi qua LDP và **phải bằng nhau**. Lệch là PW không lên. Lệnh `show xconnect` chỉ báo `DN`, còn `show mpls l2transport vc 100 detail` mới ghi rõ là MTU mismatch.

Core cũng cần lớn hơn so với L3VPN, vì phải chở cả header Ethernet của khách:

| Thành phần | Byte | Cộng dồn |
| --- | --- | --- |
| Gói IP của khách | 1500 | 1500 |
| Header Ethernet của khách | 14 | 1514 |
| Hai label | 8 | 1522 |
| Control word | 4 | 1526 |
| VLAN tag của khách | 4 | 1530 |

Trên thực tế người ta đặt core 9000 trở lên cho khỏi phải tính.

### Control word để làm gì

Bốn byte này là tùy chọn với Ethernet, hai đầu tự thương lượng. Lợi ích đáng kể nhất liên quan tới **chia tải trong core**. Router giữa đường thường nhìn 4 bit đầu tiên sau chồng label để đoán loại gói: `4` là IPv4, `6` là IPv6. Nếu MAC đích của khách tình cờ bắt đầu bằng `4` hoặc `6`, router tưởng là gói IP và băm nhầm, làm frame của một luồng đi nhiều đường và tới lộn xộn. Control word luôn bắt đầu bằng `0` nên không bị nhầm.

## 3. VPLS: Cái Switch Giả

[![VPLS với full mesh pseudowire giữa các PE](/assets/img/diagrams/l2vpn-vpls.svg)](/assets/img/diagrams/l2vpn-vpls.svg)

Ba điểm trở lên thì sợi dây không đủ. PE phải cư xử như switch: học MAC nguồn, chuyển theo MAC đích, và **flood** frame broadcast, unknown unicast, multicast (gọi chung là **BUM**).

Các PE nối với nhau bằng **full mesh pseudowire**. Mesh nghĩa là có vòng, vậy chống loop bằng gì khi không ai muốn chạy STP qua core?

**Split horizon:** frame nhận từ một pseudowire **không được** gửi ra pseudowire khác, chỉ được gửi ra AC. Vì PE nguồn đã tự gửi cho mọi PE khác rồi, không ai cần chuyển hộ. Chính vì vậy **mesh phải đủ**. Thiếu một PW giữa PE2 và PE3 thì khách ở hai nơi đó không thấy nhau, dù cả hai vẫn thông với PE1.

```text
! IOS XE, PE1
interface GigabitEthernet2
 service instance 100 ethernet
  encapsulation default
!
l2vpn vfi context KHACH-A
 vpn id 100
 member 10.0.0.2 encapsulation mpls
 member 10.0.0.3 encapsulation mpls
!
bridge-domain 100
 member GigabitEthernet2 service-instance 100
 member vfi KHACH-A
```

**VFI** gom các pseudowire. **Bridge-domain** gom cổng khách với VFI và là nơi học MAC. Số bridge-domain chỉ có nghĩa trên router đó, không phải VLAN ID.

### Bớt việc khi có nhiều PE

Mười PE là 45 pseudowire, khai tay mỗi PE chín dòng. Hai việc có thể tự động hóa, và hãy tách chúng ra khi đọc tài liệu:

| Việc | Làm tay | Tự động |
| --- | --- | --- |
| **Discovery:** có những PE nào? | Khai `member` | BGP |
| **Signaling:** dùng label nào? | | LDP hoặc BGP |

- **Martini:** signaling bằng LDP.
- **Kompella:** discovery và signaling đều bằng BGP.

```text
l2vpn vfi context KHACH-A
 vpn id 100
 autodiscovery bgp signaling ldp
```

**H-VPLS** xử lý số lượng theo cách khác: chia hai tầng. Các PE nhỏ ở rìa (u-PE) chỉ có một pseudowire lên PE lớn (n-PE), chỉ các n-PE mới full mesh với nhau.

### VPLS còn dở ở đâu

1. **Học MAC bằng cách flood.** MAC chưa biết là phải gửi khắp nơi.
2. **Không nối được một khách vào hai PE mà cả hai cùng chạy.** Một link phải đứng chờ.
3. **PE hỏng thì phải chờ** xóa MAC và học lại.
4. **E-Tree khó làm** khi nhiều lá nằm trên cùng một PE.

EVPN được thiết kế để giải bốn điểm này.

## 4. EVPN: Học MAC Bằng BGP

[![Năm route type chính của EVPN](/assets/img/diagrams/evpn-route-types.svg)](/assets/img/diagrams/evpn-route-types.svg)

[![CE nối hai PE theo kiểu all-active trong EVPN](/assets/img/diagrams/evpn-multihoming.svg)](/assets/img/diagrams/evpn-multihoming.svg)

Ý tưởng cốt lõi: PE học MAC từ cổng khách như bình thường, rồi **quảng bá MAC đó bằng BGP**. PE khác nhận được là biết ngay MAC ở đâu, không cần flood để tìm.

EVPN chỉ là **control plane**. Phần chở gói có thể là MPLS (hay gặp ở nhà mạng), VXLAN (hay gặp ở data center) hoặc SRv6. Hiểu EVPN trên một loại là hiểu trên cả ba.

Các từ mới:

| Từ | Nghĩa | Tương đương ở L3VPN |
| --- | --- | --- |
| **EVI** | Một phiên bản EVPN | VRF |
| **RD, RT** | Y như trước, thường tự sinh | RD, RT |
| **ES** | Nhóm link nối **một** CE tới một hay nhiều PE | |
| **ESI** | Mã 10 byte của ES. Toàn số 0 nghĩa là chỉ nối một PE | |
| **DF** | PE được cử gửi BUM xuống CE nối nhiều PE | |

### Năm loại route

Học theo câu hỏi mà mỗi loại trả lời:

| Loại | Tên | Trả lời câu hỏi |
| --- | --- | --- |
| **1** | Ethernet Auto-Discovery | "Tôi nối tới ES này" và dùng cho VPWS |
| **2** | MAC/IP Advertisement | "MAC này, và có thể cả IP này, ở chỗ tôi" |
| **3** | Inclusive Multicast | "Tôi có tham gia EVI này, có BUM thì gửi tôi một bản" |
| **4** | Ethernet Segment | "Ai cùng nối ES này với tôi, để bầu DF?" |
| **5** | IP Prefix | "Mạng IP này ở chỗ tôi", dùng khi định tuyến |

E-LAN nối đơn cần loại 2 và 3. Nối nhiều PE cần thêm 1 và 4.

### Theo chân một frame

CE1 vừa bật lên và gửi ARP request.

1. PE1 học MAC của CE1 trên cổng khách, phát **route loại 2**.
2. ARP là broadcast. PE1 nhìn danh sách PE đã gửi **route loại 3**, nhân frame ra và gửi cho từng PE, dùng **label BUM** mà mỗi PE đã báo. Cách này gọi là **ingress replication**.
3. CE3 trả lời. PE3 học MAC CE3, phát route loại 2. Frame trả lời đi thẳng về PE1, vì PE3 đã có MAC CE1 từ BGP.
4. Từ đây mọi frame giữa CE1 và CE3 là unicast, không flood.

Trên PE1, MAC của CE1 có đồng hồ đếm hết hạn vì học từ cổng. MAC của CE3 thì không, nó tồn tại tới khi PE3 rút route.

Khi route loại 2 mang cả IP, PE có thể tự trả lời ARP thay cho máy ở xa (**ARP suppression**), giảm thêm broadcast.

Khi một máy ảo chuyển từ PE1 sang PE2, PE2 phát route loại 2 với **sequence number** cao hơn. Mọi PE theo bản mới, PE1 rút bản cũ. Đó là **MAC mobility**.

### Nối một CE vào hai PE

```text
          PE1 \
CE1 (LAG)      >---- core ---- PE3 ---- CE3
          PE2 /
```

CE1 chạy một port-channel bình thường. PE1 và PE2 khai **cùng LACP system MAC** nên CE1 tưởng đang nối với một thiết bị, và khai **cùng ESI**. Không cần dây nối giữa PE1 với PE2 như MLAG.

Bốn cơ chế giữ cho việc này không gây loop hay trùng frame:

- **Bầu DF** (route loại 4): chỉ một PE gửi BUM xuống CE1. Mặc định các PE được xếp theo IP rồi chia đều theo VLAN, nên mỗi PE làm DF cho một phần VLAN.
- **Split horizon** (label ESI trong route loại 1): CE1 gửi broadcast lên PE1, PE1 gửi cho PE2. PE2 nhìn label ESI, biết frame xuất phát từ chính ES này và không gửi ngược về CE1.
- **Aliasing** (route loại 1 theo EVI): MAC CE1 có thể chỉ được PE1 quảng bá, nhưng PE3 biết PE2 cũng nối ES đó, nên chia tải cho cả hai.
- **Mass withdraw** (route loại 1 theo ES): link PE1-CE1 đứt, PE1 rút **một** route và mọi PE ngừng dùng PE1 cho toàn bộ MAC sau ES đó, không cần chờ rút từng MAC.

**All-active** là cả hai PE cùng chuyển. **Single-active** là một PE chuyển, một PE chờ.

## 5. Cấu Hình EVPN

E-LAN trên IOS XE, nối đơn. Trước hết là BGP:

```text
router bgp 65000
 neighbor 10.0.0.9 remote-as 65000
 neighbor 10.0.0.9 update-source Loopback0
 address-family l2vpn evpn
  neighbor 10.0.0.9 activate
  neighbor 10.0.0.9 send-community extended
!
l2vpn evpn
 replication-type ingress
!
l2vpn evpn instance 1 vlan-based
!
bridge-domain 100
 member GigabitEthernet2 service-instance 100
 member evpn-instance 1
```

So với VPLS: không khai PE nào khác. RD và RT tự sinh, RT theo dạng `<AS>:<số EVI>`, nên **số EVI phải giống nhau** giữa các PE hoặc phải khai RT tay.

`vlan-based` là một VLAN ứng với một EVI. Hai kiểu còn lại là `vlan-bundle` (nhiều VLAN chung một bridge-domain, MAC không được trùng giữa các VLAN) và `vlan-aware` (nhiều bridge-domain trong một EVI, phân biệt bằng Ethernet tag).

**EVPN-VPWS** thay targeted LDP bằng BGP cho dịch vụ điểm tới điểm. Mỗi đầu có một mã, và khai chéo nhau:

```text
! IOS XR, PE1
l2vpn
 xconnect group EVPN
  p2p HN-DN
   interface GigabitEthernet0/0/0/2.100
   neighbor evpn evi 100 target 301 source 101
! PE3 khai: target 101 source 301
```

Loại dịch vụ này chỉ dùng route loại 1, vì sợi dây không cần học MAC.

**Nối hai PE trên IOS XR:**

```text
lacp system mac 1111.1111.1111
evpn
 interface Bundle-Ether1
  ethernet-segment
   identifier type 0 00.01.00.00.00.00.00.00.01
```

## 6. So Sánh Nhanh

| | VPWS (LDP) | VPLS (LDP) | EVPN |
| --- | --- | --- | --- |
| Hình dạng | 2 điểm | Nhiều điểm | Cả hai |
| Báo label bằng | Targeted LDP | Targeted LDP | BGP |
| Học MAC | Không cần | Từ dữ liệu, có flood | Từ BGP |
| Tìm PE | Khai tay | Khai tay hoặc BGP | BGP |
| Nối hai PE, cả hai cùng chạy | Không | Không | Có |
| Kèm định tuyến IP | Không | Không | Có, route loại 2 và 5 |

## 7. Carrier Ethernet

Bản đầy đủ có cấu hình: [đọc bài riêng](/writeups/ccnp/carrier-ethernet/).

### Q-in-Q và E-Access

Khách muốn giữ nguyên VLAN của mình, nhà mạng gắn thêm một tag bên ngoài. Tag của khách là **C-tag**, tag của nhà mạng là **S-tag**. Tại điểm nối hai nhà mạng (**NNI**), mỗi khách có một S-tag:

```text
CE1 gửi:  [C-tag 100]
Trên NNI: [S-tag 1234][C-tag 100]
CE2 nhận: [C-tag 100]
```

Trên cổng NNI: `encapsulation dot1q 1234` cùng `rewrite ingress tag pop 1 symmetric`.

**802.1ah (MAC-in-MAC)** đi thêm một bước: bọc cả frame trong một header Ethernet mới, nên switch giữa mạng không phải học MAC của khách.

### OAM: ai lỗi, bạn hay nhà mạng?

| | 802.3ah (Link OAM) | 802.1ag (CFM) |
| --- | --- | --- |
| Phạm vi | Một link | Từ đầu tới cuối dịch vụ |
| Ví như | BFD cho dây Ethernet | Ping và traceroute ở lớp 2 |
| Hay dùng | PE tới thiết bị đặt ở nhà khách | Dịch vụ qua nhiều nhà mạng |
| Điểm hay | **Dying gasp:** báo trước khi mất điện; loopback từ xa | Tách được lỗi theo từng đoạn |

CFM chia theo **level** từ 0 đến 7, số lớn bao số nhỏ. Thường khách dùng 5 đến 7, nhà cung cấp dịch vụ 3 đến 4, nhà vận hành từng đoạn 0 đến 2. Thiết bị cho bản tin level cao hơn đi qua và chặn level thấp hơn hoặc bằng, nên khách không nhìn được bên trong nhà mạng.

- **MEP:** điểm ở biên của domain, phát bản tin kiểm tra (CCM) đều đặn.
- **MIP:** điểm ở giữa, chỉ trả lời khi được hỏi.

Ý nghĩa thực tế: xconnect `up` chỉ chứng minh control plane tốt. CFM chứng minh frame thật sự đi qua được.

### Vòng Ethernet: REP và G.8032

Mạng gom thường nối vòng tròn để có dự phòng với ít cáp. Vòng thì phải chặn một chỗ, và STP hội tụ chậm so với yêu cầu của nhà mạng.

| | REP | G.8032 (ERPS) |
| --- | --- | --- |
| Nguồn gốc | Cisco | Chuẩn ITU-T |
| Chỗ bị chặn | Alternate port | RPL (ring protection link) do bạn chọn |
| Phát hiện lỗi | Bản tin LSL của REP | CFM, có thể nhanh tới 3,3 ms |
| Báo lỗi | Bản tin REP trong segment | R-APS SF khi hỏng, NR khi đã lành |

Cả hai chỉ chịu được **một** chỗ hỏng. Hỏng hai chỗ thì vòng bị cắt đôi.

## 8. Sửa Lỗi

| Triệu chứng | Nghĩ tới | Kiểm tra |
| --- | --- | --- |
| PW down | MTU lệch, VC ID lệch, AC bên kia down, không tới được loopback | `show mpls l2transport vc <id> detail`, đọc dòng `Last error` |
| PW up, không ping được | VLAN hai đầu khác nhau, thiếu `rewrite` | So `encapsulation` và `rewrite` hai bên |
| Gói nhỏ qua, gói lớn mất | MTU core | `ping ... size 1500 df-bit` từ CE |
| VPLS: hai site không thấy nhau, cùng thấy site thứ ba | Thiếu PW trong mesh | `show l2vpn vfi` |
| EVPN không có route loại 2 | PE chưa học được MAC từ cổng khách | `show bridge-domain`, cho CE gửi traffic |
| EVPN có route trong BGP, không vào bridge-domain | RT lệch do số EVI khác nhau | `show l2vpn evpn evi detail` |
| CE nối hai PE nhận frame trùng | ESI hai bên khác nhau, nên cả hai cùng làm DF | `show bgp l2vpn evpn route-type 4` |

## 9. Câu Hỏi Tự Kiểm Tra

1. VC ID và VC label khác nhau thế nào? Cái nào phải giống nhau ở hai đầu?
2. AC của PE1 có MTU 1500, PE2 có MTU 1600. PW có lên không?
3. Vì sao VPLS bắt buộc full mesh?
4. PE1 cần gửi một broadcast trong EVPN. Nó biết phải gửi cho ai nhờ route loại mấy?
5. CE1 nối PE1 và PE2, cùng ESI. PE3 chỉ nhận route loại 2 từ PE1. PE3 có gửi qua PE2 được không?
6. EVPN-VPWS có cần route loại 2 không? Vì sao?
7. Khách báo dịch vụ hỏng, xconnect ở cả hai nhà mạng đều `up`. Công cụ nào chỉ ra đoạn lỗi?
8. Khách gửi gói IP 1500 byte có VLAN tag qua VPWS có control word. Core cần chở bao nhiêu byte, không tính header Ethernet của core?

<details markdown="1"><summary>Xem đáp án</summary>

1. VC ID là tên của dây, do người cấu hình đặt và phải giống nhau. VC label do từng PE tự cấp, thường khác nhau.
2. Không. MTU của hai AC phải bằng nhau.
3. Vì split horizon cấm chuyển tiếp giữa các pseudowire. PE chỉ nhận được frame từ chính PE nguồn.
4. Loại 3.
5. Được, nhờ aliasing: route loại 1 cho PE3 biết PE2 cũng nối tới ES đó.
6. Không. Dịch vụ điểm tới điểm không học MAC, frame vào là ra đầu kia.
7. CFM (802.1ag). Mỗi nhà mạng kiểm tra được đoạn của mình ở level riêng.
8. 1500 + 14 + 4 + 4 + 8 = 1530 byte.

</details>

## Nguồn Tham Khảo

- CCNP SP Study Guide: [E-Line](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/ios-xe-ethernet-services/e-line), [VPLS](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/ios-xe-ethernet-services/e-lan-vpls), [VPLS với BGP autodiscovery](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/ios-xe-ethernet-services/vpls-with-bgp-autodiscovery), [Introduction to EVPN](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/evpn/introduction-to-evpn), [EVPN VPWS](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/evpn/e-line-evpn-vpws), [EVPN multi-homed](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/evpn/e-line-evpn-vpws-multi-homed), [CFM](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/carrier-ethernet/802.1ag-cfm)
- Slide khóa Cisco MPLS v2.2, module 6 và 7 (đọc để hiểu, không trích)
- Đọc thêm: [RFC 7432](https://www.rfc-editor.org/rfc/rfc7432), [RFC 8214](https://www.rfc-editor.org/rfc/rfc8214), [RFC 4762](https://www.rfc-editor.org/rfc/rfc4762), [RFC 4448](https://www.rfc-editor.org/rfc/rfc4448)

## Tài nguyên

| Nhóm | Link | Hợp để | Lời giải | Lưu ý |
|---|---|---|---|---|
| Lý thuyết | [E-Line](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/ios-xe-ethernet-services/e-line.md), [VPLS](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/ios-xe-ethernet-services/e-lan-vpls.md), [VPLS BGP autodiscovery](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/ios-xe-ethernet-services/vpls-with-bgp-autodiscovery.md) (theo mục lục) | L2VPN trên XE | Không áp dụng | Tài liệu không chính thức |
| Lý thuyết | [Giới thiệu EVPN](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/evpn/introduction-to-evpn.md), [EVPN VPWS](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/evpn/e-line-evpn-vpws.md), [trên XR](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/evpn/e-line-evpn-vpws-on-ios-xr.md), [multihomed](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/evpn/e-line-evpn-vpws-multi-homed.md) (theo mục lục) | EVPN theo hướng SP | Không áp dụng | Như trên |
| Lý thuyết | [RFC 7432](https://www.rfc-editor.org/info/rfc7432/), [bản thảo kế nhiệm](https://datatracker.ietf.org/doc/draft-ietf-bess-rfc7432bis/12/) (bản thảo chưa mở kiểm tra) | Tra route type | Không áp dụng | Chưa rõ trạng thái hiện tại của bản thảo |
| Video | Chưa tìm kiếm | | | Không kết luận là không có |
| Lab | [Basic VPWS](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/vpws/basic-vpws.md), [VPLS với LDP](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/vpls/basic-vpls-with-ldp.md), [EVPN VPWS](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/evpn/evpn-vpws.md) (theo mục lục) | 11 lab VPWS, 16 VPLS, 14 EVPN | Chưa kiểm tra | Mức CCIE |
| Lab | [nmaxi/mpls-vpns-all-in-one](https://github.com/nmaxi/mpls-vpns-all-in-one) | Đối chiếu EVPN single-homed, multihomed, VPWS | Config hoàn chỉnh, không có giải thích | Bản cuối 2019 |

## Bài tự soạn

1. **Dò đường của một MAC.** Hai PE, mỗi PE một host. Khi host A ping host B, ghi route EVPN nào xuất hiện và theo thứ tự nào. Đạt khi chỉ ra được type 2 và type 3 trong bảng BGP.
2. **VPLS so với EVPN.** Dựng cùng dịch vụ hai điểm bằng VPLS rồi bằng EVPN. Bắt gói trên core và so lượng flood trước khi PE biết MAC đích.
3. **VPWS trên SR.** Dùng lại core SR để dựng EVPN VPWS. Cố ý đặt sai target ở một PE, ghi trạng thái hai đầu, rồi sửa.
