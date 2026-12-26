---
layout: page-toc
title: "Buổi 36: NAT IPv4, static, dynamic và PAT"
permalink: /writeups/ccna-theory/buoi-36-nat-ipv4-static-dynamic-pat/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Cả nhà bạn có cả chục thiết bị mang địa chỉ `192.168.x.x`, nhà hàng xóm cũng y hệt. Vậy mà cả hai đều vào Internet được, dù nhà mạng chỉ cấp cho mỗi nhà một địa chỉ. Router đang **dịch địa chỉ**.

Học xong, bạn sẽ:

- Hiểu vì sao cần NAT và đọc được bảng dịch.
- Phân biệt static NAT, dynamic NAT, PAT.
- Cấu hình và tìm lỗi cả ba.

Nguồn bài giảng: [video Buổi 36 trên YouTube](https://www.youtube.com/watch?v=Qw43NpRGV3Q).

## Vì sao cần NAT?

IPv4 chỉ có 32 bit, địa chỉ public có hạn. Giải pháp: bên trong dùng địa chỉ **private**, ra Internet mới đổi sang public. NAT chạy trên router hoặc firewall ở biên.

| Dải private | CIDR |
| --- | --- |
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Địa chỉ private không được định tuyến trên Internet.

## NAT hoạt động thế nào?

[![Địa chỉ inside local và inside global khi qua NAT](/assets/img/diagrams/ccna36-nat.svg)](/assets/img/diagrams/ccna36-nat.svg)

1. `192.168.10.10` gửi gói ra ngoài.
2. Router tra ACL xem có được dịch không, rồi thay **IP nguồn** (và port, nếu PAT) bằng địa chỉ public, ghi vào **bảng NAT**.
3. Web server trả lời về địa chỉ public.
4. Router tra bảng, đổi **IP đích** lại thành `192.168.10.10`.

| Thuật ngữ | Nghĩa |
| --- | --- |
| Inside local | Địa chỉ thật của máy trong, private |
| Inside global | Địa chỉ máy trong nhìn từ ngoài, public |
| Outside global | Địa chỉ thật của máy ngoài |
| Outside local | Địa chỉ máy ngoài nhìn từ trong (thường giống outside global) |

Theo dõi hai máy cùng mở một website qua PAT, địa chỉ public chung là `209.165.200.1`:

| Máy | Inside local | Inside global | Outside global |
| --- | --- | --- | --- |
| PC1 | 192.168.10.10:50001 | 209.165.200.1:50001 | 203.0.113.5:443 |
| PC2 | 192.168.10.11:50001 | 209.165.200.1:1024 | 203.0.113.5:443 |

Hai máy tình cờ chọn cùng port `50001`, nên router đổi port của PC2 sang số khác (số cụ thể tùy router). Gói trả lời về port nào thì router biết giao cho máy đó.

"Inside/outside" là máy ở phía nào, "local/global" là nhìn từ phía nào.

## Ba kiểu

[![So sánh static NAT, dynamic NAT và PAT](/assets/img/diagrams/ccna36-ba-kieu-nat.svg)](/assets/img/diagrams/ccna36-ba-kieu-nat.svg)

| Kiểu | Cách ánh xạ | Ưu | Hạn chế |
| --- | --- | --- | --- |
| Static | Một private ↔ một public cố định | Từ ngoài vào được, hợp server | Tốn một public cho mỗi máy |
| Dynamic | Mượn public từ pool | Linh hoạt | Pool hết thì máy khác chờ |
| PAT (overload) | Nhiều private chung một public, phân biệt bằng port | Tiết kiệm nhất, phổ biến nhất | Ngoài không tự khởi tạo vào được |

Cả ba đều cần đánh dấu phía:

```text
interface g0/0
 ip address 192.168.10.1 255.255.255.0
 ip nat inside
 no shutdown
interface g0/1
 ip address 209.165.200.1 255.255.255.252
 ip nat outside
 no shutdown
ip route 0.0.0.0 0.0.0.0 209.165.200.2
```

(Địa chỉ cổng ngoài là ví dụ.)

## Lab static NAT

Server `192.168.10.254` cần truy cập được từ ngoài:

```text
ip nat inside source static 192.168.10.254 209.165.200.5
```

Router ISP cần route về địa chỉ public này qua router của bạn.

## Lab dynamic NAT

```text
ip nat pool DYNAMIC_NAT 209.165.200.9 209.165.200.10 netmask 255.255.255.252
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat inside source list 1 pool DYNAMIC_NAT
```

Pool hai địa chỉ: máy thứ ba sẽ không ra được cho đến khi một dòng dịch hết hạn (hoặc bạn `clear ip nat translation *`). ISP cần route `209.165.200.8/30`.

## Lab PAT

Vừa làm lab dynamic NAT thì gỡ luật cũ trước: `clear ip nat translation *` rồi `no ip nat inside source list 1 pool DYNAMIC_NAT`.

Dùng luôn IP cổng ngoài:

```text
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat inside source list 1 interface g0/1 overload
```

Hoặc dùng pool có overload: `ip nat inside source list 1 pool <TÊN> overload`.

ACL ở đây **chọn ai được dịch**, không phải để chặn.

## Kiểm tra

```text
show ip nat translations
show ip nat statistics
show access-lists
clear ip nat translation *
debug ip nat
```

Trong bảng PAT, nhiều dòng cùng inside global nhưng khác port.

## Checklist debug

| Kiểm tra | Lỗi hay gặp |
| --- | --- |
| `ip nat inside` / `outside` | Thiếu hoặc đặt ngược |
| ACL | Sai wildcard, thiếu mạng |
| Tên pool, số ACL | Gõ lệch giữa các lệnh |
| Từ khóa `overload` | Quên, chỉ một máy ra được mỗi địa chỉ |
| Default route | Router không biết đường ra |
| Route phía ISP | Không biết đường về địa chỉ pool |

Cấu hình xong mà bảng trống là bình thường cho đến khi có traffic: ping trước rồi mới xem.

## Kinh nghiệm thực tế

- NAT không phải firewall. Nó che địa chỉ nhưng không thay được ACL hay firewall.
- Static NAT mở server ra Internet thì phải kèm ACL chỉ cho đúng port cần.
- Muốn đổi cấu hình NAT mà IOS báo đang dùng: `clear ip nat translation *` trước.

## Tự kiểm tra

1. `192.168.10.10` là loại địa chỉ nào trong thuật ngữ NAT?
2. Từ khóa nào biến dynamic NAT thành PAT?
3. Server nội bộ cần truy cập từ ngoài dùng kiểu nào?

<details markdown="1">
<summary>Đáp án</summary>

1. Inside local.
2. `overload`.
3. Static NAT.

</details>

[← Buổi 35](/writeups/ccna-theory/buoi-35-acl-access-control-list/) · [Buổi 37: NAT/PAT và WAN →](/writeups/ccna-theory/buoi-37-nat-pat-wan-concepts/)
