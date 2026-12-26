---
layout: page-toc
title: "CCNP - MPLS Traffic Engineering: RSVP-TE, CSPF Và Fast Reroute"
permalink: /writeups/ccnp/mpls-te/
toc: true
---

Config và lệnh trong trang này **chưa được chạy trên thiết bị**; hãy thử trong lab trước. Nên đọc [MPLS và LDP](/writeups/ccnp/mpls/) trước bài này.

## Hiểu Nhanh Trước Khi Đọc

Ứng dụng bản đồ luôn chỉ đường ngắn nhất, nên giờ cao điểm ai cũng dồn vào một con phố trong khi đường vòng vắng tanh. IGP cư xử đúng như vậy. Traffic Engineering là người điều phối: xe tải nặng đi đường vòng rộng, xe nhỏ đi đường ngắn, và mỗi đoàn xe phải đăng ký chỗ trước.

## 1. Vấn Đề Mà IGP Không Tự Giải Được

[![Bài toán con cá: IGP dồn hết traffic lên đường ngắn](/assets/img/diagrams/te-fish.svg)](/assets/img/diagrams/te-fish.svg)

```text
          100 Mbps        100 Mbps
      R2 ---------- R3 ---------- R4 --- R5
     /  \                        /
   R1    \---- R6 ---- R7 ------/
           1 Gbps   1 Gbps   1 Gbps
```

Đường trên ít hop hơn nên IGP dồn hết vào đó. R1 đẩy 140 Mbps tới R5 thì mất 40 Mbps, còn đường dưới 1 Gbps để không.

Các cách chữa quen thuộc đều dở. Chỉnh metric thì cả luồng dời sang đường kia, chuyển chỗ nghẽn chứ không chia được. Static route và policy routing phải làm trên từng router. Nguyên nhân gốc là IP chuyển gói theo **đích**, và mỗi router tự quyết định.

TE nhắm vào tình trạng nghẽn **kéo dài do phân bố traffic kém**. Nghẽn thoáng qua do burst là việc của QoS. Còn nếu mọi đường đều đầy thì phải mua thêm băng thông, TE không tạo ra chỗ trống.

## 2. Bốn Việc Của MPLS TE

| Bước | Câu hỏi | Ai làm |
| --- | --- | --- |
| 1. Phát tán thông tin | Link nào còn bao nhiêu chỗ? | OSPF hoặc IS-IS mở rộng |
| 2. Tính đường | Đường nào đáp ứng yêu cầu? | CSPF trên router đầu tunnel |
| 3. Dựng đường | Giữ chỗ và cấp label | RSVP-TE |
| 4. Đưa traffic vào | Gói nào đi vào tunnel? | Autoroute, static route, PBR |

Bước 4 hay bị quên nhất. Tunnel hiện `up/up` mà traffic vẫn đi đường cũ thì gần như chắc chắn là thiếu bước này.

Router đầu tunnel gọi là **headend**, router cuối là **tailend**, ở giữa là **midpoint**. Tunnel **một chiều**. Muốn cả hai chiều phải dựng hai tunnel.

## 3. Bước 1: Phát Tán Thông Tin Vào TED

IGP thường chỉ nói "link này cost 10". Cho TE thì cần thêm: băng thông vật lý, băng thông được phép giữ chỗ, phần còn trống theo từng mức ưu tiên, TE metric và affinity. OSPF chở chúng trong **opaque LSA type 10**. IS-IS chở trong **TLV 22**, nên phải bật `metric-style wide`.

Tất cả gom vào **TED** (traffic engineering database). Vì chỉ giao thức link-state mới có cả tấm bản đồ, TE không chạy với EIGRP hay RIP. Cũng vì bản đồ chỉ đầy đủ trong một area hoặc level, tunnel tự tính đường mặc định chỉ nằm trong một area.

Ba thông số của link hay dùng:

- **Băng thông giữ chỗ được:** `ip rsvp bandwidth` không kèm số thì lấy 75% băng thông cổng. Trên cổng 1 Gbps là 750 Mbps.
- **TE metric:** mặc định bằng IGP metric. Đặt riêng bằng `mpls traffic-eng administrative-weight`. Nhờ tách ra, bạn có thể để IGP metric theo băng thông và TE metric theo độ trễ.
- **Affinity:** 32 bit như những tấm thẻ màu gắn cho link. Tunnel nói "chỉ đi link xanh" hoặc "tránh link đỏ".

## 4. Bước 2: CSPF

**CSPF** là SPF có thêm một bước dọn dẹp: **xóa khỏi bản đồ mọi link không đạt yêu cầu, rồi chạy SPF trên phần còn lại**. Chỉ headend tính.

Ví dụ, tunnel cần 60 Mbps từ A tới D:

