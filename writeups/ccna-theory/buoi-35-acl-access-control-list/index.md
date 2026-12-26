---
layout: page-toc
title: "Buổi 35: Access Control List"
permalink: /writeups/ccna-theory/buoi-35-acl-access-control-list/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Định tuyến xong thì ai cũng tới được mọi nơi, đúng như mặc định của router. Giờ phòng khách không được vào mạng kế toán, và chỉ admin được SSH vào router. Công cụ cho việc đó là **ACL**.

Học xong, bạn sẽ:

- Hiểu router đọc ACL ra sao và implicit deny.
- Tính wildcard mask.
- Viết standard và extended ACL, đặt đúng cổng, đúng chiều.

Nguồn bài giảng: [video Buổi 35 trên YouTube](https://www.youtube.com/watch?v=OBv-gBj9brA). Thực hành Packet Tracer bài **5.1.8** và **5.1.9**.

## ACL là gì?

[![Thứ tự xử lý gói qua ACL](/assets/img/diagrams/ccna35-acl-xu-ly.svg)](/assets/img/diagrams/ccna35-acl-xu-ly.svg)

Danh sách câu lệnh `permit` / `deny` để lọc gói dựa trên header. Giống danh sách của bảo vệ ở cửa.

Ba quy tắc:

1. Đọc **từ trên xuống**, khớp dòng đầu tiên thì làm theo và **dừng**.
2. Cuối danh sách luôn có **`deny any` ngầm**. Chỉ viết `deny` mà không có `permit` là chặn sạch.
3. ACL chỉ có tác dụng khi được **áp** vào interface (hoặc VTY).

Chiều: **in** là gói đi vào router qua cổng đó, **out** là đi ra. Luôn đứng ở vị trí router mà nhìn. Mỗi cổng, mỗi chiều, mỗi giao thức chỉ một ACL.

## Wildcard mask

**0 = phải khớp, 1 = bỏ qua.**

| Muốn khớp | Wildcard | Viết tắt |
| --- | --- | --- |
| Một máy 192.168.10.10 | 0.0.0.0 | `host 192.168.10.10` |
| Mạng /24 | 0.0.0.255 | |
| Mạng /26 | 0.0.0.63 | |
| Tất cả | 255.255.255.255 | `any` |

## Standard và extended

[![Vị trí đặt ACL standard và extended](/assets/img/diagrams/ccna35-vi-tri-acl.svg)](/assets/img/diagrams/ccna35-vi-tri-acl.svg)

| | Standard | Extended |
| --- | --- | --- |
| Số | 1–99, 1300–1999 | 100–199, 2000–2699 |
| Lọc theo | Chỉ **IP nguồn** | Nguồn, đích, giao thức, port |
| Nên đặt | **Gần đích** | **Gần nguồn** |

Standard không biết gói đi đâu, đặt gần nguồn sẽ chặn cả những đường không định chặn. Extended biết rõ, chặn sớm để khỏi tốn băng thông.

## Standard ACL

```text
access-list 10 remark Chan may 192.168.10.10
access-list 10 deny host 192.168.10.10
access-list 10 permit 192.168.10.0 0.0.0.255
interface g0/1
 ip access-group 10 out
```

`remark` chỉ là chú thích. Muốn cho qua mọi thứ còn lại: `access-list 10 permit any`.

## Named ACL

Dễ đọc và sửa được từng dòng:

```text
ip access-list standard CHI_ADMIN
 permit 192.168.99.0 0.0.0.255
line vty 0 15
 access-class CHI_ADMIN in
```

Trên VTY dùng `access-class`, không phải `ip access-group`.

## Extended ACL

```text
ip access-list extended KHACH
 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit udp 192.168.30.0 0.0.0.255 any eq 53
 permit udp any any eq bootps
 permit tcp 192.168.30.0 0.0.0.255 any eq 80
 permit tcp 192.168.30.0 0.0.0.255 any eq 443
interface g0/2
 ip access-group KHACH in
```

Cú pháp: `permit|deny <giao thức> <nguồn> <wildcard> <đích> <wildcard> [eq port]`. Giao thức `ip` là mọi thứ; `icmp` cho ping. Dòng `bootps` để máy khách còn xin được DHCP.

Viết **cụ thể trước, tổng quát sau**.

### Thử làm router: ba gói đi qua ACL `KHACH`

Laptop khách `192.168.30.50` gửi ba gói. Đọc từ trên xuống như router:

| Gói | Dòng khớp đầu tiên | Kết quả |
| --- | --- | --- |
| HTTPS tới `192.168.10.5` (kế toán) | Dòng 1, `deny ip` tới `192.168.10.0` | **Bỏ**, dù dòng 5 cho phép port 443 |
| HTTPS tới `203.0.113.5` | Dòng 1 không khớp đích… dòng 5 khớp | **Cho qua** |
| Ping tới `8.8.8.8` | Không dòng nào nói về ICMP | **Bỏ** bởi implicit deny |

Giờ thử chuyển dòng `deny` xuống cuối. Gói đầu tiên sẽ khớp dòng port 443 trước và lọt vào mạng kế toán. Cùng năm dòng đó, chỉ đổi thứ tự là thủng.

## Sửa và xem

```text
show access-lists
show ip interface g0/2
ip access-list extended KHACH
 no 40
 45 permit tcp 192.168.30.0 0.0.0.255 any eq 8080
```

Các dòng tự đánh số 10, 20, 30… nên `40` ở đây là dòng cho port 80. Luôn `show access-lists` để xem số trước khi xóa: xóa nhầm dòng `30` là khách mất DHCP.

`show access-lists` cho số thứ tự dòng và **bộ đếm khớp**, công cụ tìm lỗi tốt nhất.

## Quy trình làm lab

1. Đọc yêu cầu: chặn, cho ai, đến đâu.
2. Vẽ đường gói đi: nguồn → router gần nguồn → trung gian → router gần đích → đích.
3. Tính wildcard.
4. Viết từ cụ thể đến tổng quát.
5. Áp đúng cổng, đúng chiều.
6. Thử cả trường hợp **bị chặn** và **được phép**, rồi `show access-lists`.

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân |
| --- | --- |
| Chặn hết | Thiếu `permit`, implicit deny |
| Không chặn gì | Chưa áp, sai chiều, hoặc dòng `permit` rộng đứng trước |
| Ping đi được mà dịch vụ không | Chưa permit đúng port |
| Mất DHCP, DNS | Quên cho phép chúng |

## Kinh nghiệm thực tế

- Áp ACL trên cổng đang dùng để quản trị từ xa là cách nhanh nhất để tự khóa mình. Hẹn `reload in 10` trước.
- Viết xong cả danh sách rồi mới áp.
- ACL trên router không lọc gói do chính router sinh ra theo chiều out.
- Thêm `deny ip any any` tường minh ở cuối để thấy bộ đếm của những gói bị bỏ.

## Tự kiểm tra

1. ACL chỉ có `deny host 10.0.0.5`. Máy `10.0.0.6` qua được không?
2. Standard ACL đặt gần đâu?
3. Wildcard của `/27`?
4. Lệnh áp ACL vào VTY?

<details markdown="1">
<summary>Đáp án</summary>

1. Không, implicit deny.
2. Gần đích.
3. 0.0.0.31.
4. `access-class <tên> in`.

</details>

[← Buổi 34](/writeups/ccna-theory/buoi-34-ospf-advanced-pointtopoint-passive-drbdr/) · [Buổi 36: NAT →](/writeups/ccna-theory/buoi-36-nat-ipv4-static-dynamic-pat/)
