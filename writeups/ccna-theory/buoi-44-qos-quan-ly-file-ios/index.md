---
layout: page-toc
title: "Buổi 44: QoS, sao lưu và nâng cấp IOS"
permalink: /writeups/ccna-theory/buoi-44-qos-quan-ly-file-ios/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Hai chủ đề trong buổi này không liên quan nhiều đến nhau, nhưng đều là việc của người vận hành mạng: giữ cho cuộc gọi không vỡ tiếng khi đường truyền đầy, và giữ cho cấu hình không mất khi thiết bị hỏng.

Học xong, bạn sẽ:

- Giải thích được từng bước QoS từ phân loại tới shaping.
- Đọc được các giá trị DSCP hay gặp.
- Sao lưu, khôi phục cấu hình qua TFTP và SCP.
- Nâng cấp IOS theo thứ tự an toàn.

## Phần 1: QoS

[![Trình tự xử lý QoS trên một thiết bị](/assets/img/diagrams/ccna44-qos.svg)](/assets/img/diagrams/ccna44-qos.svg)

[![Giá trị DSCP hay gặp](/assets/img/diagrams/ccna44-dscp.svg)](/assets/img/diagrams/ccna44-dscp.svg)

### QoS không tạo thêm băng thông

Đường WAN 100 Mbps. Ai đó tải bộ cài 5 GB, đúng lúc giám đốc đang gọi video. Gói tin của cả hai dồn vào cùng một hàng đợi, và mặc định router xử lý kiểu **ai đến trước phục vụ trước**.

File tải chậm thêm hai giây thì không ai để ý. Giọng nói trễ nửa giây thì cuộc gọi hỏng. **QoS** là quyết định **ai phải chờ** khi không đủ chỗ. Nếu đường truyền còn rộng thì chẳng ai phải chờ, và QoS gần như không làm gì.

Bốn thứ cần quan tâm:

| Đại lượng | Nghĩa | Mốc thường dùng cho thoại (một chiều) |
| --- | --- | --- |
| Bandwidth | Lượng dữ liệu mỗi giây | Khoảng 30–128 kbps mỗi cuộc gọi |
| Delay | Thời gian đi tới nơi | Dưới 150 ms |
| Jitter | Độ **chênh lệch** giữa các lần trễ | Dưới 30 ms |
| Loss | Tỷ lệ mất gói | Dưới 1% |

Vì sao jitter đáng sợ? Trễ đều 100 ms thì tai quen được. Lúc 20, lúc 140 thì tiếng nói méo, mất chữ.

### Đi theo một gói thoại

**Bước 1. Phân loại (classification).** Nhận ra gói này là gì: theo ACL, số port, hoặc nhìn sâu vào ứng dụng (NBAR). Việc này tốn sức, nên chỉ làm một lần ở rìa mạng.

**Bước 2. Đánh dấu (marking).** Dán nhãn để các thiết bị phía sau khỏi phải nhận dạng lại. Giống quầy check-in sân bay: kiểm tra vé một lần, dán nhãn "ưu tiên" lên hành lý, băng chuyền chỉ việc nhìn nhãn.

| Nhãn | Nằm ở | Số mức | Đi được bao xa |
| --- | --- | --- | --- |
| **CoS** | Tag 802.1Q (tầng 2) | 8 (3 bit) | Chỉ trên đoạn trunk, qua router là mất |
| **DSCP** | IP header (tầng 3) | 64 (6 bit) | Suốt đường đi |

Các giá trị DSCP hay gặp:

| Tên | Số | Dùng cho |
| --- | --- | --- |
| **EF** | 46 | Thoại |
| AF41 | 34 | Video hội nghị |
| CS3 | 24 | Báo hiệu cuộc gọi (có nơi dùng AF31 = 26) |
| CS6 | 48 | Giao thức định tuyến |
| CS1 | 8 | Lưu lượng kém ưu tiên |
| Default (BE) | 0 | Mọi thứ còn lại |

