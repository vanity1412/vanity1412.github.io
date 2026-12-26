---
layout: page-toc
title: "Buổi 42: Wi-Fi doanh nghiệp với WLC và lightweight AP"
permalink: /writeups/ccna-theory/buoi-42-wifi-doanh-nghiep-wlc-ap/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Ở nhà bạn có một router Wi-Fi, đổi mật khẩu mất hai phút. Bây giờ thử với một trường học có 120 chiếc AP. Đăng nhập 120 lần? Và khi sinh viên vừa đi vừa gọi video từ tầng 1 lên tầng 3, ai lo cho cuộc gọi không đứt?

Buổi này nói về cách doanh nghiệp giải hai bài toán đó. Phần sóng và bảo mật cơ bản đã có ở [Buổi 28](/writeups/ccna-theory/buoi-28-l2-mitigation-wireless-lan/), phần router gia đình ở [Buổi 29](/writeups/ccna-theory/buoi-29-wireless-lan-wrt300n-packettracer/).

Học xong, bạn sẽ:

- Chọn được kênh cho nhiều AP mà không tự gây nhiễu.
- Phân biệt autonomous, lightweight, FlexConnect và cloud.
- Biết cổng switch nối AP và WLC phải là access hay trunk.
- Tạo được một WLAN trên giao diện WLC và biết từng mục để làm gì.

## Sóng: chọn kênh cho đúng

[![Kênh không chồng lấn ở các băng tần Wi-Fi](/assets/img/diagrams/ccna42-kenh.svg)](/assets/img/diagrams/ccna42-kenh.svg)

### Vì sao 2,4 GHz chỉ có ba kênh dùng được?

Các kênh 2,4 GHz cách nhau 5 MHz, nhưng mỗi kênh phát rộng khoảng 20 MHz. Giống những chiếc xe tải rộng bốn làn chạy trên đường kẻ vạch từng làn: muốn không quệt nhau phải cách nhau năm làn. Vì vậy chỉ có **1, 6, 11**.

"Tôi chọn kênh 3 cho khỏi đụng ai" là ý tồi. Kênh 3 đè lên **cả** kênh 1 lẫn kênh 6. Hai AP **cùng** kênh còn nghe hiểu nhau và nhường nhau. Hai AP **chồng một phần** thì chỉ thấy bên kia là tiếng ồn.

| Loại nhiễu | Khi nào | Hậu quả |
| --- | --- | --- |
| Co-channel | Hai AP cùng kênh, nghe được nhau | Phải chia lượt, chậm đi |
| Adjacent-channel | Hai kênh chồng một phần (1 và 3) | Hỏng frame, gửi lại liên tục |
| Không phải Wi-Fi | Lò vi sóng, Bluetooth, camera không dây | Nhiễu thất thường ở 2,4 GHz |

### Ba băng tần

| | 2,4 GHz | 5 GHz | 6 GHz |
| --- | --- | --- | --- |
| Tầm phủ | Xa nhất | Vừa | Gần nhất |
| Số kênh không chồng nhau | 3 | Nhiều (tùy quốc gia) | Rất nhiều |
| Mức đông đúc | Rất đông | Vừa | Ít |
| Chuẩn | Wi-Fi 4, 6, 7 | Wi-Fi 4, 5, 6, 7 | Wi-Fi 6E, 7 |
| Bảo mật | WPA2, WPA3 | WPA2, WPA3 | Bắt buộc WPA3 (hoặc OWE cho mạng mở) |

Kênh rộng hơn (40, 80, 160 MHz) thì nhanh hơn nhưng **số kênh còn lại ít đi**. Văn phòng nhiều AP thường dùng 20 hoặc 40 MHz: mười AP mỗi cái một kênh riêng tốt hơn mười AP siêu nhanh giẫm lên nhau.

### RSSI và SNR

- **RSSI**: tín hiệu mạnh cỡ nào, tính bằng dBm, luôn âm. Càng **gần 0** càng mạnh: −50 tốt hơn −75.
- **SNR**: tín hiệu cao hơn tiếng ồn bao nhiêu dB. RSSI −65 với nền nhiễu −90 cho SNR 25 dB.

Nói chuyện trong thư viện thì thầm cũng nghe, còn trong quán bar hét vẫn không rõ. Cái quyết định là khoảng cách giữa giọng bạn và tiếng ồn, tức là SNR. Mốc thiết kế thường gặp cho thoại là khoảng −67 dBm và SNR 25 dB.

## Bốn kiểu kiến trúc

