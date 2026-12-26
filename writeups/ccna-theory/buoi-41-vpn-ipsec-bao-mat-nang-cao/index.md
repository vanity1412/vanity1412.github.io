---
layout: page-toc
title: "Buổi 41: VPN IPsec và bảo mật nâng cao"
permalink: /writeups/ccna-theory/buoi-41-vpn-ipsec-bao-mat-nang-cao/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Chi nhánh Đà Nẵng cần mở file trên server ở Hà Nội. Thuê đường truyền riêng thì đắt. Đi qua Internet thì rẻ, nhưng dữ liệu kế toán sẽ chạy qua thiết bị của những người bạn không hề quen. **VPN** giải bài toán đó: đi trên đường công cộng, trong một chiếc xe kín.

Học xong, bạn sẽ:

- Giải thích được IPsec bảo vệ dữ liệu bằng cách nào.
- Phân biệt site-to-site với remote access, tunnel mode với transport mode.
- Dùng đúng root guard, loop guard, storm control và RA guard.
- Nói được vì sao mật khẩu mạnh vẫn chưa đủ.

## Phần 1: VPN IPsec

[![Đàm phán IPsec qua IKE](/assets/img/diagrams/ccna41-ike.svg)](/assets/img/diagrams/ccna41-ike.svg)

[![Gói IPsec ESP ở transport mode và tunnel mode](/assets/img/diagrams/ccna41-esp.svg)](/assets/img/diagrams/ccna41-esp.svg)

### VPN phải bảo đảm bốn điều

| Yêu cầu | Câu hỏi | Làm bằng |
| --- | --- | --- |
| Bí mật (confidentiality) | Người khác có đọc được không? | Mã hóa, ví dụ AES |
| Toàn vẹn (integrity) | Có ai sửa dọc đường không? | Băm, ví dụ SHA-256 (HMAC) |
| Xác thực (authentication) | Bên kia đúng là chi nhánh mình không? | Khóa chung (PSK) hoặc chứng chỉ số |
| Chống phát lại (anti-replay) | Có ai ghi lại gói cũ rồi gửi lại không? | Đánh số thứ tự |

Vì sao cần điều thứ tư? Kẻ xấu không đọc được gói "chuyển 10 triệu", nhưng nếu chép lại và gửi thêm năm lần thì sao? Số thứ tự giúp bên nhận nhận ra gói đã dùng rồi.

### Các mảnh ghép của IPsec

IPsec không phải một giao thức mà là một bộ.

| Mảnh | Việc | Chạy trên |
| --- | --- | --- |
| **IKE** (nên dùng IKEv2) | Hai bên nhận mặt nhau, thống nhất thuật toán, tạo khóa | UDP 500 |
| **ESP** | Chở dữ liệu: mã hóa, xác thực, chống phát lại | IP protocol 50 |
| **AH** | Chỉ xác thực, **không mã hóa** | IP protocol 51 |

Thực tế gần như luôn dùng ESP. AH vừa không mã hóa, vừa không đi qua NAT được: nó xác thực cả địa chỉ IP bên ngoài, mà việc của NAT chính là sửa địa chỉ đó.

ESP cũng vướng với PAT vì **không có số port** để PAT phân biệt. Cách giải là **NAT Traversal**: phát hiện có NAT ở giữa thì bọc ESP trong **UDP 4500**. Mở firewall cho VPN mà quên UDP 4500 là lỗi kinh điển.

Trình tự khi hai router dựng đường hầm:

1. Có gói cần bảo vệ (LAN này gửi sang LAN kia).
2. IKE: hai bên thống nhất thuật toán, trao đổi Diffie-Hellman để cùng tính ra một khóa mà **không gửi khóa đó qua mạng**.
3. Hai bên xác thực nhau bằng PSK hoặc chứng chỉ.
4. Thỏa thuận tham số cho đường chở dữ liệu. Mỗi thỏa thuận gọi là một **SA** (Security Association).
5. Dữ liệu chạy trong ESP. Hết hạn thì tạo khóa mới.

