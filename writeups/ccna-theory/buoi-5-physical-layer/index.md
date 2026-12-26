---
layout: page-toc
title: "Buổi 5: Tầng vật lý"
permalink: /writeups/ccna-theory/buoi-5-physical-layer/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Một tấm ảnh bạn gửi đi, rốt cuộc nó rời máy tính dưới dạng gì? Không phải ảnh. Nó là điện chạy trên dây đồng, ánh sáng chạy trong sợi thủy tinh, hoặc sóng vô tuyến bay trong không khí. Tầng lo việc đó là **Physical Layer**, tầng 1 của mô hình OSI.

Học xong, bạn sẽ:

- Nói được Physical Layer làm gì và gồm những thành phần nào.
- Phân biệt encoding và signaling.
- Phân biệt bandwidth, latency, throughput và goodput.
- Chọn đúng loại cáp cho từng kết nối.

Nguồn bài giảng: [video Buổi 5 trên YouTube](https://www.youtube.com/watch?v=M6Dh82bmsLI).

## Tầng vật lý làm gì?

Physical Layer quy định cách đưa các bit 0 và 1 qua môi trường truyền dẫn. Nó không biết và không cần biết chuỗi bit đó là ảnh, tin nhắn hay trang web. Nhiệm vụ của nó chỉ là bên này phát ra, bên kia nhận đúng.

Nếu coi mạng là một tòa nhà thì tầng này là móng và đường dây điện. Không có nó, mọi tầng phía trên không có chỗ để gửi gì đi.

Phần cứng bạn chạm được đều thuộc tầng này:

| Thành phần | Nghĩa | Ví dụ |
| --- | --- | --- |
| Hardware device | Thiết bị | PC, switch, router |
| Media | Đường truyền | Dây đồng, cáp quang, sóng Wi-Fi |
| Connector | Đầu nối | RJ45, LC, SC |
| NIC | Card mạng | Card Ethernet, card Wi-Fi |

## Chuẩn để các hãng cắm được vào nhau

Card mạng của hãng này cắm vào switch của hãng kia vẫn chạy vì cả hai theo chuẩn chung, do các tổ chức như ISO, TIA/EIA, IEEE, ANSI và ITU-T ban hành. Khi học Ethernet (802.3) và Wi-Fi (802.11), bạn sẽ gặp IEEE nhiều nhất.

Tầng vật lý gắn chặt với tầng Data Link ngay trên nó: card mạng phải biết bên dưới là dây hay sóng thì mới đóng và xử lý frame cho phù hợp.

## Ba nhóm việc của tầng 1

1. **Physical components**: có phần cứng, dây, đầu nối.
2. **Encoding**: biến chuỗi bit thành mẫu theo quy ước để bên nhận tách được đâu là bit, đâu là điểm bắt đầu và kết thúc. Ví dụ Manchester encoding thể hiện 0 và 1 bằng chiều chuyển mức điện áp.
3. **Signaling**: phát các mẫu đó thành tín hiệu thật.

| Môi trường | Tín hiệu |
| --- | --- |
| Cáp đồng | Xung điện |
| Cáp quang | Xung ánh sáng (LED hoặc laser) |
| Không dây | Sóng vô tuyến |

Encoding là "viết thế nào", signaling là "phát đi bằng gì".

## Bandwidth, latency, throughput, goodput

Hãy hình dung một đường ống nước.

| Khái niệm | Nghĩa | Với đường ống |
| --- | --- | --- |
| Bandwidth | Lượng dữ liệu tối đa môi trường truyền được mỗi giây | Độ to của ống |
| Latency | Thời gian dữ liệu đi từ nơi gửi đến nơi nhận | Nước mất bao lâu để tới đầu kia |
| Throughput | Lượng dữ liệu truyền được thực tế mỗi giây | Nước thật sự chảy ra |
| Goodput | Phần throughput là dữ liệu có ích, đã trừ header, gói gửi lại, gói điều khiển | Nước sạch dùng được |

Luôn có **goodput ≤ throughput ≤ bandwidth**. Gói cước 100 Mbps mà tải file chỉ được khoảng 11 MB/s là bình thường: đơn vị mạng tính bằng **bit** (Mb), còn trình tải file hiện **byte** (MB), và 1 byte bằng 8 bit. Một phần băng thông còn dành cho header.

Đơn vị: bps, Kbps, Mbps, Gbps, mỗi bậc gấp 1000 lần.

### Băng thông lớn không có nghĩa là nhanh phản hồi

Một xe tải chở đầy ổ cứng chạy từ Hà Nội vào Sài Gòn chuyển được lượng dữ liệu khổng lồ. Băng thông của nó rất cao. Nhưng bạn không thể gọi video bằng xe tải, vì mỗi câu nói mất cả ngày mới tới.

- **Tải file 1 GB** cần băng thông: ở 100 Mbps mất ít nhất 80 giây (8.000 Mb ÷ 100 Mbps).
- **Chơi game, gọi thoại** cần latency thấp. Gói tin rất nhỏ, nên nâng từ 100 lên 1000 Mbps gần như không giúp gì.

Latency còn có giới hạn vật lý. Ánh sáng trong sợi quang đi khoảng 200.000 km mỗi giây, nên một server cách 12.000 km cần ít nhất 120 mili giây cho một vòng đi về. Không gói cước nào mua được con số thấp hơn, chỉ có cách đặt server gần bạn hơn.

## Cáp đồng

[![Ba kiểu bấm cáp đồng và trường hợp dùng](/assets/img/diagrams/ccna05-cap-dong.svg)](/assets/img/diagrams/ccna05-cap-dong.svg)

Rẻ, dễ lắp, phổ biến nhất trong LAN. Nhược điểm là tín hiệu yếu dần theo khoảng cách (attenuation) và bị nhiễu.

| Loại | Đặc điểm |
| --- | --- |
| UTP (không bọc chống nhiễu) | Bốn cặp dây xoắn, đầu RJ45, dùng nhiều nhất |
| STP (có bọc) | Chống nhiễu tốt hơn, đắt và khó lắp hơn |
| Coaxial (đồng trục) | Lõi đồng có lớp chắn bao quanh, dùng cho truyền hình cáp, anten |

Hai loại nhiễu hay gặp: **EMI/RFI** từ động cơ, đèn huỳnh quang, sóng radio, và **crosstalk** giữa các cặp dây cạnh nhau. Xoắn các cặp dây là để giảm chúng. Một đoạn cáp xoắn đôi Ethernet dài tối đa **100 m**.

### Cáp thẳng, cáp chéo, cáp console

Đầu RJ45 bấm theo một trong hai chuẩn màu **T568A** hoặc **T568B**.

| Cáp | Cách bấm | Dùng nối |
| --- | --- | --- |
| Straight-through | Hai đầu cùng chuẩn | Thiết bị khác loại: PC ↔ switch, router ↔ switch |
| Crossover | Một đầu A, một đầu B | Thiết bị cùng loại: switch ↔ switch, PC ↔ PC, router ↔ router, và PC ↔ router |
| Rollover (console) | Đảo ngược thứ tự chân | Máy tính ↔ cổng console |

Nhiều thiết bị hiện đại có **Auto-MDIX**, tự đổi chiều nên cắm cáp nào cũng chạy. Đề thi CCNA và Packet Tracer vẫn yêu cầu bạn biết chọn đúng.

## Cáp quang

[![So sánh cáp quang single-mode và multimode](/assets/img/diagrams/ccna05-cap-quang.svg)](/assets/img/diagrams/ccna05-cap-quang.svg)

Truyền bằng ánh sáng qua lõi thủy tinh, nên đi rất xa, băng thông lớn và không bị nhiễu điện từ. Đổi lại đắt hơn và cần cẩn thận khi thi công.

| | Single-mode | Multimode |
| --- | --- | --- |
| Lõi | Nhỏ (khoảng 9 µm) | Lớn (50 hoặc 62,5 µm) |
| Nguồn sáng | Laser | LED hoặc laser VCSEL |
| Khoảng cách | Xa, nhiều km | Ngắn, thường vài trăm mét |
| Dùng ở | Đường trục, WAN | Trong tòa nhà, trung tâm dữ liệu |

Đầu nối thường gặp: **ST**, **SC**, **LC**. Một kết nối quang thường dùng hai sợi, một để phát và một để nhận.

### Module SFP và mức tín hiệu quang

Cổng quang trên switch thường là một khe trống, bạn cắm **module SFP** vào rồi mới cắm dây. Hai đầu phải cùng loại: cùng tốc độ, cùng bước sóng, cùng kiểu sợi (single-mode hoặc multimode). Cắm lệch loại thì đèn không lên, dù dây hoàn toàn tốt.

Cáp quang có hai sợi, một gửi một nhận. TX bên này phải vào **RX bên kia**. Link không lên sau khi vừa cắm dây mới thì thử đảo hai đầu sợi ở **một** phía trước đã.

Ánh sáng yếu dần theo khoảng cách, chỗ bẩn và chỗ dây bị bẻ gập. Module có hỗ trợ sẽ tự đo:

```text
show interfaces transceiver detail
```

Kết quả tính bằng **dBm**, càng âm càng yếu. Lệnh này in luôn ngưỡng của chính module, nên hãy so với ngưỡng đó thay vì học thuộc một con số.

| Rx Power | Hiểu là |
| --- | --- |
| Nằm giữa ngưỡng cao và thấp | Bình thường |
| Dưới ngưỡng cảnh báo thấp | Đầu cắm bẩn, dây gập, quá xa |
| Khoảng −40 dBm | Gần như không có ánh sáng: đứt, chưa cắm, hoặc đầu kia tắt |
| Trên ngưỡng cao | Quá mạnh, ví dụ module tầm xa nối bằng dây ngắn, cần bộ suy hao |

Lau đầu cắm bằng dụng cụ chuyên dụng trước khi thay thứ gì đắt tiền. Và đừng bao giờ nhìn thẳng vào đầu sợi quang: tia laser không nhìn thấy được nhưng làm hỏng mắt.

## Không dây

Tiện vì không cần đi dây, nhưng phủ sóng có giới hạn, dễ bị nhiễu, bị tường chắn, mọi người trong vùng phủ sóng đều "nghe" được và phải chia nhau băng thông. Vì vậy cần mã hóa (WPA2, WPA3).

Chuẩn hay gặp: **Wi-Fi** (IEEE 802.11), **Bluetooth** (IEEE 802.15, tầm gần), **WiMAX** (IEEE 802.16), **Zigbee** (IEEE 802.15.4, thiết bị IoT).

## Thực hành trong Packet Tracer

1. Đặt hai PC, hai switch và một router.
2. Nối từng cặp bằng cách **tự chọn** loại dây, không dùng chọn tự động: PC–switch dùng Copper Straight-Through, switch–switch dùng Copper Cross-Over, PC–switch qua console dùng Console.
3. Thử nối sai dây giữa PC và router (dùng cáp thẳng) rồi quan sát đèn.
4. Trên switch, kiểm tra cổng:

```text
show ip interface brief
show interfaces fastEthernet0/1
```

Đọc dòng đầu của `show interfaces`: `up, line protocol is up` là tốt. `down/down` thường do dây, cổng hoặc đầu bên kia tắt. `administratively down` là cổng bị `shutdown`.

## Kinh nghiệm thực tế

- Lỗi mạng hãy nghi phần dễ nhất trước: dây lỏng, cắm nhầm cổng, đầu RJ45 gãy lẫy.
- Dán nhãn hai đầu mỗi sợi dây. Vài phút lúc lắp đặt tiết kiệm cả buổi lúc sửa.
- Không nhìn thẳng vào đầu sợi quang đang hoạt động: ánh sáng hồng ngoại không thấy được nhưng hại mắt.

## Tự kiểm tra

1. Cáp nào nối hai switch đời cũ?
2. Đường truyền gần phòng máy bơm công suất lớn, chạy 300 m. Bạn chọn cáp gì?
3. Sắp xếp throughput, bandwidth, goodput theo thứ tự tăng dần.
4. Cổng báo `administratively down` thì sửa bằng lệnh nào?

<details markdown="1">
<summary>Đáp án</summary>

1. Crossover.
2. Cáp quang: vượt giới hạn 100 m của cáp đồng và không bị nhiễu điện từ.
3. Goodput, throughput, bandwidth.
4. `no shutdown` trong chế độ cấu hình interface.

</details>

## Thuật ngữ trong bài

| Thuật ngữ | Nghĩa |
| --- | --- |
| Attenuation | Tín hiệu yếu dần theo khoảng cách |
| Crosstalk | Nhiễu lẫn giữa các cặp dây |
| NIC | Card mạng |
| Auto-MDIX | Cổng tự điều chỉnh cho cáp thẳng hoặc chéo |

[← Buổi 4](/writeups/ccna-theory/buoi-4-wireshark-osi/) · [Buổi 6: Hệ cơ số, Packet Tracer và ICMP →](/writeups/ccna-theory/buoi-6-he-co-so-packet-tracer-va-wireshark-icmp/)