| Link | Cost | Còn trống | Giữ hay bỏ |
| --- | --- | --- | --- |
| A-B | 10 | 100 Mbps | Giữ |
| B-D | 10 | 40 Mbps | **Bỏ** |
| A-C | 10 | 80 Mbps | Giữ |
| C-D | 20 | 80 Mbps | Giữ |

IGP chọn A-B-D (cost 20). CSPF chọn A-C-D (cost 30), vì B-D đã bị xóa trước khi tính.

Kết quả là danh sách địa chỉ từng hop, gọi là **ERO** (explicit route object). Bạn cũng có thể tự viết danh sách thay cho CSPF:

```text
ip explicit-path name VIA-R6 enable
 next-address 10.0.0.2
 next-address 10.0.0.6
 next-address 10.0.0.7
 next-address 10.0.0.4
 next-address 10.0.0.5
!
ip explicit-path name TRANH-R3 enable
 exclude-address 10.0.0.3
```

Mỗi `next-address` mặc định là hop **strict**, phải nối trực tiếp với hop trước nó, nên danh sách phải ghi đủ cả R2 và R4. Nếu chỉ muốn nói "đi ngang qua R6", dùng `next-address loose 10.0.0.6`.

Kiểu `exclude-address` thường dễ sống hơn: chỉ nói chỗ cần tránh và để CSPF lo phần còn lại.

Khai nhiều `path-option`, số nhỏ được thử trước. Luôn để một lựa chọn `dynamic` ở cuối, nếu không, hỏng một router trong danh sách là tunnel sập hẳn.

## 5. Bước 3: RSVP-TE Dựng Đường

[![RSVP PATH đi xuôi và RESV đi ngược](/assets/img/diagrams/te-rsvp.svg)](/assets/img/diagrams/te-rsvp.svg)

```text
          PATH: "cần 60M, đi theo ERO này, xin label" -->
  Headend ----------- Midpoint ----------- Tailend
          <-- RESV: "được, dùng label này"
```

1. Headend gửi **PATH** theo ERO, kèm yêu cầu label và băng thông.
2. Mỗi router kiểm tra còn đủ chỗ không. Không đủ thì trả PathErr.
3. Tailend trả lời bằng **RESV**, đi ngược lại đúng đường đó. Mỗi router **lúc này mới thật sự trừ băng thông** và gắn label của mình vào cho router phía trước.
4. RESV về tới headend thì tunnel lên.

Tailend thường trả implicit-null, nên PHP vẫn diễn ra như với LDP.

Ba điểm phân biệt với LDP:

| | LDP | RSVP-TE |
| --- | --- | --- |
| Label cấp theo | Prefix | Tunnel |
| Kiểu | Tự gửi, không cần hỏi | Hỏi mới cấp (downstream on demand) |
| Router giữa nhớ gì | Label cho mỗi prefix | Trạng thái của **từng tunnel** |

RSVP là soft state, phải làm mới định kỳ khoảng 30 giây. Full mesh giữa 100 PE là 9900 tunnel, và các P router phải nhớ những tunnel đi qua chúng. Đây là lý do nhiều mạng chuyển sang [Segment Routing](/writeups/ccnp/segment-routing/).

**Hiểu lầm rất phổ biến:** giữ 60 Mbps **không** có nghĩa là traffic bị giới hạn 60 Mbps, cũng không được ưu tiên. Đó chỉ là sổ ghi chỗ để không nhận quá nhiều tunnel vào một link. Muốn bóp hoặc ưu tiên thật thì phải cấu hình QoS.

### Ưu tiên và giành chỗ

Mỗi tunnel có hai con số từ 0 (mạnh nhất) đến 7 (yếu nhất): **setup priority** dùng khi đi giành chỗ, **hold priority** dùng khi giữ chỗ. Tunnel mới đẩy được tunnel cũ khi setup của nó mạnh hơn hold của tunnel kia. Mặc định là `7 7`, tức không ai đẩy ai.

Ví dụ tunnel thoại đặt `2 2`, tunnel dữ liệu để `7 7`. Khi hết chỗ, tunnel thoại lên được và tunnel dữ liệu phải tìm đường khác.

Router không cho đặt hold yếu hơn setup, vì khi đó hai tunnel sẽ đá nhau ra liên tục.

## 6. Bước 4: Đưa Traffic Vào Tunnel

| Cách | Khi nào dùng |
| --- | --- |
| Static route ra `Tunnel1` | Một vài đích cụ thể |
| Policy-based routing | Chọn theo nguồn hoặc ứng dụng |
| **Autoroute announce** | Phổ biến nhất: mọi đích nằm sau tailend tự đi vào tunnel |
| **Forwarding adjacency** | Muốn router khác cũng thấy tunnel như một link |

**Autoroute** chỉ ảnh hưởng headend. Khi chạy SPF, headend coi tunnel như dây nối thẳng tới tailend. Router khác không biết tunnel tồn tại.

