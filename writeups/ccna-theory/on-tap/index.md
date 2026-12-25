---
layout: page-toc
title: "CCNA - Bài tập subnet và câu hỏi ôn tập"
permalink: /writeups/ccna-theory/on-tap/
toc: true
---

Làm trước, rồi mới xem đáp án ở cuối mỗi phần. Câu hỏi tự soạn để ôn, không phải đề thi của Cisco. Câu hỏi phần tự động hóa nằm trong [bài tự động hóa](/writeups/ccna-theory/tu-dong-hoa-va-ai/).

## 1. Bài Tập Subnet

1. `192.168.10.77/26`: network, broadcast, dải host?
2. `172.16.45.200/20`: network và broadcast?
3. `10.20.30.40/13`: network và broadcast?
4. Cần 500 host trong một mạng, prefix nhỏ nhất đủ dùng là gì?
5. Chia `192.168.1.0/24` theo VLSM cho các LAN 100, 50, 20 host và một link 2 host.
6. `192.168.5.130/27` và `192.168.5.160/27` có cùng subnet không?
7. Wildcard mask của `/22`?
8. Gộp `10.1.0.0/24` đến `10.1.3.0/24` thành một route.

### Đáp Án

| Câu | Đáp án |
| --- | --- |
| 1 | Network `.64`, broadcast `.127`, host `.65` đến `.126` |
| 2 | `172.16.32.0`, broadcast `172.16.47.255` |
| 3 | `10.16.0.0`, broadcast `10.23.255.255` |
| 4 | `/23`, có 510 host |
| 5 | `.0/25` (100), `.128/26` (50), `.192/27` (20), `.224/30` (link) |
| 6 | Không. Một máy thuộc `.128/27`, máy kia thuộc `.160/27` |
| 7 | `0.0.3.255` |
| 8 | `10.1.0.0/22` |

## 2. Switching

1. Switch làm gì với unicast chưa biết MAC đích?
2. Switch nào được bầu làm root bridge?
3. Trạng thái nào của RSTP thay cho blocking và listening?
4. Hai đầu EtherChannel đều `passive` thì sao?
5. Native VLAN lệch giữa hai đầu trunk gây gì?
6. BPDU guard làm gì khi nhận BPDU?

| Câu | Đáp án |
| --- | --- |
| 1 | Flood ra mọi cổng cùng VLAN, trừ cổng vào |
| 2 | Bridge ID nhỏ nhất: priority rồi đến MAC |
| 3 | Discarding |
| 4 | Không hình thành, cần ít nhất một đầu `active` |
| 5 | Traffic không gắn tag lọt sang VLAN khác, CDP báo mismatch |
| 6 | Đưa cổng vào err-disabled |

## 3. Routing

1. Router chọn route theo thứ tự nào?
2. AD của connected, static, OSPF?
3. Floating static route cần gì?
4. OSPF bầu DR dựa trên gì?
5. Hai router OSPF không lên neighbor, kể bốn thứ phải khớp.
6. HSRP priority mặc định là bao nhiêu, preempt bật hay tắt?

| Câu | Đáp án |
| --- | --- |
| 1 | Prefix khớp dài nhất, rồi AD, rồi metric |
| 2 | 0, 1, 110 |
| 3 | AD lớn hơn route chính |
| 4 | Priority cao nhất, hòa thì router ID cao nhất |
| 5 | Area, subnet và mask, hello và dead timer, kiểu stub (router ID phải khác nhau) |
| 6 | 100, mặc định tắt |

## 4. Dịch Vụ Và Bảo Mật

1. Bốn bước DHCP?
2. PAT khác NAT tĩnh thế nào?
3. ACL standard nên đặt ở đâu?
4. Ba chế độ vi phạm của port security?
5. DAI dựa vào bảng nào?
6. TACACS+ và RADIUS dùng giao thức truyền nào?
7. Syslog mức 3 là gì?
8. SNMPv3 hơn v2c ở điểm nào?

| Câu | Đáp án |
| --- | --- |
| 1 | Discover, Offer, Request, Acknowledge |
| 2 | PAT cho nhiều máy dùng chung một địa chỉ, phân biệt bằng port |
| 3 | Gần đích |
| 4 | Protect, restrict, shutdown |
| 5 | Bảng binding của DHCP snooping |
| 6 | TACACS+ dùng TCP, RADIUS dùng UDP |
| 7 | Error |
| 8 | Có xác thực và mã hóa |

## 5. Không Dây

1. Ba kênh không chồng nhau ở 2.4 GHz?
2. AP và WLC nói chuyện bằng giao thức gì?
3. WPA3-Personal thay PSK bằng cơ chế nào?

| Câu | Đáp án |
| --- | --- |
| 1 | 1, 6, 11 |
| 2 | CAPWAP |
| 3 | SAE |
