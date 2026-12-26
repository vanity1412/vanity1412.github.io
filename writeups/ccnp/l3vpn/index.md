---
layout: page-toc
title: "CCNP - L3VPN"
permalink: /writeups/ccnp/l3vpn/
toc: true
---

Config và lệnh trong trang này **chưa được chạy trên thiết bị**; hãy thử trong lab trước. Ý nghĩa các ghi chú trong bảng tài nguyên nằm ở [trang lộ trình](/writeups/ccnp/lo-trinh/#quy-ước-đánh-dấu).

## Hiểu Nhanh Trước Khi Đọc

Hãy hình dung một tòa nhà văn phòng cho nhiều công ty thuê. Mỗi công ty có tầng riêng với cách đánh số phòng riêng, nên công ty nào cũng có "phòng 101" mà không lẫn nhau. Tầng riêng là **VRF**. Khi gửi thư nội bộ qua phòng văn thư chung, phải ghi thêm mã công ty để phân biệt các "phòng 101", đó là **RD**. Còn danh sách "ai được nhận thư của ai" là **RT**.

Bài này đi từ câu hỏi "vì sao phải có từng món đó", rồi theo một route và một gói tin đi hết đường. Nên đọc [MPLS và LDP](/writeups/ccnp/mpls/) trước.

## 1. Bài Toán

Công ty có văn phòng ở Hà Nội và Đà Nẵng, muốn hai nơi thông nhau như chung một mạng. Trước khi có MPLS VPN, có hai hướng:

| Cách | Nhà mạng làm gì | Điểm dở |
| --- | --- | --- |
| **Overlay** (leased line, Frame Relay, GRE, IPsec) | Chỉ cho các đường ống, không biết route của khách | N văn phòng muốn đi thẳng với nhau cần N(N-1)/2 đường ống, làm tay từng cái |
| **Peer-to-peer** kiểu cũ | Router nhà mạng nói chuyện định tuyến với khách | Mọi khách chung một bảng route, không được trùng IP, chặn nhau bằng ACL |

MPLS L3VPN lấy phần tốt của cả hai. Khách chỉ cần **một** kết nối tới router nhà mạng, các văn phòng tự có đường đi tối ưu tới nhau, mà vẫn dùng IP trùng với khách khác được.

## 2. Ai Biết Gì

[![Mô hình MPLS L3VPN với CE, PE và P](/assets/img/diagrams/l3vpn-topo.svg)](/assets/img/diagrams/l3vpn-topo.svg)

```text
 CE1 ---- PE1 ---- P ---- PE2 ---- CE2
 khách    |<--- mạng nhà cung cấp --->|   khách
```

| Router | Biết route khách? | Chạy gì |
| --- | --- | --- |
| **CE** | Có, của chính khách đó | Định tuyến bình thường, **không** có MPLS |
| **PE** | Có, mỗi khách một bảng | IGP + LDP với core, MP-BGP với PE khác, giao thức với CE |
| **P** | **Không** | Chỉ IGP + LDP |

Dòng cuối là lý do mô hình này mở rộng được. Thêm một nghìn khách, P router không phải nhớ thêm route nào. Nó chỉ cần biết đường tới loopback của các PE.

Vì sao các PE trao đổi route khách bằng BGP mà không bằng OSPF? Có thể có hàng trăm nghìn route, chỉ BGP chịu nổi. BGP còn chạy được giữa hai router không kề nhau, nên P không phải tham gia. Và BGP dễ gắn thêm thông tin vào route, điều mà RT cần tới.

## 3. VRF: Mỗi Khách Một Router Ảo

**VRF** là một bộ riêng gồm bảng route, bảng CEF, danh sách cổng và tiến trình định tuyến. Một cổng chỉ thuộc một VRF, một VRF có thể có nhiều cổng.

```text
vrf definition KHACH-A
 rd 65000:100
 address-family ipv4
  route-target export 65000:100
  route-target import 65000:100
 exit-address-family
!
interface GigabitEthernet2
 vrf forwarding KHACH-A
 ip address 172.16.1.1 255.255.255.252
```

Hai điều hay làm người mới mất thời gian:

- Gõ `vrf forwarding` là router **xóa IP** của cổng. Phải gõ lại IP sau đó.
- Mọi lệnh kiểm tra phải kèm tên VRF: `show ip route vrf KHACH-A`, `ping vrf KHACH-A ...`. Quên `vrf` là bạn đang nhìn bảng toàn cục và tưởng mất route.

Tên VRF chỉ có nghĩa trên router đó, phân biệt hoa thường. Hai PE đặt tên khác nhau vẫn thông, vì thứ nối chúng lại là RT.

VRF không cần MPLS. Dùng riêng VRF để tách mạng trên một router gọi là **VRF-lite**.

## 4. RD: Làm Cho Địa Chỉ Hết Trùng

[![RD ghép với prefix thành route VPNv4](/assets/img/diagrams/l3vpn-rd.svg)](/assets/img/diagrams/l3vpn-rd.svg)

Khách A và khách B đều có `10.1.1.0/24`. Khi PE1 gửi cả hai qua BGP, router nhận sẽ nghĩ đó là hai đường tới **cùng một** mạng và chọn một, bỏ một.

**Route distinguisher** là 8 byte gắn trước địa chỉ:

```text
65000:100:10.1.1.0/24      <- của khách A
65000:200:10.1.1.0/24      <- của khách B
```

Kết quả là địa chỉ **VPNv4** dài 12 byte (với IPv6 là VPNv6, 24 byte). BGP thấy hai mạng khác nhau và giữ cả hai.

Hết. RD **chỉ làm mỗi việc đó**. Nó không nói route thuộc VPN nào và không quyết định ai được nhận. Hai PE dùng RD khác nhau cho cùng một khách, VPN vẫn chạy bình thường.

## 5. RT: Ai Được Nhận Route Nào

**Route target** là extended community gắn vào route:

- **Export RT:** thẻ dán lên route khi nó rời VRF.
- **Import RT:** danh sách thẻ mà VRF chấp nhận.

Route mang nhiều thẻ, VRF import nhiều thẻ. Chỉ cần **trùng một** là route được nhận.

Tại sao không dùng luôn RD cho gọn? Vì một VRF chỉ có một RD, còn một route có thể cần đi vào nhiều VPN. Có RT rồi, các mô hình sau chỉ khác nhau ở cách dán thẻ:

| Mô hình | Export | Import |
| --- | --- | --- |
| **Mọi site thông nhau** | `65000:100` | `65000:100` |
| **Hub and spoke**, phía spoke | `65000:2` | `65000:1` |
| Hub and spoke, phía hub | `65000:1` | `65000:2` |
| **Dịch vụ dùng chung**, phía khách A | `65000:100` | `65000:100` và `65000:900` |
| Dịch vụ dùng chung, phía server | `65000:900` | `65000:100` và `65000:200` |

Trong hub and spoke, hai spoke không thấy nhau vì không spoke nào import thẻ `65000:2`. Trong mô hình dịch vụ chung, khách A và khách B đều tới được server nhưng không tới được nhau. Đổi lại, IP của các khách phải khác nhau ở phần được import vào VRF server.

Khi cần chọn kỹ hơn ("chỉ lấy default route từ VRF INTERNET"), dùng `import map` trên IOS XE hoặc `import route-policy` trên IOS XR. Nhớ là bộ lọc này áp cho **mọi** route import, nên nếu chỉ cho phép `0.0.0.0/0` thì các site của chính khách cũng mất route của nhau.

### RD khác nhau trên từng PE

Khách nối vào cả PE1 và PE2, cùng quảng bá `10.20.0.0/16`. Nếu hai PE dùng chung RD, route reflector thấy hai đường tới cùng một mạng, chọn một và chỉ gửi một. PE ở xa không thể chia tải, và khi PE1 hỏng thì phải chờ BGP học lại.

Đặt RD riêng cho từng PE, ví dụ `10.0.0.1:100` và `10.0.0.2:100`, thì RR coi là hai mạng khác nhau và gửi cả hai. PE ở xa import cả hai vào VRF nhờ RT giống nhau. Muốn chia tải thì thêm `maximum-paths ibgp 2`.

## 6. Hành Trình Của Một Route

Mạng `10.2.0.0/24` ở sau CE2, đi về phía CE1:

1. **CE2 báo PE2** bằng eBGP, OSPF, hay PE2 có static route. Route vào bảng VRF KHACH-A.
2. **PE2 đưa vào MP-BGP.** Nó thêm RD, dán export RT, đặt next hop là **loopback của chính nó**, và cấp một **VPN label**, ví dụ `45`.
3. **PE2 gửi cho PE1** (thường qua route reflector) trên address family `vpnv4`.
4. **PE1 so RT.** Khớp với import của VRF KHACH-A, nên bỏ RD và cài `10.2.0.0/24` vào VRF. Không khớp với VRF nào thì PE1 vứt luôn route, để tiết kiệm bộ nhớ.
5. **PE1 báo CE1** bằng giao thức PE-CE.

VPN label do BGP mang, không phải LDP. LDP chỉ lo label tới loopback PE.

## 7. Hành Trình Của Một Gói Tin

[![Hai lớp label trên đường đi của gói L3VPN](/assets/img/diagrams/l3vpn-label-stack.svg)](/assets/img/diagrams/l3vpn-label-stack.svg)

CE1 gửi tới `10.2.0.5`. Vì sao một label không đủ? Label transport đưa gói tới PE2, nhưng ở đó PE2 chỉ thấy một gói IP tới `10.2.0.5` mà không biết là của khách nào. Label thứ hai trả lời câu đó.

```text
CE1      PE1            P              PE2         CE2
 IP  ->  [30][45] IP -> [45] IP   ->   IP     ->
         push 2 label   pop 30 (PHP)   tra 45: VRF A
```

1. PE1 nhận gói ở cổng thuộc VRF A nên tra bảng VRF A. Kết quả: next hop `PE2`, VPN label `45`.
2. PE1 tìm đường tới loopback PE2: label transport `30`. Gắn `45` rồi gắn `30` ra ngoài.
3. P đổi hoặc gỡ `30`. Nó không quan tâm `45`.
4. PE2 thấy `45`, biết ngay phải gửi ra cổng nào của VRF A.

VPN label **không đổi** trên suốt đường. Transport label đổi ở mỗi hop. Có một ràng buộc quan trọng rút ra từ đây: **next hop BGP phải là chính router đã cấp VPN label**. Bất cứ ai đổi next hop thì phải cấp lại label.

Mặc định Cisco cấp một VPN label cho **mỗi prefix**. Khách có rất nhiều route thì có thể chuyển sang một label cho mỗi VRF để tiết kiệm, đổi lại PE cuối phải tra thêm bảng IP của VRF.

## 8. Cấu Hình Hoàn Chỉnh

Phần core (IGP, LDP) làm như bài MPLS. Dưới đây là phần thêm vào trên PE1.

```text
! IOS XE
router bgp 65000
 bgp router-id 10.0.0.1
 no bgp default ipv4-unicast
 neighbor 10.0.0.2 remote-as 65000
 neighbor 10.0.0.2 update-source Loopback0
 !
 address-family vpnv4
  neighbor 10.0.0.2 activate
  neighbor 10.0.0.2 send-community extended
 exit-address-family
 !
 address-family ipv4 vrf KHACH-A
  neighbor 172.16.1.2 remote-as 65101
  neighbor 172.16.1.2 activate
 exit-address-family
```

```text
! IOS XR
vrf KHACH-A
 address-family ipv4 unicast
  import route-target
   65000:100
  export route-target
   65000:100
!
interface GigabitEthernet0/0/0/1
 vrf KHACH-A
 ipv4 address 172.16.2.1 255.255.255.252
!
route-policy PASS
  pass
end-policy
!
router bgp 65000
 address-family vpnv4 unicast
 !
 neighbor 10.0.0.1
  remote-as 65000
  update-source Loopback0
  address-family vpnv4 unicast
 !
 vrf KHACH-A
  rd 65000:100
  address-family ipv4 unicast
  !
  neighbor 172.16.2.2
   remote-as 65102
   address-family ipv4 unicast
    route-policy PASS in
    route-policy PASS out
```

Khác biệt dễ vấp trên XR: RD thường đặt trong `router bgp`, và eBGP **bắt buộc** có route-policy ở cả hai chiều, thiếu thì không route nào được gửi hay nhận.

`send-community extended` là thứ chở RT. IOS XE tự thêm khi bạn `activate` neighbor vpnv4. Nếu ai đó lỡ tay xóa, phiên BGP vẫn lên mà không VRF nào nhận được route.

## 9. Giao Thức Giữa PE Và CE

### Static

Dễ nhất. Nhớ đưa vào BGP:

```text
ip route vrf KHACH-A 10.1.0.0 255.255.0.0 172.16.1.2
router bgp 65000
 address-family ipv4 vrf KHACH-A
  redistribute static
```

### eBGP

Phổ biến nhất vì không cần redistribute. Có một cái bẫy: khách dùng **cùng AS** ở mọi site.

```text
Site 1 (AS 65101) --- nhà mạng (AS 65000) --- Site 2 (AS 65101)
```

CE2 nhận route có AS path `65000 65101`, thấy số AS của mình trong đó, tưởng là loop và bỏ. Hai cách chữa:

| Cách | Cấu hình ở | Làm gì |
| --- | --- | --- |
| `neighbor <CE> as-override` | PE | Thay AS của khách bằng AS nhà mạng, CE2 thấy `65000 65000` |
| `neighbor <PE> allowas-in` | CE | Chấp nhận thấy AS của mình một số lần |

Cả hai đều tắt một phần cơ chế chống loop của BGP. Với site nối vào hai PE, route có thể đi vòng về đúng nơi nó sinh ra. Thêm **Site of Origin (SoO)**: gắn mã site lên route lúc nhận, và PE không gửi route đó lại cho site cùng mã.

### OSPF

Khách muốn các site trông như chung một mạng OSPF. Nếu redistribute theo kiểu thường, mọi route từ site khác sẽ thành external (LSA 5). MPLS VPN xử lý tốt hơn: coi cả mạng nhà cung cấp như một lớp nằm **trên** area 0, gọi là **superbackbone**. PE đóng vai ABR.

- PE nguồn ghi loại route, area và cost của OSPF vào extended community và MED.
- PE đích đọc lại và phát ra **LSA 3** (inter-area), giữ nguyên cost.

Điều này chỉ xảy ra khi hai PE có cùng **domain ID**. Trên IOS XE, domain ID mặc định lấy từ số tiến trình OSPF. PE1 chạy `router ospf 10 vrf A`, PE2 chạy `router ospf 20 vrf A` thì route biến thành external. Đặt tay cho chắc: `domain-id 1.1.1.1`.

```text
router ospf 10 vrf KHACH-A
 network 172.16.1.0 0.0.0.3 area 0
 redistribute bgp 65000 subnets
router bgp 65000
 address-family ipv4 vrf KHACH-A
  redistribute ospf 10 match internal external 1 external 2
```

Phải ghi `match` đầy đủ, mặc định chỉ route internal được đưa vào BGP.

**Chống loop bằng down bit.** Site nối hai PE: PE1 đưa route từ BGP vào OSPF, PE2 học lại từ OSPF và đưa ngược vào BGP. Để tránh, PE bật **down bit** trong LSA nó phát ra, và PE nào thấy bit này sẽ không dùng LSA đó. Với route external, thêm một lớp nữa là **domain tag**, chứa số AS của nhà mạng.

Hệ quả hay gặp: nếu CE của khách cũng dùng VRF, nó sẽ áp dụng luật đó và bỏ route. Trên CE ấy phải tắt kiểm tra bằng `capability vrf-lite`.

**Sham link.** Hai site cùng area, có MPLS VPN và thêm một đường thuê chậm nối thẳng để dự phòng. OSPF luôn chọn intra-area trước inter-area, bất kể cost. Đường chậm là intra-area, đường MPLS là inter-area, nên traffic dồn hết vào **đường chậm**. Sham link tạo một liên kết OSPF ảo giữa hai PE trong cùng area, để đường MPLS cũng thành intra-area và so được bằng cost.

```text
interface Loopback10
 vrf forwarding KHACH-A
 ip address 10.255.0.1 255.255.255.255
router ospf 10 vrf KHACH-A
 area 1 sham-link 10.255.0.1 10.255.0.2 cost 10
router bgp 65000
 address-family ipv4 vrf KHACH-A
  network 10.255.0.1 mask 255.255.255.255
```

Hai địa chỉ `/32` này phải nằm trong VRF và được quảng bá bằng **BGP**, không bằng OSPF. Quảng bá bằng OSPF thì chính sham link làm mất đường tới đầu bên kia.

### EIGRP

PE chép các thành phần metric EIGRP vào extended community, và PE bên kia dựng lại. Route vẫn là internal nếu hai đầu cùng số AS EIGRP. Khi redistribute BGP vào EIGRP phải có metric, nếu không CE không nhận được route từ những nguồn không phải EIGRP.

### Giới hạn số route

Một khách lỡ tay đổ toàn bộ bảng Internet vào VRF có thể làm PE hết bộ nhớ và ảnh hưởng mọi khách khác. Luôn đặt trần:

```text
vrf definition KHACH-A
 address-family ipv4
  maximum routes 1000 80
router bgp 65000
 address-family ipv4 vrf KHACH-A
  neighbor 172.16.1.2 maximum-prefix 500 80
```

## 10. Cho Khách Ra Internet

| Cách | Mô tả | Nhận xét |
| --- | --- | --- |
| VRF Internet và RT | Internet nằm trong một VRF riêng, khách import default route từ đó | Gọn, mở rộng tốt. Khách tự NAT |
| Route leak ra bảng toàn cục | `ip route vrf A 0.0.0.0 0.0.0.0 <gw> global`, kèm đường về | Đơn giản, khó quản lý khi nhiều khách |
| NAT trên PE | PE dịch địa chỉ cho nhiều VRF, phân biệt nhau nhờ VPN label | Khách không cần làm gì, PE phải gánh NAT |

Với cả ba cách, nhớ kiểm tra **đường về**. Gói đi ra được mà không về là lỗi thường gặp nhất ở phần này.

## 11. Khách Nằm Trên Hai Nhà Mạng: Inter-AS

[![Ba phương án Inter-AS L3VPN](/assets/img/diagrams/l3vpn-interas.svg)](/assets/img/diagrams/l3vpn-interas.svg)

Hai nhà mạng nối nhau qua hai router biên **ASBR**. Có ba cách, ngày càng tin nhau nhiều hơn:

| | Option A | Option B | Option C |
| --- | --- | --- | --- |
| Hai ASBR nói gì với nhau | IP thường, mỗi VRF một phiên | Một phiên eBGP VPNv4 | BGP-LU chỉ cho loopback PE |
| ASBR cần có VRF không | Có, mọi VRF | Không | Không |
| ASBR giữ route VPN không | Có | Có | Không, hai RR trao đổi trực tiếp |
| Gói trên link nối | IP trần | 1 label VPN | 2 label |
| VPN label | Mỗi bên riêng | Đổi ở mỗi ASBR | Giữ nguyên từ đầu đến cuối |
| Mức mở rộng | Kém | Tốt | Tốt nhất |
| Mức cách ly | Tốt nhất | Vừa | Thấp nhất |

**Option A** coi bên kia như một CE. Dễ hiểu, dễ sửa, có thể đặt QoS và giới hạn cho từng khách. Hai trăm khách là hai trăm subinterface và hai trăm phiên BGP.

**Option B** hay hỏng ở bốn chỗ:

1. ASBR không có VRF nên tự vứt route VPNv4. Tắt bằng `no bgp default route-target filter` (XE) hoặc `retain route-target all` (XR).
2. RT hai bên khác nhau. Phải import RT của bên kia hoặc thống nhất.
3. Quên `next-hop-self` khi ASBR gửi route vào trong, nên PE không biết đường tới next hop.
4. IOS XR cần static route `/32` tới địa chỉ ASBR bên kia để gắn được label.

**Option C** trao loopback của PE cho nhau, nên chỉ hợp khi hai AS cùng một chủ. RR hai bên lập eBGP multihop và phải có `next-hop-unchanged`, nếu không RR sẽ chen vào giữa đường traffic.

**CSC (carrier supporting carrier)** là trường hợp khác: khách của bạn cũng là một nhà mạng có MPLS. Họ mua L3VPN của bạn để nối các vùng của họ. Bạn chỉ nhận loopback `/32` của họ, kèm trao đổi label ở link PE-CE bằng BGP-LU hoặc LDP. Route của khách cuối đi thẳng giữa các PE của họ, bạn không bao giờ thấy. Trong core của bạn, gói có ba label.

## 12. Route Reflector Cho VPN

Full mesh iBGP giữa hàng trăm PE là không thực tế, nên dùng RR.

- RR **không cần** có VRF. Khi có client VPNv4, IOS tự giữ mọi route kể cả khi không VRF nào import.
- RR không nên đổi next hop. Đổi thì traffic đi qua RR và VPN label mất nghĩa.
- RR không cần nằm trên đường traffic, chỉ cần tới được loopback các PE.

Mặc định RR gửi **mọi** route VPN cho mọi PE, và PE vứt phần không cần. **RT Constraint** (address family `rtfilter unicast`) cho PE báo trước "tôi chỉ cần các RT này", RR chỉ gửi đúng phần đó.

## 13. Sửa Lỗi Theo Hai Luồng

Tách hai câu hỏi ra. **Route có tới không?** Rồi mới hỏi **gói có đi được không?** Hai luồng chạy ngược chiều nhau.

**Luồng route**, đi từ CE có mạng về phía CE cần tới:

| Bước | Lệnh | Nếu thiếu |
| --- | --- | --- |
| PE2 có route từ CE2? | PE2: `show ip route vrf KHACH-A` | Lỗi giao thức PE-CE |
| Đã vào BGP kèm RT? | PE2: `show bgp vpnv4 unicast vrf KHACH-A 10.2.0.0` | Thiếu redistribute, thiếu export RT |
| PE1 nhận được? | PE1: `show bgp vpnv4 unicast all 10.2.0.0` | Phiên vpnv4, `send-community`, hoặc import RT không khớp |
| PE1 cài vào VRF? | PE1: `show ip route vrf KHACH-A` | Import RT; next hop không tới được |
| CE1 nhận được? | CE1: `show ip route` | Thiếu redistribute chiều về, trùng AS |

**Luồng gói tin:**

| Bước | Lệnh | Mong đợi |
| --- | --- | --- |
| PE1 gắn đủ hai label? | `show ip cef vrf KHACH-A 10.2.0.0 detail` | Có label VPN và label transport |
| LSP tới PE2 liền mạch? | `ping mpls ipv4 10.0.0.2/32` | `!!!!!` |
| PE2 hiểu label VPN? | `show mpls forwarding-table vrf KHACH-A` | Label khớp với label PE1 gắn |
| Gói lớn đi được? | `ping vrf KHACH-A ... size 1500 df-bit` | Thành công |

| Triệu chứng | Nghĩ tới đầu tiên |
| --- | --- |
| Có đủ route hai đầu mà ping không được | LSP giữa hai PE bị đứt |
| Một chiều có route, một chiều không | RT export và import đặt lệch một bên |
| Route OSPF biến thành `O E2` | Khác domain ID |
| Ping được, web treo | MTU |
| PE ping CE bên kia không được, CE-CE được | Link PE-CE chưa được quảng bá vào BGP |

## 14. Câu Hỏi Tự Kiểm Tra

1. PE1 đặt RD `65000:1`, PE2 đặt RD `65000:2` cho cùng một khách, RT giống nhau. VPN có chạy không?
2. VRF export `65000:101` và import `65000:100`. Bên kia export và import `65000:100`. Ai học được route của ai?
3. P router hỏng thì mất route khách không? P có bao nhiêu route khách?
4. Vì sao loopback PE phải là `/32` và không được gộp trong core?
5. Khách dùng AS 65101 ở cả hai site. PE đã có route, CE2 thì không. Vì sao và chữa thế nào?
6. Hai site cùng area 1, có thêm đường thuê 10 Mbps. Traffic không đi MPLS. Cần gì?
7. Trong Option B, gói tin trên link giữa hai ASBR có mấy label?
8. Route đầy đủ trong VRF ở hai PE, `ping mpls` tới PE bên kia trả về `B`. Lỗi nằm ở đâu?

<details markdown="1"><summary>Xem đáp án</summary>

1. Có. RD chỉ chống trùng địa chỉ, RT mới quyết định import.
2. VRF này học được route của bên kia. Bên kia không học được, vì route mang thẻ `65000:101`.
3. P không giữ route khách nào. Nếu còn đường khác tới PE, route VPN không đổi, chỉ đổi transport label.
4. Để có một LSP liền từ PE tới PE. Gộp ở giữa làm router gộp phải gỡ label sớm và nhìn thấy VPN label mà nó không cấp.
5. CE2 thấy AS của mình trong AS path. Dùng `as-override` trên PE hoặc `allowas-in` trên CE.
6. Sham link, với cost thấp hơn đường thuê.
7. Một, là VPN label do ASBR bên kia cấp.
8. Trong core: một P router không có label cho loopback PE đó. Kiểm tra LDP trên cổng của router báo lỗi.

</details>

Thực hành: [Lab MPLS L3VPN](/writeups/ccnp/lab-mpls-l3vpn/) và [câu hỏi ôn](/writeups/ccnp/on-tap-mpls/).

## Nguồn Tham Khảo

- CCNP SP Study Guide: [RD và RT, phần 1](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn/an-in-depth-look-at-rd-and-rt-pt.-1), [phần 2](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn/an-in-depth-look-at-rd-and-rt-pt.-2), [phần 3](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn/an-in-depth-look-at-rd-and-rt-pt.-3), [phần 4](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn/an-in-depth-look-at-rd-and-rt-pt.-4), [Inter-AS](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn/inter-as-l3vpn-pt.-1-overview), [CSC](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn/csc-carrier-supporting-carrier), [PE NAT](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn/pe-nat)
- Slide khóa Cisco MPLS v2.2, module 4 và 5 (đọc để hiểu, không trích)
- Đọc thêm: [RFC 4364](https://www.rfc-editor.org/rfc/rfc4364), [RFC 4577](https://www.rfc-editor.org/rfc/rfc4577), [RFC 4684](https://www.rfc-editor.org/rfc/rfc4684)

## Tài nguyên

| Nhóm | Link | Hợp để | Lời giải | Lưu ý |
|---|---|---|---|---|
| Lý thuyết | [CCNP SP: L3VPN](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn.md), [RD và RT](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn/an-in-depth-look-at-rd-and-rt-pt.-1.md), [Inter-AS](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn/inter-as-l3vpn-pt.-1-overview.md), [Option A](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn/inter-as-l3vpn-pt.-2-option-a.md), [B](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn/inter-as-l3vpn-pt.-3-option-b.md), [C](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn/inter-as-l3vpn-pt.-4-option-c.md), [CSC](https://ccnp-sp.gitbook.io/studyguide/routing/l3vpn/csc-carrier-supporting-carrier.md) (theo mục lục) | Đọc trọn mảng L3VPN | Không áp dụng | Tài liệu không chính thức |
| Lý thuyết | [RFC 4364](https://datatracker.ietf.org/doc/rfc4364/) | Mục 4, 5 và 10 | Không áp dụng | Đọc sau khi đã làm một lab |
| Video | [BGP/MPLS Layer 3 VPNs](https://www.youtube.com/watch?v=VvHk4-lOMwA), [MPLS L3VPN from Scratch](https://www.youtube.com/watch?v=fr_l3qxZSso), [Configure Cisco MPLS L3 VPNs](https://www.youtube.com/watch?v=pia2WceaevQ), [MPLS Made easy: L3VPN](https://www.youtube.com/watch?v=wFXJ_lfhOCc) (chưa mở kiểm tra) | Xem cách dựng từ đầu | Không áp dụng | Chưa rõ kênh, chất lượng |
| Lab | [Partitioned RRs](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/intra-as-l3vpn/partitioned-rrs.md), [Inter-AS Option A](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/inter-as-l3vpn/inter-as-option-a.md), [CSC](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/inter-as-l3vpn/csc.md) (theo mục lục) | 11 lab intra-AS và 12 lab inter-AS | Chưa kiểm tra | Mức CCIE |
| Lab | [nmaxi/mpls-vpns-all-in-one](https://github.com/nmaxi/mpls-vpns-all-in-one) | Đối chiếu config: L3VPN, VPLS, EVPN trên nền SR | Config hoàn chỉnh, **không có đề và giải thích** | Cập nhật cuối 2019; không dạy LDP; README nói file lab chỉ import vào EVE-NG Pro |
| Lab | [L3VPN với SR-MPLS core trong netlab](https://blog.ipspace.net/2026/03/netlab-sr-mpls-l3vpn/) (chưa mở kiểm tra) | Nối L3VPN sang SR | Chưa rõ | Làm sau phần SR |

Lab tiếng Việt cho L3VPN khá tốt; xem [phần nguồn tiếng Việt](/writeups/ccnp/thi-va-tai-lieu/#nguồn-tiếng-việt-tốt-cho-l3vpn-thiếu-is-is).

## Bài tự soạn

1. **Hub và spoke bằng RT.** Hub export 65000:100, import 65000:200. Spoke làm ngược lại. Đạt khi spoke thấy hub mà không trực tiếp thấy spoke khác.
2. **RD hay RT?** Đang chạy tốt, đổi RD ở một PE và ghi kết quả; khôi phục, rồi đổi import RT.

   <details markdown="1"><summary>Xem đáp án</summary>

   sau khi BGP cập nhật lại, đổi RD vẫn thông, còn đổi RT thì mất route.

   </details>
3. **Route còn, traffic mất.** Tắt LDP trên một link P-P là đường duy nhất. Dùng quy trình từng tầng ở trên để chứng minh lỗi nằm ở LSP, không phải ở BGP.
4. **Đếm label.** Tính MTU cần cho gói 1500 byte với Option A trong AS (hai label) và Option C (ba label).

   <details markdown="1"><summary>Xem đáp án</summary>

   1508 và 1512, nếu mỗi label 4 byte.

   </details>

## Bài Liên Quan Trên Blog

- [MPLS L3VPN: VRF, RD, RT](/writeups/network-operations-portfolio/research-notes/mpls-l3vpn-vrf-rd-rt/)