Metric của tunnel mặc định bằng **đường IGP ngắn nhất** tới tailend, không phải cost của đường tunnel thật sự đi. Vì vậy tunnel đi vòng vẫn được chọn. Với chính địa chỉ tailend, router dùng tunnel chứ không chia tải với đường IP dù metric bằng nhau. Chỉnh được bằng `autoroute metric relative -5` hoặc `absolute`.

**Forwarding adjacency** quảng bá tunnel vào IGP. Vì IGP cần thấy link ở cả hai chiều, phải có tunnel ngược lại và cũng bật tính năng này. Với OSPF, nhớ đặt `ip ospf cost` cho tunnel, vì băng thông mặc định của cổng tunnel rất thấp nên cost tự tính sẽ rất cao.

## 7. Cấu Hình Đầy Đủ (IOS XE)

Trên **mọi** router core:

```text
mpls traffic-eng tunnels
!
router ospf 1
 mpls traffic-eng router-id Loopback0
 mpls traffic-eng area 0
!
interface GigabitEthernet1
 mpls ip
 mpls traffic-eng tunnels
 ip rsvp bandwidth 750000
```

Nếu dùng IS-IS:

```text
router isis
 metric-style wide
 mpls traffic-eng router-id Loopback0
 mpls traffic-eng level-2
```

Chỉ trên **headend**:

```text
interface Tunnel1
 ip unnumbered Loopback0
 tunnel mode mpls traffic-eng
 tunnel destination 10.0.0.5
 tunnel mpls traffic-eng priority 5 5
 tunnel mpls traffic-eng bandwidth 60000
 tunnel mpls traffic-eng path-option 10 explicit name VIA-R6
 tunnel mpls traffic-eng path-option 20 dynamic
 tunnel mpls traffic-eng autoroute announce
```

Đơn vị băng thông là **kbps**, nên 60 Mbps là `60000`. `ip unnumbered` bắt buộc phải có, thiếu nó cổng tunnel không chuyển được IP. Không cần `tunnel source`.

Bên IOS XR, tunnel là `interface tunnel-te1`, còn RSVP và TE khai ở hai khối riêng `rsvp` và `mpls traffic-eng`.

### VPN đi qua TE tunnel

Nếu tunnel kết thúc ở đúng **PE đích** thì hai label là đủ: label tunnel và label VPN. Nếu tunnel kết thúc ở một **P router**, P đó nhận gói sau PHP và sẽ thấy label VPN mà nó không hiểu. Khi đó phải chạy LDP qua tunnel để có thêm lớp label tới PE:

```text
! headend
interface Tunnel1
 mpls ip
!
! tailend (P router): nhận phiên LDP targeted từ headend
mpls ldp discovery targeted-hello accept
```

## 8. Fast Reroute

[![Fast Reroute bảo vệ link bằng backup tunnel tính sẵn](/assets/img/diagrams/te-frr.svg)](/assets/img/diagrams/te-frr.svg)

Không có FRR, khi link đứt phải lần lượt: phát hiện, IGP phát tán, headend tính lại, RSVP dựng đường mới. Có thể mất cả giây.

FRR dựng sẵn **backup tunnel**. Router nằm ngay trước chỗ đứt tự chuyển traffic sang, mục tiêu thường nhắc tới là dưới 50 ms. Trong lúc đó headend thong thả dựng đường mới rồi chuyển hẳn sang.

| Từ | Nghĩa |
| --- | --- |
| PLR | Router đứng ngay trước chỗ hỏng, nơi "vá tại chỗ" |
| MP | Router nơi đường vòng nhập lại đường chính |
| NHOP tunnel | Vòng qua một **link**, đích là hop kế tiếp |
| NNHOP tunnel | Vòng qua cả một **node**, đích là hop sau nữa |

```text
          link hỏng
  R1 --- R2 ---X--- R3 --- R4
          \        /
           \- R5 -/        R2 = PLR, R3 = MP
```

Khi chuyển sang đường vòng, R2 vẫn đổi sang đúng label mà R3 chờ, rồi **gắn thêm** label của backup tunnel lên trên. R5 pop label ngoài, R3 nhận label quen thuộc và không biết là đã có sự cố.

Với NNHOP thì khó hơn: R2 phải biết label của router cách hai hop. Vì thế tunnel bật FRR sẽ yêu cầu mọi router ghi label của mình vào bản tin RESV (record route) để PLR đọc được.

```text
! Trên headend của tunnel cần bảo vệ
interface Tunnel1
 tunnel mpls traffic-eng fast-reroute

! Trên PLR (R2)
ip explicit-path name TRANH-LINK-R3 enable
 exclude-address 10.2.3.2
!
interface Tunnel100
 ip unnumbered Loopback0
 tunnel mode mpls traffic-eng
 tunnel destination 10.0.0.3
 tunnel mpls traffic-eng path-option 1 explicit name TRANH-LINK-R3
!
interface GigabitEthernet3
 mpls traffic-eng backup-path Tunnel100
```

