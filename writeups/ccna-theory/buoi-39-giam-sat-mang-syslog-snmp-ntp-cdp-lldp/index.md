---
layout: page-toc
title: "Buổi 39: Giám sát mạng với Syslog, SNMP, NTP, CDP và LLDP"
permalink: /writeups/ccna-theory/buoi-39-giam-sat-mang-syslog-snmp-ntp-cdp-lldp/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Sáng thứ Hai, có người báo: "Khoảng 2 giờ đêm qua mạng chập chờn." Bạn không ngồi đó lúc 2 giờ đêm. Bây giờ mọi thứ chạy bình thường. Làm sao biết chuyện gì đã xảy ra?

Câu trả lời là thiết bị phải tự ghi nhật ký, ghi đúng giờ, và gửi về một chỗ. Buổi này nói về các công cụ làm việc đó.

Học xong, bạn sẽ:

- Đọc được một dòng syslog: ai báo, nặng cỡ nào, chuyện gì.
- Hiểu SNMP lấy số liệu và nhận cảnh báo ra sao.
- Đồng bộ giờ bằng NTP và biết vì sao phải làm trước tiên.
- Dùng CDP, LLDP để kiểm tra sơ đồ mạng có đúng thực tế không.

## Bốn công cụ, bốn câu hỏi

| Công cụ | Trả lời câu hỏi |
| --- | --- |
| Syslog | Chuyện gì **đã xảy ra**? |
| SNMP | Thiết bị **đang thế nào**: CPU, băng thông, nhiệt độ? |
| NTP | **Lúc mấy giờ**? |
| CDP, LLDP | Ai đang **cắm vào đâu**? |

## NTP: chỉnh giờ trước đã

[![Phân cấp stratum của NTP](/assets/img/diagrams/ccna39-ntp.svg)](/assets/img/diagrams/ccna39-ntp.svg)

Router ghi cổng rớt lúc 02:03. Switch ghi mất kết nối lúc 01:47. Cái nào xảy ra trước, cái nào là nguyên nhân? Nếu đồng hồ hai máy lệch nhau 20 phút thì hai dòng log đó gần như vô dụng.

**NTP** (Network Time Protocol, UDP 123) cho mọi thiết bị lấy giờ từ một nguồn chung. Khoảng cách tới nguồn chuẩn đo bằng **stratum**:

| Stratum | Là gì |
| --- | --- |
| 0 | Đồng hồ nguyên tử, GPS |
| 1 | Server nối trực tiếp với stratum 0 |
| 2, 3… | Lấy giờ từ tầng ngay phía trên |
| 16 | Chưa đồng bộ, không dùng được |

Số càng nhỏ càng gần nguồn chuẩn. Giống trò truyền tin: người đứng gần người nói đầu tiên nghe chính xác hơn.

```text
! Mọi thiết bị
clock timezone ICT 7
ntp server 192.168.99.10

! Router làm nguồn giờ nội bộ, khi không có nguồn bên ngoài
ntp master 3
```

Client lấy giờ từ một server stratum 3 sẽ tự thành stratum 4.

```text
show clock detail
show ntp status
show ntp associations
```

Trong `show ntp associations`, dấu `*` đứng đầu dòng nghĩa là "đang đồng bộ với nguồn này". Vừa cấu hình xong mà chưa thấy `*` thì chờ thêm: NTP cần nhiều lần trao đổi mới tin một nguồn, thường mất vài phút.

## Syslog: nhật ký của thiết bị

[![Tám mức severity của syslog](/assets/img/diagrams/ccna39-syslog.svg)](/assets/img/diagrams/ccna39-syslog.svg)

Bạn đã thấy syslog nhiều lần rồi. Mỗi khi gõ `no shutdown`, dòng chữ nhảy ra giữa lúc bạn đang gõ chính là nó:

```text
*Dec 25 02:03:11.482: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to down
```

| Phần | Trong ví dụ | Nghĩa |
| --- | --- | --- |
| Thời gian | `Dec 25 02:03:11.482` | Dấu `*` phía trước báo giờ này **chưa đáng tin** (chưa đồng bộ NTP) |
| Facility | `LINEPROTO` | Phần nào của hệ thống báo |
| Severity | `5` | Mức nghiêm trọng |
| Mnemonic | `UPDOWN` | Tên ngắn của sự kiện |
| Nội dung | `Line protocol on…` | Mô tả |

### Tám mức nghiêm trọng

| Mức | Tên | Ví dụ |
| --- | --- | --- |
| 0 | Emergency | Hệ thống không dùng được |
| 1 | Alert | Phải xử lý ngay |
| 2 | Critical | Tình trạng nguy cấp |
| 3 | Error | Cổng đổi trạng thái: `%LINK-3-UPDOWN` |
| 4 | Warning | Cảnh báo |
| 5 | Notification | Bình thường nhưng đáng chú ý: `%SYS-5-CONFIG_I` (có người vừa sửa cấu hình) |
| 6 | Informational | Thông tin |
| 7 | Debugging | Kết quả lệnh `debug` |

