---
layout: page-toc
title: "Buổi 32: Floating static route"
permalink: /writeups/ccna-theory/buoi-32-static-route-floating-route/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Công ty có hai đường ra: cáp quang chính và một đường dự phòng chậm hơn. Bạn muốn bình thường đi cáp quang, chỉ khi nó đứt mới đi đường kia, và không phải dậy lúc nửa đêm để đổi cấu hình. **Floating static route** làm đúng việc đó.

Học xong, bạn sẽ:

- Viết được ba kiểu static route.
- Hiểu administrative distance.
- Cấu hình và kiểm thử đường dự phòng cho IPv4, IPv6.

Nguồn bài giảng: [video Buổi 32 trên YouTube](https://www.youtube.com/watch?v=Sy7D3xMMOQw).

## Ba kiểu khai báo

```text
! Next-hop: chỉ địa chỉ router kế tiếp
ip route 10.0.4.0 255.255.255.0 10.0.12.2

! Exit interface: chỉ cổng đi ra
ip route 10.0.4.0 255.255.255.0 s0/0/0

! Fully specified: cả hai
ip route 10.0.4.0 255.255.255.0 g0/0 10.0.12.2
```

| Kiểu | Đặc điểm |
| --- | --- |
| Next-hop | Next-hop là IP của router đối diện trên link chung. Router phải tra thêm lần nữa để biết đi cổng nào |
| Exit interface | Hợp với link point-to-point (serial). Trên Ethernet, router coi như mọi đích đều nối thẳng và ARP cho từng địa chỉ, nên tránh |
| Fully specified | Rõ nhất. **Bắt buộc** với IPv6 khi next-hop là link-local |

## Administrative distance

[![Bảng administrative distance thường gặp](/assets/img/diagrams/ccna32-ad.svg)](/assets/img/diagrams/ccna32-ad.svg)

AD là độ tin cậy của **nguồn** route. Cùng một đích mà có nhiều nguồn thì AD **thấp nhất** được đưa vào bảng.

| Nguồn | AD |
| --- | --- |
| Connected | 0 |
| Static | 1 |
| eBGP | 20 |
| EIGRP summary | 5 |
| EIGRP (nội) | 90 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| EIGRP external | 170 |
| iBGP | 200 |

Thứ tự xét: **prefix dài nhất** trước; cùng prefix thì so AD; cùng nguồn thì so metric.

### AD và longest prefix match: ai xét trước?

Chỗ này nhiều người nhầm. Bảng của router có:

```text
O   10.0.4.0/24 [110/2] via 10.0.12.2
S   10.0.0.0/8  [1/0]   via 10.0.13.3
```

Gói tới `10.0.4.10` đi đâu? AD của static là 1, "đáng tin" hơn hẳn 110. Nhưng gói vẫn đi theo **OSPF** qua `10.0.12.2`.

Lý do là hai câu hỏi được trả lời ở hai thời điểm khác nhau. **AD** trả lời "route nào được **vào bảng**" khi nhiều nguồn cùng nói về **đúng một prefix**. `/24` và `/8` là hai prefix khác nhau nên không tranh nhau, cả hai đều vào. **Longest prefix match** trả lời "gói này dùng dòng nào", và `/24` cụ thể hơn.

## Floating static route

[![Floating static route làm đường dự phòng](/assets/img/diagrams/ccna32-floating.svg)](/assets/img/diagrams/ccna32-floating.svg)

Thêm số AD **cao hơn** route chính vào cuối lệnh. Route này "nổi" bên ngoài bảng, chỉ hạ xuống khi route chính biến mất.

```text
            ┌── R2 ──┐   (chính)
PC ── R1 ───┤        ├─── mạng 10.0.4.0/24
            └── R3 ──┘   (dự phòng)
```

```text
! R1
ip route 10.0.4.0 255.255.255.0 10.0.12.2
ip route 10.0.4.0 255.255.255.0 10.0.13.3 5
```

Route chính AD 1, route phụ AD 5. Đường về ở phía bên kia cũng cần một cặp tương tự, không thì chỉ dự phòng được một chiều. Muốn làm dự phòng cho OSPF thì AD phải lớn hơn 110.

### IPv6

```text
ipv6 route 2001:db8:4::/64 2001:db8:12::2
ipv6 route 2001:db8:4::/64 2001:db8:13::3 5
ipv6 route ::/0 g0/1 fe80::3 5
```

## Kiểm thử

1. `show ip route`: chỉ thấy `[1/0] via 10.0.12.2`.
2. `tracert 10.0.4.10` từ PC: đi qua R2.
3. `shutdown` cổng R1 nối R2.
4. `show ip route`: giờ là `[5/0] via 10.0.13.3`.
5. Ping lại, `tracert` đi qua R3.
6. `no shutdown`, route chính quay về.

`show run | section ip route` để thấy cả route dự phòng đang ẩn.

## Điểm mù của floating route

Giữa router của bạn và nhà mạng thường có một switch hoặc modem:

```text
R1 ──── modem ──✕── nhà mạng
   up/up        đứt ở đây
```

Cáp đứt phía sau modem, nhưng đoạn R1–modem vẫn sáng đèn. R1 thấy cổng `up`, giữ nguyên route chính, và đều đặn ném gói vào chỗ chết. Đường dự phòng nằm im vì không ai gọi nó.

Cách chữa là cho router chủ động hỏi thăm. **IP SLA** ping định kỳ, **track** theo dõi kết quả, và route chính chỉ tồn tại khi track còn sống:

```text
ip sla 1
 icmp-echo 10.0.12.2 source-interface g0/0
 frequency 5
ip sla schedule 1 life forever start-time now
track 1 ip sla 1 reachability
ip route 10.0.4.0 255.255.255.0 10.0.12.2 track 1
ip route 10.0.4.0 255.255.255.0 10.0.13.3 5
```

Ping hỏng thì route chính bị gỡ và route AD 5 thế chỗ. (Nhớ xóa route chính cũ không có `track`.) Phần này vượt đề CCNA và Packet Tracer có thể không hỗ trợ, nhưng hiểu nó bạn mới thấy rõ giới hạn của floating route.

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Cả hai route cùng trong bảng | Quên đặt AD cho route phụ, thành chia tải |
| Route phụ không lên khi đứt | Cổng phía R1 vẫn `up` dù đường phía xa đứt |
| Đi đường dự phòng mà không về | Thiếu floating route ở chiều về |

## Kinh nghiệm thực tế

- Static route chỉ biến mất khi cổng ra down hoặc next-hop không còn đi tới được. Nhà mạng đứt ở xa mà cổng của bạn vẫn sáng thì nó không biết. Ngoài đời xử lý bằng **IP SLA tracking** hoặc định tuyến động.
- Kiểm thử đường dự phòng định kỳ, nhiều đường "dự phòng" đã hỏng từ lâu mà không ai hay.

## Tự kiểm tra

1. AD mặc định của static route?
2. Muốn static route dự phòng cho OSPF, AD đặt thế nào?
3. Vì sao IPv6 với next-hop link-local phải ghi cổng?

<details markdown="1">
<summary>Đáp án</summary>

1. 1.
2. Lớn hơn 110.
3. Link-local chỉ có nghĩa trong một liên kết, router cần biết liên kết nào.

</details>

[← Buổi 31](/writeups/ccna-theory/buoi-31-routing-static-route-ipv4-ipv6/) · [Buổi 33: OSPF single area →](/writeups/ccna-theory/buoi-33-single-area-ospf-dynamic-routing/)
