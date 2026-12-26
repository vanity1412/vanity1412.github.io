---
layout: page-toc
title: "CCNP - MPLS, LDP và RSVP-TE"
permalink: /writeups/ccnp/mpls/
toc: true
---

Config và lệnh trong trang này **chưa được chạy trên thiết bị**; hãy thử trong lab trước. Ý nghĩa các ghi chú trong bảng tài nguyên nằm ở [trang lộ trình](/writeups/ccnp/lo-trinh/#quy-ước-đánh-dấu).

## Hiểu Nhanh Trước Khi Đọc

Giống gửi hàng có dán mã vạch. Trạm đầu đọc địa chỉ một lần rồi dán mã, các trạm sau chỉ quét mã và chuyển đi, không cần mở ra xem người nhận là ai. Mã đó là label.

Bài này đi theo đúng thứ tự một gói tin gặp phải: label trông ra sao, ai phát label, router ghi label vào bảng nào, rồi chuyện gì xảy ra khi có sự cố. Phần điều hướng traffic theo băng thông nằm ở bài riêng: [MPLS Traffic Engineering](/writeups/ccnp/mpls-te/).

## 1. Định Tuyến IP Thường Vướng Ở Đâu

Với IP thường, **mỗi router tự tra bảng route lại từ đầu** dựa trên địa chỉ đích. Cách đó chạy tốt, nhưng kéo theo ba hệ quả khó chịu với nhà mạng:

- Router ở giữa mạng cũng phải biết đường tới mọi đích, kể cả hàng trăm nghìn route Internet hay route của khách hàng.
- Hai khách dùng trùng `10.0.0.0/8` thì router ở giữa không phân biệt được.
- Mọi gói cùng đích đi cùng một đường. Muốn cho một phần traffic đi vòng qua link rảnh thì không có cách gọn gàng.

MPLS sửa cả ba bằng một ý: **chỉ tra IP một lần ở cửa vào**, gắn một con số (label), và từ đó trở đi chỉ nhìn con số.

MPLS không thay thế IP routing. Nó dựa vào IP routing để biết đường, rồi đổi cách chuyển gói trên đường đó. Đừng tin câu "MPLS nhanh hơn IP": phần cứng ngày nay tra IP cũng ở tốc độ đường truyền. Người ta dùng MPLS vì các dịch vụ chạy trên nó: L3VPN, L2VPN, traffic engineering.

## 2. Các Từ Phải Thuộc

| Từ | Nghĩa dễ hiểu |
| --- | --- |
| LSR | Router biết chuyển gói theo label. Router nằm giữa gọi là **P** |
| Edge LSR | Router ở rìa, vừa nói IP vừa nói label. Trong mạng VPN gọi là **PE** |
| CE | Router của khách, không biết gì về MPLS |
| FEC | Nhóm gói được đối xử y như nhau: cùng đường, cùng cách phục vụ. Với LDP, mỗi prefix trong bảng route là một FEC |
| LSP | Chuỗi router mà gói có label đi qua. LSP **một chiều**, chiều về là một LSP khác |
| Label binding | Cặp "prefix này ứng với label này" |

## 3. Label Trông Như Thế Nào

[![Cấu trúc 32 bit của một MPLS label](/assets/img/diagrams/mpls-shim.svg)](/assets/img/diagrams/mpls-shim.svg)

Label là một mẩu 4 byte chèn giữa header Layer 2 và header IP, nên hay được gọi là "lớp 2,5".

```text
| Ethernet (type 0x8847) | Label ngoài | Label trong | IP | Data |

Mỗi label 32 bit:
| Label: 20 bit | TC: 3 bit | S: 1 bit | TTL: 8 bit |
```

- **Label (20 bit):** con số để tra. `0` đến `15` là dành riêng, nên label bạn thấy trên router Cisco IOS thường bắt đầu từ `16`, còn IOS XR bắt đầu từ `24000`.
- **TC (3 bit):** trước đây tên là EXP. Mang mức ưu tiên QoS.
- **S (1 bit):** bằng `1` ở label nằm sát IP nhất. Router nhìn bit này để biết đã hết chồng label chưa.
- **TTL (8 bit):** chống loop, giống TTL của IP.

EtherType `0x8847` báo cho bên nhận biết sau header Ethernet là label chứ không phải IP.

Có thể xếp nhiều label thành chồng (**label stack**). Router chỉ xử lý label **trên cùng**.

| Dịch vụ | Số label thường gặp | Từ ngoài vào trong |
| --- | --- | --- |
| Chuyển IP qua core | 1 | Transport |
| L3VPN hoặc L2VPN | 2 | Transport, dịch vụ |
| VPN đi qua TE tunnel tới giữa đường | 3 | Tunnel, transport, dịch vụ |

## 4. Ba Thao Tác Với Label

[![Push, swap, pop và PHP dọc một LSP](/assets/img/diagrams/mpls-push-swap-pop.svg)](/assets/img/diagrams/mpls-push-swap-pop.svg)

Bốn router thẳng hàng, R4 giữ mạng `172.16.4.0/24`:

```text
 IP          [30]          [41]         IP            IP
 --> R1 ----------> R2 ----------> R3 ------> R4 ------->
     push 30        swap 30->41    pop        tra IP
```

- **Push (impose):** R1 tra IP một lần, gắn label `30`.
- **Swap:** R2 thấy `30`, đổi thành `41`. Nó không nhìn vào IP.
- **Pop:** R3 gỡ label và giao gói IP cho R4.

Label chỉ có nghĩa **giữa hai router kề nhau**. Số `30` là do R2 tự chọn rồi báo cho R1: "muốn gửi tới `172.16.4.0/24` qua tôi thì dán số 30". Vì vậy câu cần khắc vào đầu là: **bên nhận chọn label, bên gửi dùng label đó**. Label đi ngược chiều với dữ liệu.

## 5. Control Plane, Data Plane Và Bốn Cái Bảng

[![Bốn bảng dùng trong MPLS](/assets/img/diagrams/mpls-4-bang.svg)](/assets/img/diagrams/mpls-4-bang.svg)

Phần này nhiều người học lướt rồi vướng mãi, nên đi chậm một chút.

| Bảng | Chứa gì | Ai điền | Xem bằng |
| --- | --- | --- | --- |
| RIB | Route tốt nhất tới mỗi prefix | IGP, BGP, static | `show ip route` |
| LIB | **Mọi** label đã học, từ mọi neighbor | LDP | `show mpls ldp bindings` |
| FIB | Dùng cho gói đến là **IP** | RIB cộng LIB | `show ip cef <prefix> detail` |
| LFIB | Dùng cho gói đến đã có **label** | RIB cộng LIB | `show mpls forwarding-table` |

RIB và LIB thuộc control plane, là nơi suy nghĩ. FIB và LFIB thuộc data plane, là nơi làm.

Mẹo nhớ: gói đến là IP thì hỏi **FIB**, gói đến có label thì hỏi **LFIB**. Còn LIB là cuốn sổ ghi lại mọi thứ nghe được, kể cả thứ hiện chưa dùng.

FIB là bảng của **CEF**. MPLS gắn label dựa trên FIB, nên trên Cisco tắt CEF là MPLS không chạy.

## 6. Bảng Được Điền Từng Bước Ra Sao

Xét R2 trong hình ở mục 4, và thêm R5 nối với cả R2 lẫn R3 để có đường dự phòng.

**Bước 1. IGP chạy trước.** R2 biết `172.16.4.0/24` đi qua R3. FIB có next hop, chưa có label.

**Bước 2. R2 tự cấp label.** Nó chọn `30` cho prefix này mà không cần đợi ai. Đây gọi là **independent control**.

**Bước 3. R2 báo cho mọi LDP neighbor.** R1, R3 và R5 đều nhận được "172.16.4.0/24 = 30", kể cả R3 là router nằm phía đích và sẽ không bao giờ dùng tới. Không ai hỏi mà vẫn gửi, nên gọi là **downstream unsolicited**.

**Bước 4. R2 nhận label của người khác.** R3 báo `41`, R5 báo `52`. R2 ghi **cả hai** vào LIB. Giữ cả label chưa dùng tới gọi là **liberal retention**.

**Bước 5. Chọn cái để dùng.** Next hop theo bảng route là R3, nên R2 lấy `41`:

```text
LIB của R2 cho 172.16.4.0/24:   local 30 | từ R3: 41 | từ R5: 52
FIB  của R2:   172.16.4.0/24  -> next hop R3, gắn 41
LFIB của R2:   vào 30         -> ra 41, next hop R3
```

IGP quyết định đường, LDP chỉ biến đường đó thành LSP. Nếu label "đi sai đường", hãy kiểm tra IGP trước.

Bốn từ khóa trên là cách LDP hoạt động mặc định trên mạng Ethernet, và là câu hỏi thi quen thuộc: per-platform label space, downstream unsolicited, independent control, liberal retention.

**Per-platform label space** nghĩa là một label dùng chung cho cả router, không phân biệt cổng vào. LDP ID kết thúc bằng `:0`, ví dụ `10.0.0.2:0`, chính là để nói điều này. Hai router nối nhau bằng ba link song song vẫn chỉ cần một phiên LDP. Cái giá là router hàng xóm có thể gửi label bất kỳ và vẫn được chuyển, nên **không bật MPLS trên cổng nối khách hàng**.

## 7. PHP: Gỡ Label Sớm Một Bước

Nếu R4 nhận gói còn label, nó phải tra hai lần: tra LFIB để biết cần gỡ, rồi tra FIB để chuyển IP. Để tránh, R4 báo cho R3 một label đặc biệt là **implicit-null** (giá trị `3`), nghĩa là "gỡ luôn đi rồi hãy đưa cho tôi". R3 pop, R4 chỉ còn tra một lần. Đó là **penultimate hop popping**.

Label `3` chỉ xuất hiện trong thông báo LDP, không bao giờ nằm trong gói tin.

PHP có một tác dụng phụ: gỡ label sớm thì mất luôn 3 bit TC. Nếu cần giữ mức ưu tiên QoS tới tận R4, dùng **explicit-null** (label `0` cho IPv4, `2` cho IPv6). Gói vẫn mang một label rỗng tới R4 để R4 đọc TC.

```text
! IOS XE, trên router cuối
mpls ldp explicit-null
```

## 8. Pop Label Và No Label Không Giống Nhau

Đây là chỗ phân biệt được người đã từng sửa lỗi MPLS.

| Cột Outgoing trong LFIB | Nghĩa | Tốt hay xấu |
| --- | --- | --- |
| Một con số | Swap bình thường | Tốt |
| `Pop Label` | Neighbor yêu cầu PHP, gỡ **một** label trên cùng | Tốt, nếu mình là router kế cuối |
| `No Label` (XR: `Unlabelled`) | Không có label nào từ next hop, gỡ **cả chồng** rồi gửi IP trần | Thường là LSP đứt |

Hãy nhớ lại VPN có hai label. `Pop Label` để lại label dịch vụ, PE cuối vẫn hiểu. `No Label` thì mất cả hai, router kế tiếp nhận một gói IP của khách mà nó không có route, và bỏ gói.

Cái bẫy là **ping giữa hai PE vẫn thành công**, vì ping loopback chỉ là IP thường và được chuyển bằng IP. Mạng "thông" mà VPN chết. Cách kiểm tra đúng nằm ở mục 14.

## 9. Đừng Summarize Loopback Của PE

Giả sử R3 gộp `10.0.0.4/32` thành `10.0.0.0/16` rồi mới quảng bá cho R2 và R1. Với hai router này, đích giờ là `/16`, và R3 là nơi sinh ra route đó, nên R3 báo implicit-null cho `/16`. R2 pop label ngay trước R3. LSP bị **chặt làm hai khúc**, và R3 phải tra IP để đi tiếp.

Với IP thường thì không sao. Với VPN, R3 nhìn thấy label dịch vụ mà nó không hề cấp, và gói bị bỏ hoặc chuyển nhầm. Quy tắc: loopback PE đi trong IGP ở dạng `/32`, không gộp. Khi mạng quá lớn cho một IGP thì dùng Unified MPLS ở mục 13.

## 10. LDP Lập Quan Hệ Như Thế Nào

[![Trình tự lập phiên LDP](/assets/img/diagrams/mpls-ldp-session.svg)](/assets/img/diagrams/mpls-ldp-session.svg)

LDP làm hai việc bằng hai giao thức khác nhau.

**Tìm nhau: UDP 646.** Trên mỗi cổng có `mpls ip`, router gửi Hello tới `224.0.0.2`, 5 giây một lần, hết hạn sau 15 giây. Hello chứa **LDP ID** (router ID cộng label space) và **transport address**.

**Nói chuyện: TCP 646.** Hai bên mở TCP giữa hai transport address. Bên có địa chỉ **cao hơn** chủ động mở, bên kia nghe ở cổng 646. Sau đó trao đổi Initialization, rồi Keepalive. Nhận được Keepalive đầu tiên là phiên lên `Oper` và bắt đầu gửi label. Mặc định keepalive 60 giây, hold 180 giây.

Có neighbor trong `show mpls ldp discovery` nhưng không có trong `show mpls ldp neighbor` tức là UDP qua được còn TCP thì không. Nguyên nhân gần như luôn là **không có route tới transport address**. Lệnh discovery sẽ ghi `no route`.

Transport address mặc định là LDP router ID. Khác với OSPF và BGP, nơi router ID chỉ là cái tên, router ID của LDP là **địa chỉ thật phải ping tới được**. Router chọn theo thứ tự: cấu hình tay, loopback, rồi cổng vật lý. IOS chọn loopback có IP cao nhất; IOS XR chọn loopback có số thứ tự thấp nhất.

Đừng để router ID rơi vào IP của một cổng vật lý. Cổng đó rớt thì mọi phiên LDP cùng rớt, và bạn sẽ thấy hiện tượng "MPLS lâu lâu lại chết". Luôn cố định bằng loopback:

```text
mpls ldp router-id Loopback0 force
```

**Targeted LDP** dành cho hai router không kề nhau: Hello gửi unicast thẳng tới địa chỉ của bên kia. L2VPN dùng nó để báo label pseudowire, và session protection cũng dùng nó.

## 11. Cấu Hình

Phần bắt buộc chỉ có hai việc: IGP chạy đúng, và bật LDP trên mọi cổng core.

```text
! IOS XE
ip cef
mpls ldp router-id Loopback0 force
interface GigabitEthernet1
 mpls ip
```

```text
! IOS XR
mpls ldp
 router-id 10.0.0.1
 interface GigabitEthernet0/0/0/0
```

Mạng nhiều cổng thì dễ quên một cái. Cho IGP tự bật LDP trên mọi cổng nó chạy:

```text
! IOS XE
router ospf 1
 mpls ldp autoconfig
```

Các tùy chọn đáng dùng:

| Muốn | Cấu hình (IOS XE) |
| --- | --- |
| Chỉ cấp label cho loopback /32, bảng gọn hơn | `mpls ldp label` rồi `allocate global host-routes` |
| Xác thực phiên | `mpls ldp neighbor 10.0.0.2 password ...` |
| Bắt mọi phiên phải có mật khẩu, kể cả phiên đang chạy | `mpls ldp password required` |
| Giấu core khỏi traceroute của khách | `no mpls ip propagate-ttl forwarded` |

Xác thực LDP dùng TCP MD5, giống BGP. Một điểm dễ nhầm: trên IOS XE, đặt mật khẩu không làm rớt phiên đang chạy. Phiên cũ vẫn sống mà không có xác thực cho tới khi bạn thêm `password required` hoặc reset.

Vì mọi LSP dịch vụ đều kết thúc ở loopback PE, label cho các dải link `/30` không giúp gì. Lọc bớt làm LFIB dễ đọc hơn hẳn lúc sửa lỗi.

### MTU

Mỗi label thêm 4 byte. Gói 1500 byte với hai label thành 1508, với ba label thành 1512. Cổng core và switch ở giữa phải chịu được, nếu không gói nhỏ qua còn gói lớn mất, một lỗi rất khó đoán vì ping mặc định vẫn thông.

```text
interface GigabitEthernet1
 mtu 9000
 mpls mtu 1512
```

Kiểm tra bằng ping có kích thước lớn và cấm chia gói: `ping 10.0.0.4 size 1500 df-bit`.

## 12. TTL, Loop Và Traceroute

Ở cửa vào, router giảm IP TTL rồi **chép** sang label TTL. Trong core chỉ label TTL giảm dần. Ở cửa ra, giá trị được chép ngược về IP. Nhờ vậy nếu có routing loop, gói có label vẫn hết TTL và bị bỏ.

Cũng nhờ vậy traceroute của khách thấy từng P router. Có một chi tiết thú vị: P router không biết route của khách, vậy nó gửi thông báo "TTL hết" về cho khách bằng cách nào? Nó gắn lại đúng chồng label đó và đẩy thông báo **đi tiếp tới cuối LSP**. PE cuối có VRF nên mới biết đường gửi ngược về. Vì thế độ trễ hiện ở các hop giữa thường gần bằng nhau và gần bằng cả vòng, không phải do hop đó chậm.

Muốn giấu core, tắt việc chép TTL. Label TTL khi đó luôn bắt đầu từ 255 nên không P router nào thấy TTL về 0.

| Lệnh trên IOS XE | Khách traceroute | Bạn traceroute từ PE |
| --- | --- | --- |
| Mặc định | Thấy hết core | Thấy hết core |
| `no mpls ip propagate-ttl forwarded` | Không thấy P | Vẫn thấy, tiện sửa lỗi |
| `no mpls ip propagate-ttl` | Không thấy P | Không thấy |

Dòng giữa thường là lựa chọn hợp lý. Phải cấu hình trên **mọi PE**, vì mỗi PE quyết định cho chiều đi vào từ phía nó. Trên IOS XR lệnh là `mpls ip-ttl-propagate disable forwarded`.

## 13. Khi Link Đứt Và Khi Link Lên Lại

**Link R2-R3 đứt.** IGP tính lại, next hop mới là R5. Label của R5 (`52`) đã nằm sẵn trong LIB từ trước, nên R2 chỉ việc thay vào LFIB. MPLS gần như không cộng thêm thời gian, tốc độ phục hồi do IGP quyết định. Đó là phần thưởng của liberal retention.

**Link R2-R3 lên lại.** Lần này mới nguy hiểm. IGP lập quan hệ xong trước và chuyển route về R3, trong khi phiên LDP với R3 còn đang bắt tay. Trong vài giây đó R2 có next hop mà không có label: LFIB hiện `No Label`, và VPN đứt dù bảng route đẹp đẽ. Lỗi xuất hiện đúng lúc mọi thứ có vẻ đã khỏe lại.

Có hai cách chữa:

| | LDP-IGP sync | LDP session protection |
| --- | --- | --- |
| Ý tưởng | Bắt IGP chờ LDP | Không để phiên LDP chết |
| Cách làm | Quảng bá metric tối đa cho link cho tới khi LDP xong | Duy trì thêm targeted hello, phiên sống qua đường vòng |
| Không giúp được khi | | Router chỉ có một đường, vì không có đường vòng để giữ phiên |
| Cấu hình (XE) | `mpls ldp sync` trong router ospf hoặc isis | `mpls ldp session protection` |

Nếu chỉ chọn một thì chọn sync, vì nó xử lý được cả router chỉ có một uplink. Lưu ý: khi không thấy LDP neighbor nào, sync có thể khiến OSPF không gửi hello và chờ mãi. Giới hạn thời gian chờ bằng `mpls ldp igp sync holddown <mili giây>`.

**Mạng quá lớn cho một IGP.** **Unified MPLS** (Seamless MPLS) chia mạng thành nhiều vùng IGP, và dùng **BGP labeled unicast** để chở loopback `/32` kèm label giữa các vùng. Router biên vùng đặt next hop là chính mình và nối hai khúc LSP lại. Gói lúc đi trong core có ba label: transport tới router biên, label BGP-LU cho PE đích, và label dịch vụ.

## 14. Kiểm Tra LSP Cho Đúng Cách

Ping thường có thể thành công nhờ IP dù LSP đã đứt. **LSP ping** tránh được điều đó: nó gửi UDP cổng 3503 với địa chỉ đích thuộc `127.0.0.0/8`. Router nào trên đường làm mất label sẽ không thể định tuyến tiếp gói này, nên lỗi lộ ra ngay.

```text
ping mpls ipv4 10.0.0.4/32
traceroute mpls ipv4 10.0.0.4/32
```

Trên IOS XR phải bật `mpls oam` trước. LSP ping kiểm tra một FEC nên phải ghi đúng độ dài prefix, `/32` chứ không chỉ địa chỉ.

| Ký hiệu | Nghĩa |
| --- | --- |
| `!` | Thành công |
| `B` | Cổng ra không có label: LSP đứt tại đây |
| `Q` | Không gửi được, thường vì không có label cho FEC này |
| `L` | Hop trung gian, có label ở cổng ra |

## 15. Bảng Sửa Lỗi

| Triệu chứng | Nguyên nhân hay gặp | Kiểm tra |
| --- | --- | --- |
| Discovery trống | Thiếu `mpls ip` ở một đầu, ACL chặn UDP 646 | `show mpls interfaces` ở **cả hai** bên |
| Discovery có, neighbor không | Không có route tới transport address, sai mật khẩu | `show mpls ldp discovery`, ping loopback tới loopback |
| Có neighbor, thiếu label của một prefix | Lọc quảng bá label, prefix không có trong bảng route | `show mpls ldp bindings <prefix> <mask>` |
| LFIB trống | CEF tắt | `show ip cef` |
| Ping PE thông, VPN chết | LSP đứt ở giữa (`No Label`) | `ping mpls`, dò LFIB từng hop |
| Gói nhỏ qua, gói lớn mất | MTU core không tính label | `ping ... size 1500 df-bit` |
| MPLS chập chờn sau khi một cổng rớt | LDP router ID lấy từ cổng vật lý | `show mpls ldp discovery` xem Local LDP Identifier |
| VPN đứt vài giây khi link **lên lại** | IGP hội tụ trước LDP | Bật LDP-IGP sync |

Cẩn thận với `debug mpls packets`: nó làm router chuyển sang xử lý chậm, không dùng trên thiết bị đang chạy thật.

## 16. Câu Hỏi Tự Kiểm Tra

1. R2 nhận gói mang label `30`. Ai đã chọn số `30`?
2. LIB của một router có ba label cho cùng một prefix. Label nào được đưa vào LFIB, dựa vào đâu?
3. Vì sao khi link đứt MPLS hồi phục nhanh, mà khi link lên lại thì có thể mất gói?
4. `Pop Label` và `No Label` khác nhau ở điểm nào khi gói có hai label?
5. Ping từ PE1 tới loopback PE2 thành công 100%. Đã kết luận được LSP tốt chưa?
6. Bạn muốn khách không thấy core trong traceroute nhưng đội vận hành vẫn thấy. Dùng lệnh nào, ở đâu?
7. Gói IP 1500 byte của khách đi qua L3VPN trên một TE tunnel có ba label. MPLS MTU tối thiểu là bao nhiêu?

<details markdown="1"><summary>Xem đáp án</summary>

1. Chính R2. Bên nhận chọn label rồi báo cho bên gửi.
2. Label của neighbor đang là next hop trong bảng route.
3. Khi đứt, label của đường dự phòng đã có sẵn trong LIB. Khi lên lại, IGP chuyển route về trước lúc phiên LDP kịp trao đổi label.
4. `Pop Label` gỡ một label, còn lại label dịch vụ. `No Label` gỡ hết, PE cuối không còn biết gói thuộc VPN nào.
5. Chưa. Ping có thể được chuyển bằng IP thường. Phải dùng `ping mpls ipv4 <PE2>/32`.
6. `no mpls ip propagate-ttl forwarded`, trên mọi PE.
7. 1500 + 3 x 4 = 1512 byte.

</details>

Thực hành: [Lab MPLS L3VPN](/writeups/ccnp/lab-mpls-l3vpn/) và [câu hỏi ôn](/writeups/ccnp/on-tap-mpls/).

## Nguồn Tham Khảo

- CCNP SP Study Guide: [LDP transport address](https://ccnp-sp.gitbook.io/studyguide/mpls/ldp/ldp-transport-address), [LDP/IGP sync](https://ccnp-sp.gitbook.io/studyguide/mpls/ldp/ldp-igp-sync), [session protection](https://ccnp-sp.gitbook.io/studyguide/mpls/ldp/ldp-session-protection), [conditional advertisement](https://ccnp-sp.gitbook.io/studyguide/mpls/ldp/ldp-conditional-advertisement), [LDP authentication](https://ccnp-sp.gitbook.io/studyguide/mpls/ldp/ldp-authentication), [traceroute trong MPLS](https://ccnp-sp.gitbook.io/studyguide/mpls/mpls-oam/classic-traceroute-behavior-in-mpls-networks), [LSP ping](https://ccnp-sp.gitbook.io/studyguide/mpls/mpls-oam/lsp-ping), [Unified MPLS](https://ccnp-sp.gitbook.io/studyguide/mpls/unified-mpls)
- Slide khóa Cisco MPLS v2.2, module 1 đến 3 (đọc để hiểu, không trích)
- Đọc thêm: [RFC 3031](https://www.rfc-editor.org/rfc/rfc3031), [RFC 5036](https://www.rfc-editor.org/rfc/rfc5036), [RFC 8029](https://www.rfc-editor.org/rfc/rfc8029)

## Tài nguyên

| Nhóm | Link | Hợp để | Lời giải | Lưu ý |
|---|---|---|---|---|
| Lý thuyết | [CCNP SP: LDP](https://ccnp-sp.gitbook.io/studyguide/mpls/ldp.md), [LDP/IGP sync](https://ccnp-sp.gitbook.io/studyguide/mpls/ldp/ldp-igp-sync.md), [session protection](https://ccnp-sp.gitbook.io/studyguide/mpls/ldp/ldp-session-protection.md), [Unified MPLS](https://ccnp-sp.gitbook.io/studyguide/mpls/unified-mpls.md), [MPLS OAM](https://ccnp-sp.gitbook.io/studyguide/mpls/mpls-oam.md) (theo mục lục) | Nền LDP theo SPCOR | Không áp dụng | Tài liệu không chính thức |
| Lý thuyết | RSVP-TE: [TED](https://ccnp-sp.gitbook.io/studyguide/mpls/mpls-te/mpls-te-basics-pt.-1-ted.md), [RSVP](https://ccnp-sp.gitbook.io/studyguide/mpls/mpls-te/mpls-te-basics-pt.2-rsvp.md), [CSPF](https://ccnp-sp.gitbook.io/studyguide/mpls/mpls-te/mpls-te-basics-pt.3-cspf.md), [routing](https://ccnp-sp.gitbook.io/studyguide/mpls/mpls-te/mpls-te-basics-pt.4-routing.md), [FRR](https://ccnp-sp.gitbook.io/studyguide/mpls/mpls-te/mpls-te-fast-reroute-frr.md) (theo mục lục) | Đọc lần lượt 5 trang | Không áp dụng | Tài liệu không chính thức |
| Lý thuyết | [IOS XE 3S LDP Guide](https://www.cisco.com/en/US/docs/ios-xml/ios/mp_ldp/configuration/xe-3s/mp-ldp-xe-3s-book.html) (chưa mở kiểm tra) | Tra lệnh | Không áp dụng | Dòng XE cũ |
| Video | [MPLS Evolution: LDP, RSVP-TE đến SR](https://www.youtube.com/watch?v=8Bl0TTEprj4) (chưa mở kiểm tra) | Nhìn bức tranh chung | Không áp dụng | Chưa tìm thấy series riêng về RSVP-TE |
| Khóa học | [APNIC MPLS 1 ngày](https://academy.apnic.net/en/catalog/mpls-1day), [5 ngày](https://academy.apnic.net/en/catalog/mpls-5days/) (chưa mở kiểm tra) | Học có cấu trúc | Chưa rõ | Cần tài khoản; kiểm tra khóa còn mở không |
| Lab | [LDP transport address](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/ldp/ldp-transport-address-troubleshooting), [LDP và ECMP](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/ldp/ldp-and-ecmp.md) (bài sau theo mục lục) | Mục lục có 14 lab LDP | Bài đầu **có đáp án và giải thích** | Cần image Cisco hợp lệ |
| Lab | [Basic TE tunnel với OSPF](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/mpls-te/basic-te-tunnel-w-ospf.md) (theo mục lục) | Bài đầu trong 42 lab TE | Chưa kiểm tra | Mức CCIE |
| Lab | [netlab MPLS module](https://netlab.tools/module/mpls/) | Dựng nhanh IS-IS + LDP | netlab tự sinh config | Không hỗ trợ LDP trên interface VRF |

## Bài tự soạn

1. **Hello có, session không.** Dựng hai LSR rồi gỡ loopback của một bên khỏi IGP. Dự đoán output của `show mpls ldp discovery` và `show mpls ldp neighbor`, sau đó sửa.
2. **Theo dấu label.** Bốn router thẳng hàng R1-R2-R3-R4. Ghi thao tác label ở từng hop khi R1 gửi tới loopback R4.

   <details markdown="1"><summary>Xem đáp án</summary>

   R1 push, R2 swap, R3 pop. Bật explicit-null ở R4 và so sánh.

   </details>
3. **Sync với hai IGP.** Có hai đường song song. Tắt LDP trên đường chính, giữ IGP và bật sync. Làm một lần với OSPF, một lần với IS-IS, rồi ghi hai hành vi khác nhau.
4. **CSPF trên giấy.** Đường A-B-D cost 20, link B-D còn 40 Mbps. Đường A-C-D cost 30, mọi link còn 100 Mbps. Tunnel cần 60 Mbps.

   <details markdown="1"><summary>Xem đáp án</summary>

   A-C-D, vì B-D bị loại trước khi tính SPF.

   </details>
