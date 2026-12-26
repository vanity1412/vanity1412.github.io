---
layout: page-toc
title: "Buổi 46: Sóng Wi-Fi, container, EUI-64, DNS, cổng biên và AI"
permalink: /writeups/ccna-theory/buoi-46-bo-sung-de-v2/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Các ý của đề v2.0 mà những buổi trước mới nói lướt. Lệnh trong bài **chưa được chạy lại trên thiết bị**.

## 1. Sóng và nhiễu Wi-Fi

[![Nhiễu đồng kênh và nhiễu kênh lân cận](/assets/img/diagrams/ccna46-nhieu.svg)](/assets/img/diagrams/ccna46-nhieu.svg)

| Băng | Ưu | Nhược |
| --- | --- | --- |
| 2.4 GHz | Đi xa, xuyên tường tốt | Chỉ có kênh 1, 6, 11 không chồng nhau, đông |
| 5 GHz | Nhiều kênh | Đi gần hơn; một số kênh phải tránh radar (DFS) |
| 6 GHz | Rất nhiều kênh trống | Gần hơn nữa, máy cũ không hỗ trợ, bắt buộc WPA3 hoặc OWE |

- **RSSI** là độ mạnh tín hiệu thu, tính bằng dBm. Số âm càng gần 0 càng mạnh: -50 tốt, -80 yếu.
- **SNR** = tín hiệu trừ nhiễu nền. Tín hiệu -60 dBm trên nền -90 dBm cho SNR 30 dB.
- Cứ **+3 dB** là gấp đôi công suất, **+10 dB** là gấp mười.
- Kênh rộng (40, 80 MHz) nhanh hơn nhưng còn ít kênh để chia.

| Loại nhiễu | Nguyên nhân | Xử lý |
| --- | --- | --- |
| Cùng kênh | Nhiều AP dùng chung một kênh, phải chia lượt | Phân kênh xen kẽ, giảm công suất |
| Kênh kề | Kênh chồng một phần, như 1 và 3 | Chỉ dùng 1, 6, 11 |
| Không phải Wi-Fi | Lò vi sóng, Bluetooth, thiết bị không dây khác | Dời AP, chuyển sang 5 GHz |
| Vật cản | Tường bê tông, kim loại, nước hấp thụ hoặc phản xạ | Đặt lại vị trí AP |

Bảo mật: WPA2-Personal dùng PSK với AES. WPA3-Personal dùng **SAE**, chống đoán mật khẩu ngoại tuyến, và bắt buộc bảo vệ khung quản lý (PMF).

## 2. Máy ảo và container

| | Máy ảo | Container |
| --- | --- | --- |
| Gồm gì | Cả hệ điều hành khách | Ứng dụng và thư viện |
| Kernel | Riêng | Dùng chung với máy chủ |
| Khởi động | Chậm hơn | Vài giây hoặc nhanh hơn |
| Cách ly | Mạnh hơn | Nhẹ hơn |

Hypervisor **type 1** chạy thẳng trên phần cứng (ESXi), **type 2** chạy trên hệ điều hành (VirtualBox). Máy ảo nối ra ngoài qua **switch ảo**, nên cổng switch vật lý tới máy chủ thường là trunk.

## 3. EUI-64 và chia prefix IPv6

Tạo interface ID 64 bit từ MAC `001A.2B3C.4D5E`:

1. Tách đôi: `001A2B` và `3C4D5E`.
2. Chèn `FFFE` vào giữa: `001A:2BFF:FE3C:4D5E`.
3. Đảo bit thứ 7 của byte đầu: `00` thành `02`.

Kết quả: `021A:2BFF:FE3C:4D5E`.

```text
interface GigabitEthernet0/0
 ipv6 address 2001:DB8:1:1::/64 eui-64
 no shutdown
```

Kiểm tra bằng `show ipv6 interface brief`. Thấy `FF:FE` ở giữa interface ID là biết địa chỉ tạo kiểu EUI-64.

| Được cấp | Chia được | Dùng cho |
| --- | --- | --- |
| /48 | 65.536 mạng /64 | Một site lớn |
| /56 | 256 mạng /64 | Chi nhánh nhỏ, hộ gia đình |
| /64 | Một mạng | Một LAN (SLAAC cần đúng /64) |
| /127 | 2 địa chỉ | Link point-to-point |