| Kiểu | Bộ não ở đâu | Hợp với |
| --- | --- | --- |
| **Autonomous** | Trong từng AP | Vài AP |
| **Lightweight + WLC** | WLC trong trụ sở | Tòa nhà, trường học |
| **FlexConnect** | WLC ở trụ sở, AP ở chi nhánh | Chi nhánh nhỏ qua WAN |
| **Cloud-managed** (Cisco Meraki) | Dashboard trên Internet | Nhiều điểm nhỏ, ít người IT |

Với kiểu cloud, dữ liệu của người dùng **không** chạy lên cloud. Chỉ cấu hình và số liệu giám sát đi lên đó. Mất Internet, Wi-Fi nội bộ vẫn chạy, chỉ là bạn tạm không chỉnh được.

### Split-MAC và CAPWAP

Với lightweight AP, công việc được chẻ đôi:

| AP làm (cần nhanh tức thì) | WLC làm (cần nhìn toàn cục) |
| --- | --- |
| Phát beacon, trả ACK | Xác thực, liên kết client |
| Mã hóa, giải mã sóng | Roaming giữa các AP |
| Đệm frame cho máy đang ngủ | Chọn kênh, công suất cho cả tòa nhà |

Vì sao không đưa hết về WLC? ACK phải trả trong vài **micro giây**, chạy một vòng về WLC là quá muộn. Ngược lại, một AP không thể tự biết 119 AP kia đang dùng kênh nào.

Hai bên nói chuyện qua đường hầm **CAPWAP**:

| Đường | Cổng | Chở |
| --- | --- | --- |
| Control | UDP 5246 | Cấu hình, luôn mã hóa (DTLS) |
| Data | UDP 5247 | Frame của người dùng |

### Đi theo một gói tin

Laptop ở tầng 3 (VLAN 20) gửi gói ra Internet, AP ở **local mode**:

1. Laptop phát frame Wi-Fi tới AP.
2. AP bọc cả frame đó vào CAPWAP, gửi tới IP của WLC. Switch ở giữa chỉ thấy một gói IP từ AP đến WLC, nằm trong VLAN **quản lý AP**.
3. WLC mở bọc, chuyển thành frame Ethernet và gắn tag VLAN 20.
4. Frame ra trunk của WLC, tới gateway VLAN 20 rồi ra Internet.

Từ đây suy ra được luôn cách cấu hình cổng switch, không cần học thuộc:

| Cổng nối tới | Kiểu cổng | Vì sao |
| --- | --- | --- |
| AP local mode | **Access** (VLAN quản lý AP) | Mọi VLAN người dùng đã nằm trong đường hầm |
| AP FlexConnect có chuyển mạch tại chỗ | **Trunk** | AP tự thả từng SSID ra đúng VLAN |
| Autonomous AP nhiều SSID | **Trunk** | Như trên |
| WLC | **Trunk**, thường gộp LAG | WLC thả mọi VLAN người dùng ra đây |

## Các chế độ của AP

| Chế độ | AP làm gì |
| --- | --- |
| **Local** | Mặc định. Phục vụ client, đưa lưu lượng về WLC |
| **FlexConnect** | Có thể chuyển lưu lượng ngay tại chi nhánh |
| **Monitor** | Không phục vụ client, chuyên nghe để phát hiện AP lạ |
| **Sniffer** | Bắt frame Wi-Fi gửi về máy chạy Wireshark |
| **Rogue detector** | Nghe phía dây xem AP lạ có cắm vào mạng mình không (AP đời mới đã bỏ) |
| **Bridge/Mesh** | Nối không dây giữa các AP hoặc hai tòa nhà |
| **SE-Connect** | Phân tích phổ, tìm nguồn nhiễu |

Vì sao có FlexConnect? Chi nhánh Cần Thơ in một trang ra máy in cách ba mét. Ở local mode, dữ liệu chạy ra WLC tại TP.HCM rồi quay về Cần Thơ. Tốn WAN vô ích, và WAN đứt là Wi-Fi cũng mất. FlexConnect cho dữ liệu đi thẳng tại chỗ, và vẫn tiếp tục phục vụ khi mất liên lạc với WLC.

## WLC nối vào mạng thế nào

[![AP lightweight nối WLC bằng đường hầm CAPWAP](/assets/img/diagrams/ccna42-capwap.svg)](/assets/img/diagrams/ccna42-capwap.svg)

Cổng vật lý trên WLC:

