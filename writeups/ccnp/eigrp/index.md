---
layout: page-toc
title: "CCNP - EIGRP Đầy Đủ: DUAL, Metric, Summary, Stub, Named Mode"
permalink: /writeups/ccnp/eigrp/
toc: true
---

Theo mục 1.9 của đề ENARSI 300-410 v1.1. Cấu hình **chưa được chạy trên thiết bị**. Thực hành ở [bài lab EIGRP](/writeups/ccnp/eigrp-lab/).

## 1. EIGRP Là Gì

Distance vector nâng cao, chạy trực tiếp trên IP (protocol **88**), multicast `224.0.0.10` (IPv6 `FF02::A`). Router chỉ biết điều neighbor kể, nhưng giữ sẵn đường dự phòng không loop nên hội tụ nhanh. Ba bảng:

| Bảng | Chứa | Lệnh |
| --- | --- | --- |
| Neighbor | Láng giềng | `show ip eigrp neighbors` |
| Topology | Mọi đường học được và metric | `show ip eigrp topology` |
| Routing | Đường tốt nhất | `show ip route eigrp` |

| Gói | Việc | Cần ACK |
| --- | --- | --- |
| Hello | Tìm và giữ neighbor | Không |
| Update | Gửi route khi có thay đổi | Có |
| Query | Hỏi đường khi mất route | Có |
| Reply | Trả lời Query | Có |
| ACK | Xác nhận | Không |

Phần bảo đảm gửi đến nơi do RTP của EIGRP lo. EIGRP không gửi lại cả bảng định kỳ.

## 2. Neighbor

Hai router thành neighbor khi **cùng AS number, cùng K value, cùng subnet (địa chỉ primary), khớp xác thực**. Timer **không cần** giống nhau.

| Loại link | Hello | Hold |
| --- | --- | --- |
| LAN, point-to-point | 5 s | 15 s |
| NBMA tốc độ T1 trở xuống | 60 s | 180 s |

Hold time gửi trong hello là thời gian **đầu kia** phải chờ trước khi coi mình đã chết. Đổi bằng `ip hello-interval eigrp <as>` và `ip hold-time eigrp <as>`.

Trong `show ip eigrp neighbors`: `Q Cnt` khác 0 kéo dài nghĩa là gói đang kẹt, `SRTT` và `RTO` là thời gian đi về và thời gian chờ gửi lại.

## 3. Metric

Mặc định K1 = K3 = 1, K2 = K4 = K5 = 0:

```text
metric = 256 × (10^7 / bandwidth nhỏ nhất theo kbps + tổng delay theo chục micro giây)
```

Ví dụ đường đi qua các link nhỏ nhất 256 kbps, bốn chặng mỗi chặng delay 20.000 µs:

- Bandwidth: 10^7 / 256 = 39.062, nhân 256 được khoảng 10.000.000.
- Delay: 4 × 2.000 = 8.000, nhân 256 được 2.048.000.
- Metric khoảng **12.048.000**.

Muốn lái đường thì chỉnh **delay**. Chỉnh `bandwidth` còn ảnh hưởng QoS và lượng băng thông EIGRP được dùng. EIGRP mặc định dùng tối đa 50% bandwidth của cổng (`ip bandwidth-percent eigrp`).

## 4. DUAL

[![Passive và Active trong DUAL](/assets/img/diagrams/eigrp-dual.svg)](/assets/img/diagrams/eigrp-dual.svg)

| Khái niệm | Nghĩa |
| --- | --- |
| RD (reported/advertised distance) | Metric neighbor tự tính tới đích |
| FD | Metric tốt nhất của mình tới đích |
| Successor | Next hop đường tốt nhất |
| Feasibility condition | **RD của neighbor < FD hiện tại** |
| Feasible successor | Neighbor đạt điều kiện trên, dự phòng sẵn |

Ví dụ: đường qua A có FD 20. Đường qua B có RD 10, tổng 30: B là feasible successor. Đường qua C có RD 25, tổng 45: C **không** đạt, dù có thể vẫn không loop. `show ip eigrp topology all-links` mới thấy C.

Mất successor:

- Có feasible successor: chuyển ngay, route vẫn **Passive**.
- Không có: route sang **Active**, gửi Query cho neighbor và đợi đủ Reply.

## 5. Query, SIA Và Cách Giới Hạn

Query lan tiếp nếu neighbor cũng không có đường khác. Mạng lớn, Reply đến chậm thì route **Stuck-in-Active**. Giữa thời hạn active (mặc định 3 phút), router gửi SIA-Query để hỏi neighbor còn đang tìm không; không có SIA-Reply thì reset phiên.