Tên AF có quy luật: **AFxy = 8x + 2y**. `x` là lớp (1–4, càng cao càng được ưu ái), `y` là mức dễ bị bỏ (1–3, càng cao càng **dễ bị bỏ**). AF41 = 8×4 + 2×1 = 34. Nên khi nghẽn, AF43 bị bỏ trước AF41, dù số 43 trông "to" hơn.

**Tin nhãn từ đâu?** Người dùng có thể tự dán nhãn EF cho game của mình. **Trust boundary** là ranh giới mà từ đó bạn tin nhãn. Thường đặt ở điện thoại IP hoặc switch access: tin điện thoại, không tin PC cắm phía sau.

**Bước 3. Xếp hàng (queuing).** Chỉ có ý nghĩa khi nghẽn.

| Cách | Hoạt động | Vấn đề |
| --- | --- | --- |
| FIFO | Một hàng duy nhất | Thoại kẹt sau file lớn |
| CBWFQ | Mỗi lớp được hứa một phần băng thông | Thoại vẫn phải chờ lượt |
| **LLQ** | CBWFQ cộng một hàng **ưu tiên tuyệt đối** | Hàng ưu tiên bị **giới hạn**, để không lấn hết |

Vì sao phải giới hạn? Xe cứu thương luôn được đi trước. Nhưng nếu nửa số xe trong thành phố đều hú còi thì các xe còn lại không bao giờ đi được.

**Bước 4. Tránh nghẽn (WRED).** Hàng đợi sắp đầy thì bỏ ngẫu nhiên vài gói kém quan trọng **trước**. TCP thấy mất gói sẽ tự giảm tốc. Nếu chờ đầy hẳn mới bỏ, mọi luồng TCP cùng giảm rồi cùng tăng, đường truyền lúc trống lúc kẹt.

**Bước 5. Giới hạn tốc độ.**

| | Policing | Shaping |
| --- | --- | --- |
| Vượt mức thì | **Bỏ** hoặc hạ nhãn | **Giữ lại**, gửi sau |
| Thêm độ trễ | Không | Có |
| Chiều | Vào và ra | Chỉ ra |
| Thường ở | Nhà mạng | Phía khách hàng |

Hai cái hay đi thành cặp. Bạn thuê 50 Mbps trên cổng 1 Gbps. Nhà mạng **police** ở 50, thừa là bỏ. Bạn nên **shape** ở 50 trước khi gửi, để tự chọn gói nào chờ thay vì để nhà mạng bỏ bừa cả gói thoại.

Tất cả hành vi trên tại một thiết bị (xếp hàng, bỏ, giới hạn) gọi chung là **PHB** (per-hop behavior): mỗi chặng tự xử lý theo nhãn. Hệ quả: một chặng ở giữa không cấu hình QoS thì gói thoại lại xếp hàng như mọi gói khác tại đó.

### Nhìn qua cấu hình

CCNA chủ yếu hỏi khái niệm, nhưng đọc được đoạn này giúp bạn gom mọi thứ lại:

```text
class-map match-any THOAI
 match dscp ef
class-map match-any VIDEO
 match dscp af41
!
policy-map RA-WAN
 class THOAI
  priority percent 20
 class VIDEO
  bandwidth percent 30
 class class-default
  fair-queue
!
interface g0/1
 service-policy output RA-WAN
```

`priority` tạo hàng ưu tiên của LLQ, tối đa 20% khi nghẽn. `bandwidth` là phần **tối thiểu** được hứa. Xem số gói vào từng lớp bằng `show policy-map interface g0/1`. Số của lớp THOAI luôn bằng 0 thì nhãn đã bị mất hoặc chưa từng được dán.

## Phần 2: Quản lý file

### Cái gì nằm ở đâu?

| Bộ nhớ | Chứa | Mất điện |
| --- | --- | --- |
| RAM | `running-config`, bảng định tuyến | Mất |
| NVRAM | `startup-config` | Còn |
| Flash | File IOS | Còn |
| ROM | Chương trình khởi động, ROMMON | Còn |

