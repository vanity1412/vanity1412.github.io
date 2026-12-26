---
layout: page-toc
title: "Buổi 12: VLSM, chia mạng theo nhu cầu"
permalink: /writeups/ccna-theory/buoi-12-vlsm-chia-mang-theo-nhu-cau/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Công ty có một phòng 110 máy, một phòng 10 máy và vài đường nối giữa các router chỉ cần đúng 2 địa chỉ. Nếu chia mọi mạng bằng nhau, đường nối router cũng ngốn mấy chục địa chỉ để dùng có 2. **VLSM** cho phép cắt mỗi miếng một cỡ.

Học xong, bạn sẽ:

- Hiểu vì sao chia đều gây lãng phí.
- Chọn được prefix vừa đủ cho một số host.
- Chia một dải địa chỉ theo nhu cầu mà không chồng lấn.

Cần nắm chắc [Buổi 11](/writeups/ccna-theory/buoi-11-ipv4-subnetting/) trước: chưa tính được network và broadcast thì chưa làm VLSM được.

## Ôn nhanh: chia đều

Chia `192.168.1.0/24` thành 8 mạng: mượn 3 bit được `/27`, mỗi mạng 32 địa chỉ, 30 host dùng được.

Vấn đề: mạng chỉ cần 10 máy mà được cấp `/26` (62 host) thì thừa hơn 50 địa chỉ. Mạng cần 110 máy thì `/27` lại không đủ.

## FLSM và VLSM

| | FLSM (chia đều) | VLSM (chia theo nhu cầu) |
| --- | --- | --- |
| Prefix | Mọi subnet giống nhau | Mỗi subnet một khác |
| Ưu | Dễ tính | Tiết kiệm địa chỉ |
| Nhược | Lãng phí | Phải cẩn thận để không chồng lấn |

VLSM chỉ dùng được với giao thức định tuyến **classless**, tức gửi kèm mask (OSPF, EIGRP, RIPv2, BGP).

## Chọn prefix

Tìm h nhỏ nhất sao cho **2^h − 2 ≥ số host cần**, rồi prefix = 32 − h.

| Cần tối đa | h | Prefix | Cỡ khối |
| --- | --- | --- | --- |
| 2 | 2 | /30 | 4 |
| 6 | 3 | /29 | 8 |
| 14 | 4 | /28 | 16 |
| 30 | 5 | /27 | 32 |
| 62 | 6 | /26 | 64 |
| 126 | 7 | /25 | 128 |

Nhớ tính cả địa chỉ của gateway (cổng router) vào số host cần.

## Ba bước, và một nguyên tắc

1. Sắp nhu cầu **từ lớn đến nhỏ**.
2. Chọn prefix vừa đủ cho mạng đầu danh sách.
3. Cấp khối trống đầu tiên, rồi chia tiếp phần còn lại.

Cấp mạng lớn trước vì một khối phải bắt đầu ở bội số của cỡ nó. Cấp mạng nhỏ trước dễ làm phần còn lại bị vụn, không đủ chỗ liền cho mạng lớn.

### Làm ngược thì hỏng thế nào?

Giả sử bạn cấp đường nối router trước: `192.168.1.0/30`. Địa chỉ trống kế tiếp là `.4`, nên bạn đặt luôn phòng 110 máy vào `192.168.1.4/25`.

Sai rồi. Khối `/25` chỉ có thể bắt đầu ở `.0` hoặc `.128`. Với router, `.4/25` là một địa chỉ **nằm trong** mạng `192.168.1.0/25`, tức là chồng lên đường nối bạn vừa cấp.

Còn nếu rải mạng nhỏ lung tung, ví dụ một `/28` ở `.0` và một `/28` ở `.128`, thì cả hai nửa đều đã dính. Vẫn trống tới 224 địa chỉ mà không còn chỗ cho **một** khối `/25` nào. Giống bãi đỗ xe: xe máy đỗ rải rác thì xe buýt hết chỗ, dù bãi còn rất rộng.

## Ví dụ: chia 192.168.1.0/24

[![Bản đồ VLSM trên một mạng /24](/assets/img/diagrams/ccna12-vlsm.svg)](/assets/img/diagrams/ccna12-vlsm.svg)

Nhu cầu: 110, 50, 20, 10, 2 và 2 host.

| Mạng | Cần | Prefix | Network | Dải dùng được | Broadcast |
| --- | --- | --- | --- | --- | --- |
| LAN A | 110 | /25 | 192.168.1.0 | .1 – .126 | .127 |
| LAN B | 50 | /26 | 192.168.1.128 | .129 – .190 | .191 |
| LAN C | 20 | /27 | 192.168.1.192 | .193 – .222 | .223 |
| LAN D | 10 | /28 | 192.168.1.224 | .225 – .238 | .239 |
| WAN 1 | 2 | /30 | 192.168.1.240 | .241 – .242 | .243 |
| WAN 2 | 2 | /30 | 192.168.1.244 | .245 – .246 | .247 |

Còn trống `192.168.1.248/29` để dành. Mẹo kiểm tra: broadcast của mạng trước cộng 1 phải ra network của mạng sau.

## Thực hành trong Packet Tracer

1. Dựng ba router nối nhau, mỗi router một hoặc hai LAN.
2. Gán địa chỉ theo bảng trên: gateway lấy địa chỉ đầu, PC lấy địa chỉ cuối.
3. Nhập mask dạng thập phân, ví dụ `/30` là `255.255.255.252`.
4. `show ip interface brief` rồi ping từng cặp nối trực tiếp.

Nếu router báo `% 192.168.1.0 overlaps with GigabitEthernet0/0`, bạn đã cấp hai khối đè lên nhau.

## Kinh nghiệm thực tế

- Chừa chỗ cho tương lai. Phòng đang 50 người mà cấp đúng `/26` thì chỉ còn chỗ cho 11 thiết bị nữa (62 trừ 50 máy và 1 gateway), nhất là khi mỗi người có cả điện thoại.
- Ghi bảng cấp phát vào một chỗ (spreadsheet hoặc công cụ IPAM). Không ghi thì vài tháng sau không ai biết dải nào còn trống.
- Cấp các khối liền nhau theo khu vực để sau này gộp route (summarization) được.

## Tự kiểm tra

1. Cần 60 host thì chọn prefix nào? Cần 63 thì sao?
2. Chia `10.0.0.0/24` cho 100, 25 và 2 host.
3. Vì sao cấp mạng lớn trước?

<details markdown="1">
<summary>Đáp án</summary>

1. 60 host: `/26`. 63 host: `/25`, vì `/26` chỉ có 62.
2. `10.0.0.0/25`, `10.0.0.128/27`, `10.0.0.160/30`.
3. Để phần còn lại không bị vụn và mỗi khối bắt đầu đúng ranh giới của nó.

</details>

[← Buổi 11](/writeups/ccna-theory/buoi-11-ipv4-subnetting/) · [Buổi 13: IPv6 →](/writeups/ccna-theory/buoi-13-ipv6/)
