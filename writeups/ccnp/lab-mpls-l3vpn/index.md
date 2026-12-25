---
layout: page-toc
title: "Lab MPLS L3VPN: Nhìn Tận Mắt Hai Lớp Label"
permalink: /writeups/ccnp/lab-mpls-l3vpn/
toc: true
---

Đọc lý thuyết L3VPN thì ai cũng thuộc câu "gói đi trong core mang hai label". Bài này dựng đúng một mạng nhỏ để thấy câu đó xảy ra, và có số liệu lấy từ file capture.

> Topology theo một bộ lab GNS3 của khóa học MPLS mà mình được chia sẻ. Config bên dưới mình viết lại cho đủ và **chưa chạy lại**. Số label trong mục 6 đọc từ file capture đi kèm bộ lab, không phải từ lần chạy của mình.

## 1. Đề bài

Một nhà mạng có hai khách hàng, A và B. Cả hai dùng **trùng địa chỉ** `192.168.1.0/24` đến `192.168.4.0/24`. Mỗi khách cần nối hai chi nhánh của mình qua core, và khách này không được thấy route của khách kia.

```text
CE1-A --10.1.1.0/24--\                                              /--10.1.3.0/24-- CE2-A
                      PE1 --192.168.11.0-- P1 --192.168.12.0-- P2 --192.168.13.0-- PE2
CE1-B --10.1.2.0/24--/                                              \--10.1.4.0/24-- CE2-B

Lo0: PE1 = 1.1.1.1    PE2 = 2.2.2.2      Core: OSPF + LDP      AS 65010
```

Trên các link CE-PE, CE là `.1`, PE là `.2`. Mỗi CE có hai loopback: chi nhánh 1 dùng `192.168.1.0` và `192.168.2.0`, chi nhánh 2 dùng `192.168.3.0` và `192.168.4.0`.

Làm theo thứ tự, xong tầng nào kiểm tra tầng đó rồi mới đi tiếp.

## 2. Tầng 1: IGP và LDP trong core

```text
! PE1 (P1, P2, PE2 làm tương tự theo địa chỉ của mình)
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 ip ospf 1 area 0
interface FastEthernet1/0
 ip address 192.168.11.1 255.255.255.0
 ip ospf 1 area 0
 mpls ip
 no shutdown
```

Kiểm tra: `show ip ospf neighbor`, `show mpls ldp neighbor`, rồi `ping 2.2.2.2 source Loopback0` từ PE1. Nếu bước này chưa thông thì đừng đụng tới VRF.

## 3. Tầng 2: VRF

```text
! PE1. PE2 khai y hệt hai VRF này
ip vrf CustomerA
 rd 65010:11
 route-target both 65010:11
ip vrf CustomerB
 rd 65010:22
 route-target both 65010:22
!
interface FastEthernet0/0
 ip vrf forwarding CustomerA
 ip address 10.1.1.2 255.255.255.0
 no shutdown
interface FastEthernet0/1
 ip vrf forwarding CustomerB
 ip address 10.1.2.2 255.255.255.0
 no shutdown
```

Kiểm tra: `ping vrf CustomerA 10.1.1.1`. Trên PE2, cổng nối CE2-A là `10.1.3.2`, cổng nối CE2-B là `10.1.4.2`.

## 4. Tầng 3: MP-BGP giữa hai PE

```text
router bgp 65010
 neighbor 2.2.2.2 remote-as 65010
 neighbor 2.2.2.2 update-source Loopback0
 address-family vpnv4
  neighbor 2.2.2.2 activate
  neighbor 2.2.2.2 send-community extended
```

P1 và P2 không chạy BGP. Đó chính là điểm hay của MPLS: core không cần biết route khách.

## 5. Tầng 4: RIP giữa PE và CE

```text
! PE1
router rip
 version 2
 address-family ipv4 vrf CustomerA
  network 10.0.0.0
  redistribute bgp 65010 metric transparent
  no auto-summary
 address-family ipv4 vrf CustomerB
  network 10.0.0.0
  redistribute bgp 65010 metric transparent
  no auto-summary
router bgp 65010
 address-family ipv4 vrf CustomerA
  redistribute rip
 address-family ipv4 vrf CustomerB
  redistribute rip

! CE1-A
router rip
 version 2
 network 10.0.0.0
 network 192.168.1.0
 network 192.168.2.0
 no auto-summary
```

Phải redistribute **cả hai chiều**. Quên một chiều thì route chỉ đi được một nửa đường. Bộ lab gốc dùng `metric 2`; `metric transparent` giữ lại số hop của RIP.

Config lưu sẵn trong bộ lab gốc thiếu VRF của khách B trên PE2 và thiếu `router rip` trên CE1-A. Nạp thẳng vào sẽ không thông, nên đây cũng là bài tìm lỗi khá hay.

## 6. Gói ping trông ra sao trên dây

Ping từ `192.168.1.1` (CE1-A) sang `10.1.3.1` (CE2-A), đọc trong capture:

| Chiều | Bắt ở link | Label ngoài | Label trong |
| --- | --- | --- | --- |
| Đi | PE1 đến P1 | 17 | 19 |
| Đi | P2 đến PE2 | đã bị pop | 19 |
| Về | PE2 đến P2 | 17 | 23 |
| Về | P1 đến PE1 | đã bị pop | 23 |

Cách đọc:

- **19** và **23** là VPN label. Chúng đi nguyên từ PE này sang PE kia, cho PE đích biết gói thuộc VRF nào.
- **17** là label transport ở đoạn đầu. Ở đoạn cuối nó biến mất vì router kế cuối đã pop (**PHP**).
- Hai chiều dùng VPN label khác nhau, vì mỗi PE tự cấp label cho route của mình.

Khi bạn tự chạy, số label sẽ khác. Cái cần giống là hình dạng: hai label ở đầu, một label ở cuối.

## 7. Lệnh kiểm tra và lỗi hay gặp

| Lệnh | Cần thấy |
| --- | --- |
| `show ip route vrf CustomerA` | Route `B` tới mạng của chi nhánh bên kia |
| `show bgp vpnv4 unicast all labels` | Label vào và ra của từng prefix |
| `show ip cef vrf CustomerA 192.168.3.0` | Hai label sẽ được gắn |
| `traceroute vrf CustomerA 10.1.3.1` | Từng hop trong core kèm label |

| Triệu chứng | Nghĩ tới |
| --- | --- |
| BGP VPNv4 lên nhưng VRF không có route xa | RT lệch, thiếu `send-community extended` |
| PE thấy route nhưng CE không | Thiếu redistribute BGP vào RIP |
| Route đủ nhưng ping không qua | Thiếu `mpls ip` trên một link core |

## 8. Tự thử thách

1. Tắt `mpls ip` trên link P1-P2 rồi ping lại. Đoán trước kết quả, sau đó giải thích.
2. Thêm RT để khách A thấy được một loopback của khách B. Chuyện gì xảy ra khi hai bên trùng địa chỉ?
3. Đổi PE-CE từ RIP sang eBGP. Vì sao hai chi nhánh cùng AS lại cần `as-override`?

Đọc lại lý thuyết: [MPLS và LDP](/writeups/ccnp/mpls/), [L3VPN](/writeups/ccnp/l3vpn/). Làm tiếp: [Câu hỏi ôn MPLS](/writeups/ccnp/on-tap-mpls/).
