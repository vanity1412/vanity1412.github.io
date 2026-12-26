---
layout: page-toc
title: "Buổi 24: FHRP và HSRP, dự phòng default gateway"
permalink: /writeups/ccna-theory/buoi-24-fhrp-hsrp-default-gateway-redundancy/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Bạn đã nối dây dự phòng, chạy STP và EtherChannel. Rồi router làm gateway chết. Cả phòng mất Internet, dù bên cạnh còn một router nữa đang rảnh. Vì mỗi PC chỉ biết **một** địa chỉ gateway, và địa chỉ đó vừa biến mất.

Học xong, bạn sẽ:

- Hiểu vì sao default gateway là điểm lỗi đơn.
- Giải thích được router ảo, active và standby.
- Cấu hình và kiểm thử HSRP trong Packet Tracer.

Nguồn bài giảng: [video Buổi 24 trên YouTube](https://www.youtube.com/watch?v=xk-iwp_bsJA).

## FHRP

[![So sánh HSRP, VRRP và GLBP](/assets/img/diagrams/ccna24-fhrp.svg)](/assets/img/diagrams/ccna24-fhrp.svg)

**First Hop Redundancy Protocol** là nhóm giao thức dự phòng cho chặng đầu tiên của client. Ý tưởng: nhiều router thật giả làm **một router ảo**. PC trỏ gateway vào địa chỉ ảo và không cần biết router thật nào đang phục vụ. Giống số hotline: gọi một số, ai trực thì người đó nghe.

| Giao thức | Nguồn | Cách chia việc |
| --- | --- | --- |
| HSRP | Cisco | Active / Standby |
| VRRP | Chuẩn mở | Master / Backup |
| GLBP | Cisco | Chia tải giữa nhiều router |

## HSRP

[![HSRP với một gateway ảo dùng chung](/assets/img/diagrams/ccna24-hsrp.svg)](/assets/img/diagrams/ccna24-hsrp.svg)

| Khái niệm | Ý nghĩa |
| --- | --- |
| Virtual IP (VIP) | Gateway mà client dùng |
| Virtual MAC | MAC đi cùng VIP, giữ nguyên khi đổi router |
| Active | Đang giữ VIP và chuyển traffic |
| Standby | Chờ sẵn, nghe hello |
| Group | Các router dự phòng cho nhau phải cùng số group |
| Priority | Cao hơn thắng, mặc định 100. Bằng nhau thì IP cổng cao hơn thắng |
| Preempt | Cho router priority cao giành lại vai trò active. Mặc định tắt |
| Hello / Hold | 3 giây / 10 giây |

MAC ảo của HSRP version 1 là `0000.0c07.acXX` (XX là số group dạng hex), version 2 là `0000.0c9f.fXXX`.

PC hỏi ARP cho VIP, router active trả lời bằng MAC ảo. Khi standby tiếp quản, nó dùng đúng IP và MAC đó, nên PC không phải đổi gì.

## Lab

| Thành phần | Địa chỉ |
| --- | --- |
| LAN client | 192.168.1.0/24 |
| R0 phía LAN | 192.168.1.100 |
| R1 phía LAN | 192.168.1.200 |
| **VIP phía LAN** (gateway của PC) | 192.168.1.254 |
| Mạng server | 200.200.200.0/24 |
| VIP phía server | 200.200.200.200 |

R0 (muốn làm active):

```text
hostname R0
interface g0/0
 ip address 192.168.1.100 255.255.255.0
 standby 1 ip 192.168.1.254
 standby 1 priority 150
 standby 1 preempt
 no shutdown
interface g0/1
 ip address 200.200.200.1 255.255.255.0
 standby 2 ip 200.200.200.200
 standby 2 priority 150
 standby 2 preempt
 no shutdown
```

R1:

```text
hostname R1
interface g0/0
 ip address 192.168.1.200 255.255.255.0
 standby 1 ip 192.168.1.254
 standby 1 preempt
 no shutdown
interface g0/1
 ip address 200.200.200.2 255.255.255.0
 standby 2 ip 200.200.200.200
 standby 2 preempt
 no shutdown
```

(Địa chỉ `.1` và `.2` phía server là ví dụ.) PC đặt gateway `192.168.1.254`, server đặt gateway `200.200.200.200` để đường về cũng được dự phòng.

## Interface tracking

Nếu cổng phía server của R0 đứt mà cổng LAN vẫn sống, R0 vẫn làm active cho PC và nuốt gói. Chiều ngược lại cũng vậy: cổng LAN đứt mà R0 vẫn active phía server thì gói trả lời từ server tới R0 rồi bị bỏ. Vì thế mỗi group phải theo dõi cổng của phía bên kia:

```text
interface g0/0
 standby 1 track g0/1 60
interface g0/1
 standby 2 track g0/0 60
```

150 − 60 = 90, thấp hơn 100 của R1, và R1 (đã bật preempt) giành quyền.

Packet Tracer có thể không nhận con số ở cuối và chỉ trừ mặc định 10. Khi đó 150 − 10 = 140 vẫn cao hơn R1, nên hãy đặt priority của R0 là 105 cho cả hai group (105 − 10 = 95).

## Kiểm tra

```text
show standby
show standby brief
```

Cột `State` cho biết Active hay Standby. Thử từ PC: `ping -t <server>`, tắt cổng LAN của R0, mất vài gói rồi ping lại được.

Chuyện gì xảy ra trong mấy giây đó, với timer mặc định:

| Thời điểm | Sự kiện |
| --- | --- |
| 0 giây | Cổng LAN của R0 tắt, R1 không còn nhận hello |
| Khoảng 7–10 giây | R1 hết hold time, chuyển từ Standby sang Active |
| Ngay sau đó | R1 gửi gratuitous ARP bằng MAC ảo để switch học lại cổng |
| Tiếp theo | PC vẫn gửi tới đúng IP và MAC cũ, giờ R1 nhận |
| R0 sống lại | Vì có `preempt` và priority 150, R0 giành lại vai trò Active |

Trên PC, `arp -a` trước và sau phải cho **cùng một MAC** cho `192.168.1.254`. Đó là bằng chứng rõ nhất rằng PC không hề biết router đã đổi.

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Cả hai đều Active | Hai router không nhận được hello của nhau (sai VLAN, đứt link), hoặc khác group |
| R0 sống lại nhưng không active | Chưa `preempt` |
| PC mất mạng khi chuyển | PC đặt gateway là IP thật thay vì VIP |
| Đi được nhưng không về | Phía trên không biết đường về qua router dự phòng |

## Kinh nghiệm thực tế

- Đặt active HSRP trùng với [root bridge](/writeups/ccna-theory/buoi-22-stp-tuning-etherchannel/) của VLAN đó.
- Muốn chia tải: VLAN 10 active ở R0, VLAN 20 active ở R1.
- Kiểm thử chuyển đổi **trước khi** đưa vào dùng. Dự phòng chưa thử là dự phòng chưa có.

## Tự kiểm tra

1. PC dùng IP nào làm gateway?
2. Priority mặc định là mấy?
3. R0 priority 150 khởi động lại xong có tự làm active không nếu không có preempt?

<details markdown="1">
<summary>Đáp án</summary>

1. Virtual IP.
2. 100.
3. Không, R1 giữ vai trò active.

</details>

[← Buổi 23](/writeups/ccna-theory/buoi-23-dhcpv4-router-pool-relay/) · [Buổi 25: Ôn tập DHCP relay, HSRP, static route →](/writeups/ccna-theory/buoi-25-dhcp-relay-hsrp-static-routing-review/)
