---
layout: page-toc
title: "CCNP - BGP"
permalink: /writeups/ccnp/bgp/
toc: true
---

Config và lệnh trong trang này **chưa được chạy trên thiết bị**; hãy thử trong lab trước. Ý nghĩa các ghi chú trong bảng tài nguyên nằm ở [trang lộ trình](/writeups/ccnp/lo-trinh/#quy-ước-đánh-dấu).

## Hiểu Nhanh Trước Khi Đọc

IGP giống tìm đường trong một thành phố: đường nào ngắn thì đi. BGP giống chọn đường bay quốc tế: còn tùy hợp đồng, chi phí và ai chịu cho mình quá cảnh. Vì thế học BGP chủ yếu là học **cách ra chính sách**, rồi học cách đọc xem vì sao router chọn đường này.

Có ba câu hỏi theo bạn suốt bài:

1. Phiên BGP có lên không?
2. Route có tới, có hợp lệ, có được chọn không?
3. Route được chọn rồi có được gửi tiếp cho ai không?

Gần như mọi sự cố BGP rơi vào một trong ba câu đó.

## 1. BGP Dùng Để Làm Gì

[![eBGP giữa các AS và iBGP trong một AS](/assets/img/diagrams/bgp-ebgp-ibgp.svg)](/assets/img/diagrams/bgp-ebgp-ibgp.svg)

BGP trao đổi route giữa các **AS** (autonomous system), tức các mạng do những tổ chức khác nhau quản lý. Trong mạng nhà mạng, nó còn chở route VPN, EVPN và nhiều loại thông tin khác. IGP chỉ giữ loopback và link hạ tầng.

- Chạy trên **TCP 179**. TCP lo phần gửi lại và đúng thứ tự, nên BGP không cần tự làm.
- Neighbor phải khai bằng tay ở cả hai bên.
- Sau khi gửi hết bảng route lần đầu, chỉ gửi phần thay đổi.
- AS riêng: 64512 đến 65534 (2 byte) và 4200000000 đến 4294967294 (4 byte).

| | eBGP | iBGP |
| --- | --- | --- |
| Neighbor | Khác AS | Cùng AS |
| TTL mặc định | 1 | 255 |
| Next hop khi quảng bá | Đổi thành địa chỉ của mình | **Giữ nguyên** |
| AS_PATH | Thêm AS của mình | Không đổi |
| Local preference | Không gửi | Có gửi |
| Gửi tiếp route cho | Mọi neighbor | **Không** gửi cho iBGP peer khác |
| AD trên Cisco | 20 | 200 |

Hai ô in đậm sinh ra phần lớn lỗi iBGP. Mục 5 sẽ đi qua từng lỗi.

## 2. Đưa Phiên Lên

| State | Nghĩa | Nếu kẹt, kiểm tra |
| --- | --- | --- |
| Idle | Chưa thử, hoặc bị chặn | Có route tới neighbor không, có bị `shutdown` hay vượt maximum-prefix không |
| Connect | Đang chờ TCP | ACL, firewall chặn cổng 179 |
| Active | Mở TCP không được, đang thử lại | Sai địa chỉ, sai `update-source`, TTL |
| OpenSent, OpenConfirm | Đang trao đổi OPEN | Sai số AS, lệch capability |
| Established | Đang trao đổi route | |

`Active` nghe như tốt, nhưng thực ra là **chưa lên**.

Bốn loại bản tin: **OPEN** (giới thiệu, thương lượng), **UPDATE** (thêm hoặc rút route), **KEEPALIVE** (mặc định 60 giây một lần, hold time 180 giây), **NOTIFICATION** (báo lỗi rồi đóng phiên). Hold time thương lượng theo giá trị nhỏ hơn.

### eBGP giữa hai loopback: TTL hay kiểm tra kết nối?

Có hai rào cản khác nhau mà nhiều tài liệu gộp làm một:

1. **Kiểm tra kết nối trực tiếp.** Router đòi địa chỉ eBGP peer phải nằm trên mạng nối trực tiếp. Loopback của peer thì không, nên router **không gửi cả TCP SYN**.
2. **TTL bằng 1.** Gói không sống qua được router thứ hai.

Hai router nối thẳng nhau, peer qua loopback, chỉ vướng rào cản thứ nhất. Lệnh vừa đủ là `disable-connected-check`. Còn `ebgp-multihop 2` cũng chạy được vì nó tắt luôn phép kiểm tra, đồng thời tăng TTL. Khi peer cách xa thật, cần `ebgp-multihop` với số đủ lớn.

Dù cách nào cũng cần route tới loopback bên kia và `update-source`.

### TTL security

`ebgp-multihop` chỉ đổi TTL lúc **gửi**, không kiểm tra lúc **nhận**, nên không có tác dụng bảo mật. `ttl-security hops 1` (GTSM) làm khác: gửi với TTL 255 và chỉ nhận gói có TTL từ 254 trở lên. TTL không thể tăng trên đường đi, nên kẻ ở cách 20 hop không thể giả được.

Hai lệnh này không dùng chung trên một neighbor, và TTL security phải bật ở cả hai bên.

## 3. Path Attribute

Sách thường chia bốn nhóm: well-known mandatory, well-known discretionary, optional transitive, optional non-transitive. Dễ nhớ hơn nếu hỏi hai câu cho từng attribute: **có đi sang AS khác không**, và **dùng để làm gì**.

| Attribute | Sang AS khác? | Dùng để |
| --- | --- | --- |
| ORIGIN | Có | Ghi route vào BGP bằng cách nào: `i` là lệnh `network`, `?` là redistribute |
| AS_PATH | Có | Chống loop và chọn đường |
| NEXT_HOP | Có, và đổi ở biên AS | Địa chỉ phải tới được thì route mới dùng được |
| LOCAL_PREF | **Không** | Cả AS thống nhất đường **ra** |
| MED | Chỉ tới AS láng giềng, không đi tiếp | Gợi ý đường **vào** |
| COMMUNITY | Có, nếu router được phép gửi | Nhãn gắn lên route để bên khác xử lý theo |
| ATOMIC_AGGREGATE | Có | Báo route đã gộp, AS_PATH có thể thiếu |
| ORIGINATOR_ID, CLUSTER_LIST | Không | Chống loop giữa các route reflector |

**Weight** không phải attribute. Nó là con số của riêng một router Cisco, không gửi cho ai.

Community có sẵn hay dùng: `no-export` (không ra khỏi AS nhận), `no-advertise` (không gửi tiếp cho ai). Community của mỗi nhà mạng có dạng `AS:giá-trị`, ý nghĩa do họ tự công bố.

**Khi gộp route** bằng `aggregate-address`, AS_PATH của route con bị bỏ và ATOMIC_AGGREGATE được gắn vào. Thêm `summary-only` để chỉ gửi route gộp. Tùy chọn `as-set` giữ lại danh sách AS, nhưng AS_SET hiện không còn được khuyến khích vì gây khó cho RPKI.

## 4. Chọn Best Path

[![Thứ tự chọn best path của BGP trên Cisco](/assets/img/diagrams/bgp-best-path.svg)](/assets/img/diagrams/bgp-best-path.svg)

Trước khi so sánh, route phải **hợp lệ**: next hop tới được và AS_PATH không chứa AS của mình. Sau đó Cisco so lần lượt, dừng ở tiêu chí đầu tiên có khác biệt:

1. **Weight** cao nhất
2. **Local preference** cao nhất
3. Route do chính router này tạo ra
4. **AS_PATH** ngắn nhất
5. **Origin**: `i` hơn `?`
6. **MED** thấp nhất, mặc định chỉ so giữa các route từ **cùng một AS láng giềng**
7. **eBGP** hơn iBGP
8. **IGP metric** tới next hop thấp nhất
9. Phá hòa: route eBGP cũ hơn, router ID thấp hơn, cluster list ngắn hơn, địa chỉ neighbor thấp hơn

### Tập đọc một ví dụ

Bảng minh họa cho prefix `203.0.113.0/24`, đứng ở R1 thuộc AS 65001:

| Đường | Weight | Local pref | AS_PATH | MED | Loại |
| --- | --- | --- | --- | --- | --- |
| A | 0 | 100 | 65010 65030 | 0 | eBGP |
| B | 0 | 100 | 65020 65025 65030 | 0 | eBGP |
| C | 0 | 200 | 65040 65041 65042 65030 | 50 | iBGP |

C thắng ngay ở bước 2, dù AS_PATH dài nhất và là iBGP. Nếu C mất, A thắng B ở bước 4. Khi đọc `show ip bgp <prefix>`, hãy tập làm đúng như vậy: đi từ trên xuống và dừng ở chỗ khác nhau đầu tiên.

Bước 8 gây ra hiện tượng **hot potato**: mỗi router đẩy gói ra khỏi AS ở cửa gần **mình** nhất. Vì thế hai router trong cùng AS có thể chọn hai cửa khác nhau mà không phải lỗi.

### Multipath và add-path

Mặc định BGP chỉ cài một đường. Bật `maximum-paths 2` cho eBGP hoặc `maximum-paths ibgp 2` cho iBGP thì các đường **ngang nhau tới bước 8** được cài cùng. Trên bản IOS XE mà tác giả tài liệu thử, AS_PATH phải giống nhau **từng số một**. `bgp bestpath as-path multipath-relax` nới thành chỉ cần cùng độ dài.

Dù cài nhiều đường, router vẫn chỉ có **một** best path và chỉ gửi đường đó. Muốn gửi nhiều đường cho neighbor phải bật **add-path**. Có sẵn đường dự phòng thì **BGP PIC** mới chuyển nhanh được khi đường chính hỏng.

`maximum-paths eibgp` coi eBGP và iBGP ngang nhau. Router sẽ cảnh báo có thể gây loop, vì hai router biên có thể chọn gửi qua nhau.

## 5. iBGP: Ba Cái Bẫy

[![Route reflector thay cho full mesh iBGP](/assets/img/diagrams/bgp-rr.svg)](/assets/img/diagrams/bgp-rr.svg)

Hình dung AS 65000 có PE1 và PE2 ở biên, P ở giữa. PE1 học `172.16.0.0/16` từ khách.

```text
CE --- PE1 ---- P ---- PE2 --- ISP
```

**Bẫy 1: next hop.** PE1 gửi route cho PE2 mà giữ next hop là địa chỉ CE. PE2 không biết đường tới đó, route hiện trong BGP nhưng không có dấu `>`. Sửa bằng `next-hop-self` trên PE1.

**Bẫy 2: router ở giữa.** Sửa xong, PE2 có route và gửi gói về phía PE1 qua P. Nhưng P không chạy BGP, nhìn đích `172.16.x.x` và bỏ gói. Có ba cách: cho P chạy iBGP, dùng MPLS để P chỉ nhìn label (**BGP-free core**), hoặc đổ BGP vào IGP. Đừng dùng cách thứ ba: IGP không chịu nổi bảng Internet.

Xưa kia luật **synchronization** được đặt ra vì chính bẫy này: không dùng route iBGP nếu IGP chưa biết nó. Thiết bị hiện nay tắt sẵn.

**Bẫy 3: không chuyển tiếp.** P có iBGP với cả PE1 và PE2, nhưng route học từ PE1 **không được** gửi cho PE2. Lý do: trong một AS, AS_PATH không đổi nên không có gì để phát hiện loop. Vậy mọi router phải có phiên với mọi router khác: `n(n-1)/2` phiên, 100 router là 4.950 phiên.

### Route reflector

RR được phép phá luật đó, với bảng sau:

| RR nhận route từ | Gửi tiếp cho |
| --- | --- |
| Client | Mọi client khác và non-client |
| Non-client | Chỉ client |
| eBGP peer | Tất cả |

Để thay cho AS_PATH, RR gắn **ORIGINATOR_ID** (router nào đưa route vào) và **CLUSTER_LIST** (đã qua cụm nào). Thấy tên mình là bỏ.

Cần nhớ khi thiết kế:

- Đặt ít nhất **hai RR**, và giữ phiên iBGP giữa chúng.
- RR chỉ gửi đường **nó** thấy tốt nhất. Các PE ở xa có thể nhận cửa ra gần RR mà không gần mình.
- RR không cần nằm trên đường đi của gói. Nó chỉ cần CPU và RAM.

**Confederation** là cách khác: chia AS thành nhiều AS con. Ít gặp hơn RR.

## 6. Cấu Hình

```text
! IOS XE
router bgp 65001
 bgp router-id 10.0.0.1
 neighbor 10.0.0.9 remote-as 65001
 neighbor 10.0.0.9 update-source Loopback0
 neighbor 192.0.2.2 remote-as 65002
 address-family ipv4
  network 203.0.113.0 mask 255.255.255.0
  neighbor 10.0.0.9 activate
  neighbor 10.0.0.9 next-hop-self
  neighbor 10.0.0.9 send-community both
  neighbor 192.0.2.2 activate
  neighbor 192.0.2.2 route-map ISP-IN in
  neighbor 192.0.2.2 route-map ISP-OUT out
```

`network` chỉ quảng bá khi bảng route có **đúng** prefix và mask đó. Muốn quảng bá khối /24 đã chia nhỏ bên trong, thêm `ip route 203.0.113.0 255.255.255.0 Null0`.

```text
! IOS XR
route-policy PASS
  pass
end-policy
!
router bgp 65001
 bgp router-id 10.0.0.2
 address-family ipv4 unicast
 !
 neighbor 192.0.2.2
  remote-as 65002
  address-family ipv4 unicast
   route-policy PASS in
   route-policy PASS out
```

Trên XR, eBGP **không có route-policy thì không nhận và không gửi gì**. Phiên vẫn Established, và dấu `!` trong `show bgp summary` là gợi ý. `PASS` chỉ dùng trong lab.

## 7. Chính Sách

### Điều khiển chiều ra và chiều vào

Chiều **ra** do mình quyết: đặt local preference khi **nhận** route. Chiều **vào** do người khác quyết, mình chỉ thuyết phục. Sức thuyết phục tăng dần:

| Cách | Dùng khi | Giới hạn |
| --- | --- | --- |
| **MED** | Nhiều link tới **cùng một** AS | Thua nếu bên kia có đặt local preference |
| **AS_PATH prepend** | Nối nhiều AS | Cũng thua local preference |
| **Community** của nhà mạng | Prepend không ăn thua | Bên kia phải hỗ trợ |
| **Quảng bá prefix dài hơn** | Cần chắc chắn | Phình bảng route; không ngắn hơn /24 với IPv4 |

Vì sao prepend mười lần vẫn không ăn thua? Nhà mạng thường đặt local preference cao cho route từ **khách trả tiền**, và local preference được so **trước** AS_PATH. Lúc đó phải gửi community mà nhà mạng đã công bố, để nhờ họ tự hạ local preference.

```text
ip prefix-list MY-NET permit 203.0.113.0/24
!
route-map ISP-B-OUT permit 10
 match ip address prefix-list MY-NET
 set as-path prepend 65001 65001
 set community 65002:80
!
route-map ISP-A-IN permit 10
 set local-preference 200
```

Chỉ prepend AS **của mình**. Giá trị `65002:80` ở trên chỉ là ví dụ, mỗi nhà mạng có bảng riêng. Hãy nhớ `send-community`, vì IOS mặc định bỏ community khi gửi.

Đổi chính sách xong, dùng `clear ip bgp <neighbor> soft in` hoặc `soft out`. Đừng `clear ip bgp *` trên mạng thật: mọi phiên sẽ rớt.

### Đừng trở thành transit

Công ty nối hai ISP mà không lọc chiều ra sẽ kể route của ISP này cho ISP kia. ISP thích đường qua khách, thế là traffic Internet chạy xuyên qua link của công ty. Cách chặn là chỉ gửi route sinh ra trong AS mình, tức AS_PATH rỗng:

```text
ip as-path access-list 1 permit ^$
!
router bgp 65001
 address-family ipv4
  neighbor 192.0.2.2 filter-list 1 out
```

Nên dùng thêm prefix-list theo khối địa chỉ của mình để có hai lớp chặn.

### RPL trên IOS XR

```text
route-policy ISP-IN
  if destination in BOGONS then
    drop
  elseif community matches-any PREFER-LOW then
    set local-preference 80
  else
    set local-preference 150
  endif
end-policy
```

RPL đọc như một đoạn code, có `if`, có tham số và gọi policy khác. `pass` và `done` cho route qua, `drop` bỏ ngay. Không có hành động nào thì route bị bỏ.

## 8. Bảo Vệ BGP

| Rủi ro | Biện pháp |
| --- | --- |
| Giả gói để reset phiên | MD5 hoặc TCP-AO, TTL security |
| Peer đổ quá nhiều route | `maximum-prefix` |
| Peer gửi route bậy | Lọc prefix, lọc bogon, RPKI |
| Route lên xuống liên tục | Dampening |
| DDoS | RTBH, Flowspec |

**MD5** xác thực, không mã hóa. Hash tính trên cả nội dung nên không chép lại từ gói cũ được. Log `No MD5 digest` là một bên chưa cấu hình, `Invalid MD5 digest` là hai bên khác nhau.

**maximum-prefix** mặc định cảnh báo ở 75% và đóng phiên khi vượt. Phiên nằm ở `Idle (PfxCt)` tới khi có người `clear`, trừ khi thêm `restart <phút>`. IOS XR có sẵn giới hạn cho mọi neighbor.

**Dampening** cộng 1000 điểm phạt mỗi lần route rớt. Vượt 2000 thì ngừng dùng, điểm giảm một nửa sau mỗi 15 phút, xuống dưới 750 thì dùng lại. Bật với tham số mặc định dễ phạt oan những route chỉ rớt vài lần, nên cân nhắc kỹ.

**RPKI** so prefix và **AS nguồn** với bản ghi ROA có chữ ký: Valid, Invalid, NotFound. Nó không kiểm tra phần còn lại của đường đi. **BGPsec** làm việc đó bằng cách ký từng chặng, nhưng gần như chưa ai triển khai.

### RTBH và Flowspec khi bị DDoS

Bản đầy đủ có cấu hình: [đọc bài riêng](/writeups/ccnp/bgp-bao-mat/).

**RTBH** (remotely triggered black hole): mọi PE có sẵn một route tĩnh tới `192.0.2.1` ra `Null0`. Khi `203.0.113.10` bị tấn công, một router phát qua iBGP route `203.0.113.10/32` với next hop `192.0.2.1`. Mọi PE bỏ traffic đó ngay ở biên. Cái giá: máy bị tấn công cũng mất mạng, nhưng phần còn lại sống.

Kết hợp với **uRPF loose** thì chặn được theo **nguồn**, vì nguồn trỏ về `Null0` sẽ bị uRPF loại.

**Flowspec** mịn hơn: phát qua BGP cả điều kiện (nguồn, đích, port, giao thức, độ dài gói) lẫn hành động (bỏ, giới hạn tốc độ, chuyển sang VRF khác). Mạnh nên cũng nguy hiểm, một rule sai lan ra toàn mạng trong vài giây.

## 9. Hội Tụ Nhanh

Hold time 180 giây là quá lâu. Đừng ép timer xuống quá thấp vì mỗi keepalive đều tốn CPU. Dùng **BFD**:

```text
interface GigabitEthernet1
 bfd interval 300 min_rx 300 multiplier 3
!
router bgp 65001
 neighbor 192.0.2.2 fall-over bfd
```

BFD phát hiện mất link trong khoảng 300 × 3 = 900 ms và báo cho BGP, OSPF, IS-IS cùng lúc. Nó đặc biệt có ích khi giữa hai router có switch hoặc thiết bị truyền dẫn, vì cổng vẫn `up` dù phía xa đã đứt.

**Graceful restart** giải bài toán khác: router đổi sang RP dự phòng, phần cứng vẫn chuyển gói, và neighbor tạm giữ route cũ thay vì xóa. **NSR** làm được việc đó mà không cần neighbor giúp.

## 10. Sửa Lỗi

| Lệnh (XE) | Trả lời câu hỏi |
| --- | --- |
| `show ip bgp summary` | Phiên lên chưa, nhận bao nhiêu prefix |
| `show ip bgp <prefix>` | Có những đường nào, vì sao chọn |
| `show ip bgp neighbors <ip> advertised-routes` | Mình đã gửi gì |
| `show ip bgp neighbors <ip> routes` | Mình đã nhận và giữ gì |

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Có route, không có dấu `>` | Next hop không tới được |
| `r>` (RIB-failure) | Bảng route đã có prefix đó từ giao thức AD thấp hơn |
| Route không được gửi đi | `network` lệch mask, policy chiều ra, luật iBGP |
| Có route, ping không được | Router giữa đường không có route, hoặc thiếu đường **về** |
| Community biến mất | Thiếu `send-community` |
| XR: Established nhưng 0 prefix | Thiếu route-policy |
| Idle (PfxCt) | Vượt maximum-prefix |
| Phiên lên rồi rớt đều đặn mỗi 3 phút | Keepalive qua được nhưng UPDATE lớn thì không: kiểm tra MTU |

## Mở Rộng BGP Theo Đề SPRI

Cấu hình trong mục này **chưa được chạy trên thiết bị**.

### Confederation

Chia một AS lớn thành nhiều **sub-AS**. Trong một sub-AS vẫn là iBGP full mesh (hoặc RR), giữa các sub-AS là phiên eBGP đặc biệt. Bên ngoài chỉ thấy một AS.

```text
router bgp 65001
 bgp confederation identifier 100
 bgp confederation peers 65002 65003
 neighbor 10.0.12.2 remote-as 65002
```

Giữa các sub-AS, next hop, local preference và MED được giữ nguyên. AS_PATH thêm đoạn confederation để chống loop, đoạn này bị gỡ khi route ra ngoài và **không tính** vào độ dài AS_PATH.

### Dynamic neighbor

Router chấp nhận phiên từ bất kỳ địa chỉ nào trong một dải, không phải khai từng neighbor. Hợp với RR hoặc hub có rất nhiều client.

```text
router bgp 65000
 bgp listen range 10.0.0.0/24 peer-group CLIENTS
 bgp listen limit 200
 neighbor CLIENTS peer-group
 neighbor CLIENTS remote-as 65000
 neighbor CLIENTS update-source Loopback0
 address-family ipv4
  neighbor CLIENTS activate
  neighbor CLIENTS route-reflector-client
```

Router này chỉ chờ, phía bên kia phải chủ động kết nối.

### Add-path và best external

RR chỉ gửi best path, nên PE ở xa không biết đường dự phòng. **Add-path** cho gửi nhiều đường cho cùng một prefix, mỗi đường một path ID. Hai đầu phải cùng thỏa thuận capability.

```text
router bgp 65000
 address-family ipv4
  bgp additional-paths select best 2
  bgp additional-paths send receive
  neighbor 10.0.0.1 additional-paths send
  neighbor 10.0.0.1 advertise additional-paths best 2
```

`bgp advertise-best-external` giải quyết một trường hợp khác: PE dự phòng đang chọn đường iBGP làm best nên im lặng về đường eBGP của chính nó.

### BGP PIC

Không có PIC, khi một next hop chết router phải sửa FIB cho **từng prefix**, hàng trăm nghìn prefix thì rất lâu. PIC để các prefix cùng trỏ tới một đối tượng next hop và cài sẵn đường dự phòng, nên chỉ cần đổi một chỗ.

| Loại | Bảo vệ khỏi | Cần |
| --- | --- | --- |
| PIC Core | Link hay router **trong core** đứt | IGP hội tụ nhanh, FIB phân cấp |
| PIC Edge | PE hoặc link eBGP đứt | Có sẵn đường dự phòng trong BGP (add-path, best external) |

```text
router bgp 65000
 address-family ipv4
  bgp additional-paths install
```

Kiểm tra bằng `show ip cef <prefix> detail`, tìm dòng đường dự phòng (`repair`).

### NSF, NSR và timer

- **NSF / Graceful Restart:** khi control plane khởi động lại, data plane vẫn chuyển gói, neighbor giữ route tạm. Cần neighbor **hỗ trợ**. Lệnh: `bgp graceful-restart`.
- **NSR:** router có hai supervisor tự đồng bộ trạng thái phiên, neighbor **không biết gì**.
- **Timer:** `neighbor X timers 10 30` đổi keepalive và hold. Muốn phát hiện dưới một giây thì dùng BFD: `neighbor X fall-over bfd`.

### RPL: tập, tham số và phân cấp

```text
prefix-set CUST
  203.0.113.0/24 le 28
end-set
!
as-path-set PEER-AS
  ios-regex '^65010(_65010)*$'
end-set
!
community-set BLACKHOLE
  65000:666
end-set
!
route-policy SET-LP($LP)
  set local-preference $LP
end-policy
!
route-policy CUST-IN
  if destination in CUST and as-path in PEER-AS then
    apply SET-LP(200)
    pass
  endif
end-policy
```

- **Policy set** là danh sách đặt tên, sửa một chỗ áp dụng mọi nơi.
- **Parameterized:** `SET-LP($LP)` dùng lại với giá trị khác nhau.
- **Hierarchical:** `apply` gọi policy khác.
- Route không gặp `pass`, `done` hay lệnh `set` nào thì bị **bỏ**.

| Regex AS_PATH | Khớp |
| --- | --- |
| `^$` | Route sinh trong AS mình |
| `^65010_` | Nhận trực tiếp từ AS 65010 |
| `_65010$` | Sinh ra ở AS 65010 |
| `_65010_` | Có đi qua AS 65010 |

## 11. Câu Hỏi Tự Kiểm Tra

1. Hai router nối thẳng, eBGP qua loopback, đã có route tĩnh và `update-source`. Phiên vẫn không lên. Vì sao?
2. PE2 thấy route trong BGP nhưng không có `>`. Next hop là địa chỉ link giữa PE1 và khách. Sửa thế nào?
3. PE1 và PE2 có iBGP, route đủ, ping vẫn chết ở P. Nêu hai cách sửa.
4. Bạn prepend 8 lần tới ISP-B mà traffic vẫn vào qua ISP-B. Vì sao, và làm gì tiếp?
5. Route A có local pref 100 và AS_PATH dài 1. Route B có local pref 150 và AS_PATH dài 5. Route nào thắng?
6. RR nhận route từ một non-client. Nó gửi cho ai?
7. Vì sao `ebgp-multihop 3` không giúp gì cho bảo mật, còn `ttl-security hops 3` thì có?
8. RPKI báo Valid. Có chắc đường đi là thật không?

<details markdown="1"><summary>Xem đáp án</summary>

1. Do phép kiểm tra kết nối trực tiếp. Thêm `disable-connected-check` hoặc `ebgp-multihop 2` ở cả hai bên.
2. `next-hop-self` trên PE1 cho neighbor PE2, hoặc đưa link đó vào IGP.
3. Cho P chạy iBGP (qua RR), hoặc chạy MPLS để P chỉ chuyển theo label.
4. ISP-B đặt local preference cao cho route từ khách, và nó được so trước AS_PATH. Dùng community của ISP-B để họ hạ local preference.
5. B. Local preference được so trước.
6. Chỉ các client, cùng với eBGP peer.
7. Multihop chỉ đổi TTL khi gửi. TTL security kiểm tra TTL khi nhận.
8. Không. RPKI chỉ xác nhận AS nguồn được phép quảng bá prefix.

</details>

## Nguồn Tham Khảo

- CCNP SP Study Guide: [Path attributes](https://ccnp-sp.gitbook.io/studyguide/routing/bgp/an-intuitive-look-at-path-attributes), [BGP multipath](https://ccnp-sp.gitbook.io/studyguide/routing/bgp/bgp-load-sharing-multipath), [TTL security](https://ccnp-sp.gitbook.io/studyguide/routing/bgp-security/bgp-ttl-security-pt.-1), [RTBH](https://ccnp-sp.gitbook.io/studyguide/routing/bgp-security/rtbh), [Flowspec](https://ccnp-sp.gitbook.io/studyguide/routing/bgp-security/flowspec), [BFD](https://ccnp-sp.gitbook.io/studyguide/misc/high-availability-ha/bfd)
- [BGP Labs](https://bgplabs.net/): transit, route reflector, local preference, MED, prepend và community. Có lab chạy bằng phần mềm miễn phí
- Đọc thêm: [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271), [RFC 4456](https://www.rfc-editor.org/rfc/rfc4456), [RFC 7454](https://www.rfc-editor.org/rfc/rfc7454)

## Tài nguyên

| Nhóm | Link | Hợp để | Lời giải | Lưu ý |
|---|---|---|---|---|
| Lý thuyết | [Select BGP best path](https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/13753-25.html) | **Đọc đầu tiên** | Không áp dụng | Không nói về RPKI |
| Lý thuyết | [CCNP SP: BGP](https://ccnp-sp.gitbook.io/studyguide/routing/bgp.md), [RPL](https://ccnp-sp.gitbook.io/studyguide/routing/bgp/rpl.md), [BGP security](https://ccnp-sp.gitbook.io/studyguide/routing/bgp-security.md) (theo mục lục) | Theo SPCOR, có RPL của XR | Không áp dụng | Mục lục không có trang RPKI riêng |
| Lý thuyết | [ASR 9000 XR BGP](https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/710x/routing/configuration/guide/b-routing-cg-asr9000-710x/implementing-bgp.html), [NCS 5500 XR BGP PDF](https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5500/bgp/25xx/configuration/guide/b-bgp-cg-ncs5500-25xx.pdf) (chưa mở kiểm tra) | Tra cú pháp XR | Không áp dụng | Tài liệu dài |
| Video | [BGP-CCNP playlist](https://www.youtube.com/playlist?list=PLmgyxPj-5jn4khW_NaIUF1YEqgfRJEGtr), [Configuring BGP on IOS XR](https://www.youtube.com/watch?v=VpDO53lIBOA) (chưa mở kiểm tra) | Xem thao tác | Không áp dụng | Chưa rõ kênh và ngôn ngữ |
| Lab | [BGP labs](https://bgplabs.net/): [session](https://bgplabs.net/basic/1-session/), [iBGP transit](https://bgplabs.net/ibgp/2-transit/), [RR](https://bgplabs.net/ibgp/3-rr/), [stop transit](https://bgplabs.net/policy/2-stop-transit/), [local-pref](https://bgplabs.net/policy/5-local-preference/), [MED](https://bgplabs.net/policy/6-med/), [prepend](https://bgplabs.net/policy/7-prepend/), [community](https://bgplabs.net/policy/8-community-attach/) (trang con theo mục lục) | **Lab BGP tốt nhất**, làm đúng thứ tự này | Trang mục lục không nói rõ | Không có lab RPKI; còn 5 bài sắp ra |
| Lab | [NSRC: Local Preference 2025](https://nsrc.org/workshops/2025/zamren/bgp/networking/bgp-deploy/en/labs/bgp-policy-lp.html), [address plan](https://nsrc.org/workshops/2025/zamren/bgp/networking/bgp-deploy/en/labs/address-plan-4AS.html) (trang sau theo mục lục) | Policy theo góc nhìn ISP, IPv4 và IPv6 | Một phần: mẫu cho một router | Nối tiếp lab filter trước đó |
| Lab | [CCNP SP: BGP fundamentals](https://ccnp-sp.gitbook.io/studyguide/labs/lab-challenges/bgp-fundamentals.md), [BGP security](https://ccnp-sp.gitbook.io/studyguide/labs/lab-challenges/bgp-security.md) (theo mục lục) | Ôn theo SPCOR | Chưa kiểm tra | Chưa rõ platform |
| Lab | [NetworkLessons BGP Lab 1](https://networklessons.com/bgp/bgp-professional-lab-1) (chưa mở kiểm tra) | Lab tổng hợp | Chưa rõ | Chưa rõ miễn phí hay trả phí |

## Bài tự soạn

1. **Best path trên giấy.** Đường 1: local-pref 100, AS_PATH dài 2. Đường 2: local-pref 200, AS_PATH dài 4. Đường 3: local-pref 200, AS_PATH dài 3. Weight bằng nhau.

   <details markdown="1"><summary>Xem đáp án</summary>

   đường 3.

   </details>
2. **Ai nhận được route?** Một RR có client C1, C2 và non-client N1, N2; N1 và N2 không peer với nhau. Dự đoán ai nhận route sinh từ C1 và từ N1.

   <details markdown="1"><summary>Xem đáp án</summary>

   route của C1 tới C2, N1, N2; route của N1 chỉ tới C1, C2.

   </details>
3. **Phân loại RPKI.** Có một bản ghi 203.0.113.0/24, max length 24, AS 65001. Phân loại: /24 từ 65001; 203.0.113.0/25 từ 65001; /24 từ 65002; 198.51.100.0/24 từ 65001.

   <details markdown="1"><summary>Xem đáp án</summary>

   Valid, Invalid, Invalid, NotFound.

   </details>
4. **Hai ISP.** AS của bạn nối hai ISP. Ưu tiên ISP A chiều ra, prepend sang ISP B cho chiều vào, và không làm transit. Đạt khi ISP B không thấy prefix nào của ISP A qua bạn.

## Bài Liên Quan Trên Blog

- [BGP trên Junos](/writeups/learn-juniper/bgp-junos-os/)
