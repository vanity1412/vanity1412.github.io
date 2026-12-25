---
layout: page-toc
title: "CCNA 15 - Lý thuyết tổng hợp Wireless và WLAN"
permalink: /writeups/ccna-packet-tracer-writeups/15-wireless-wlan/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab WLAN.

## 1. Kiến Trúc

| Kiểu | Đặc điểm |
| --- | --- |
| Router không dây gia đình | Router, switch, AP và DHCP trong một hộp |
| Autonomous AP | Mỗi AP cấu hình riêng |
| Lightweight AP và WLC | WLC cấu hình tập trung, AP nối về qua CAPWAP |

## 2. Băng Tần Và Kênh

2.4 GHz đi xa hơn nhưng chỉ có ba kênh không chồng nhau: 1, 6, 11. 5 GHz nhiều kênh hơn, xuyên tường kém hơn.

## 3. Bảo Mật

| Chế độ | Xác thực bằng | Phù hợp |
| --- | --- | --- |
| WPA2 Personal (PSK) | Một passphrase chung | Gia đình, văn phòng nhỏ |
| WPA2 Enterprise (802.1X) | Tài khoản riêng qua RADIUS | Doanh nghiệp |

Dùng AES. WEP và TKIP đã lỗi thời. Đổi mật khẩu quản trị mặc định của router.

## 4. Trên WLC

Một WLAN gắn với một interface động, interface đó thuộc một VLAN. Đường nối AP, WLC và router phải mang đủ các VLAN này.

## 5. Khi Không Kết Nối Được

1. Đúng SSID và đúng chữ hoa chữ thường.
2. Cùng kiểu bảo mật và passphrase.
3. Nhận được IP chưa, có phải `169.254.x.x` không.
4. WLAN đã `Enabled` chưa, gắn đúng interface chưa.
5. AP đã join WLC chưa.

## 6. Sóng Và Định Danh

- **BSS** là một AP và các client của nó, nhận diện bằng BSSID (MAC của radio). **ESS** là nhiều AP chung một SSID để roaming.
- Tín hiệu yếu dần theo khoảng cách và vật cản. Đo bằng RSSI và SNR.
- Nhiễu đến từ kênh trùng hoặc chồng nhau, và thiết bị khác ở 2.4 GHz như lò vi sóng, Bluetooth.

## 7. WPA, WPA2 Và WPA3

| Chuẩn | Mã hóa | Ghi chú |
| --- | --- | --- |
| WPA | TKIP | Lỗi thời |
| WPA2 | AES-CCMP | Personal dùng PSK, Enterprise dùng 802.1X |
| WPA3 | AES-CCMP hoặc GCMP | Personal dùng SAE chống dò passphrase offline, bắt buộc PMF |

## 8. Kiến Trúc Cisco Và Chế Độ AP

Lightweight AP chia việc với WLC (split-MAC): AP lo phần thời gian thực, WLC lo xác thực, roaming, cấu hình.

| Chế độ | AP làm gì |
| --- | --- |
| Local | Mặc định, đưa traffic về WLC qua CAPWAP |
| FlexConnect | Chuyển traffic tại chỗ, hợp cho chi nhánh |
| Monitor | Chỉ nghe, không phục vụ client |
| Sniffer | Bắt gói gửi về máy phân tích |
| Rogue detector | Phát hiện AP lạ từ phía mạng dây |
| Bridge | Nối hai mạng không dây |

WLC nối switch bằng trunk, gộp nhiều cổng thì dùng LAG (phía switch đặt `mode on` với WLC AireOS). QoS profile trên WLAN gồm Platinum (thoại), Gold (video), Silver (mặc định), Bronze (nền).

## 9. Tham Khảo

- Đề bài Packet Tracer 13.1 đến 13.5 của Cisco Networking Academy.
- [RFC 5415 - CAPWAP Protocol Specification](https://www.rfc-editor.org/rfc/rfc5415)
