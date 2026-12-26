---
layout: page-toc
title: "Buổi 2: Cisco IOS"
permalink: /writeups/ccna-theory/buoi-2-cisco-ios/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Bạn vừa mở hộp một con switch mới, cắm điện, đèn sáng. Giờ bạn muốn đặt tên và đặt mật khẩu cho nó, nhưng nó không có màn hình, không có bàn phím, cũng chưa có địa chỉ IP. Làm sao "nói chuyện" với nó? Buổi này trả lời câu đó.

Học xong, bạn sẽ:

- Hiểu Cisco IOS là gì và khác gì hệ điều hành trên máy tính.
- Kết nối được vào switch bằng cáp console.
- Biết mình đang ở chế độ lệnh nào và chuyển qua lại được.
- Cấu hình hostname, mật khẩu, banner, IP quản trị và lưu lại.

Nguồn bài giảng: [video Buổi 2 trên YouTube](https://www.youtube.com/watch?v=M-cZF_6OV3Y).

## Thiết bị mạng cũng cần hệ điều hành

Switch và router là máy tính chuyên dụng: có CPU, RAM, bộ nhớ lưu trữ và cổng mạng. Muốn phần cứng đó làm việc thì phải có hệ điều hành (operating system), phần mềm quản lý phần cứng và cung cấp môi trường cho các dịch vụ chạy. Máy tính của bạn dùng Windows hoặc Linux, còn thiết bị Cisco dùng **Cisco IOS**.

Một hệ điều hành thường được chia thành các lớp:

| Lớp | Việc nó làm |
| --- | --- |
| Hardware | Phần cứng: CPU, RAM, cổng mạng |
| Kernel (nhân) | Phần lõi của hệ điều hành, điều khiển phần cứng và phân chia tài nguyên |
| Shell | Lớp nhận lệnh từ người dùng rồi chuyển xuống kernel |

Bạn không chạm trực tiếp vào kernel. Bạn nói chuyện với shell, bằng một trong hai kiểu giao diện.

## GUI và CLI

**GUI** (Graphical User Interface) dùng cửa sổ, biểu tượng và chuột, như khi bạn double-click mở thư mục. **CLI** (Command Line Interface) chỉ có dòng chữ: bạn gõ lệnh, thiết bị trả lời.

| | GUI | CLI |
| --- | --- | --- |
| Cách dùng | Bấm chuột | Gõ lệnh |
| Ưu điểm | Dễ làm quen | Nhanh, nhẹ, chép lại và tự động hóa được |
| Nhược điểm | Tốn tài nguyên, khó lặp lại hàng loạt | Phải nhớ lệnh |

Router và switch Cisco chủ yếu được cấu hình bằng CLI. Gõ lệnh cho một switch hay cho một trăm switch thì vẫn là đoạn chữ đó, nên CLI rất hợp với công việc quản trị.

## Vào thiết bị lần đầu bằng cáp console

Switch mới chưa có IP nên bạn chưa thể truy cập từ xa. Cách cơ bản nhất là cắm cáp console trực tiếp từ máy tính vào cổng **Console** trên thiết bị. Ngoài đời, đầu cáp phía máy tính thường là cổng serial hoặc USB, và bạn mở phần mềm như PuTTY hay Tera Term.

| Cách truy cập | Cần gì | Khi nào dùng |
| --- | --- | --- |
| Console | Cáp console, ngồi cạnh thiết bị | Cấu hình ban đầu, khôi phục khi mạng hỏng |
| Telnet | Thiết bị đã có IP | Truy cập từ xa, không mã hóa, nên tránh |
| SSH | Thiết bị đã có IP và đã bật SSH | Truy cập từ xa có mã hóa, nên dùng |

Trong Packet Tracer:

1. Kéo một PC và một switch 2960 ra.
2. Chọn dây **Console** (màu xanh nhạt), nối cổng **RS232** của PC vào cổng **Console** của switch.
3. Bấm vào PC, mở **Desktop → Terminal**, giữ thông số mặc định (9600 bits per second, 8 data bits, không parity, 1 stop bit) rồi bấm OK.
4. Nhấn Enter, bạn sẽ thấy `Switch>`.

## Các chế độ lệnh

[![Các chế độ lệnh của Cisco IOS và lệnh chuyển qua lại](/assets/img/diagrams/ccna02-che-do-ios.svg)](/assets/img/diagrams/ccna02-che-do-ios.svg)

IOS chia CLI thành nhiều tầng quyền. Mỗi chế độ chỉ nhận một nhóm lệnh, nên gõ đúng lệnh ở sai chế độ vẫn báo lỗi. Hãy nhìn dấu nhắc để biết mình đang ở đâu.

Hình dung như một tòa nhà: sảnh ai cũng vào được, phòng điều hành cần chìa khóa, và muốn sửa thứ gì thì phải vào đúng phòng chứa nó.

| Chế độ | Dấu nhắc | Làm được gì | Vào bằng |
| --- | --- | --- | --- |
| User EXEC | `Switch>` | Xem thông tin cơ bản | Mặc định khi đăng nhập |
| Privileged EXEC | `Switch#` | `show`, `copy`, `reload` và mọi lệnh quản trị | `enable` |
| Global Configuration | `Switch(config)#` | Cấu hình chung cho cả thiết bị | `configure terminal` |
| Line Configuration | `Switch(config-line)#` | Cấu hình đường truy cập console, VTY | `line console 0`, `line vty 0 15` |
| Interface Configuration | `Switch(config-if)#` | Cấu hình từng cổng | `interface fa0/1`, `interface vlan 1` |

Ba lệnh để đi ra:

- `exit`: lùi một tầng.
- `end` hoặc `Ctrl+Z`: về thẳng Privileged EXEC.
- `disable`: từ Privileged EXEC về User EXEC.

Đi thử một vòng:

```text
Switch> enable
Switch# configure terminal
Switch(config)# line console 0
Switch(config-line)# exit
Switch(config)# interface vlan 1
Switch(config-if)# end
Switch#
```

Muốn chạy lệnh `show` khi đang ở chế độ cấu hình, thêm `do` phía trước, ví dụ `do show running-config`.

### Vì sao phải chia nhiều chế độ?

Hãy tưởng tượng bạn trực ca đêm và chỉ cần xem cổng nào đang tắt. Nếu mọi lệnh nằm chung một chỗ, gõ nhầm một dòng là cả tầng mất mạng. Chia chế độ buộc bạn phải **cố ý** bước qua một cánh cửa trước khi thay đổi gì đó: `>` để nhìn, `#` để quản trị, `(config)#` để sửa.

Có một điều dễ làm người mới giật mình: IOS không có nút "Áp dụng". Lệnh cấu hình có hiệu lực **ngay khi bạn nhấn Enter**. Gõ `shutdown` nhầm cổng thì cổng đó tắt luôn, không ai hỏi lại. Vì vậy hãy đọc dấu nhắc trước mỗi lần nhấn Enter.

## Cú pháp lệnh và công cụ trợ giúp

Một lệnh IOS thường gồm **command** (lệnh), **keyword** (từ khóa cố định) và **argument** (giá trị bạn tự điền):

```text
ping 192.168.1.1          → command + argument
show ip interface brief   → command + keyword
hostname SW1              → command + argument
```

Bạn không cần thuộc lòng:

| Công cụ | Ví dụ | Tác dụng |
| --- | --- | --- |
| `?` | `?` | Liệt kê lệnh dùng được ở chế độ hiện tại |
| `?` sau chữ | `sh?` | Liệt kê lệnh bắt đầu bằng `sh` |
| `?` sau dấu cách | `show ?` | Gợi ý từ tiếp theo |
| `Tab` | `conf` + `Tab` | Tự điền thành `configure` |
| Viết tắt | `en`, `conf t`, `sh ip int br` | Chạy được nếu phần viết tắt không trùng lệnh khác |
| Mũi tên lên | | Gọi lại lệnh vừa gõ |

Vài thông báo lỗi bạn sẽ gặp:

| Thông báo | Nghĩa là |
| --- | --- |
| `% Invalid input detected at '^' marker.` | Gõ sai ở vị trí dấu `^`, hoặc đang ở sai chế độ |
| `% Incomplete command.` | Thiếu tham số |
| `% Ambiguous command` | Viết tắt quá ngắn, trùng nhiều lệnh |

Gõ sai lệnh ở dấu nhắc `#`, đôi khi IOS tưởng đó là tên máy và đi tra DNS, làm bạn phải chờ. Lệnh `no ip domain-lookup` tắt việc đó. Muốn hủy một cấu hình đã nhập, gõ lại nó với `no` phía trước.

## Cấu hình cơ bản và bảo mật

Đây là phần bạn sẽ làm đi làm lại ở hầu hết mọi lab. Mật khẩu trong ví dụ là mật khẩu luyện tập, đừng dùng cho thiết bị thật.

```text
enable
configure terminal
hostname SW1
no ip domain-lookup

enable secret class

line console 0
 password cisco
 login
 exit

line vty 0 15
 password cisco
 login
 exit

service password-encryption
banner motd #Chi nguoi duoc phep moi duoc truy cap!#
end
```

Giải thích từng phần:

- `hostname`: đặt tên để khỏi gõ nhầm sang thiết bị khác. Tên không có dấu cách.
- `enable secret`: khóa đường vào Privileged EXEC, lưu dưới dạng băm. Nó mạnh hơn `enable password` (lưu dạng văn bản rõ, ai xem cấu hình cũng đọc được). Nếu cấu hình cả hai, IOS dùng `enable secret`.
- `line console 0`: khóa đường cắm cáp trực tiếp.
- `line vty 0 15`: khóa 16 đường truy cập từ xa (Telnet, SSH).
- `login`: bắt thiết bị hỏi mật khẩu. Đặt `password` mà quên `login` thì không ai bị hỏi gì.
- `service password-encryption`: che các mật khẩu dạng chữ trong file cấu hình. Đây là mã hóa yếu, chỉ chống người nhìn lén, không chống được người có ý phá.
- `banner motd`: thông báo hiện khi truy cập. Ký tự `#` đánh dấu đầu và cuối nội dung, nên bên trong không được chứa nó.

## Đặt IP cho switch để quản trị từ xa

Cổng của switch Layer 2 không gắn IP trực tiếp. Bạn đặt IP lên một cổng ảo gọi là **SVI** (Switch Virtual Interface), mặc định là `vlan 1`:

```text
configure terminal
interface vlan 1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.1.1
end
```

`ip default-gateway` cần thiết khi bạn quản trị switch từ một mạng khác.

## Lưu cấu hình

[![Các loại bộ nhớ trên thiết bị Cisco và lệnh chép cấu hình](/assets/img/diagrams/ccna02-bo-nho.svg)](/assets/img/diagrams/ccna02-bo-nho.svg)

IOS giữ cấu hình ở hai nơi:

| File | Nằm ở | Đặc điểm |
| --- | --- | --- |
| `running-config` | RAM | Đang chạy, lệnh bạn gõ có hiệu lực ngay, mất khi tắt nguồn |
| `startup-config` | NVRAM | Được nạp khi khởi động |

Gõ xong mà không lưu thì mất điện là mất hết. Lưu bằng:

```text
copy running-config startup-config
```

Nhấn Enter để giữ tên file mặc định. Dạng ngắn là `write memory`. Ngược lại, muốn đưa thiết bị về trắng thì chạy `erase startup-config` rồi `reload`.

## Thực hành

Luyện với bài Packet Tracer **2.2.5.5 (Configuring IOS)** hoặc tự làm theo đề này:

1. Nối PC với switch bằng cáp console.
2. Đặt hostname `SW1`, `enable secret`, mật khẩu console và VTY.
3. Bật mã hóa mật khẩu, thêm banner.
4. Đặt IP cho `vlan 1`, đặt IP cho PC cùng mạng và nối thêm dây mạng (straight-through) vào cổng `fa0/1`.
5. Lưu cấu hình, `reload`, kiểm tra xem mọi thứ còn không.

Các lệnh kiểm tra:

| Lệnh | Cho bạn biết |
| --- | --- |
| `show running-config` | Cấu hình đang chạy |
| `show startup-config` | Cấu hình đã lưu |
| `show ip interface brief` | IP và trạng thái từng cổng |
| `show version` | Phiên bản IOS, thời gian hoạt động, phần cứng |

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Terminal trống trơn | Cắm nhầm cổng, dùng nhầm dây, chưa nhấn Enter, hoặc sai tốc độ 9600 |
| Lệnh báo `Invalid input` | Đang ở sai chế độ |
| Reload xong mất hết | Chưa lưu `startup-config` |
| Telnet bị từ chối, báo chưa đặt mật khẩu | VTY có `login` nhưng chưa có `password` |
| Không ping được IP của switch | `vlan 1` chưa `no shutdown`, hoặc không cổng nào trong VLAN 1 đang hoạt động |

## Kinh nghiệm thực tế

- Dấu nhắc là thứ đầu tiên cần nhìn khi lệnh báo lỗi.
- Trên thiết bị thật, trước khi đổi cấu hình từ xa, hãy lưu bản đang chạy tốt. Có thể hẹn `reload in 10` để thiết bị tự quay về nếu bạn lỡ khóa mình ở ngoài, rồi `reload cancel` khi mọi thứ ổn.
- `show running-config | section line` hay `| include hostname` giúp khỏi cuộn qua cả file.

## Tự kiểm tra

1. Dấu nhắc là `Router(config-if)#`. Bạn đang ở đâu và làm sao về thẳng Privileged EXEC?
2. `enable password` và `enable secret` cùng được đặt, mật khẩu nào có hiệu lực?
3. Vì sao cấu hình lần đầu phải dùng console mà không dùng SSH?
4. Bạn đổi hostname, không lưu, rồi rút điện. Khi bật lại, tên là gì?

<details markdown="1">
<summary>Đáp án</summary>

1. Đang cấu hình một interface. Gõ `end` hoặc nhấn `Ctrl+Z`.
2. `enable secret`.
3. SSH cần thiết bị đã có IP và đã được bật SSH, còn thiết bị mới chưa có cả hai.
4. Tên cũ, theo `startup-config`.

</details>

## Thuật ngữ trong bài

| Thuật ngữ | Nghĩa |
| --- | --- |
| IOS | Hệ điều hành của router và switch Cisco |
| Kernel / Shell | Phần lõi của hệ điều hành / lớp nhận lệnh |
| CLI / GUI | Giao diện dòng lệnh / đồ họa |
| VTY | Đường truy cập ảo cho Telnet, SSH |
| SVI | Cổng ảo của switch dùng để gắn IP |
| RAM / NVRAM | Bộ nhớ mất khi tắt nguồn / bộ nhớ giữ được |

[← Buổi 1](/writeups/ccna-theory/buoi-1-thanh-phan-mang-packettracer-formatted/) · [Buổi 3: Giao thức và mô hình mạng →](/writeups/ccna-theory/buoi-3-giao-thuc-va-mo-hinh-mang/)