Hai cách chặn Query lan xa: **summarization** (router không biết prefix cụ thể trả lời ngay) và **stub**.

### Stub

```text
router eigrp 100
 eigrp stub connected summary
```

Stub báo cho hub biết, hub **không gửi Query** cho nó. Chỉ cấu hình ở router chi nhánh, không cấu hình ở router trung chuyển.

| Tùy chọn | Stub được quảng bá |
| --- | --- |
| `connected` | Mạng nối trực tiếp (mặc định) |
| `summary` | Summary (mặc định) |
| `static` | Static đã redistribute |
| `redistributed` | Route redistribute |
| `receive-only` | Không quảng bá gì; không dùng chung với tùy chọn khác |

## 6. Summarization

```text
interface Serial0/0/1
 ip summary-address eigrp 100 192.168.0.0 255.255.224.0
```

- Router tự cài route summary về **Null0** (AD **5**) để chống loop.
- Metric summary lấy theo route con nhỏ nhất. Hết route con thì summary bị rút.
- `auto-summary` gom theo lớp A, B, C. IOS 15 trở đi **tắt sẵn**; tài liệu đời cũ ghi là bật.

## 7. Load Balancing

Mặc định chia tải trên tối đa 4 đường **bằng metric** (`maximum-paths`). Đường không bằng nhau:

```text
router eigrp 100
 variance 2
```

Đường được dùng phải **là feasible successor** và có metric **nhỏ hơn variance × FD**. Variance to đến đâu cũng không kéo được đường không đạt feasibility. Traffic chia tỷ lệ nghịch với metric.

## 8. Passive Interface Và Default Route

```text
router eigrp 100
 passive-interface default
 no passive-interface Serial0/0/0
```

Cổng passive không gửi hello, không có neighbor, nhưng subnet vẫn được quảng bá.

Quảng bá default: `ip summary-address eigrp 100 0.0.0.0 0.0.0.0` trên cổng, hoặc `redistribute static` với `ip route 0.0.0.0 0.0.0.0`. `ip default-network` trong tài liệu cũ không nên dùng nữa.

## 9. Xác Thực

```text
key chain EIGRP-KEYS
 key 1
  key-string <chuoi-bi-mat>
!
interface Serial0/0/0
 ip authentication key-chain eigrp 100 EIGRP-KEYS
 ip authentication mode eigrp 100 md5
```

Key ID và chuỗi phải khớp. Khi xoay khóa dùng `send-lifetime`, `accept-lifetime` chồng lấn nhau và đồng bộ giờ bằng NTP.

## 10. Classic Và Named Mode, IPv6, VRF

Named mode gom mọi thứ vào một chỗ, dùng **wide metric** 64 bit (phân biệt được link trên 1 Gbps) và hỗ trợ SHA-256.

```text
router eigrp CAMPUS
 address-family ipv4 unicast autonomous-system 100
  network 10.0.0.0
  eigrp router-id 1.1.1.1
  af-interface default
   passive-interface
  exit-af-interface
  af-interface Serial0/0/0
   no passive-interface
   authentication mode hmac-sha-256 <chuoi-bi-mat>
  exit-af-interface
  topology base
   variance 2
  exit-af-topology
 exit-address-family
 address-family ipv6 unicast autonomous-system 100
  eigrp router-id 1.1.1.1
 exit-address-family
```

VRF: `address-family ipv4 unicast vrf CUST-A autonomous-system 100`.

## 11. Chẩn Đoán

| Triệu chứng | Kiểm tra |
| --- | --- |
| Không lên neighbor | AS, K value, subnet, passive, xác thực, ACL chặn protocol 88 |
| Neighbor rớt liên tục | `Q Cnt`, link một chiều, MTU, hold time |
| Thiếu route | Summary, distribute-list, stub, split horizon trên hub |
| Route có trong topology mà không vào bảng | Nguồn khác có AD thấp hơn |
| SIA | Query đi quá xa: thêm summary, stub |

AD: summary 5, nội 90, ngoại 170.

## Tự Kiểm Tra

1. FD 20, đường khác RD 22, tổng 25. Có phải feasible successor không?
2. Hai router hello khác nhau có thành neighbor không?
3. `variance 3` có dùng được đường không đạt feasibility không?
4. Summary của EIGRP tạo ra route gì tại chỗ?
5. Stub giúp gì?

<details markdown="1">
<summary>Đáp án</summary>

1. Không, RD 22 không nhỏ hơn FD 20.
2. Có.
3. Không.
4. Route về Null0, AD 5.
5. Không bị hỏi Query, hội tụ nhanh và tránh SIA.

</details>

[Thực hành: Lab EIGRP →](/writeups/ccnp/eigrp-lab/)
