---
layout: page-toc
title: "Câu Hỏi Ôn MPLS Và L3VPN"
permalink: /writeups/ccnp/on-tap-mpls/
toc: true
---

Mười sáu câu tự soạn để ôn sau khi đọc [MPLS](/writeups/ccnp/mpls/) và [L3VPN](/writeups/ccnp/l3vpn/). Trả lời thành tiếng trước rồi hãy mở đáp án. Câu nào ấp úng thì quay lại đọc đúng phần đó.

## Câu 1

Label MPLS nằm ở đâu trong frame?

<details markdown="1"><summary>Xem đáp án</summary>

Giữa header Layer 2 và header Layer 3, nên hay được gọi là lớp 2,5.

</details>

## Câu 2

Một label dài 4 byte gồm những trường nào?

<details markdown="1"><summary>Xem đáp án</summary>

Label 20 bit, TC 3 bit, S 1 bit, TTL 8 bit.

</details>

## Câu 3

Label được phân phối bởi control plane hay data plane?

<details markdown="1"><summary>Xem đáp án</summary>

Control plane (LDP, RSVP, BGP, IGP với SR). Data plane chỉ push, swap, pop theo bảng đã có.

</details>

## Câu 4

LIB, LFIB và FIB khác nhau thế nào?

<details markdown="1"><summary>Xem đáp án</summary>

LIB giữ mọi label học được. LFIB dùng cho gói đến đã có label. FIB dùng cho gói đến là IP và quyết định gắn label gì.

</details>

## Câu 5

Vì sao CEF phải bật thì MPLS mới chạy trên Cisco?

<details markdown="1"><summary>Xem đáp án</summary>

Label được gắn dựa trên FIB của CEF.

</details>

## Câu 6

Hello LDP dùng địa chỉ và port nào, phiên dùng gì?

<details markdown="1"><summary>Xem đáp án</summary>

UDP 646 tới 224.0.0.2, sau đó TCP 646 giữa hai transport address.

</details>

## Câu 7

PHP giúp router nào và giúp gì?

<details markdown="1"><summary>Xem đáp án</summary>

Router cuối khỏi phải tra hai lần, vì router kế cuối đã gỡ label transport.

</details>

## Câu 8

Router core có cần chạy BGP trong mạng L3VPN không?

<details markdown="1"><summary>Xem đáp án</summary>

Không. Core chỉ cần IGP và phân phối label.

</details>

## Câu 9

Trong L3VPN, label nào do LDP cấp, label nào do MP-BGP cấp?

<details markdown="1"><summary>Xem đáp án</summary>

Label ngoài (transport) do LDP, label trong (VPN) do MP-BGP.

</details>

## Câu 10

RD 65010:11 và 65010:22 có tác dụng gì khi hai khách trùng địa chỉ?

<details markdown="1"><summary>Xem đáp án</summary>

Biến hai prefix giống nhau thành hai route VPNv4 khác nhau.

</details>

## Câu 11

Thiếu send-community extended thì sao?

<details markdown="1"><summary>Xem đáp án</summary>

RT không được gửi đi, PE bên kia không import route.

</details>

## Câu 12

Vì sao loopback của PE nên là /32?

<details markdown="1"><summary>Xem đáp án</summary>

Next hop VPN là loopback đó. Sai độ dài mask hoặc bị summarize thì LSP không tới đúng PE.

</details>

## Câu 13

VPWS khác VPLS ở điểm nào?

<details markdown="1"><summary>Xem đáp án</summary>

VPWS là dây điểm nối điểm, không học MAC. VPLS hoạt động như switch, có học MAC.

</details>

## Câu 14

MPLS TE giải quyết vấn đề gì mà IGP không làm được?

<details markdown="1"><summary>Xem đáp án</summary>

Đưa traffic qua đường không phải ngắn nhất theo ràng buộc băng thông, để link rảnh không bị bỏ phí.

</details>

## Câu 15

RSVP làm gì trong MPLS TE?

<details markdown="1"><summary>Xem đáp án</summary>

Báo hiệu dọc đường đã tính, xin giữ băng thông và phân phối label cho tunnel.

</details>

## Câu 16

Traceroute trong core không hiện P router từ phía khách. Vì sao có thể?

<details markdown="1"><summary>Xem đáp án</summary>

Nhà mạng tắt TTL propagation (no mpls ip propagate-ttl).

</details>