**Số càng nhỏ càng nặng.** Câu tiếng Anh hay dùng để nhớ thứ tự: *Every Awesome Cisco Engineer Will Need Ice cream Daily*.

Khi đặt một mức, bạn nhận mức đó **và mọi mức nặng hơn**. `logging trap warnings` (mức 4) gửi từ 0 đến 4. Đây là chỗ đề thi rất hay hỏi.

### Log đi đâu?

| Nơi | Đặc điểm | Lệnh |
| --- | --- | --- |
| Console | Hiện ngay trên màn hình cáp console | `logging console` |
| Terminal (VTY) | Phiên SSH, mặc định **không** hiện | `terminal monitor` trong mỗi phiên |
| Buffer | Trong RAM, mất khi khởi động lại | `logging buffered 16384` |
| Server | Còn mãi, gom nhiều thiết bị | `logging host 192.168.99.10` |

Câu chuyện đầu bài có một chi tiết ác: nếu lúc 2 giờ đêm router **tự khởi động lại**, buffer trong RAM mất sạch, đúng lúc bạn cần nó nhất. Đó là lý do phải có server.

```text
service timestamps log datetime msec
logging buffered 16384
logging host 192.168.99.10
logging trap informational
line console 0
 logging synchronous
```

`logging synchronous` giữ cho dòng lệnh bạn đang gõ dở không bị log chen ngang. Xem lại bằng `show logging`.

## SNMP: hỏi thăm sức khỏe

[![SNMP get, set và trap](/assets/img/diagrams/ccna39-snmp.svg)](/assets/img/diagrams/ccna39-snmp.svg)

Syslog chỉ nói khi có chuyện. Muốn vẽ biểu đồ băng thông cả tháng, bạn phải chủ động hỏi đều đặn. Đó là việc của **SNMP**.

| Thành phần | Vai trò |
| --- | --- |
| Manager (NMS) | Phần mềm giám sát, đi hỏi và vẽ biểu đồ |
| Agent | Phần mềm trên router, switch, trả lời |
| MIB | Danh mục những thứ có thể hỏi, xếp thành cây |
| OID | Địa chỉ của một mục trong cây, ví dụ `1.3.6.1.2.1.1.3.0` là thời gian đã chạy |

Hình dung bác sĩ và bệnh nhân. Bác sĩ (manager) cứ 5 phút lại hỏi "nhịp tim bao nhiêu?" (`Get`). Nhưng nếu bệnh nhân đau dữ dội, họ không chờ tới lượt hỏi mà bấm chuông gọi ngay (`Trap`).

| Bản tin | Ai gửi | Cổng đích | Ghi chú |
| --- | --- | --- | --- |
| Get, GetNext, GetBulk | Manager | UDP 161 | Đọc |
| Set | Manager | UDP 161 | **Sửa** cấu hình, nên hạn chế |
| Trap | Agent | UDP 162 | Báo rồi thôi, không biết có tới không |
| Inform | Agent | UDP 162 | Báo và chờ xác nhận, không có thì gửi lại |

### Vì sao phải là SNMPv3?

| Phiên bản | Xác thực bằng | Mã hóa |
| --- | --- | --- |
| v1, v2c | Community string, gửi **văn bản rõ** | Không |
| v3 | User, có băm | Có (mức `authPriv`) |

Community string thực chất là mật khẩu, mà rất nhiều thiết bị vẫn để `public` cho đọc và `private` cho ghi. Ai bắt được gói tin là đọc được. Với quyền ghi (`rw`), họ sửa được cả cấu hình router.

```text
! v2c, chỉ đọc, chỉ cho máy giám sát
access-list 10 permit host 192.168.99.10
snmp-server community Lab-Doc-2026 ro 10
snmp-server host 192.168.99.10 version 2c Lab-Doc-2026
snmp-server enable traps

! v3, mã hóa
snmp-server group GIAMSAT v3 priv
snmp-server user nms GIAMSAT v3 auth sha Lab-Auth-2026 priv aes 128 Lab-Priv-2026
```

## CDP và LLDP: ai đang cắm vào đâu?

Sơ đồ mạng trong tủ tài liệu thường vẽ từ hai năm trước. Từ đó tới nay ai đã đổi dây? Thay vì lần theo từng sợi cáp, bạn hỏi chính thiết bị. Mỗi thiết bị định kỳ tự giới thiệu với hàng xóm **cắm trực tiếp**.

| | CDP | LLDP |
| --- | --- | --- |
| Của ai | Cisco | Chuẩn mở IEEE 802.1AB |
| Trên thiết bị Cisco | Thường bật sẵn | Thường phải bật |
| Gửi mỗi | 60 giây | 30 giây |
| Giữ thông tin | 180 giây | 120 giây |
| Bật toàn cục | `cdp run` | `lldp run` |
| Trên cổng | `cdp enable` | `lldp transmit`, `lldp receive` |

Cả hai chạy ở tầng 2, nên thấy được hàng xóm **dù hai bên chưa có IP**. Rất tiện khi IP cấu hình sai và bạn không ping được gì.

### Đối chiếu sơ đồ với thực tế

Tài liệu ghi: "SW1 `G0/1` nối R1 `G0/0`, SW1 `G0/2` nối SW2 `G0/1`." Bạn gõ trên SW1:

