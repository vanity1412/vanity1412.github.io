---
layout: page-toc
title: "Buổi 38: Tổng kết CCNA và project cuối"
permalink: /writeups/ccna-theory/buoi-38-tong-ket-ccna-final-project/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Đến đây bạn đã cấu hình được từng thứ một. Project cuối hỏi câu khó hơn: ghép tất cả lại, mạng có chạy không, và khi không chạy thì bạn tìm lỗi ở đâu?

Buổi này ôn ba kỳ: nền tảng mạng; switching, routing, wireless; rồi OSPF, ACL, NAT, WAN.

Nguồn bài giảng: [video Buổi 38 trên YouTube](https://www.youtube.com/watch?v=hX4LBr2l86g).

## Bản đồ kiến thức

| Nhóm | Cần nhớ | Lệnh, khái niệm | Đọc lại |
| --- | --- | --- | --- |
| Nền tảng | Thiết bị, media, protocol, OSI, TCP/IP | end/intermediary device | [1](/writeups/ccna-theory/buoi-1-thanh-phan-mang-packettracer-formatted/), [3](/writeups/ccna-theory/buoi-3-giao-thuc-va-mo-hinh-mang/) |
| Ethernet | Frame, MAC, switch học nguồn, chuyển theo đích | `show mac address-table` | [7](/writeups/ccna-theory/buoi-7-data-link-ethernet-switching-tai-lieu-hoc-tap/) |
| ARP, NDP | IPv4 dùng ARP, IPv6 dùng NDP | `arp -a`, `show ip arp`, NS/NA | [10](/writeups/ccna-theory/buoi-10-phan-giai-dia-chi-arp-ndp/) |
| Địa chỉ | Subnet, prefix, gateway, private/public | /24, /26, /64 | [11](/writeups/ccna-theory/buoi-11-ipv4-subnetting/), [13](/writeups/ccna-theory/buoi-13-ipv6/) |
| Transport, Application | TCP/UDP, port, bắt tay ba bước | TCP 22/80/443, UDP 53/67/68 | [15](/writeups/ccna-theory/buoi-15-transport-application-layer/) |

## VLAN, trunk, inter-VLAN

- VLAN chia broadcast domain. Trunk 802.1Q chở nhiều VLAN trên một link.
- Ba cách inter-VLAN: legacy, router-on-a-stick, switch layer 3.
- Đọc lại: [18](/writeups/ccna-theory/buoi-18-switching-vlan-trunk/), [19](/writeups/ccna-theory/buoi-19-vlan-trunk-native-dtp/), [20](/writeups/ccna-theory/buoi-20-intervlan-routing/).

## STP, EtherChannel, dự phòng

- STP chống loop: root bridge, root port, designated, blocking.
- EtherChannel gộp link: LACP `active`, PAgP `desirable`.
- HSRP dự phòng gateway bằng virtual IP.
- DHCP: DORA, relay bằng `ip helper-address`.
- Đọc lại: [21](/writeups/ccna-theory/buoi-21-stp-spanning-tree-protocol/) đến [24](/writeups/ccna-theory/buoi-24-fhrp-hsrp-default-gateway-redundancy/).

## Bảo mật và wireless

Port security, DHCP snooping, DAI, BPDU Guard, AAA, 802.1X, WPA2/WPA3. Đọc lại: [26](/writeups/ccna-theory/buoi-26-lan-security-aaa-radius-8021x/) đến [29](/writeups/ccna-theory/buoi-29-wireless-lan-wrt300n-packettracer/).

## OSPF

- Link-state: dựng LSDB, chạy SPF, đưa đường tốt nhất vào routing table.
- Phân biệt neighbor table, LSDB, routing table.
- router-id, wildcard, `network`, `passive-interface`, DR/BDR, cost.

## ACL

- Standard lọc theo nguồn, đặt gần đích.
- Extended lọc nguồn, đích, giao thức, port, đặt gần nguồn.
- Đọc từ trên xuống, cuối là implicit deny.

## NAT/PAT

- Static: một private ↔ một public cố định.
- Dynamic: mượn từ pool, ai trước được trước.
- PAT: nhiều máy chung một public, phân biệt bằng port.

## WAN

Nối LAN ở nhiều nơi qua nhà cung cấp. Topology: point-to-point, hub-and-spoke, dual-homed, full mesh, partial mesh. Thuật ngữ: DTE, DCE, CPE, CO, service provider, leased line, packet switching, MPLS, VPN.

## Project tích hợp

[![Mô hình mạng tổng hợp cuối khóa](/assets/img/diagrams/ccna38-project.svg)](/assets/img/diagrams/ccna38-project.svg)

Đề bài tự luyện gom cả ba kỳ. Một công ty có trụ sở và một chi nhánh:

| Yêu cầu | Chi tiết |
| --- | --- |
| VLAN trụ sở | 10 Kế toán, 20 Kỹ thuật, 30 Khách, 99 Quản trị |
| Địa chỉ | Chia `192.168.0.0/22` bằng VLSM theo số máy bạn tự đặt |
| Switching | Trunk, native VLAN riêng, EtherChannel giữa hai switch, root bridge chỉ định |
| Gateway | Inter-VLAN trên switch layer 3 hoặc router-on-a-stick |
| DHCP | Server tập trung, relay |
| Routing | OSPF area 0 giữa trụ sở và chi nhánh, default route ra ISP |
| Bảo mật | SSH, port security, DHCP snooping, ACL chặn Khách vào mạng nội bộ |
| Internet | PAT |

### Gợi ý chia địa chỉ

Giả sử Khách 200 máy, Kỹ thuật 100, chi nhánh 60, Kế toán 50, Quản trị 20 và một đường nối hai router. Xếp từ lớn đến nhỏ:

| Mạng | Cần | Cấp | Broadcast |
| --- | --- | --- | --- |
| VLAN 30 Khách | 200 | `192.168.0.0/24` | `192.168.0.255` |
| VLAN 20 Kỹ thuật | 100 | `192.168.1.0/25` | `192.168.1.127` |
| LAN chi nhánh | 60 | `192.168.1.128/26` | `192.168.1.191` |
| VLAN 10 Kế toán | 50 | `192.168.1.192/26` | `192.168.1.255` |
| VLAN 99 Quản trị | 20 | `192.168.2.0/27` | `192.168.2.31` |
| Đường nối router | 2 | `192.168.2.32/30` | `192.168.2.35` |

Hãy tự chia trước rồi mới so. Chi nhánh 60 máy cộng gateway là 61 trên 62 địa chỉ, vừa khít. Trong mạng thật, bạn có dám cấp sát như vậy không?

Làm theo thứ tự, **kiểm tra xong mới sang bước sau**:

1. Sơ đồ và bảng IP.
2. Cấu hình cơ bản, hostname, mật khẩu.
3. VLAN, trunk, EtherChannel, STP.
4. Gateway và inter-VLAN.
5. OSPF và default route.
6. DHCP.
7. NAT.
8. ACL và bảo mật, làm **cuối** để không nhầm lỗi cấu hình với gói bị chặn.
9. Lưu cấu hình.

## Tìm lỗi từ dưới lên

| Tầng | Hỏi | Lệnh |
| --- | --- | --- |
| 1 | Cổng có `up` không? | `show ip interface brief` |
| 2 | Đúng VLAN, trunk đúng, STP chặn gì? | `show vlan brief`, `show interfaces trunk`, `show spanning-tree` |
| 3 | IP, gateway, route? | `ipconfig`, `show ip route`, `show ip ospf neighbor` |
| 4+ | ACL, NAT, dịch vụ? | `show access-lists`, `show ip nat translations` |

### Phá án: Kế toán không ra được Internet

Bạn làm xong cả chín bước. Kỹ thuật vào web được, Kế toán thì không.

1. **Khoanh vùng.** Kỹ thuật vẫn ra được, nên đường ISP và default route ổn. Lỗi chỉ dính tới VLAN 10.
2. PC Kế toán ping gateway: được. Tầng 1, 2 và SVI ổn.
3. PC Kế toán ping server ở chi nhánh: được. OSPF ổn.
4. Ping `8.8.8.8`: thất bại. Chỉ hỏng khi **ra ngoài**.
5. Trên router biên, `show ip nat translations`: có dòng của Kỹ thuật, không có dòng nào của Kế toán.
6. `show access-lists`: ACL dùng cho NAT chỉ `permit` mạng của Kỹ thuật.

Thêm mạng Kế toán vào ACL là xong. Để ý bước 1: chỉ một câu "ai vẫn chạy được?" đã loại bỏ nửa số nguyên nhân trước khi gõ lệnh nào.

## Kinh nghiệm thực tế

- Lưu file `.pkt` thành nhiều phiên bản theo từng bước. Hỏng thì quay lại, khỏi dò cả mạng.
- Sửa một thứ, thử, rồi mới sửa thứ tiếp theo.
- Ghi lại lỗi và cách sửa. Đó là tài liệu ôn thi tốt nhất của bạn.

## Tự kiểm tra

1. PC ở VLAN 10 ping được gateway, không ra Internet. Kể ba chỗ cần xem theo thứ tự.
2. Vì sao cấu hình ACL sau cùng?

<details markdown="1">
<summary>Đáp án</summary>

1. Ví dụ: `show ip route` (default route), `show ip nat translations` và ACL của NAT, rồi ACL trên các cổng.
2. Để khi ping hỏng bạn biết đó là lỗi nền, không phải do bị lọc.

</details>

Sáu bài bổ sung từ [Buổi 39](/writeups/ccna-theory/buoi-39-giam-sat-mang-syslog-snmp-ntp-cdp-lldp/) đến [Buổi 44](/writeups/ccna-theory/buoi-44-qos-quan-ly-file-ios/) đi tiếp những phần đề thi có hỏi mà 37 buổi trước chưa nói kỹ. Sau đó là [đề cương CCNA 200-301](/writeups/ccna-theory/de-cuong-ccna/), [tự động hóa mạng](/writeups/ccna-theory/tu-dong-hoa-va-ai/) và [bài tập ôn](/writeups/ccna-theory/on-tap/).

[← Buổi 37](/writeups/ccna-theory/buoi-37-nat-pat-wan-concepts/) · [Buổi 39: Giám sát mạng →](/writeups/ccna-theory/buoi-39-giam-sat-mang-syslog-snmp-ntp-cdp-lldp/)
