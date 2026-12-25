---
layout: page-toc
title: "CCNA 11 - Lý thuyết tổng hợp OSPF"
permalink: /writeups/ccna-packet-tracer-writeups/11-ospf/theory/
toc: true
---

Trang này gom những điều cần nắm trước khi làm các lab OSPF trong track. Phạm vi là **single-area OSPFv2** theo chương trình CCNA.

## 1. OSPF Làm Gì

OSPF là giao thức định tuyến **link-state**. Mỗi router mô tả các link của mình bằng LSA, gửi cho các router cùng area. Khi đã đồng bộ, mọi router trong area có chung một bản đồ (LSDB). Từ bản đồ đó, mỗi router tự chạy thuật toán SPF để tính đường ngắn nhất và đưa vào bảng định tuyến.

- Administrative distance mặc định: **110**.
- Gói Hello gửi tới `224.0.0.5`. DR và BDR lắng nghe thêm `224.0.0.6`.
- OSPF chạy thẳng trên IP, protocol number `89`, không dùng TCP hay UDP.

## 2. Lên Neighbor

| Trạng thái | Đang xảy ra gì |
| --- | --- |
| Down | Chưa nghe thấy gì |
| Init | Nhận được Hello, nhưng trong đó chưa có router ID của mình |
| 2-Way | Hai bên đã thấy nhau. DR/BDR được bầu ở giai đoạn này |
| ExStart | Thỏa thuận ai gửi trước |
| Exchange | Trao đổi bản tóm tắt LSDB (DBD) |
| Loading | Xin các LSA còn thiếu |
| Full | Hai LSDB đã đồng bộ |

Muốn lên neighbor, hai đầu phải **khớp** area, subnet, hello/dead timer, xác thực và cờ stub. Router ID phải **khác** nhau. MTU lệch thường làm kẹt ở ExStart hoặc Exchange. Process ID thì không cần giống.

Trên link Ethernet và serial, timer mặc định là Hello 10 giây, Dead 40 giây.

## 3. Router ID

Router chọn theo thứ tự:

1. Lệnh `router-id`.
2. IP lớn nhất trên loopback.
3. IP lớn nhất trên các interface còn lại.

Router ID được chốt khi process khởi động. Muốn đổi khi đang chạy thì dùng `clear ip ospf process`.

## 4. Bật OSPF Trên Interface

```text
router ospf 10
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 passive-interface g0/0/0
```

hoặc đặt thẳng trên cổng:

```text
interface g0/0/0
 ip ospf 10 area 0
```

Wildcard mask bằng `255.255.255.255` trừ subnet mask. Lệnh `network` chọn **interface** có IP nằm trong dải, không phải "quảng bá một mạng bất kỳ".

`passive-interface` chặn Hello trên cổng đó nhưng subnet vẫn được quảng bá. Dùng cho cổng LAN.

## 5. DR Và BDR

Chỉ bầu trên mạng nhiều router chung một segment, ví dụ Ethernet. Link point-to-point không bầu.

- Priority cao nhất làm DR, cao nhì làm BDR. Mặc định là `1`, đặt `0` là không tham gia.
- Bằng priority thì so router ID.
- Không giành quyền: router mới lên không đẩy được DR đang tại vị.
- DROTHER lên `Full` với DR và BDR, dừng ở `2-Way` với DROTHER khác.

## 6. Cost

```text
cost = reference bandwidth / bandwidth của interface
```

Reference bandwidth mặc định là 100 Mbps, kết quả lấy phần nguyên và nhỏ nhất là 1. Vì vậy FastEthernet, Gigabit và 10 Gigabit đều có cost 1. Serial T1 (1544 Kbps) có cost 64.

| Muốn làm gì | Lệnh |
| --- | --- |
| Phân biệt được link nhanh hơn 100 Mbps | `auto-cost reference-bandwidth 10000` (đặt giống nhau trên mọi router) |
| Ép cost một cổng | `ip ospf cost 10` |
| Đổi giá trị bandwidth dùng để tính | `bandwidth 64` (đơn vị Kbps, không đổi tốc độ thật) |

Cost cộng dồn theo chiều đi ra. Hai đường bằng cost thì cùng vào bảng định tuyến.

## 7. Phát Default Route

Trên router nối ra Internet:

```text
ip route 0.0.0.0 0.0.0.0 s0/1/0
router ospf 1
 default-information originate
```

Các router khác sẽ thấy `O*E2 0.0.0.0/0`.

## 8. Lệnh Kiểm Tra

| Lệnh | Trả lời câu hỏi |
| --- | --- |
| `show ip ospf neighbor` | Neighbor lên chưa, ai là DR/BDR |
| `show ip protocols` | Process, router ID, network, passive interface |
| `show ip ospf interface` | Area, timer, cost, priority, network type |
| `show ip route ospf` | Đã học được route nào |

## 9. Khi Neighbor Không Lên

Đi theo thứ tự, mỗi lần sửa một thứ:

1. Hai cổng `up/up` và ping được nhau.
2. Cả hai cổng đã bật OSPF, cùng area.
3. Không cổng nào bị passive.
4. Hello/dead timer và xác thực giống nhau.
5. Router ID không trùng.
6. MTU giống nhau.

## 10. OSPFv3 Cho IPv6

Nguyên tắc giống OSPFv2, khác ở chỗ bật trên từng cổng và neighbor nói chuyện bằng địa chỉ link-local.

```text
ipv6 unicast-routing
ipv6 router ospf 1
 router-id 1.1.1.1
interface g0/0
 ipv6 ospf 1 area 0
```

Router không có địa chỉ IPv4 nào thì bắt buộc đặt `router-id`. IOS XE mới còn có cú pháp `router ospfv3 1` và `ospfv3 1 ipv6 area 0`.

| Lệnh | Cho biết |
| --- | --- |
| `show ipv6 ospf neighbor` | Neighbor và trạng thái |
| `show ipv6 ospf interface brief` | Cổng nào đang chạy OSPFv3 |
| `show ipv6 route ospf` | Route đã học |

Multicast tương ứng là `FF02::5` và `FF02::6`.

## 11. Các Lab

| Lab | Nội dung chính |
| --- | --- |
| [2.2.13](/writeups/ccna-packet-tracer-writeups/11-ospf/lab-01/) | Ba cách bật OSPF, passive interface |
| [2.3.11](/writeups/ccna-packet-tracer-writeups/11-ospf/lab-02/) | Bầu DR/BDR |
| [2.4.11](/writeups/ccna-packet-tracer-writeups/11-ospf/lab-03/) | Timer và bandwidth |
| [2.5.3](/writeups/ccna-packet-tracer-writeups/11-ospf/lab-04/) | Phát default route |
| [2.6.6](/writeups/ccna-packet-tracer-writeups/11-ospf/lab-05/) | Kiểm tra OSPF |
| [2.7.1](/writeups/ccna-packet-tracer-writeups/11-ospf/lab-06/) | Cấu hình tổng hợp |
| [ospf_full](/writeups/ccna-packet-tracer-writeups/11-ospf/lab-07/) | Bài thực hành thêm |

## 12. Tham Khảo

- [RFC 2328 - OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328)
- [Cisco Press - Configure, Verify, and Troubleshoot Single Area OSPFv2](https://www.ciscopress.com/articles/article.asp?p=3203554&seqNum=3)
- [Cisco Press - Implementing OSPFv2 Using network Commands](https://www.ciscopress.com/articles/article.asp?p=3197438&seqNum=3)
