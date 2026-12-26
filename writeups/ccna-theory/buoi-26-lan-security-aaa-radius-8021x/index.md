---
layout: page-toc
title: "Buổi 26: Bảo mật LAN, AAA, RADIUS và 802.1X"
permalink: /writeups/ccna-theory/buoi-26-lan-security-aaa-radius-8021x/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Công ty có 40 router và switch, mỗi thiết bị một tài khoản `admin` riêng. Một quản trị viên nghỉ việc. Ai đi đổi mật khẩu trên cả 40 thiết bị, và làm sao biết hôm qua người đó đã gõ lệnh gì?

Học xong, bạn sẽ:

- Kể được các mối đe dọa và lớp phòng vệ trong một mạng doanh nghiệp.
- Phân biệt authentication, authorization, accounting.
- So sánh xác thực local với RADIUS và TACACS+.
- Hiểu 802.1X chặn thiết bị lạ ngay tại cổng switch.

Nguồn bài giảng: [video Buổi 26 trên YouTube](https://www.youtube.com/watch?v=fguDBZ09i_U).

## Vì sao phải bảo mật LAN?

Mạng có switch, router, PC chạy được mới là mức "kết nối được". Vận hành thật cần thêm kiểm soát.

| Mối đe dọa | Là gì | Hậu quả |
| --- | --- | --- |
| DDoS | Tấn công từ chối dịch vụ từ nhiều máy | Dịch vụ ngừng |
| Data breach | Dữ liệu bị truy cập, đánh cắp | Lộ thông tin, rắc rối pháp lý |
| Malware, ransomware | Mã độc, ví dụ WannaCry mã hóa dữ liệu đòi tiền | Mất dữ liệu, dừng hoạt động |

## Các lớp bảo vệ

| Giải pháp | Để làm gì |
| --- | --- |
| Firewall, NGFW, IDS/IPS | Bảo vệ biên mạng, lọc, phát hiện và chặn tấn công |
| VPN | Kênh mã hóa giữa chi nhánh (Hà Nội, Đà Nẵng, Sài Gòn) hoặc người làm từ xa |
| NAC | Kiểm soát ai, thiết bị nào được vào mạng |
| Endpoint protection | Chống mã độc, EDR trên máy người dùng và server |
| Email security | Chặn spam, phishing, mã độc qua thư |

Cài antivirus thôi chưa đủ. Bảo mật là nhiều lớp cộng log và chính sách.

## Xác thực local

Cách bạn đã dùng khi cấu hình SSH:

```text
username admin secret Lab-Admin-2026
line vty 0 15
 login local
```

| Ưu | Hạn chế |
| --- | --- |
| Dễ, hợp lab nhỏ | Mỗi thiết bị phải tạo user riêng |
| Không cần server | Đổi mật khẩu phải đi từng thiết bị |
| Làm phương án dự phòng tốt | Không ghi nhận tập trung ai đã làm gì |

## AAA

| Thành phần | Câu hỏi | Ví dụ |
| --- | --- | --- |
| Authentication | Bạn là ai? | Đăng nhập bằng username, password |
| Authorization | Bạn được làm gì? | Chỉ xem, hay được cấu hình |
| Accounting | Bạn đã làm gì? | Giờ đăng nhập, lệnh đã chạy |

Giống thẻ ra vào: quẹt để biết bạn là ai, thẻ quyết định mở được cửa nào, và hệ thống ghi giờ bạn vào.

### Một buổi sáng có AAA

Lan, nhân viên trực ca, SSH vào switch tầng 3:

1. **Authentication:** switch hỏi server: "Có Lan, mật khẩu này đúng không?" Server gật.
2. **Authorization:** Lan gõ `show vlan brief`, được. Lan gõ `configure terminal`, bị từ chối vì nhóm trực ca chỉ được xem.
3. **Accounting:** server ghi lại Lan vào lúc 8:02, đã gõ những lệnh nào, thoát lúc 8:10.

Tháng sau Lan chuyển công ty. Quản trị viên khóa **một** tài khoản trên server, và Lan mất quyền trên cả 40 thiết bị. Đó là câu trả lời cho câu hỏi ở đầu bài.

## RADIUS và TACACS+

[![So sánh RADIUS và TACACS+](/assets/img/diagrams/ccna26-radius-tacacs.svg)](/assets/img/diagrams/ccna26-radius-tacacs.svg)

Thay vì mỗi thiết bị tự giữ tài khoản, chúng hỏi một **AAA server**.

| | RADIUS | TACACS+ |
| --- | --- | --- |
| Nguồn | Chuẩn mở (RFC 2865) | Cisco |
| Giao thức | UDP 1812, 1813 (bản cũ 1645, 1646) | TCP 49 |
| Mã hóa | Chỉ mật khẩu | Toàn bộ nội dung |
| AAA | Gộp authentication và authorization | Tách riêng cả ba |
| Hay dùng cho | Người dùng vào mạng (Wi-Fi, 802.1X) | Quản trị thiết bị |

### Lab RADIUS trong Packet Tracer

Trên Server: **Services → AAA**, bật Service, thêm client (tên router, IP, khóa chung, loại Radius), rồi thêm user.

Trên router:

```text
username backup secret Lab-Backup-2026
aaa new-model
radius server AAA1
 address ipv4 192.168.1.10 auth-port 1645
 key Lab-Radius-Key
aaa authentication login default group radius local
line vty 0 4
 login authentication default
```

`group radius local` nghĩa là hỏi RADIUS trước, server **không trả lời** thì mới dùng tài khoản local. Nếu server trả lời "sai mật khẩu" thì không chuyển sang local.

Ở buổi học, lab này bị lỗi đăng nhập. Những thứ cần soát khi gặp:

| Kiểm tra | Lỗi hay gặp |
| --- | --- |
| Ping từ router đến server | Đứt đường |
| Khóa chung | Hai bên khác nhau |
| Client IP trên server | Không phải IP cổng router dùng để gửi |
| Port | Server và router lệch 1645/1812 |
| Loại server | Server chọn Tacacs mà router cấu hình radius |

Phiên bản IOS cũ trong Packet Tracer có thể dùng cú pháp `radius-server host 192.168.1.10 key ...`.

### Cấu hình TACACS+

Cách làm giống RADIUS, chỉ đổi tên:

```text
tacacs server TAC1
 address ipv4 192.168.1.10
 key Lab-Tacacs-Key
aaa authentication login default group tacacs+ local
aaa authorization exec default group tacacs+ local
aaa accounting exec default start-stop group tacacs+
```

Ba dòng cuối đúng là ba chữ A: ai được vào, được quyền gì, và ghi lại giờ vào giờ ra. Trong Packet Tracer, nhớ chọn loại **Tacacs** cho client ở **Services → AAA** của Server.

## 802.1X

[![Ba vai trò trong 802.1X](/assets/img/diagrams/ccna26-8021x.svg)](/assets/img/diagrams/ccna26-8021x.svg)

Xác thực **trước khi** cổng được dùng. Ba vai:

| Vai | Là ai |
| --- | --- |
| Supplicant | Máy người dùng |
| Authenticator | Switch hoặc access point |
| Authentication server | RADIUS |

Hình dung cổng switch như cửa quán bar có bảo vệ. Khách (supplicant) đứng ngoài cửa. Bảo vệ (authenticator) không tự biết ai trong danh sách, chỉ cầm giấy tờ của khách và gọi bộ đàm hỏi quản lý (RADIUS).

Trình tự khi bạn cắm dây:

1. Cổng lên nhưng ở trạng thái **unauthorized**: chỉ frame **EAPOL** đi qua. DHCP hay ping đều bị chặn.
2. Switch hỏi danh tính (EAP-Request/Identity), máy trả lời.
3. Switch bóc lớp EAPOL, bọc nội dung vào gói RADIUS rồi gửi server. Nó là người đưa thư, không tự chấm đúng sai.
4. Server và máy trao đổi tiếp qua switch cho đến khi có kết quả.
5. Server đồng ý: cổng chuyển sang **authorized**, có thể kèm gán VLAN. Rút dây ra là cổng quay về bước 1.

Khác biệt so với port security: port security hỏi "MAC này là gì", thứ giả được trong vài giây. 802.1X hỏi "bạn là ai, chứng minh đi". Đây là nền của NAC và của Wi-Fi WPA2/WPA3-Enterprise.

## Kinh nghiệm thực tế

- Luôn giữ một tài khoản local dự phòng, và **thử** nó.
- Trước khi gõ `aaa new-model` trên thiết bị thật, mở sẵn một phiên console. Sai phương thức xác thực là tự khóa mình.
- Mỗi người một tài khoản. Dùng chung `admin` thì accounting vô nghĩa.

## Tự kiểm tra

1. Giới hạn một user chỉ được xem cấu hình là chữ A nào?
2. RADIUS và TACACS+, cái nào mã hóa toàn bộ gói?
3. Trong 802.1X, switch đóng vai gì?

<details markdown="1">
<summary>Đáp án</summary>

1. Authorization.
2. TACACS+.
3. Authenticator.

</details>

[← Buổi 25](/writeups/ccna-theory/buoi-25-dhcp-relay-hsrp-static-routing-review/) · [Buổi 27: Tấn công Layer 2 và port security →](/writeups/ccna-theory/buoi-27-layer2-attacks-port-security/)