Thứ tự khởi động: ROM tự kiểm tra (POST) → bootstrap tìm IOS → nạp IOS từ flash vào RAM → nạp `startup-config`. Không có `startup-config` thì hỏi bạn có muốn vào setup không.

### Chọn giao thức

| | Cổng | Đăng nhập | Mã hóa |
| --- | --- | --- | --- |
| TFTP | UDP 69 | Không | Không |
| FTP | TCP 21 (điều khiển), 20 (dữ liệu, chế độ active) | Có, văn bản rõ | Không |
| SCP | TCP 22 | Có | **Có** |
| SFTP | TCP 22 | Có | **Có** |

File cấu hình chứa mật khẩu băm, community SNMP và toàn bộ sơ đồ mạng. Gửi qua TFTP nghĩa là ai bắt được gói cũng đọc được hết. TFTP ổn trong lab và mạng quản trị riêng, còn lại nên dùng SCP hoặc SFTP.

### Sao lưu và khôi phục

```text
copy running-config startup-config
copy running-config tftp:
copy running-config scp://admin@192.168.99.10/R1-2026-12-25.cfg
```

Khôi phục có một cái bẫy. `copy tftp: running-config` **trộn** chứ không **thay thế**. Bản sao lưu không có ACL 100, còn cấu hình đang chạy thì có, vậy sau khi chép ACL 100 **vẫn còn**. Cổng đang `shutdown` cũng không tự bật, vì file sao lưu thường không ghi dòng `no shutdown`.

Muốn trở lại đúng bản cũ, chép vào `startup-config` rồi `reload`, hoặc dùng `configure replace` nếu thiết bị hỗ trợ:

```text
configure replace flash:R1-tot.cfg
```

### Cho phép SCP vào router

Muốn dùng máy tính chép file thẳng lên router:

```text
! Đã có hostname, domain name, khóa RSA và SSH như Buổi 8
aaa new-model
aaa authentication login default local
aaa authorization exec default local
username admin privilege 15 secret Lab-SCP-2026
ip scp server enable
```

Tài khoản cần đủ quyền (mức 15) để ghi file. Thiếu dòng `aaa authorization exec` là lỗi hay gặp: đăng nhập SSH được mà SCP bị từ chối. Nhớ giữ một phiên console trước khi gõ `aaa new-model`.

Trên máy tính:

```text
scp R1-moi.cfg admin@192.168.1.1:flash:R1-moi.cfg
```

Máy dùng OpenSSH đời mới mà báo lỗi giao thức thì thử thêm `-O`. Từ bản 9.0, lệnh `scp` mặc định chạy bằng SFTP bên dưới, còn `-O` ép dùng SCP kiểu cũ.

### Nâng cấp IOS từng bước

Nâng cấp là lúc dễ biến router thành cục gạch. Thứ tự dưới đây giúp mỗi bước đều có đường lui.

**1. Xem đang có gì.**

```text
show version
show flash:
```

Ghi lại tên file IOS hiện tại, dung lượng flash còn trống, RAM và dòng `Configuration register`.

**2. Sao lưu** cả cấu hình lẫn IOS cũ.

```text
copy running-config tftp:
copy flash: tftp:
```

**3. Chép IOS mới vào.**

```text
ping 192.168.99.10
copy tftp: flash:
```

**4. Kiểm tra file nguyên vẹn.** Đừng bỏ bước này.

```text
verify /md5 flash:ten-file-ios-moi.bin
```

So kết quả với mã băm trên trang tải của Cisco. Lệch dù chỉ một ký tự thì chép lại, **không** khởi động lại.

**5. Chỉ định file khởi động.** Đặt IOS cũ làm phương án hai.

```text
no boot system
boot system flash:ten-file-ios-moi.bin
boot system flash:ten-file-ios-cu.bin
end
copy running-config startup-config
show running-config | include boot
```

**6. Khởi động lại và kiểm tra.**

