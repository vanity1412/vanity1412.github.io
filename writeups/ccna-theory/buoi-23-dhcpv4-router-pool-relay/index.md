---
layout: page-toc
title: "Buổi 23: DHCPv4, pool trên router và relay"
permalink: /writeups/ccna-theory/buoi-23-dhcpv4-router-pool-relay/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Đặt IP tay cho 3 máy thì ổn. Cho 300 máy, cộng thêm điện thoại của khách ra vào cả ngày, thì không. **DHCP** phát địa chỉ tự động, và router Cisco làm được việc đó.

Học xong, bạn sẽ:

- Kể được bốn bước DORA.
- Cấu hình DHCP pool trên router cho một hay nhiều VLAN.
- Dùng `ip helper-address` khi server ở mạng khác.
- Tìm lỗi khi máy không nhận được IP.

Nguồn bài giảng: [video Buổi 23 trên YouTube](https://www.youtube.com/watch?v=Vk3UrtopJv0).

## DHCP cấp những gì?

| Thông số | Ý nghĩa |
| --- | --- |
| IP address | Địa chỉ máy sẽ dùng |
| Subnet mask | Phạm vi mạng con |
| Default gateway | Đường ra mạng khác |
| DNS server | Phân giải tên miền |
| Domain name | Tên miền nội bộ |
| Lease time | Được mượn địa chỉ bao lâu |

## DORA

[![Bốn bản tin DHCP DORA](/assets/img/diagrams/ccna23-dora.svg)](/assets/img/diagrams/ccna23-dora.svg)

| Bước | Bản tin | Hướng | Nội dung |
| --- | --- | --- | --- |
| 1 | **D**iscover | Client → broadcast | Có DHCP server nào không? |
| 2 | **O**ffer | Server → client | Tôi có địa chỉ này cho bạn |
| 3 | **R**equest | Client → broadcast | Tôi lấy địa chỉ đó |
| 4 | **A**CK | Server → client | Xác nhận, dùng đi |

Request vẫn broadcast để các server khác biết client đã chọn ai. Client dùng UDP port 68, server port 67.

### Vì sao phải tới bốn bước?

Hai bước nghe có vẻ đủ: xin, rồi cho. Nhưng trong LAN có thể có **hai** DHCP server, và cả hai cùng giơ tay mời. Request được phát broadcast để một câu nói làm hai việc: server được chọn biết mà chốt, server còn lại biết mà thu lời mời về. ACK ở cuối là lúc địa chỉ thật sự thuộc về client.

### Địa chỉ là đồ mượn

Client không sở hữu địa chỉ, nó **thuê**. Với lease 24 giờ:

| Thời điểm | Client làm gì |
| --- | --- |
| Giờ thứ 12 (50%) | Gửi Request **thẳng** tới server cũ xin gia hạn |
| Giờ thứ 21 (87,5%) | Server cũ im lặng thì **broadcast** Request, server nào gia hạn cũng được |
| Giờ thứ 24 | Không ai trả lời: phải bỏ địa chỉ, làm lại từ Discover |

Điều này giải thích một sự cố rất khó hiểu: DHCP server chết lúc sáng mà **không ai kêu ca**, rồi đến chiều các máy lần lượt rớt mạng. Địa chỉ đang thuê vẫn dùng được cho đến khi hết hạn.


Không ai trả lời thì Windows tự đặt `169.254.x.x`.

## DHCP pool trên router

```text
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp pool LAN1
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
 domain-name lab.local
 lease 1
```

| Lệnh | Vai trò |
| --- | --- |
| `ip dhcp excluded-address` | Dải **không** cấp (gateway, server, máy in). Gõ ở global, không nằm trong pool |
| `ip dhcp pool <tên>` | Tạo pool |
| `network` | Dải được cấp |
| `default-router` | Gateway cho client |
| `dns-server` | DNS cho client |
| `domain-name` | Domain cho client |
| `no ip dhcp pool <tên>` | Xóa pool cũ |

Router chọn pool dựa theo địa chỉ cổng nhận Discover (hoặc địa chỉ relay gửi kèm). (Lệnh `lease` có trên router thật; Packet Tracer không hỗ trợ đầy đủ.)

## DHCP theo VLAN với router-on-a-stick

Thay vì đặt mỗi VLAN một server, một router cấp cho tất cả:

| VLAN | Mạng | Gateway | Pool |
| --- | --- | --- | --- |
| 2 | 192.168.1.0/24 | 192.168.1.1 | VLAN2 |
| 3 | 10.0.0.0/24 | 10.0.0.1 | VLAN3 |
| 4 | 172.16.1.0/24 | 172.16.1.1 | VLAN4 |

```text
interface g0/0
 no shutdown
interface g0/0.2
 encapsulation dot1q 2
 ip address 192.168.1.1 255.255.255.0
interface g0/0.3
 encapsulation dot1q 3
 ip address 10.0.0.1 255.255.255.0
interface g0/0.4
 encapsulation dot1q 4
 ip address 172.16.1.1 255.255.255.0
!
ip dhcp excluded-address 192.168.1.1
ip dhcp excluded-address 10.0.0.1
ip dhcp excluded-address 172.16.1.1
ip dhcp pool VLAN2
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
ip dhcp pool VLAN3
 network 10.0.0.0 255.255.255.0
 default-router 10.0.0.1
ip dhcp pool VLAN4
 network 172.16.1.0 255.255.255.0
 default-router 172.16.1.1
```

Cổng switch nối router phải là **trunk**.

## Server tập trung và relay

[![DHCP relay với ip helper-address](/assets/img/diagrams/ccna23-relay.svg)](/assets/img/diagrams/ccna23-relay.svg)

Đưa DHCP server sang mạng riêng, ví dụ `10.0.0.254`. Broadcast không qua router, nên trên **mỗi cổng gateway phía client**:

```text
interface g0/0.2
 ip helper-address 10.0.0.254
```

Router chuyển Discover thành unicast tới server và ghi địa chỉ cổng nhận vào trường **giaddr**, để server chọn đúng pool. Server cần có route về các mạng client.

## Router làm DHCP client

Cổng nối nhà mạng thường nhận IP động:

```text
interface g0/1
 ip address dhcp
 no shutdown
```

## Kiểm tra

```text
show ip dhcp binding      địa chỉ đã cấp cho ai
show ip dhcp pool         còn bao nhiêu địa chỉ
show ip dhcp conflict     địa chỉ bị trùng
debug ip dhcp server events
```

Trên PC: **IP Configuration → DHCP**, hoặc `ipconfig /release` rồi `ipconfig /renew`.

## Máy không nhận IP thì xem gì?

Câu hỏi đầu tiên: Discover có tới được server không?

| Kiểm tra | Lỗi hay gặp |
| --- | --- |
| VLAN của cổng PC | Sai VLAN |
| Trunk lên router | Chưa trunk hoặc VLAN không được phép |
| Cổng gateway | Chưa `no shutdown` |
| `ip helper-address` | Đặt nhầm cổng, sai IP server |
| `network` trong pool | Không khớp subnet của cổng gateway |
| Route | Server không có đường về |
| `show ip dhcp pool` | Hết địa chỉ |

## Kinh nghiệm thực tế

- Đặt `excluded-address` **trước** khi tạo pool, không thì router có thể cấp mất địa chỉ của chính server.
- Mạng khách đông người ra vào nên đặt lease ngắn, mạng văn phòng thì dài hơn.
- Ai đó cắm router Wi-Fi nhà vào mạng công ty (rogue DHCP) làm máy nhận gateway lạ. Chống bằng [DHCP snooping](/writeups/ccna-theory/buoi-27-layer2-attacks-port-security/).

## Tự kiểm tra

1. Viết đủ bốn bước DORA.
2. `ip helper-address` trỏ tới đâu, đặt ở đâu?
3. Máy nhận `169.254.10.5` nghĩa là gì?

<details markdown="1">
<summary>Đáp án</summary>

1. Discover, Offer, Request, ACK.
2. Trỏ tới DHCP server, đặt trên cổng gateway phía client.
3. Không nhận được trả lời từ DHCP server.

</details>

[← Buổi 22](/writeups/ccna-theory/buoi-22-stp-tuning-etherchannel/) · [Buổi 24: HSRP →](/writeups/ccna-theory/buoi-24-fhrp-hsrp-default-gateway-redundancy/)
