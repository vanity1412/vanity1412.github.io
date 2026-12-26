---
layout: page-toc
title: "Buổi 20: Inter-VLAN routing"
permalink: /writeups/ccna-theory/buoi-20-intervlan-routing/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Bạn đã chia VLAN để tách phòng kế toán và phòng kỹ thuật. Giờ cả hai cần dùng chung một máy chủ in ở VLAN khác. Tách được rồi, làm sao cho chúng nói chuyện lại **một cách có kiểm soát**?

VLAN là các broadcast domain riêng, nên đi từ VLAN này sang VLAN kia phải qua thiết bị **tầng 3**. Đó là inter-VLAN routing.

Học xong, bạn sẽ:

- So sánh ba cách: legacy, router-on-a-stick, switch layer 3.
- Cấu hình được cả ba trong Packet Tracer.
- Tìm lỗi khi hai VLAN không ping được.

Nguồn bài giảng: [video Buổi 20 trên YouTube](https://www.youtube.com/watch?v=5rfnJ5K3Tqc).

## So sánh nhanh

| Cách | Cần gì | Ưu | Nhược |
| --- | --- | --- | --- |
| Legacy | Mỗi VLAN một cổng router | Dễ hiểu | Tốn cổng |
| Router-on-a-stick | Một cổng router, một trunk | Tiết kiệm cổng | Một link gánh mọi VLAN |
| Switch layer 3 (SVI) | Switch có định tuyến | Nhanh, chuẩn cho LAN lớn | Thiết bị đắt hơn |

Ví dụ chung: VLAN 2 `192.168.2.0/24`, VLAN 3 `192.168.3.0/24`, gateway là `.1`.

## Cách 1: Legacy inter-VLAN routing

Mỗi VLAN một dây từ router xuống một **access port** của đúng VLAN đó.

Trên switch:

```text
vlan 2
vlan 3
interface range fa0/1 - 5
 switchport mode access
 switchport access vlan 2
interface range fa0/6 - 10
 switchport mode access
 switchport access vlan 3
```

(Cổng `fa0/5` và `fa0/10` cắm lên router.)

Trên router:

```text
interface g0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 192.168.3.1 255.255.255.0
 no shutdown
```

PC ở VLAN nào dùng gateway là IP cổng router của VLAN đó. Ba VLAN cần ba cổng, nên không mở rộng được.

## Cách 2: Router-on-a-stick

[![Router-on-a-stick với hai subinterface](/assets/img/diagrams/ccna20-roas.svg)](/assets/img/diagrams/ccna20-roas.svg)

Một đường **trunk** lên router, router chia cổng vật lý thành các **subinterface**.

Trên switch:

```text
interface g0/1
 switchport mode trunk
```

Trên router:

```text
interface g0/0
 no shutdown
interface g0/0.2
 encapsulation dot1q 2
 ip address 192.168.2.1 255.255.255.0
interface g0/0.3
 encapsulation dot1q 3
 ip address 192.168.3.1 255.255.255.0
```

Cần nhớ:

- `no shutdown` đặt trên cổng **vật lý**.
- Gõ `encapsulation dot1q` **trước** `ip address`.
- Số subinterface (`.2`) không bắt buộc trùng VLAN ID, nhưng nên trùng.
- Native VLAN thì dùng `encapsulation dot1q 99 native`.
- Cổng trunk phía switch phải đặt cứng: router không thương lượng DTP.

## Cách 3: Switch layer 3 với SVI

[![Switch layer 3 định tuyến giữa các SVI](/assets/img/diagrams/ccna20-svi.svg)](/assets/img/diagrams/ccna20-svi.svg)

Switch tự định tuyến bằng phần cứng, mỗi VLAN một SVI làm gateway.

```text
ip routing
vlan 2
vlan 3
interface vlan 2
 ip address 192.168.2.1 255.255.255.0
 no shutdown
interface vlan 3
 ip address 192.168.3.1 255.255.255.0
 no shutdown
```

Quên `ip routing` là SVI vẫn ping được từ VLAN của nó nhưng không sang VLAN khác.

Trên 3560, trunk cần khai báo đóng gói trước:

```text
interface g0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

### Routed port

Cổng switch layer 3 nối lên router có thể biến thành cổng định tuyến:

```text
interface g0/2
 no switchport
 ip address 10.0.0.1 255.255.255.252
ip route 0.0.0.0 0.0.0.0 10.0.0.2
```

Routed port không thuộc VLAN nào và hoạt động như cổng router. Nhớ cấu hình đường về trên router phía trên.

## Gói tin đi thế nào?

PC VLAN 2 gửi cho PC VLAN 3: PC thấy khác mạng nên gửi frame đến MAC của gateway. Thiết bị layer 3 nhận trong VLAN 2, định tuyến, ARP trong VLAN 3 rồi gửi ra. Với router-on-a-stick, gói đi lên trunk mang tag 2 và quay xuống cùng sợi đó mang tag 3.

Nhìn riêng router-on-a-stick, gói đi từ PC-A (`192.168.2.10`) sang PC-B (`192.168.3.10`):

| Chặng | Tag trên trunk | MAC đích | IP đích |
| --- | --- | --- | --- |
| PC-A → switch → router | 2 | MAC router | `192.168.3.10` |
| Router → switch → PC-B | 3 | MAC PC-B | `192.168.3.10` |

Router nhận và gửi trên **cùng một cổng vật lý**, chỉ khác tag. Vì thế hai máy ngồi cạnh nhau, cắm chung một switch, mà dữ liệu vẫn phải chạy lên router rồi quay xuống. Cổng đó bị dùng hai lần cho mỗi gói, và đây là lý do cách này đuối khi lưu lượng giữa các VLAN lớn. Switch layer 3 làm việc định tuyến ngay bên trong nên không có đoạn đường vòng này.

## Gặp lỗi thì xem gì?

| Bước | Lệnh | Tìm |
| --- | --- | --- |
| 1 | `ipconfig` trên PC | Gateway đúng VLAN chưa |
| 2 | `show vlan brief` | Cổng đúng VLAN chưa |
| 3 | `show interfaces trunk` | Trunk lên chưa, VLAN được phép chưa |
| 4 | `show ip interface brief` | Subinterface, SVI `up/up` chưa |
| 5 | `show ip route` | Có đủ các mạng connected chưa |

Ping theo thứ tự: gateway của mình → gateway VLAN kia → PC VLAN kia. Simulation Mode giúp thấy gói dừng ở đâu.

## Kinh nghiệm thực tế

- Định tuyến xong là mọi VLAN thấy nhau. Muốn khách không vào được kế toán thì phải thêm [ACL](/writeups/ccna-theory/buoi-35-acl-access-control-list/).
- Ping lần đầu hay timeout một, hai gói do ARP ở hai phía.
- Văn phòng nhỏ dùng router-on-a-stick là đủ; lưu lượng giữa VLAN lớn thì chuyển sang SVI.

## Tự kiểm tra

1. Router-on-a-stick đặt `no shutdown` ở đâu?
2. SVI đã cấu hình đủ mà VLAN không sang nhau được. Thiếu gì?
3. Lệnh nào biến cổng switch thành routed port?

<details markdown="1">
<summary>Đáp án</summary>

1. Cổng vật lý.
2. `ip routing`.
3. `no switchport`.

</details>

[← Buổi 19](/writeups/ccna-theory/buoi-19-vlan-trunk-native-dtp/) · [Buổi 21: Spanning Tree Protocol →](/writeups/ccna-theory/buoi-21-stp-spanning-tree-protocol/)