| Cổng | Dùng để |
| --- | --- |
| Distribution system port | Chở dữ liệu, nối switch bằng trunk |
| Service port | Quản lý riêng khi mạng chính hỏng |
| Console | Cấu hình lần đầu |
| Redundancy port | Nối hai WLC dự phòng |

Interface logic (theo kiểu WLC AireOS mà Packet Tracer mô phỏng):

| Interface | Dùng để |
| --- | --- |
| Management | IP quản trị, nói chuyện với RADIUS |
| Dynamic | Mỗi cái ứng với một VLAN người dùng |
| Virtual | IP giả dùng cho trang đăng nhập khách và DHCP relay |

**LAG** gộp nhiều cổng của WLC thành một. WLC AireOS không nói LACP hay PAgP, nên phía switch phải dùng `on`:

```text
interface range g1/0/1 - 2
 channel-group 5 mode on
interface port-channel 5
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
!
interface g1/0/10
 description AP-Tang3 local mode
 switchport mode access
 switchport access vlan 99
 spanning-tree portfast
```

Dòng Catalyst 9800 chạy IOS XE thì hỗ trợ cả LACP. Xem kỹ tài liệu của đúng thiết bị bạn có.

### Truy cập để quản trị

| Cách | Mã hóa | Nên dùng |
| --- | --- | --- |
| Telnet, HTTP | Không | Không |
| SSH, HTTPS | Có | Có |
| Console | Tại chỗ | Dự phòng |
| TACACS+ / RADIUS | | Mỗi người một tài khoản, có nhật ký |
| Cloud | HTTPS | Với thiết bị cloud-managed |

### AP tìm WLC bằng cách nào?

AP mới cắm vào chưa biết gì. Nó xin IP qua DHCP rồi thử lần lượt: hỏi broadcast trong subnet, dùng địa chỉ WLC đã nhớ, đọc **DHCP option 43**, và hỏi DNS tên `CISCO-CAPWAP-CONTROLLER.<tên miền>`. AP khác subnet với WLC mà thiếu cả option 43 lẫn DNS thì nằm im mãi.

## Tạo WLAN trên giao diện WLC

Ví dụ: SSID `NhanVien`, VLAN 20, WPA2-PSK.

**1. Tạo interface.** Vào **CONTROLLER → Interfaces → New**. Đặt tên `vlan20`, VLAN ID `20`, rồi điền IP, mask, gateway và DHCP server.

**2. Tạo WLAN.** Vào **WLANs → Create New → Go**. Điền Profile Name và SSID.

**3. Tab General.** Tích **Enabled** và chọn Interface là `vlan20`. Quên tích Enabled là lỗi phổ biến nhất, vì mọi thứ khác đều đúng mà điện thoại không thấy mạng.

**4. Tab Security → Layer 2.** Chọn **WPA+WPA2**, tích **WPA2 Policy** với **AES**, bật **PSK** và nhập passphrase (8 đến 63 ký tự ASCII). Với Enterprise thì bật **802.1X** thay cho PSK, rồi chọn RADIUS server ở tab **AAA Servers**.

**5. Tab QoS.** Chọn mức ưu tiên:

| Profile | Dành cho |
| --- | --- |
| Platinum | Thoại |
| Gold | Video |
| Silver | Mặc định |
| Bronze | Nền, mạng khách |

**6. Tab Advanced.** Vài mục hay gặp:

| Mục | Để làm gì |
| --- | --- |
| Client Exclusion | Tạm chặn máy đăng nhập sai nhiều lần |
| Session Timeout | Bắt xác thực lại sau một khoảng thời gian |
| P2P Blocking | Không cho client thấy nhau, hợp mạng khách |
| FlexConnect Local Switching | Chuyển mạch tại chi nhánh |

Bấm **Apply**, sau đó **Save Configuration**.

## WPA, WPA2, WPA3

[![Bắt tay bốn bước của WPA2](/assets/img/diagrams/ccna42-4way.svg)](/assets/img/diagrams/ccna42-4way.svg)

| | WPA | WPA2 | WPA3 |
| --- | --- | --- | --- |
| Mã hóa | TKIP | AES-CCMP | AES-CCMP, GCMP |
| Personal | PSK | PSK | **SAE** |
| Enterprise | 802.1X | 802.1X | 802.1X, có mức 192 bit |
| Bảo vệ frame quản lý (PMF) | Không | Tùy chọn | **Bắt buộc** |