```text
SW1# show cdp neighbors
Device ID   Local Intrfce   Holdtme   Capability   Platform   Port ID
R1          Gig 0/1         152       R            C2900      Gig 0/0
SW2         Gig 0/2         134       S            2960       Gig 0/2
```

- **Local Intrfce** là cổng **của mình** (SW1).
- **Port ID** là cổng **của hàng xóm**. Đây là hai cột bị đọc nhầm nhiều nhất.

Dòng R1 khớp. Dòng SW2 thì không: tài liệu ghi `G0/1`, thực tế là `G0/2`. Ai đó đã chuyển dây, và bạn vừa phát hiện ra mà không cần rời ghế.

Thêm `detail` để thấy IP và phiên bản IOS của hàng xóm. Cũng vì chúng khai hết như vậy, hãy tắt ở cổng hướng ra Internet hoặc khách: `no cdp enable`.

## Phá án: đêm qua có chuyện gì?

Quay lại câu chuyện đầu bài. Lần này mọi thiết bị đã có NTP và syslog server. Bạn lọc log quanh 2 giờ đêm:

```text
02:03:09  SW1  %LINK-3-UPDOWN: Interface GigabitEthernet0/2, changed state to down
02:03:44  R1   %OSPF-5-ADJCHG: Process 1, Nbr 3.3.3.3 on GigabitEthernet0/0 from FULL to DOWN, Neighbor Down: Dead timer expired
02:04:51  SW1  %LINK-3-UPDOWN: Interface GigabitEthernet0/2, changed state to up
02:31:20  SW1  %LINK-3-UPDOWN: Interface GigabitEthernet0/2, changed state to down
```

Vì đồng hồ khớp nhau, thứ tự kể thành một câu chuyện: cổng `G0/2` của SW1 rớt **trước**, rồi khoảng 35 giây **sau** OSPF mới mất hàng xóm. Khoảng trễ đó hợp lý: cổng của R1 không rớt, nên R1 phải chờ hết dead timer (mặc định 40 giây kể từ Hello cuối). OSPF là nạn nhân, không phải thủ phạm. Cổng lại rớt rồi lên nhiều lần, nên việc tiếp theo là kiểm tra dây và đầu cắm của `G0/2`.

## Thực hành

Blog có các lab Packet Tracer cùng chủ đề:

- [Lab 56: 10.3.4 Configure and Verify NTP](/writeups/ccna-packet-tracer-writeups/00-full-lab-tu-dau-den-cuoi/lab-56/)
- [Lab 62: 10.8.1 Configure CDP, LLDP, and NTP](/writeups/ccna-packet-tracer-writeups/00-full-lab-tu-dau-den-cuoi/lab-62/)

Tự làm thêm: đặt một Server trong Packet Tracer, bật dịch vụ **NTP** và **SYSLOG**, trỏ một router về đó, rồi tắt bật một cổng và xem log hiện trên server.

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| NTP mãi không đồng bộ | Chưa ping được server, ACL chặn UDP 123, hoặc chưa chờ đủ lâu |
| Giờ đúng phút mà lệch vài tiếng | Chưa đặt `clock timezone` |
| SSH vào không thấy log | Chưa gõ `terminal monitor` |
| Server không nhận log | Sai `logging host`, hoặc `logging trap` đặt mức quá nặng |
| Không thấy hàng xóm CDP | Đã tắt CDP, hoặc hàng xóm không phải Cisco (thử LLDP) |

## Kinh nghiệm thực tế

- Dựng thiết bị mới, cấu hình NTP và `logging host` ngay từ đầu. Chờ tới lúc có sự cố thì đã muộn.
- Đừng gửi mức debugging về server. Hàng nghìn dòng vô nghĩa che mất dòng quan trọng.
- Thấy `%SYS-5-CONFIG_I` vào giờ lạ thì hỏi ngay ai vừa sửa cấu hình.
- Đừng chạy `debug` trên thiết bị đang tải nặng. Nếu lỡ chạy, `undebug all` để tắt.

## Tự kiểm tra

1. `logging trap 3` gửi những mức nào?
2. Trap và inform khác nhau ở đâu?
3. Client lấy giờ từ server stratum 2 thì có stratum mấy?
4. Trong `show cdp neighbors`, cột nào là cổng của thiết bị bên kia?
5. Vì sao chỉ lưu log trong buffer là chưa đủ?

<details markdown="1">
<summary>Đáp án</summary>

1. 0, 1, 2 và 3.
2. Inform có xác nhận và gửi lại, trap thì không.
3. 3.
4. Port ID.
5. Buffer nằm trong RAM, mất khi thiết bị khởi động lại.

</details>

## Tham khảo

- [RFC 5905: NTPv4](https://www.rfc-editor.org/rfc/rfc5905)
- [RFC 5424: The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424)

[← Buổi 38](/writeups/ccna-theory/buoi-38-tong-ket-ccna-final-project/) · [Buổi 40: OSPFv3 và VRRP →](/writeups/ccna-theory/buoi-40-ospfv3-vrrp/)
