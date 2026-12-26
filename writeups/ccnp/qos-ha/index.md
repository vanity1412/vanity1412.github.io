---
layout: page-toc
title: "CCNP - QoS Và High Availability Trong Mạng Nhà Cung Cấp"
permalink: /writeups/ccnp/qos-ha/
toc: true
---

Config và lệnh trong trang này **chưa được chạy trên thiết bị**; hãy thử trong lab trước. Ý nghĩa các ghi chú trong bảng tài nguyên nằm ở [trang lộ trình](/writeups/ccnp/lo-trinh/#quy-ước-đánh-dấu).

## Hiểu Nhanh Trước Khi Đọc

**QoS** giống làn ưu tiên trên cầu. Nó không làm cầu rộng ra, chỉ quyết định ai đi trước khi kẹt. Cầu vắng thì làn ưu tiên gần như không có tác dụng.

**High availability** trả lời câu khác: khi một thứ hỏng, mất bao lâu mới biết, và mất bao lâu để đi đường khác.

## 1. QoS Giải Quyết Gì

| Vấn đề | Voice chịu được khoảng | QoS giúp bằng |
| --- | --- | --- |
| Delay | 150 ms một chiều | Cho đi trước trong hàng đợi |
| Jitter | 30 ms | Hàng đợi ưu tiên |
| Mất gói | 1% | Dành băng thông, bỏ gói loại khác trước |

Trình tự trên một router:

```text
phân loại -> đánh dấu -> policing (vào) -> hàng đợi -> shaping (ra)
```

Nguyên tắc: phân loại và đánh dấu **một lần ở rìa mạng**, các router core chỉ đọc dấu.

## 2. Đánh Dấu

| Trường | Ở đâu | Số bit |
| --- | --- | --- |
| CoS | Tag 802.1Q | 3 |
| TC (tên cũ EXP) | Label MPLS | 3 |
| DSCP | Header IP | 6 |

DSCP hay gặp: `EF` (46) cho voice, `AF41` (34) cho video, `AF31` (26) cho dữ liệu quan trọng, `CS6` (48) cho giao thức định tuyến, `0` cho phần còn lại.

`AFxy` đọc là: x là nhóm, y là mức dễ bị bỏ. Giá trị thập phân là `8x + 2y`, nên AF31 = 24 + 2 = 26. Trong cùng nhóm, y **lớn** thì bị bỏ **trước**.

MPLS chỉ có 3 bit, tức 8 giá trị, trong khi DSCP có 64. Nhà mạng phải gom các DSCP về vài lớp. Mặc định trên IOS XE, 3 bit đầu của DSCP được chép vào TC khi gắn label: EF (`101110`) thành TC 5.

## 3. Ba Kiểu QoS Trong MPLS

[![Ba chế độ DiffServ tunneling trong MPLS](/assets/img/diagrams/qos-mpls-mode.svg)](/assets/img/diagrams/qos-mpls-mode.svg)

Khách đánh dấu gói của họ. Giữa đường nhà mạng muốn hạ mức gói vượt hợp đồng. Dấu của khách có bị sửa không?

| Kiểu | Dấu IP của khách | PE ra xếp hàng theo |
| --- | --- | --- |
| Uniform | **Bị sửa** theo TC của nhà mạng | TC |
| Pipe | Giữ nguyên | TC của nhà mạng |
| Short-pipe | Giữ nguyên | DSCP của khách |

Uniform hợp khi core và site cùng một chủ. Với khách thuê dịch vụ, dùng pipe hoặc short-pipe.

**Chuyện PHP.** Router áp chót gỡ label ngoài, nên thông tin TC trên label đó mất trước khi tới PE. Cách xử lý là cho PE xin **explicit null**: gói tới PE vẫn còn một label số 0 mang TC.

## 4. Policing Và Shaping

[![Policing cắt phần vượt, shaping đệm lại phát sau](/assets/img/diagrams/qos-police-shape.svg)](/assets/img/diagrams/qos-police-shape.svg)

| | Policing | Shaping |
| --- | --- | --- |
| Gói vượt mức | Bỏ hoặc hạ dấu | Giữ lại chờ |
| Hướng | Vào và ra | Chỉ ra |
| Hậu quả | Mất gói, TCP phải gửi lại | Thêm delay |
| Ai dùng | Nhà mạng, để giữ hợp đồng | Khách, để không bị nhà mạng bỏ gói |

### Tính Thử

Khách mua 50 Mb/s trên cổng 1 Gb/s. Router chỉ biết gửi ở 1 Gb/s, nên shaping là "gửi một chút rồi nghỉ".

- CIR = 50 Mb/s
- Bc = 500 000 bit mỗi đợt
- Tc = Bc / CIR = 500 000 / 50 000 000 = **10 ms**
- Mỗi đợt gửi mất 500 000 / 1 000 000 000 = 0,5 ms, rồi nghỉ 9,5 ms

Một gói voice tới ngay sau đợt gửi phải chờ tới 9,5 ms. Giảm Bc xuống thì đợt nhỏ hơn, chờ ít hơn.

Hiểu chỗ này sẽ hiểu một ca hay gặp: khách than "mua 50 Mb/s mà chỉ được 20". Router khách không shape, bắn từng cụm ở 1 Gb/s, policer của nhà mạng bỏ gói, TCP giảm tốc. Đồ thị 5 phút vẫn cho thấy trung bình thấp hơn 50. Cách sửa là shape ở phía khách.

## 5. Hàng Đợi

- **LLQ**: một hàng ưu tiên tuyệt đối cho voice, có trần để không bỏ đói hàng khác.
- **CBWFQ**: mỗi lớp được hứa một mức tối thiểu, lớp nào rảnh thì lớp khác mượn.
- **WRED**: bỏ ngẫu nhiên một ít gói **trước khi** hàng đầy, để các luồng TCP không cùng giảm tốc một lúc. Đừng bật cho voice vì UDP không giảm tốc theo.

Hàng đợi dài hơn thì ít mất gói nhưng delay tăng. Không có con số đúng cho mọi loại traffic.

```text
! IOS XE, chiều ra trong core
class-map match-any VOICE
 match mpls experimental topmost 5
 match dscp ef
class-map match-any BUSINESS
 match mpls experimental topmost 3
 match dscp af31
!
policy-map CORE-OUT
 class VOICE
  priority percent 20
 class BUSINESS
  bandwidth remaining percent 60
  random-detect
 class class-default
  bandwidth remaining percent 40
!
interface GigabitEthernet2
 service-policy output CORE-OUT
```

Shape cả cổng rồi mới chia lớp bên trong thì lồng hai policy:

```text
policy-map SHAPE-50M
 class class-default
  shape average 50000000
  service-policy CORE-OUT
```

Đọc kết quả bằng `show policy-map interface`: lớp nào có gói, có drop không, có đúng lớp mình nghĩ không. Mọi gói rơi vào `class-default` nghĩa là phân loại sai.

## 6. Phát Hiện Lỗi Nhanh: BFD

[![BFD báo cho giao thức định tuyến khi mất kết nối](/assets/img/diagrams/qos-bfd.svg)](/assets/img/diagrams/qos-bfd.svg)

Cáp đứt thì interface down ngay. Nhưng nếu giữa hai router có một switch, router không thấy gì và phải chờ giao thức hết hạn chờ: OSPF 40 giây, IS-IS 30 giây, BGP 180 giây.

**BFD** gửi gói nhỏ rất đều. Thời gian phát hiện = chu kỳ x số lần mất: 50 ms x 3 = **150 ms**. Một phiên BFD phục vụ được nhiều giao thức.

```text
! IOS XE
interface GigabitEthernet1
 bfd interval 50 min_rx 50 multiplier 3
 isis bfd
```

```text
! IOS XR
router isis CORE
 interface GigabitEthernet0/0/0/0
  bfd minimum-interval 50
  bfd multiplier 3
  bfd fast-detect ipv4
```

- Control packet dùng UDP 3784. Echo dùng UDP 3785 và được bên kia trả lại ngay trong hardware, không phiền CPU.
- Đừng đặt quá thấp. BFD bị trễ vì CPU bận sẽ kéo sập neighbor đang khỏe.

BFD chỉ **báo** lỗi. Đi đường khác là việc của FRR, như [TI-LFA](/writeups/ccnp/segment-routing/) hoặc [TE FRR](/writeups/ccnp/mpls-te/).

## 7. Khi Bộ Não Khởi Động Lại: GR Và NSR

Router lớn có hai route processor. Cái chính hỏng, cái phụ lên thay, còn line card vẫn đẩy gói được. Vấn đề là neighbor thấy phiên rớt và vội tính đường khác.

| | NSF / Graceful Restart | NSR |
| --- | --- | --- |
| Ý tưởng | Nhờ neighbor "chờ tôi chút" | Tự đồng bộ trạng thái sang RP phụ |
| Neighbor cần hỗ trợ | **Có** | Không |
| Neighbor thấy gì | Phiên khởi động lại, route được giữ tạm | Không thấy gì |
| Tốn tài nguyên | Ít | Nhiều hơn |

- OSPF báo bằng Grace LSA, IS-IS bằng Restart TLV 211.
- BGP thương lượng GR lúc mở phiên. Trên IOS XE, mặc định chờ phiên lên lại 120 giây và giữ route cũ 360 giây. Bản tin **End-of-RIB** báo đã gửi đủ.

**GR và BFD dễ đá nhau.** BFD nói "hàng xóm chết rồi, đi đường khác ngay", GR nói "chờ đã". Nên dùng NSR ở chỗ có hai RP, và kiểm tra nền tảng của bạn cho BFD chạy trên line card hay RP trước khi bật cả hai.

## 8. Gom Link: LACP

Gom nhiều link thành một bundle. Một link đứt thì IGP không thấy gì, traffic dồn sang link còn lại.

- LACP gửi mỗi 30 giây (slow) hoặc 1 giây (fast), mất ba lần thì loại link. Fast nghĩa là khoảng 3 giây.
- Chia tải theo **luồng**. Một luồng duy nhất không vượt quá tốc độ một link.
- Đặt số link tối thiểu. Bundle 4x10G còn một link vẫn `up` và vẫn hút traffic của 40G. Đặt tối thiểu 3 thì nó down để IGP chuyển đường khác.

```text
! IOS XE
interface Port-channel1
 lacp min-bundle 3
```

```text
! IOS XR
interface Bundle-Ether1
 bundle minimum-active links 3
```

## 9. Ghép Lại: Một Lần Đứt Link Mất Bao Lâu

| Thiết kế | Phát hiện | Chuyển đường | Tổng cỡ |
| --- | --- | --- | --- |
| Chỉ IGP mặc định, có switch ở giữa | 30 đến 40 s | Vài trăm ms | Nửa phút |
| Thêm BFD | 150 ms | Vài trăm ms | Dưới 1 s |
| Thêm TI-LFA | 150 ms | Gần như ngay, đã nạp sẵn | Khoảng 200 ms |
| Link trực tiếp + TI-LFA | Vài ms | Gần như ngay | Dưới 50 ms |

Đây là ước lượng để so sánh, không phải số đo. Điều nên rút ra là phần **phát hiện** thường chiếm nhiều thời gian nhất.

## 10. Xử Lý Sự Cố

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Voice rè lúc cao điểm | Voice không vào LLQ, hoặc vượt trần `priority` |
| QoS đúng nhưng không có tác dụng | Không nghẽn ở interface đó, chỗ nghẽn ở phía trước |
| Tốc độ TCP thấp hơn hợp đồng nhiều | Policer bỏ gói theo cụm, khách chưa shape |
| Dấu mất ở PE cuối | PHP, cần explicit null |
| BFD chập chờn | Chu kỳ quá thấp, hoặc CPU cao |
| Chuyển RP làm mất neighbor | Neighbor không hỗ trợ GR, chưa bật NSR |
| Bundle up mà drop nhiều | Còn quá ít link, chưa đặt số tối thiểu |

## 11. Câu Hỏi Tự Kiểm Tra

1. AF43 có giá trị thập phân bao nhiêu? AF41 và AF43, cái nào bị bỏ trước?
2. Khách yêu cầu không được sửa DSCP của họ. Chọn kiểu nào?
3. CIR 20 Mb/s, Bc 400 000 bit. Tc là bao nhiêu?
4. Vì sao phía khách nên shape khi nhà mạng police?
5. BFD 100 ms, multiplier 3. Phát hiện lỗi sau bao lâu?
6. GR và NSR khác nhau ở điểm nào với neighbor?
7. Bundle 4 link, một luồng backup chạy 10 Gb/s là hết. Vì sao?

<details markdown="1"><summary>Xem đáp án</summary>

1. 8x4 + 2x3 = 38. AF43 bị bỏ trước.
2. Pipe hoặc short-pipe.
3. 400 000 / 20 000 000 = 20 ms.
4. Để gửi đều, tránh từng cụm bị policer bỏ.
5. Khoảng 300 ms.
6. GR cần neighbor hỗ trợ, NSR thì không.
7. Chia tải theo luồng, một luồng chỉ đi một link.

</details>

## Nguồn Tham Khảo

- CCNP SP Study Guide: [MPLS QoS modes](https://ccnp-sp.gitbook.io/studyguide/misc/qos/mpls-qos-modes), [Shaping and policing](https://ccnp-sp.gitbook.io/studyguide/misc/qos/qos-shaping-and-policing-part-5), [Queuing](https://ccnp-sp.gitbook.io/studyguide/misc/qos/qos-queuing-congestion-management-part-4), [BFD](https://ccnp-sp.gitbook.io/studyguide/misc/high-availability-ha/bfd), [NSF/GR](https://ccnp-sp.gitbook.io/studyguide/misc/high-availability-ha/nsf-gr)
- Đọc thêm: [RFC 3270](https://www.rfc-editor.org/rfc/rfc3270), [RFC 4594](https://www.rfc-editor.org/rfc/rfc4594), [RFC 5880](https://www.rfc-editor.org/rfc/rfc5880)

## Tài nguyên

- [CCNP SP Study Guide, phần QoS](https://ccnp-sp.gitbook.io/studyguide/misc/qos): từ khái niệm, đánh dấu, hàng đợi tới QoS trong MPLS.

## Bài tự soạn

1. **Tính shaping.** Khách mua 200 Mb/s trên cổng 1 Gb/s, Tc muốn là 5 ms. Tính Bc và thời gian gửi mỗi đợt.
2. **Thiết kế lớp.** Ba khách dùng DSCP khác nhau cho voice: EF, CS5 và 40. Viết bảng ánh xạ về TC ở PE vào, giữ nguyên DSCP của khách.
3. **Đo hội tụ.** Ping liên tục qua một link có switch ở giữa, tắt link phía xa. Ghi số gói mất khi chưa có BFD, khi có BFD, và khi có thêm TI-LFA.

<details markdown="1"><summary>Đáp án bài 1 và 2</summary>

1. Bc = CIR x Tc = 200 Mb/s x 5 ms = 1 000 000 bit. Mỗi đợt gửi 1 ms, nghỉ 4 ms.
2. CS5 và 40 là một. Cả EF (46) và CS5 (40) đều vào TC 5 tại PE vào bằng `set mpls experimental imposition 5`. Dùng pipe hoặc short-pipe để DSCP của khách không đổi.

</details>

## Bài Liên Quan Trên Blog

- [MPLS và LDP](/writeups/ccnp/mpls/)
- [MPLS Traffic Engineering](/writeups/ccnp/mpls-te/)
- [Segment Routing và TI-LFA](/writeups/ccnp/segment-routing/)