### Tunnel mode và transport mode

```text
Gói gốc:         [IP gốc][TCP][Dữ liệu]

Transport mode:  [IP gốc][ESP][TCP][Dữ liệu]
                              └── mã hóa ──┘

Tunnel mode:     [IP mới][ESP][IP gốc][TCP][Dữ liệu]
                              └────── mã hóa ──────┘
```

**Transport** giống gửi thư trong phong bì dán kín: không ai đọc được nội dung, nhưng vẫn thấy ai gửi cho ai. **Tunnel** bỏ nguyên phong bì đó vào một thùng hàng, ngoài thùng chỉ ghi địa chỉ hai bưu cục.

Site-to-site thường dùng tunnel mode, vì địa chỉ `192.168.x.x` bên trong không đi trên Internet được. Phần IP mới dùng địa chỉ public của hai router. Transport mode dùng khi hai đầu tự nói chuyện với nhau, hoặc khi đã có GRE bọc bên ngoài.

### Site-to-site và remote access

| | Site-to-site | Remote access |
| --- | --- | --- |
| Nối | Mạng với mạng | Một người với mạng |
| Đầu cuối | Hai router hoặc firewall | Phần mềm trên laptop và firewall |
| Người dùng có biết không | Không, cứ dùng như mạng nội bộ | Có, phải bật và đăng nhập |
| Kết nối | Thường luôn sẵn | Khi cần |
| Ví dụ | Hà Nội – Đà Nẵng | Nhân viên làm ở nhà |

Remote access còn hay dùng **TLS** (cổng 443) thay cho IPsec, vì mạng khách sạn, quán cà phê hiếm khi chặn cổng này.

### GRE đi kèm IPsec để làm gì?

IPsec kiểu cổ điển chỉ chở unicast, trong khi OSPF gửi Hello bằng **multicast**. **GRE** thì chở được gần như mọi thứ nhưng không mã hóa. Ghép lại: GRE bọc OSPF, IPsec bọc GRE. Nhờ vậy hai chi nhánh chạy OSPF với nhau qua Internet mà vẫn kín.

## Phần 2: Bảo vệ STP kỹ hơn

[Buổi 28](/writeups/ccna-theory/buoi-28-l2-mitigation-wireless-lan/) đã có BPDU Guard cho cổng người dùng. Còn cổng nối giữa các switch thì sao?

| Tính năng | Chống chuyện gì | Đặt ở đâu | Khi kích hoạt |
| --- | --- | --- | --- |
| **BPDU guard** | Ai đó cắm switch vào ổ mạng | Cổng PortFast | Cổng `err-disabled` |
| **Root guard** | Switch lạ cướp vai trò root | Cổng nhìn về phía switch **không bao giờ** được làm root | `root-inconsistent`, tự hồi khi BPDU mạnh hơn ngừng đến |
| **Loop guard** | Cổng đang chặn tưởng nhầm là đã an toàn | Root port, alternate port | `loop-inconsistent`, tự hồi khi có BPDU lại |
| **BPDU filter** | (Không phải bảo vệ) ngừng gửi, nhận BPDU | Rất hiếm khi dùng | Dễ gây loop |

**Root guard:** khách hàng thuê một phòng trong tòa nhà của bạn, họ mang switch riêng tới, và nó tình cờ có priority thấp hơn. Không có root guard, toàn bộ lưu lượng tòa nhà bỗng đi vòng qua chiếc switch của khách.

**Loop guard** khó hình dung hơn. Một cổng đang chặn vì nó **đều đặn nghe BPDU** từ phía bên kia. Giả sử sợi quang hỏng một chiều: bên kia vẫn gửi, bên này không nhận được. Cổng nghĩ: "Hết người rồi, mình mở ra được." Nó mở, và tạo ra đúng vòng lặp mà STP đang ngăn. Loop guard dạy nó nghĩ ngược lại: đang nghe thấy mà bỗng im lặng thì **đáng ngờ**, hãy giữ nguyên trạng thái chặn.