```text
reload
show version
show ip interface brief
show ip route
```

Configuration register nên là `0x2102`: khởi động bình thường và đọc `startup-config`. Giá trị `0x2142` bỏ qua `startup-config`, dùng khi khôi phục mật khẩu. Quên đổi lại sau đó thì mỗi lần khởi động router đều như máy mới.

Thiết bị IOS XE đời mới dùng quy trình khác với lệnh `install add file ... activate commit`. Luôn đọc hướng dẫn cho đúng dòng máy.

## Thực hành

- [Lab 61: 10.7.6 Use a TFTP Server to Upgrade a Cisco IOS Image](/writeups/ccna-packet-tracer-writeups/00-full-lab-tu-dau-den-cuoi/lab-61/)

Tự làm thêm: sao lưu `running-config` của một router lên TFTP server, tạo một loopback mới, rồi `copy tftp: running-config`. Loopback đó còn hay mất? Đoán trước khi xem.

<details markdown="1">
<summary>Kết quả</summary>

Còn. Lệnh này trộn cấu hình cũ vào cấu hình đang chạy, không xóa những gì file sao lưu không nhắc tới.

</details>

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Thoại vẫn vỡ dù đã cấu hình QoS | Nhãn bị xóa giữa đường, hoặc một chặng không có QoS |
| `%Error opening tftp` | Chưa ping được server, firewall máy tính chặn UDP 69, sai tên file |
| Không đủ chỗ trong flash | Sao lưu rồi xóa file cũ. Đừng xóa IOS đang chạy khi chưa kiểm tra file mới |
| Khởi động vào `rommon>` | Không tìm thấy IOS hợp lệ: sai `boot system` hoặc file hỏng |
| Khởi động lại mất hết cấu hình | Quên lưu, hoặc register đang là `0x2142` |

## Kinh nghiệm thực tế

- Trước khi sửa cấu hình từ xa, gõ `reload in 10`. Lỡ tay tự khóa mình thì mười phút sau router khởi động lại với cấu hình cũ. Mọi thứ ổn thì `reload cancel`. Nhớ **chưa lưu** cho đến khi kiểm tra xong.
- Bản sao lưu chưa từng thử khôi phục thì chưa chắc là bản sao lưu.
- Đặt tên file có tên thiết bị và ngày: `R1-2026-12-25.cfg`.
- Người dùng kêu chậm thì đo trước đã. Đường truyền đầy suốt cả ngày thì cần thêm băng thông, QoS không cứu được.

## Tự kiểm tra

1. DSCP EF bằng mấy, dùng cho gì?
2. Khi nghẽn, AF31 và AF33 cái nào bị bỏ trước?
3. Vượt mức thì policing và shaping làm gì?
4. Vì sao `copy tftp: running-config` không đưa router về đúng bản cũ?
5. Sau khi chép IOS mới, phải làm gì trước khi `reload`?

<details markdown="1">
<summary>Đáp án</summary>

1. 46, cho thoại.
2. AF33.
3. Policing bỏ hoặc hạ nhãn, shaping giữ lại gửi sau.
4. Nó trộn vào cấu hình đang chạy, không xóa phần thừa.
5. `verify /md5`, đặt `boot system`, lưu cấu hình.

</details>

## Tham khảo

- [Cisco: Quality of Service for Voice over IP](https://cisco.com/en/US/docs/ios/solutions_docs/qos_solutions/QoSVoIP/QoSVoIP.html)
- [NetworkLessons: How to upgrade Cisco IOS Image](https://networklessons.com/system-management/upgrade-cisco-ios-image)
- [RFC 2597: Assured Forwarding PHB](https://www.rfc-editor.org/rfc/rfc2597)

[← Buổi 43](/writeups/ccna-theory/buoi-43-kien-truc-mang-ao-hoa-cloud-vrf/) · [Buổi 45: Chẩn đoán kết nối →](/writeups/ccna-theory/buoi-45-chan-doan-ket-noi/)
