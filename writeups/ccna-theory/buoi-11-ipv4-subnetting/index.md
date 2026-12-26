---
layout: page-toc
title: "Buổi 11: IPv4 subnetting"
permalink: /writeups/ccna-theory/buoi-11-ipv4-subnetting/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

`192.168.1.128` có đặt cho máy tính được không? Câu trả lời đúng là: còn tùy. Với `/24` thì được, với `/25` thì không. Con số sau dấu gạch chéo quyết định tất cả, và buổi này dạy bạn đọc nó.

Học xong, bạn sẽ:

- Tách được phần mạng và phần host của một địa chỉ IPv4.
- Tính được địa chỉ mạng, broadcast, địa chỉ đầu và cuối dùng được.
- Biết địa chỉ nào gán được cho máy.
- Phân biệt unicast, broadcast, multicast và các dải địa chỉ đặc biệt.

Bạn cần đổi được nhị phân sang thập phân. Nếu còn chậm, xem lại [Buổi 6](/writeups/ccna-theory/buoi-6-he-co-so-packet-tracer-va-wireshark-icmp/).

## Phần mạng và phần host

[![Chia địa chỉ thành phần mạng và phần host với /26](/assets/img/diagrams/ccna11-network-host.svg)](/assets/img/diagrams/ccna11-network-host.svg)

IPv4 dài 32 bit, viết thành bốn octet. Một địa chỉ gồm **network portion** (thuộc mạng nào) và **host portion** (máy nào trong mạng đó). Giống số nhà: tên đường chung cho cả phố, số nhà riêng từng hộ.

Chỉ nhìn IP thì không biết ranh giới ở đâu. **Subnet mask** chỉ ra điều đó: các bit 1 liên tục từ trái sang đánh dấu phần mạng, phần còn lại là bit 0. Không có mask kiểu `11111111.00001111`. Ký hiệu **CIDR** `/x` nói rằng x bit đầu là phần mạng.

| CIDR | Subnet mask | Bit host | Host dùng được |
| --- | --- | --- | --- |
| /8 | 255.0.0.0 | 24 | 16.777.214 |
| /16 | 255.255.0.0 | 16 | 65.534 |
| /24 | 255.255.255.0 | 8 | 254 |
| /25 | 255.255.255.128 | 7 | 126 |
| /26 | 255.255.255.192 | 6 | 62 |
| /27 | 255.255.255.224 | 5 | 30 |
| /28 | 255.255.255.240 | 4 | 14 |
| /29 | 255.255.255.248 | 3 | 6 |
| /30 | 255.255.255.252 | 2 | 2 |

Máy tính tìm địa chỉ mạng bằng phép **AND** từng bit giữa IP và mask.

### Phép AND làm gì?

Quy tắc chỉ có một: **hai bit đều là 1 thì ra 1**, còn lại ra 0. Thử với `192.168.1.130/26`, chỉ cần nhìn octet cuối:

```text
IP    130  =  10 000010
Mask  192  =  11 000000
AND        =  10 000000  =  128
```

Chỗ mask là 1, bit của IP được giữ lại. Chỗ mask là 0, bit bị xóa. Mask giống tấm giấy đục lỗ đặt lên địa chỉ: chỉ phần mạng lộ ra. Kết quả là mạng `192.168.1.128`.

Máy tính làm phép này trước **mỗi** lần gửi: AND địa chỉ của mình, AND địa chỉ đích, so hai kết quả. Giống nhau thì gửi thẳng, khác nhau thì đưa cho gateway. Đặt sai mask là máy trả lời sai câu hỏi đó, và gửi nhầm chỗ dù IP hoàn toàn đúng.

## Bốn địa chỉ cần biết trong một subnet

| Địa chỉ | Bit host | Gán cho máy được không | Ví dụ với 192.168.10.10/24 |
| --- | --- | --- | --- |
| Network | Toàn 0 | Không | 192.168.10.0 |
| First usable | Network + 1 | Được | 192.168.10.1 |
| Last usable | Broadcast − 1 | Được | 192.168.10.254 |
| Broadcast | Toàn 1 | Không | 192.168.10.255 |

Số host dùng được là **2^h − 2**, với h là số bit host. (Ngoại lệ: link point-to-point có thể dùng `/31` với cả hai địa chỉ, và `/32` chỉ một máy.)

## Cách tính nhanh: bước nhảy

[![Chia 192.168.1.0/24 thành bốn subnet /26](/assets/img/diagrams/ccna11-bon-subnet.svg)](/assets/img/diagrams/ccna11-bon-subnet.svg)

