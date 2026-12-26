---
layout: page-toc
title: "Buổi 16: DNS, bảo mật cơ bản và mạng nhỏ"
permalink: /writeups/ccna-theory/buoi-16-dns-network-security-small-network/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Bạn nhớ tên website, không nhớ địa chỉ IP của nó. DNS nhớ giúp. Buổi này bắt đầu từ đó, rồi sang hai câu hỏi mà người quản trị một mạng nhỏ nào cũng phải trả lời: mạng này bị phá kiểu gì, và thiết kế nó ra sao.

Học xong, bạn sẽ:

- Tra được các bản ghi DNS bằng `nslookup`.
- Phân biệt lỗ hổng công nghệ, cấu hình và chính sách, cùng các kiểu tấn công.
- Gia cố cơ bản một thiết bị Cisco.
- Lên được kế hoạch cho một mạng nhỏ và lấy baseline.

Nguồn bài giảng: [video Buổi 16 trên YouTube](https://www.youtube.com/watch?v=H7ZSF5yDi3c).

## DNS

[![Quá trình phân giải tên miền](/assets/img/diagrams/ccna16-dns.svg)](/assets/img/diagrams/ccna16-dns.svg)

**DNS** (Domain Name System) ánh xạ tên miền sang địa chỉ IP, như danh bạ điện thoại. Gõ tên miền vào trình duyệt thì gần như luôn có bước phân giải DNS trước; gõ thẳng IP thì không cần.

Đường đi của một câu hỏi: máy bạn xem cache → hỏi DNS server được cấu hình (resolver) → resolver hỏi tiếp **root** → **TLD** (`.vn`, `.com`) → server **authoritative** của tên miền → trả IP về, kèm thời gian được lưu cache (**TTL**).

| Bản ghi | Ánh xạ | Dùng để |
| --- | --- | --- |
| A | Tên → IPv4 | Địa chỉ website |
| AAAA | Tên → IPv6 | Kiểm tra hỗ trợ IPv6 |
| NS | Domain → name server | Ai quản lý domain |
| MX | Domain → mail server | Ai nhận email |
| CNAME | Bí danh → tên chuẩn | Đặt alias cho subdomain |
| TXT | Văn bản | Xác minh domain, SPF, DKIM, DMARC |
| PTR | IP → tên | Tra ngược |

### nslookup

```text
nslookup
> set type=A
> actvn.vn
> set type=NS
> actvn.vn
> set type=MX
> actvn.vn
> exit
```

Gọn hơn: `nslookup -type=MX actvn.vn`. Thêm tên server ở cuối để hỏi một DNS cụ thể: `nslookup actvn.vn 8.8.8.8`. Chữ `Non-authoritative answer` nghĩa là câu trả lời lấy từ cache, không trực tiếp từ server quản lý domain. Xóa cache trên Windows: `ipconfig /flushdns`.

Hai dịch vụ quen nhắc lại: **DHCP** cấp IP, mask, gateway, DNS tự động ([Buổi 23](/writeups/ccna-theory/buoi-23-dhcpv4-router-pool-relay/)); **FTP** truyền file trên TCP 20/21 và gửi mật khẩu dạng chữ, nên thay bằng SFTP khi được.

## Bảo mật: lỗ hổng từ đâu?

| Nhóm lỗ hổng | Ví dụ |
| --- | --- |
| Công nghệ | Giao thức không mã hóa (Telnet, FTP), lỗi phần mềm trong hệ điều hành thiết bị |
| Cấu hình | Mật khẩu mặc định, mở dịch vụ thừa, quên tắt cổng không dùng |
| Chính sách | Không có quy định mật khẩu, không backup, ai cũng vào được tủ mạng |

## Các kiểu tấn công

| Kiểu | Mục tiêu | Ví dụ |
| --- | --- | --- |
| Malware | Cài mã độc | Virus (cần người chạy), worm (tự lan), trojan (đội lốt phần mềm lành) |
| Reconnaissance | Thu thập thông tin | Quét IP, quét port, tra DNS |
| Access | Chiếm quyền | Đoán mật khẩu, man-in-the-middle, phishing và lừa đảo con người |
| DoS / DDoS | Làm dịch vụ ngừng | Ngập yêu cầu từ một hay rất nhiều máy |

### Một vụ xâm nhập nhỏ

Tình huống giả định, ghép từ những lỗi rất thường gặp:

1. Kẻ tấn công quét dải IP của công ty và thấy một camera mở trang quản trị. (**Reconnaissance**)
2. Mật khẩu vẫn là mặc định của hãng, tra trên mạng là có. (**Access**, lỗ hổng cấu hình)
3. Camera nằm chung mạng với máy kế toán, nên từ đó đi đâu cũng được. (thiết kế không chia vùng)
4. Mã độc lan sang file server và mã hóa dữ liệu. (**Malware**)
5. Bản backup duy nhất nằm ngay trên server đó. (lỗ hổng chính sách)

Không bước nào cần kỹ thuật cao siêu. Và chỉ cần chặn được **một** bước là câu chuyện kết thúc khác hẳn: đổi mật khẩu, tách VLAN, hoặc có bản backup ngoài mạng. Phòng thủ nhiều lớp chính là ý này.

## Phòng thủ theo chiều sâu

[![Phòng thủ nhiều lớp từ Internet vào máy trạm](/assets/img/diagrams/ccna16-phong-thu.svg)](/assets/img/diagrams/ccna16-phong-thu.svg)

Không lớp nào đủ một mình, nên xếp nhiều lớp:

- Firewall và ACL lọc lưu lượng; IDS/IPS phát hiện và chặn.
- Cập nhật bản vá, phần mềm chống mã độc trên máy.
- **Backup** định kỳ, có bản để ngoài mạng và thử khôi phục.
- **AAA**: xác thực (bạn là ai), phân quyền (được làm gì), ghi nhận (đã làm gì). Cấp quyền ít nhất đủ dùng.
- Ghi log, đồng bộ giờ bằng NTP để log so được với nhau.
- Khóa phòng máy và đào tạo người dùng.

## Gia cố thiết bị Cisco

Mật khẩu dưới đây chỉ để luyện lab.

```text
configure terminal
hostname SW1
service password-encryption
security passwords min-length 10
enable secret Lab-Enable-2026
username admin secret Lab-Admin-2026
login block-for 120 attempts 3 within 60
ip domain-name lab.local
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
line console 0
 login local
 exec-timeout 5 0
line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
end
```

Phải đổi hostname và đặt domain trước khi tạo khóa RSA. Khóa cả 16 đường VTY (0 đến 15); chỉ khóa `0 4` trên switch là bỏ ngỏ 11 đường còn lại.

`login block-for` khóa đăng nhập 120 giây sau 3 lần sai trong 60 giây. `exec-timeout 5 0` tự thoát phiên để quên sau 5 phút.

Tắt cổng không dùng:

```text
interface range fa0/5 - 24
 shutdown
```

Và tắt dịch vụ không cần, ví dụ `no ip http server`.

## Thiết kế một mạng nhỏ

Trước khi mua gì, trả lời:

| Câu hỏi | Ý nghĩa |
| --- | --- |
| Bao nhiêu người dùng, thiết bị, vài năm tới thêm bao nhiêu? | Số cổng, dải IP |
| Ứng dụng nào chạy: web, thoại, video? | Băng thông, QoS |
| Ngân sách? | Chọn thiết bị |
| Hỏng chỗ nào thì cả mạng dừng? | Dự phòng link, thiết bị, nguồn điện |
| Ai quản lý, tài liệu ở đâu? | Sơ đồ, bảng IP, mật khẩu cất an toàn |

Quy hoạch IP theo nhóm: thiết bị mạng, server, máy in, người dùng (DHCP). Nhờ vậy nhìn địa chỉ là đoán được loại thiết bị.

## Baseline và giám sát

**Baseline** là số đo lúc mạng đang khỏe: độ trễ, đường đi, mức dùng CPU, lưu lượng. Không có nó, bạn không biết "chậm" là chậm so với cái gì.

```text
ping, tracert
show running-config
show ip interface brief
show processes cpu
show memory
show cdp neighbors
show logging
```

`show cdp neighbors detail` cho biết thiết bị Cisco hàng xóm và IP của nó, rất tiện để vẽ lại sơ đồ. CDP cũng lộ thông tin, nên tắt trên cổng hướng ra ngoài (`no cdp enable`). Theo dõi liên tục thì dùng syslog và SNMP.

## Kinh nghiệm thực tế

- "Mạng hỏng" mà `ping 8.8.8.8` được, `ping google.com` không được: lỗi DNS.
- Lưu cấu hình mọi thiết bị ra file, ghi ngày. Lúc thay thiết bị hỏng, đó là thứ quý nhất.
- Đổi mật khẩu mặc định trước khi cắm thiết bị vào mạng, không phải "để sau".

## Tự kiểm tra

1. Bản ghi nào cho biết server nhận email?
2. Đặt mật khẩu `admin` cho router thuộc nhóm lỗ hổng nào?
3. Worm khác virus thế nào?
4. Baseline dùng để làm gì?

<details markdown="1">
<summary>Đáp án</summary>

1. MX.
2. Cấu hình (và cho thấy chính sách mật khẩu yếu).
3. Worm tự lan qua mạng, virus cần người dùng kích hoạt tệp chứa nó.
4. Làm mốc so sánh để nhận ra bất thường.

</details>

[← Buổi 15](/writeups/ccna-theory/buoi-15-transport-application-layer/) · [Buổi 17: Cấu hình cơ bản cho switch →](/writeups/ccna-theory/buoi-17-switching-basic-device-config/)
