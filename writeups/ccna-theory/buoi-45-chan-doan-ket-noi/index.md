---
layout: page-toc
title: "Buổi 45: Chẩn đoán lỗi cổng, máy trạm và DHCP"
permalink: /writeups/ccna-theory/buoi-45-chan-doan-ket-noi/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Đề v2.0 đổi nhiều mục từ "mô tả" sang "chẩn đoán". Bài này gom các bước tìm lỗi nằm rải rác ở những buổi trước vào một chỗ. Lệnh trong bài **chưa được chạy lại trên thiết bị**.

Học xong, bạn sẽ:
- Đọc được bộ đếm lỗi trên cổng và đoán nguyên nhân.
- Kiểm tra cấu hình mạng trên Windows, macOS và Linux.
- Lần theo lỗi DHCP trên IOS từ client tới server.

## 1. Đi từ dưới lên

Khi người dùng báo "mất mạng", hỏi bốn câu theo thứ tự, câu nào sai thì dừng ở đó:

1. Cổng và cáp có lên không?
2. Máy có địa chỉ, mask, gateway đúng không?
3. Ping được gateway không, rồi ping được mạng xa không?
4. Phân giải tên được không, ứng dụng có chạy không?

## 2. Trạng thái cổng

[![Đọc dòng trạng thái của show interfaces](/assets/img/diagrams/ccna45-interface-status.svg)](/assets/img/diagrams/ccna45-interface-status.svg)

`show interfaces` và `show ip interface brief` cho hai cột: lớp 1 và giao thức lớp 2.

| Trạng thái | Thường là |
| --- | --- |
| up / up | Bình thường |
| down / down | Không cáp, cáp hỏng, đầu kia tắt, sai loại module |
| up / down | Lớp 1 có tín hiệu nhưng lớp 2 lỗi, ví dụ lệch encapsulation |
| administratively down | Chưa `no shutdown` |
| err-disabled | Bị khóa do port security, BPDU guard... Xem `show interfaces status err-disabled` |

## 3. Đọc bộ đếm lỗi

```text
show interfaces g0/1
show interfaces g0/1 counters errors
clear counters g0/1
```

Con số cộng dồn từ lúc khởi động. Xóa bộ đếm, chờ vài phút rồi xem lại, lỗi còn **tăng** mới là lỗi đang xảy ra.

| Bộ đếm | Nghĩa | Nghi ngờ |
| --- | --- | --- |
| CRC | Frame sai FCS | Cáp xấu, đầu nối bẩn, nhiễu điện, lệch duplex |
| runts | Frame ngắn hơn 64 byte | Va chạm, card mạng lỗi |
| giants | Frame dài hơn mức cho phép | Lệch MTU, thiếu cấu hình jumbo |
| input errors | Tổng các lỗi chiều vào | Xem các dòng con |
| late collision | Va chạm sau 64 byte đầu | **Lệch duplex**, cáp quá dài |
| output drops | Bỏ gói khi gửi | Cổng nghẽn |

**Lệch duplex** có dấu hiệu riêng: đầu half thấy late collision, đầu full thấy CRC và runt. Link vẫn `up`, chỉ chậm. Để cả hai đầu `auto`, hoặc ép cả hai giống nhau.

## 4. Cáp đồng và cáp quang

| Kiểm tra | Cáp đồng | Cáp quang |
| --- | --- | --- |
| Khoảng cách | Tối đa 100 m | Tùy loại sợi và module |
| Nối sai | Thẳng hay chéo (auto-MDIX thường tự đảo) | Tx phải nối sang Rx |
| Loại | Cat5e, Cat6, Cat6a | Multimode đi gần, single-mode đi xa |
| Mức tín hiệu | Không đo trên IOS | `show interfaces transceiver detail` |

Công suất thu quá thấp hoặc quá cao so với ngưỡng in ra đều gây lỗi. Đường ngắn mà dùng module đi xa có thể cần suy hao thêm.

## 5. Kiểm tra trên máy trạm

| Cần xem | Windows | macOS | Linux |
| --- | --- | --- | --- |
| IP, mask | `ipconfig /all` | `ifconfig` | `ip addr` |
| Gateway, bảng route | `route print` | `netstat -rn` | `ip route` |
| Bảng ARP | `arp -a` | `arp -a` | `ip neigh` |
| DNS đang dùng | `ipconfig /all` | `scutil --dns` | `resolvectl status` |
| Truy vấn DNS | `nslookup` | `dig` | `dig` |
| Đường đi | `tracert` | `traceroute` | `traceroute`, `tracepath` |
| Xin lại địa chỉ | `ipconfig /release`, `/renew` | Renew DHCP Lease trong cài đặt mạng | `nmcli connection up <tên>` |
| Wi-Fi | `netsh wlan show interfaces` | `sudo wdutil info` | `iw dev wlan0 link`, `nmcli dev wifi` |