Vì sao SAE hơn PSK? Với WPA2-PSK, kẻ xấu chỉ cần bắt **một lần** bắt tay lúc bạn vào mạng, rồi mang về nhà đoán hàng triệu mật khẩu mà không ai hay biết. Với SAE, mỗi lần đoán phải thử trực tiếp với AP. Chậm hơn rất nhiều và dễ bị phát hiện.

PMF chặn trò gửi frame "ngắt kết nối" giả để đá người khác khỏi mạng.

## Phá án: có Wi-Fi mà không có mạng

Nhân viên tầng 3 báo: thấy SSID `NhanVien`, nhập mật khẩu được, nhưng không vào web được. Tầng 1 vẫn bình thường.

1. Xem IP của máy: `169.254.18.7`. Vậy là **không xin được DHCP**. Mật khẩu đúng rồi, đừng sửa mật khẩu nữa.
2. Tầng 1 dùng cùng WLC, cùng SSID mà chạy tốt. Loại WLC và DHCP server.
3. Tầng 3 khác ở đâu? AP tầng 3 đang chạy **FlexConnect** với local switching, còn cổng switch là **access** VLAN 99.
4. AP thả frame có tag VLAN 20 ra cổng access, và switch bỏ chúng.

Cách sửa: đổi cổng thành trunk cho VLAN 20 và 99 (native 99), hoặc đưa AP về local mode nếu nó không nằm ở chi nhánh.

## Thực hành

- [Lab 73: 13.2.7 Configure a Basic WLAN on the WLC](/writeups/ccna-packet-tracer-writeups/00-full-lab-tu-dau-den-cuoi/lab-73/)
- [Lab 76: 13.3.12 Configure a WPA2 Enterprise WLAN on the WLC](/writeups/ccna-packet-tracer-writeups/00-full-lab-tu-dau-den-cuoi/lab-76/)
- [Lab 77: 13.4.5 Troubleshoot WLAN Issues](/writeups/ccna-packet-tracer-writeups/00-full-lab-tu-dau-den-cuoi/lab-77/)

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Không thấy SSID | WLAN chưa Enabled, tắt broadcast SSID, máy không hỗ trợ băng tần đó |
| Thấy SSID, không vào được | Sai passphrase, lệch kiểu bảo mật, RADIUS không trả lời |
| Vào được, IP `169.254.x.x` | VLAN thiếu trên trunk, sai interface, DHCP |
| Đầy vạch sóng mà chậm | Trùng kênh, quá nhiều client, SNR thấp |
| AP không lên WLC | Không có IP, thiếu option 43 hoặc DNS, firewall chặn UDP 5246, 5247 |
| Điện thoại cũ không vào được | WLAN chỉ bật WPA3 |

## Kinh nghiệm thực tế

- Sóng yếu thì đừng vội tăng công suất AP. AP nói to hơn nhưng điện thoại vẫn nói nhỏ như cũ, nên máy thấy đầy vạch mà gửi lên không tới. Thường phải thêm AP hoặc đổi vị trí.
- Đừng tạo quá nhiều SSID. Mỗi SSID đều phát beacon liên tục và ăn bớt thời gian sóng. Ba hoặc bốn là đủ cho đa số nơi.
- Mạng khách luôn để VLAN riêng, chặn đường vào mạng nội bộ bằng ACL.
- Khảo sát sóng khi đã có đồ đạc và có người. Phòng trống cho số đẹp hơn thực tế.

## Tự kiểm tra

1. Vì sao không nên đặt AP ở kênh 3?
2. Cổng switch nối AP local mode là access hay trunk?
3. CAPWAP dùng những cổng nào?
4. RSSI −55 và −72, cái nào mạnh hơn?
5. Chi nhánh muốn Wi-Fi vẫn chạy khi đứt WAN thì dùng chế độ nào?

<details markdown="1">
<summary>Đáp án</summary>

1. Kênh 3 chồng lên cả kênh 1 và kênh 6.
2. Access.
3. UDP 5246 (control) và 5247 (data).
4. −55.
5. FlexConnect với local switching.

</details>

## Tham khảo

- [RFC 5415: CAPWAP Protocol Specification](https://www.rfc-editor.org/rfc/rfc5415)
- [NetworkLessons: Cisco Wireless AP Modes](https://networklessons.com/wireless/cisco-wireless-ap-modes)

[← Buổi 41](/writeups/ccna-theory/buoi-41-vpn-ipsec-bao-mat-nang-cao/) · [Buổi 43: Kiến trúc mạng và ảo hóa →](/writeups/ccna-theory/buoi-43-kien-truc-mang-ao-hoa-cloud-vrf/)