## 4. Chẩn đoán DNS theo loại bản ghi

| Bản ghi | Trả về | Hỏng thì |
| --- | --- | --- |
| A, AAAA | IPv4, IPv6 của tên | Không vào được web bằng tên |
| CNAME | Tên chính của một bí danh | Bí danh trỏ tới tên không còn |
| MX | Máy nhận thư, số nhỏ được ưu tiên | Web chạy mà thư không tới |
| NS | Máy chủ có thẩm quyền của zone | Cả tên miền không phân giải được |
| PTR | Tên của một địa chỉ | Log hiện IP trần, máy nhận thư có thể từ chối |

```powershell
nslookup -type=mx example.com
```

Phép thử nhanh: ping được IP mà không ping được tên thì lỗi ở DNS. Thử hỏi một DNS server khác (`nslookup example.com 1.1.1.1`) để biết lỗi nằm ở server đang dùng hay ở bản ghi.

## 5. Cổng nối thiết bị biên

| Thiết bị | Kiểu cổng | Thêm |
| --- | --- | --- |
| PC, máy in, IoT | Access | PortFast, BPDU guard, port security |
| Điện thoại IP kèm PC | Access + voice VLAN | PoE, tin QoS từ điện thoại |
| AP tự chủ hoặc FlexConnect | Thường là trunk | Native VLAN cho quản trị, PoE |
| AP controller-based (local mode) | Access | Traffic đi trong tunnel CAPWAP về WLC |
| Máy chủ ảo hóa | Trunk, hay kèm LACP | `spanning-tree portfast trunk` |
| Firewall, thiết bị mạng khác | Trunk hoặc routed | Không bật PortFast nếu đầu kia là switch |

```text
interface GigabitEthernet1/0/5
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 110
 spanning-tree portfast
 spanning-tree bpduguard enable
 power inline auto
!
interface range GigabitEthernet1/0/23 - 24
 switchport mode trunk
 channel-group 1 mode active
```

Công suất PoE tối đa ở phía cấp nguồn: 802.3af 15,4 W, 802.3at 30 W, 802.3bt 60 W hoặc 90 W.

## 6. AI trong vận hành

**AI tạo sinh** trả lời theo câu hỏi. **Agentic AI** tự lập kế hoạch, gọi công cụ (chạy `show`, đọc log, gọi API), xem kết quả rồi làm bước tiếp. MCP là một giao thức chuẩn để nối AI với công cụ. Việc thay đổi cấu hình vẫn nên có người duyệt.

Một prompt tốt cho việc vận hành có:

| Thành phần | Ví dụ |
| --- | --- |
| Vai (persona) | "Bạn là kỹ sư NOC" |
| Chỉ dẫn | "Tìm nguyên nhân cổng flap" |
| Ngữ cảnh | Log đã lọc, sơ đồ rút gọn |
| Định dạng ra | "Bảng gồm nguyên nhân, cách kiểm tra" |
| Phân loại dữ liệu | Che mật khẩu, key, IP nội bộ, tên khách hàng trước khi gửi |

Câu trả lời của AI là giả thuyết. Kiểm tra bằng lệnh trước khi tin.

## Tự kiểm tra

1. SNR là bao nhiêu nếu tín hiệu -65 dBm và nhiễu -92 dBm?
2. MAC `0050.56AB.CDEF` cho interface ID EUI-64 nào?
3. Web công ty vào được nhưng không nhận được thư. Kiểm tra bản ghi nào?
4. Cổng nối AP local mode cấu hình kiểu gì?

<details markdown="1">
<summary>Đáp án</summary>

1. 27 dB.
2. `0250:56FF:FEAB:CDEF`.
3. MX, và bản ghi A/AAAA của máy mà MX trỏ tới.
4. Access.

</details>

[← Buổi 45](/writeups/ccna-theory/buoi-45-chan-doan-ket-noi/) · [Đề cương CCNA 200-301 →](/writeups/ccna-theory/de-cuong-ccna/)