1. Tìm octet đang bị chia, tức octet có mask khác 255 và 0.
2. **Bước nhảy = 256 − giá trị mask ở octet đó.**
3. Các mạng bắt đầu ở bội số của bước nhảy. IP nằm trong khoảng nào thì đầu khoảng là network, cuối khoảng là broadcast.

**Ví dụ 1: `172.16.1.5/22`**

Mask `255.255.252.0`, bước nhảy ở octet thứ ba là 256 − 252 = 4. Các mạng: `172.16.0.0`, `172.16.4.0`, `172.16.8.0`… Số 1 nằm trong khoảng 0–3.

**Ví dụ 2: `192.168.1.100/18`**

Mask `255.255.192.0`, bước nhảy 64. Số 1 nằm trong khoảng 0–63.

| Bài | Mask | Network | First | Last | Broadcast |
| --- | --- | --- | --- | --- | --- |
| 172.16.1.5/22 | 255.255.252.0 | 172.16.0.0 | 172.16.0.1 | 172.16.3.254 | 172.16.3.255 |
| 192.168.1.100/18 | 255.255.192.0 | 192.168.0.0 | 192.168.0.1 | 192.168.63.254 | 192.168.63.255 |

Để ý: ở bài 1, `172.16.1.0` và `172.16.2.255` là địa chỉ máy hợp lệ dù trông rất giống network và broadcast.

## Quay lại câu hỏi đầu bài

`192.168.1.128/25`: `/25` chia `192.168.1.0/24` làm hai nửa, `.0/25` và `.128/25`. Vậy `.128` là **địa chỉ mạng** của nửa sau, không gán cho máy. Đừng phán đoán theo việc con số trông "đẹp" hay không, hãy nhìn prefix.

## Chia một mạng thành nhiều mạng bằng nhau

Muốn thêm subnet thì **mượn bit** từ phần host. Mượn n bit được 2ⁿ subnet.

Chia `192.168.1.0/24` thành 4: mượn 2 bit → `/26`, bước nhảy 64: `.0`, `.64`, `.128`, `.192`. Mỗi mạng 62 host.

Khi các mạng cần số máy khác nhau, dùng [VLSM ở Buổi 12](/writeups/ccna-theory/buoi-12-vlsm-chia-mang-theo-nhu-cau/).

## Unicast, broadcast, multicast và dải đặc biệt

| Kiểu | Gửi cho | Ví dụ |
| --- | --- | --- |
| Unicast | Một máy | `192.168.1.10` |
| Broadcast | Mọi máy trong subnet | `192.168.1.255`, `255.255.255.255` |
| Multicast | Một nhóm | `224.0.0.0` – `239.255.255.255` |

| Dải | Dùng làm gì |
| --- | --- |
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Địa chỉ private (RFC 1918), không định tuyến trên Internet |
| `127.0.0.0/8` | Loopback, chính máy mình |
| `169.254.0.0/16` | Link-local, máy tự gán khi không xin được DHCP |

Về lịch sử, IPv4 từng chia lớp: A (octet đầu 1–126), B (128–191), C (192–223), D multicast, E dự phòng. Ngày nay định tuyến dùng CIDR, nhưng tên lớp vẫn xuất hiện trong đề thi.

## Kinh nghiệm thực tế

- Thuộc dãy **128, 192, 224, 240, 248, 252** và bước nhảy tương ứng **128, 64, 32, 16, 8, 4**. Đi thi không còn phải đổi nhị phân.
- Hai máy không ping được nhau dù "cùng dải": so lại mask. Một máy `/24`, một máy `/25` là lỗi rất khó thấy bằng mắt.
- Đặt quy ước trong mỗi subnet, ví dụ gateway luôn là địa chỉ đầu, server ở dải đầu, DHCP ở dải sau.

## Tự kiểm tra

1. `10.1.1.200/27` thuộc mạng nào, broadcast là gì?
2. `/29` có bao nhiêu host dùng được?
3. `172.20.5.5` là public hay private?
4. `192.168.4.0/22` có broadcast là gì?

<details markdown="1">
<summary>Đáp án</summary>

1. Bước nhảy 32, khoảng 192–223: mạng `10.1.1.192`, broadcast `10.1.1.223`.
2. 6.
3. Private (nằm trong `172.16.0.0/12`).
4. `192.168.7.255`.

</details>

[← Buổi 10](/writeups/ccna-theory/buoi-10-phan-giai-dia-chi-arp-ndp/) · [Buổi 12: VLSM →](/writeups/ccna-theory/buoi-12-vlsm-chia-mang-theo-nhu-cau/)