```text
interface g0/1
 spanning-tree guard root
interface g0/2
 spanning-tree guard loop

! hoặc bật loop guard cho cả switch
spanning-tree loopguard default
```

Hai tính năng này không dùng chung trên một cổng. Xem cổng nào đang bị giữ: `show spanning-tree inconsistentports`.

## Phần 3: Storm control và RA guard

**Storm control** đặt ngưỡng cho broadcast, multicast hoặc unicast trên từng cổng. Một card mạng hỏng phun broadcast liên tục sẽ bị cắt ở chính cổng đó, thay vì kéo cả VLAN xuống theo.

```text
interface range fa0/1 - 20
 storm-control broadcast level 5.00
 storm-control action shutdown
```

`5.00` là 5% băng thông của cổng. Không ghi `action` thì switch chỉ bỏ phần vượt ngưỡng; `shutdown` thì đưa cổng vào `err-disabled`. Xem bằng `show storm-control broadcast`.

**RA guard** là bản IPv6 của DHCP snooping. Nhớ lại [Buổi 13](/writeups/ccna-theory/buoi-13-ipv6/): máy tính tin **mọi** Router Advertisement nghe được. Một laptop chỉ cần gửi RA giả là cả VLAN lấy nó làm gateway. Đáng ngại hơn, chuyện này xảy ra cả ở công ty "không dùng IPv6", vì Windows, macOS và điện thoại đều bật IPv6 sẵn.

```text
ipv6 nd raguard policy NGUOIDUNG
 device-role host
interface range fa0/1 - 20
 ipv6 nd raguard attach-policy NGUOIDUNG
```

`device-role host` nghĩa là: phía sau cổng này chỉ có máy tính, thấy RA đi vào thì bỏ.

Gom lại, mỗi tính năng chống một kiểu nói dối:

| Kẻ xấu nói | Ai vạch mặt |
| --- | --- |
| "Tôi có 5.000 địa chỉ MAC" | Port security |
| "Tôi là DHCP server" | DHCP snooping |
| "IP gateway là của tôi" | Dynamic ARP Inspection |
| "Tôi là router IPv6" | RA guard |
| "Tôi là switch" | BPDU guard |
| "Tôi là root" | Root guard |

## Phần 4: Con người và mật khẩu

### Bốn từ hay bị lẫn

Lấy ví dụ một ngôi nhà:

| Từ | Nghĩa | Ngôi nhà | Mạng |
| --- | --- | --- | --- |
| Vulnerability | Điểm yếu | Khóa cửa bị gãy | IOS chưa vá |
| Threat | Mối nguy có thể lợi dụng điểm yếu | Có trộm trong khu | Nhóm tấn công đang quét mạng |
| Exploit | Cách khai thác cụ thể | Dùng thanh sắt cạy đúng ổ khóa đó | Đoạn mã tấn công lỗi đó |
| Mitigation | Biện pháp giảm rủi ro | Thay khóa, lắp camera | Cập nhật, đặt ACL |

### Vì sao mật khẩu mạnh vẫn chưa đủ?

Mật khẩu 20 ký tự vẫn mất nếu bạn gõ nó vào một trang giả. **MFA** (xác thực nhiều yếu tố) đòi ít nhất hai thứ **khác loại**:

| Loại | Ví dụ |
| --- | --- |
| Thứ bạn **biết** | Mật khẩu, mã PIN |
| Thứ bạn **có** | Điện thoại, khóa bảo mật, thẻ |
| Thứ thuộc về **chính bạn** | Vân tay, khuôn mặt (sinh trắc học) |