Backup tunnel **không** bật autoroute, vì nó chỉ dành cho lúc hỏng. FRR chỉ bảo vệ traffic đang nằm trong tunnel có bật `fast-reroute`. Kiểm tra bằng `show mpls traffic-eng fast-reroute database`, trạng thái mong đợi là `ready`.

## 9. Sửa Lỗi

Đi theo bốn bước ở mục 2:

| Triệu chứng | Kiểm tra |
| --- | --- |
| TED thiếu router | `show mpls traffic-eng topology`; router đó đã bật TE trong IGP chưa, IS-IS đã `wide` chưa |
| Tunnel down, "No path" | Không link nào đủ điều kiện: giảm băng thông yêu cầu, xem affinity, xem explicit path |
| PATH đi, RESV không về | Một cổng giữa đường thiếu `ip rsvp bandwidth` hoặc `mpls traffic-eng tunnels` |
| Tunnel up, traffic không vào | Thiếu autoroute, metric tunnel cao hơn đường IP |
| VPN chết khi bật tunnel tới P router | Thiếu `mpls ip` trên tunnel, hoặc đầu cuối thiếu `mpls ldp discovery targeted-hello accept` |
| Đường tốt đã có lại mà tunnel không quay về | Chờ chu kỳ reoptimize (mặc định 1 giờ) hoặc `mpls traffic-eng reoptimize` |

| Lệnh | Xem gì |
| --- | --- |
| `show mpls traffic-eng tunnels brief` | Danh sách và trạng thái |
| `show mpls traffic-eng tunnels tunnel1` | Path-option đang dùng, ERO, label |
| `show ip rsvp interface` | Băng thông đã cấp trên từng cổng |
| `show ip rsvp installed` | Tunnel nào đang giữ chỗ |
| `show ip cef <đích>` | Traffic có thật sự ra `Tunnel1` không |

## 10. Câu Hỏi Tự Kiểm Tra

1. Vì sao MPLS TE cần OSPF hoặc IS-IS mà không dùng được EIGRP?
2. CSPF khác SPF ở bước nào?
3. Băng thông thật sự bị trừ khi router nhận PATH hay RESV?
4. Tunnel A có priority `4 3`, tunnel B đang chạy có priority `5 5`. A đẩy được B không? Sau khi A lên, tunnel `3 3` có đẩy được A không?
5. Tunnel đã `up/up`, traceroute vẫn đi đường cũ. Làm gì trước tiên?
6. Backup tunnel bảo vệ node phải kết thúc ở đâu?
7. Giữ chỗ 60 Mbps rồi đẩy 90 Mbps vào tunnel thì chuyện gì xảy ra?

<details markdown="1"><summary>Xem đáp án</summary>

1. Headend cần toàn bộ bản đồ mạng kèm thông tin băng thông. Chỉ giao thức link-state có.
2. Nó xóa các link không đạt yêu cầu trước khi tính.
3. RESV.
4. Có, vì setup 4 mạnh hơn hold 5. Tunnel `3 3` không đẩy được A, vì setup 3 không mạnh hơn hold 3 của A.
5. Kiểm tra đã có `autoroute announce` hoặc static route trỏ vào tunnel chưa.
6. Ở next-next-hop, router đứng sau node được bảo vệ.
7. Vẫn đi hết nếu link còn chỗ. RSVP chỉ ghi sổ, không giới hạn tốc độ.

</details>

## Nguồn Tham Khảo

- CCNP SP Study Guide: [TED](https://ccnp-sp.gitbook.io/studyguide/mpls/mpls-te/mpls-te-basics-pt.-1-ted), [RSVP](https://ccnp-sp.gitbook.io/studyguide/mpls/mpls-te/mpls-te-basics-pt.2-rsvp), [CSPF](https://ccnp-sp.gitbook.io/studyguide/mpls/mpls-te/mpls-te-basics-pt.3-cspf), [routing](https://ccnp-sp.gitbook.io/studyguide/mpls/mpls-te/mpls-te-basics-pt.4-routing), [FRR](https://ccnp-sp.gitbook.io/studyguide/mpls/mpls-te/mpls-te-fast-reroute-frr)
- Slide khóa Cisco MPLS v2.2, phần Traffic Engineering (đọc để hiểu, không trích)
- Đọc thêm: [RFC 2702](https://www.rfc-editor.org/rfc/rfc2702), [RFC 3209](https://www.rfc-editor.org/rfc/rfc3209), [RFC 4090](https://www.rfc-editor.org/rfc/rfc4090)