Máy nhận địa chỉ `169.254.x.x` nghĩa là **không nhận được trả lời DHCP**.

### Wi-Fi kết nối không được

| Triệu chứng | Kiểm tra |
| --- | --- |
| Không thấy SSID | Băng tần máy hỗ trợ, AP có phát ở vùng đó không, SSID có ẩn không |
| Hỏi mật khẩu hoài | Sai khóa, hoặc máy không hỗ trợ WPA3 |
| Lỗi xác thực 802.1X | Tài khoản, chứng chỉ server, đồng hồ máy |
| Kết nối được nhưng không có mạng | VLAN của WLAN, DHCP, gateway |
| Chậm, rớt | RSSI, nhiễu, kênh ([Buổi 46](/writeups/ccna-theory/buoi-46-bo-sung-de-v2/)) |

## 6. DHCP trên IOS

Client xin địa chỉ theo DORA. Tìm xem gói dừng ở đâu.

| Chỗ | Lệnh | Lỗi hay gặp |
| --- | --- | --- |
| Client là router | `show ip interface brief`, `show dhcp lease` | Thiếu `ip address dhcp`, cổng tắt |
| Switch ở giữa | `show vlan brief`, `show ip dhcp snooping` | Sai VLAN; cổng về server chưa `ip dhcp snooping trust` |
| Relay | `show ip interface vlan 10` | Thiếu `ip helper-address`, đặt nhầm cổng (phải là cổng **phía client**) |
| Server | `show ip dhcp pool`, `binding`, `conflict` | Hết địa chỉ; `network` không khớp subnet của client; chưa `excluded-address` |
| Đường về | `show ip route` trên server | Server không có route về subnet client |

```text
show ip dhcp server statistics
debug ip dhcp server packet
undebug all
```

Relay ghi địa chỉ cổng phía client vào trường `giaddr`. Server dựa vào đó để chọn pool và để gửi trả lời, nên thiếu route về địa chỉ này là Offer không tới được.

## 7. Ping mở rộng và traceroute

```text
ping 10.0.0.1 source GigabitEthernet0/1 repeat 100 size 1500 df-bit
traceroute 10.0.0.1 source Loopback0
```

`source` kiểm tra luôn đường về tới đúng subnet đó. `size` kèm `df-bit` để tìm lỗi MTU.

| Ký hiệu ping | Nghĩa |
| --- | --- |
| `!` | Có trả lời |
| `.` | Hết giờ chờ |
| `U` | Router báo không tới được |
| `M` | Cần phân mảnh nhưng DF đã bật |

Trong traceroute, `*` ở giữa đường rồi vẫn đi tiếp thường chỉ là router đó không trả lời. `*` liên tục đến cuối mới đáng nghi.

## 8. Bắt gói

Trên IOS XE có **Embedded Packet Capture**:

```text
monitor capture CAP interface GigabitEthernet1 both
monitor capture CAP match ipv4 any any
monitor capture CAP start
monitor capture CAP stop
show monitor capture CAP buffer brief
monitor capture CAP export flash:cap.pcap
```

Trên switch, **SPAN** chép traffic sang một cổng cắm máy chạy Wireshark:

```text
monitor session 1 source interface GigabitEthernet0/1 both
monitor session 1 destination interface GigabitEthernet0/2
```

Packet Tracer không có capture kiểu này, hãy dùng chế độ Simulation.

## Tự kiểm tra

1. Một đầu cổng thấy late collision, đầu kia thấy CRC. Nghi gì?
2. Máy có địa chỉ `169.254.7.9`. Kết luận được gì?
3. `ip helper-address` đặt ở cổng nào?
4. Vì sao ping nên có `source`?

<details markdown="1">
<summary>Đáp án</summary>

1. Lệch duplex.
2. Máy không nhận được trả lời DHCP.
3. Cổng (hoặc SVI) phía client.
4. Để gói trả lời phải tìm được đường về đúng subnet cần kiểm tra.

</details>

[← Buổi 44](/writeups/ccna-theory/buoi-44-qos-quan-ly-file-ios/) · [Buổi 46: Phần bổ sung theo đề v2.0 →](/writeups/ccna-theory/buoi-46-bo-sung-de-v2/)
