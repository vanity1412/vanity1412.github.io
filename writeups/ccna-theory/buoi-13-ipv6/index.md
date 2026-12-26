---
layout: page-toc
title: "Buổi 13: IPv6"
permalink: /writeups/ccna-theory/buoi-13-ipv6/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

IPv4 có khoảng 4,3 tỷ địa chỉ. Nghe nhiều, cho đến khi mỗi nhà có điện thoại, laptop, TV, camera, đồng hồ và vài cảm biến. **IPv6** dài 128 bit, đủ để khỏi phải tằn tiện nữa. Nó trông đáng sợ, nhưng có quy tắc rõ ràng.

Học xong, bạn sẽ:

- Viết đầy đủ và rút gọn được địa chỉ IPv6.
- Phân biệt global unicast, link-local, unique local, multicast, anycast.
- Hiểu prefix, subnet ID, interface ID và EUI-64.
- Cấu hình IPv6 cho router và PC.

Nguồn bài giảng: [video Buổi 13 trên YouTube](https://www.youtube.com/watch?v=dMVQKf3GCxI).

## IPv6 khác gì?

| | IPv4 | IPv6 |
| --- | --- | --- |
| Độ dài | 32 bit | 128 bit |
| Cách viết | 4 số thập phân, dấu chấm | 8 nhóm hex, dấu hai chấm |
| Broadcast | Có | Không, dùng multicast |
| Phân giải MAC | ARP | NDP |
| Tự cấu hình | Nhờ DHCP | SLAAC hoặc DHCPv6 |
| Header | 20 byte trở lên | 40 byte cố định |

## Cấu trúc và rút gọn

[![Cấu trúc địa chỉ IPv6 global unicast và cách rút gọn](/assets/img/diagrams/ccna13-cau-truc-ipv6.svg)](/assets/img/diagrams/ccna13-cau-truc-ipv6.svg)

Tám **hextet**, mỗi hextet 16 bit, không phân biệt hoa thường:

```text
2001:0DB8:0000:0000:1111:2222:3333:4444
```

Hai quy tắc rút gọn:

1. Bỏ số 0 đứng **đầu** mỗi hextet: `0DB8` → `DB8`, `0000` → `0`.
2. Thay **một** chuỗi hextet toàn 0 liên tiếp bằng `::`.

| Đầy đủ | Rút gọn |
| --- | --- |
| `2001:0DB8:0000:0000:0000:0000:0000:0001` | `2001:DB8::1` |
| `FE80:0000:0000:0000:1234:5678:9ABC:DEF0` | `FE80::1234:5678:9ABC:DEF0` |
| `2001:0DB8:0000:0000:1111:0000:0000:0001` | `2001:DB8::1111:0:0:1` |

`::` chỉ được xuất hiện **một lần**, nếu không sẽ không biết mỗi chỗ thay bao nhiêu số 0. Theo RFC 5952, dùng `::` cho chuỗi dài nhất, bằng nhau thì chọn chuỗi đầu tiên, và viết chữ thường.

## Các loại địa chỉ

| Kiểu | Nghĩa |
| --- | --- |
| Unicast | Gửi cho một interface |
| Multicast | Gửi cho một nhóm |
| Anycast | Nhiều nơi dùng chung một địa chỉ, mạng đưa gói đến nơi gần nhất |

| Loại | Dải | Đặc điểm |
| --- | --- | --- |
| Global unicast (GUA) | `2000::/3` | Định tuyến được trên Internet, giống IPv4 public |
| Link-local (LLA) | `FE80::/10` | Chỉ trong một liên kết, mọi interface IPv6 đều phải có |
| Unique local | `FC00::/7` (thực tế là `FD00::/8`) | Nội bộ, giống IPv4 private |
| Multicast | `FF00::/8` | |
| Loopback | `::1` | Chính máy mình |
| Unspecified | `::` | Chưa có địa chỉ |

`2001:DB8::/32` là dải dành riêng cho tài liệu, nên các ví dụ đều dùng nó.

Multicast hay gặp: `FF02::1` (mọi node), `FF02::2` (mọi router), `FF02::5` và `FF02::6` (OSPFv3).

Một interface thường có **nhiều** địa chỉ cùng lúc: ít nhất một link-local, thêm một hoặc nhiều GUA. Gõ `ipconfig /all` trên Windows bạn sẽ thấy.

## Prefix, subnet ID, interface ID

```text
2001:DB8:ACAD : 0001 : 0000:0000:0000:0010  /64
└ routing prefix /48 ┘└subnet┘└── interface ID 64 bit ──┘
```

| Phần | Ai quyết định |
| --- | --- |
| Global routing prefix (thường /48) | Nhà cung cấp cấp cho tổ chức |
| Subnet ID (16 bit) | Bạn chia, được 65.536 mạng |
| Interface ID (64 bit) | Máy trong mạng |

LAN gần như luôn dùng `/64`, vì SLAAC yêu cầu như vậy. Chia subnet IPv6 chỉ là đếm: `:0001::/64`, `:0002::/64`…

## Interface ID từ đâu ra: EUI-64

[![Các bước tạo interface ID theo EUI-64](/assets/img/diagrams/ccna13-eui64.svg)](/assets/img/diagrams/ccna13-eui64.svg)

Từ MAC `001A.2B3C.4D5E`:

1. Chẻ đôi và chèn `FFFE` vào giữa: `001A:2BFF:FE3C:4D5E`.
2. Đảo bit thứ 7 của byte đầu: `00` → `02`.

Kết quả: `021A:2BFF:FE3C:4D5E`. Thấy `FF:FE` ở giữa là dấu hiệu EUI-64. Vì cách này lộ MAC, nhiều hệ điều hành dùng interface ID **ngẫu nhiên**.

## Máy nhận địa chỉ bằng cách nào?

[![Ba cách host nhận địa chỉ IPv6 theo cờ trong RA](/assets/img/diagrams/ccna13-slaac-dhcpv6.svg)](/assets/img/diagrams/ccna13-slaac-dhcpv6.svg)

| Cách | Lấy địa chỉ từ | Lấy thông tin khác (DNS…) |
| --- | --- | --- |
| Static | Cấu hình tay | Tay |
| SLAAC | Tự ghép prefix trong RA với interface ID | Từ RA |
| SLAAC + DHCPv6 stateless | Tự ghép | Từ DHCPv6 (cờ O) |
| DHCPv6 stateful | Server cấp (cờ M) | Server cấp |

Dù cách nào, gateway cũng học từ **Router Advertisement**, thường là địa chỉ link-local của router.

### SLAAC: máy tự đặt địa chỉ thế nào?

Bạn cắm laptop vào một mạng IPv6 lạ, không có DHCP server. Vài giây sau nó có địa chỉ:

1. Laptop tự tạo địa chỉ **link-local** `fe80::…`, đủ để nói chuyện trong đoạn mạng đó.
2. Nó hỏi cả đoạn mạng xem có ai trùng không (**DAD**). Im lặng nghĩa là dùng được.
3. Nó gửi **Router Solicitation**: "Có router nào ở đây không?"
4. Router trả **Router Advertisement**: "Mạng này là `2001:db8:acad:1::/64`, gửi ra ngoài thì qua tôi."
5. Laptop ghép prefix đó với interface ID của mình, kiểm tra trùng lần nữa, rồi dùng.

Không ai phải ghi sổ xem đã cấp địa chỉ nào. Một `/64` có 2⁶⁴ địa chỉ, khoảng 18 tỷ tỷ, nên hai máy chọn ngẫu nhiên mà trùng nhau gần như không xảy ra.

## Cấu hình

```text
configure terminal
ipv6 unicast-routing
interface GigabitEthernet0/0
 ipv6 address 2001:db8:acad:1::1/64
 ipv6 address fe80::1 link-local
 no shutdown
interface GigabitEthernet0/1
 ipv6 address 2001:db8:acad:2::1/64
 ipv6 address fe80::1 link-local
 no shutdown
end
```

`ipv6 unicast-routing` rất hay bị quên. Thiếu nó, router không chuyển gói IPv6 và không gửi RA. Đặt link-local ngắn như `fe80::1` để dễ nhớ; cùng một LLA trên hai interface là hợp lệ vì chúng ở hai liên kết khác nhau.

Trên PC: **IP Configuration → IPv6**, chọn Automatic (SLAAC) hoặc nhập tay.

```text
show ipv6 interface brief
show ipv6 route
ping 2001:db8:acad:2::10
```

## Kinh nghiệm thực tế

- Ping địa chỉ link-local phải chỉ ra đi cổng nào, ví dụ Windows dùng `ping fe80::1%12` (12 là chỉ số interface), router thì hỏi Output Interface.
- Windows hay ưu tiên IPv6. Mạng lạ mà IPv4 ổn nhưng web chập chờn thì kiểm tra IPv6.
- IPv6 không dùng NAT như thói quen ở IPv4, nên firewall phải được cấu hình đàng hoàng. Đừng nghĩ có NAT mới an toàn.

## Tự kiểm tra

1. Rút gọn `2001:0db8:0000:00a0:0000:0000:0000:0005`.
2. Địa chỉ bắt đầu bằng `FE80` đi qua router được không?
3. Từ `/48` chia `/64` được bao nhiêu subnet?
4. Lệnh nào bật định tuyến IPv6 trên router Cisco?

<details markdown="1">
<summary>Đáp án</summary>

1. `2001:db8:0:a0::5`.
2. Không.
3. 65.536.
4. `ipv6 unicast-routing`.

</details>

[← Buổi 12](/writeups/ccna-theory/buoi-12-vlsm-chia-mang-theo-nhu-cau/) · [Buổi 14: ICMP, ping và traceroute →](/writeups/ccna-theory/buoi-14-icmp-ping-traceroute/)