Mật khẩu cộng câu hỏi bí mật **không phải** MFA, vì cả hai đều là thứ bạn biết. Mã gửi về điện thoại cũng có thể bị lừa lấy, còn khóa bảo mật kiểu FIDO2 chống trang giả tốt hơn nhiều. **Chứng chỉ số** thì thay hẳn mật khẩu: máy chứng minh nó giữ khóa riêng mà không gửi khóa đó đi, hay dùng với [802.1X](/writeups/ccna-theory/buoi-26-lan-security-aaa-radius-8021x/).

Chính sách mật khẩu nên có: độ dài tối thiểu, không dùng lại giữa các nơi, dùng trình quản lý mật khẩu, đổi ngay khi nghi lộ.

### Ba phần của một chương trình bảo mật

- **Nâng cao nhận thức** (awareness): ai cũng biết phishing trông thế nào.
- **Đào tạo** (training): dạy kỹ năng theo từng vai trò, ví dụ quy trình báo cáo cho nhân viên trực.
- **Kiểm soát ra vào** (physical access control): khóa phòng máy, thẻ từ, camera, sổ khách. Người chạm được vào cổng console thì gần như làm chủ thiết bị.

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| VPN không dựng được | Hai bên lệch thuật toán hoặc PSK, firewall chặn UDP 500, 4500 |
| VPN lên mà không có dữ liệu | Lưu lượng cần bảo vệ khai lệch nhau, hoặc NAT dịch mất địa chỉ trước khi vào VPN |
| Web nhỏ được, tải file lớn thì treo | Gói bị phình vì thêm header, vượt MTU |
| Cổng uplink `root-inconsistent` | Có switch phía sau đòi làm root |
| Cổng người dùng `err-disabled` | BPDU guard, port security hoặc storm control: xem `show interfaces status err-disabled` |

## Kinh nghiệm thực tế

- Khi chọn thuật toán cho VPN, tránh DES, 3DES, MD5 và các nhóm Diffie-Hellman nhỏ (1, 2, 5). Chúng còn trong menu nhưng không nên dùng nữa.
- Đo mức broadcast bình thường trước khi đặt ngưỡng storm control. Đặt quá thấp là tự làm sập mạng vào sáng thứ Hai, lúc mọi máy cùng bật.
- VPN chỉ bảo vệ **đường đi**. Laptop đã nhiễm mã độc mà kết nối VPN thì mã độc cũng vào theo.

## Tự kiểm tra

1. ESP và AH khác nhau ở điểm quan trọng nhất nào?
2. VPN đi qua PAT cần mở port nào?
3. Vì sao site-to-site dùng tunnel mode?
4. Cổng đang chặn bỗng không nhận được BPDU. Tính năng nào ngăn nó mở ra?
5. Mật khẩu và mã PIN có phải MFA không?

<details markdown="1">
<summary>Đáp án</summary>

1. ESP mã hóa dữ liệu, AH thì không.
2. UDP 500 và UDP 4500.
3. Để giấu và chở được địa chỉ private bên trong một gói có địa chỉ public.
4. Loop guard.
5. Không, cả hai đều là thứ bạn biết.

</details>

## Tham khảo

- [Cisco: Configuring Security for VPNs with IPsec](https://www.cisco.com/en/US/docs/ios-xml/ios/sec_conn_vpnips/configuration/15-2s/sec-cfg-vpn-ipsec.html)
- [strongSwan: Introduction to the IPsec Protocol](https://docs.strongswan.org/docs/6.0/howtos/ipsecProtocol.html)
- [Cisco: Root Guard](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/10588-74.html)
- [Cisco: Loop Guard](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/10596-84.html)

[← Buổi 40](/writeups/ccna-theory/buoi-40-ospfv3-vrrp/) · [Buổi 42: Wi-Fi doanh nghiệp →](/writeups/ccna-theory/buoi-42-wifi-doanh-nghiep-wlc-ap/)
