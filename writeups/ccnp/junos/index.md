---
layout: page-toc
title: "CCNP - Junos Cho Người Đã Quen Cisco"
permalink: /writeups/ccnp/junos/
toc: true
---

Config và lệnh trong trang này **chưa được chạy trên thiết bị**; hãy thử trong lab trước. Ý nghĩa các ghi chú trong bảng tài nguyên nằm ở [trang lộ trình](/writeups/ccnp/lo-trinh/#quy-ước-đánh-dấu).

## Hiểu Nhanh Trước Khi Đọc

Gõ lệnh trên IOS giống viết thẳng lên bảng: vừa viết xong là cả lớp thấy. Gõ trên Junos giống viết nháp ra giấy: sửa thoải mái, đọc lại, rồi mới dán lên bảng một lần. Dán nhầm thì có sẵn 49 bản cũ để dán lại.

Kiến thức routing không đổi khi sang Juniper. OSPF vẫn là OSPF. Cái phải học lại là **cách nghĩ về config**, và vài mặc định khác Cisco dễ làm bạn mất thời gian.

## 1. Kiến Trúc Junos

```text
 Routing Engine (RE)          tính toán: OSPF, BGP, CLI, SNMP
   |  gửi forwarding table xuống
 Packet Forwarding Engine     đẩy gói: ASIC, filter, policer, CoS
```

- **Transit traffic** đi xuyên qua thiết bị, chỉ đụng tới PFE.
- **Exception traffic** cần xử lý riêng: gói gửi cho chính router (BGP, SSH, ping), gói có IP option, gói hết TTL. Phần gửi lên RE bị giới hạn tốc độ sẵn để RE không bị làm ngập.

PFE giữ bản sao forwarding table của riêng nó, nên RE bận hay khởi động lại một tiến trình thì gói vẫn có thể chạy tiếp. Đây là nền của các tính năng GRES và NSR.

Junos chia thành nhiều tiến trình riêng bộ nhớ. `rpd` lo routing, `dcd` lo interface, `mgd` lo quản lý. Một tiến trình chết không kéo theo cả hệ thống.

## 2. Hai Chế Độ CLI

| | Operational | Configuration |
| --- | --- | --- |
| Dấu nhắc | `>` | `#`, kèm vị trí như `[edit protocols]` |
| Dùng để | Xem, ping, khởi động lại | Sửa config |
| Vào bằng | `cli` (nếu đang ở shell của root) | `configure` |

Đang sửa config mà muốn chạy lệnh xem thì thêm `run`: `run show ospf neighbor`. Nó giống `do` của Cisco.

Phím cách để tự hoàn thành **lệnh**. Phím Tab hoàn thành cả **tên bạn tự đặt**, như tên policy.

### Đi Lại Trong Cây Config

Config của Junos là một cây thư mục:

| Lệnh | Giống |
| --- | --- |
| `edit protocols ospf` | `cd protocols/ospf` |
| `up`, `up 2` | `cd ..`, `cd ../..` |
| `top` | `cd /` |
| `exit` | Quay về chỗ trước đó |

Cùng một config có hai cách nhìn:

```text
[edit]
user@PE1# show system services
ssh;
netconf {
    ssh;
}

[edit]
user@PE1# show system services | display set
set system services ssh
set system services netconf ssh
```

`| display set` tiện để chép sang router khác hoặc đưa vào script.

### Lọc Kết Quả

| Junos | Cisco |
| --- | --- |
| `\| match OSPF` | `\| include OSPF` |
| `\| except down` | `\| exclude down` |
| `\| find pattern` | `\| begin pattern` |
| `\| count` | `\| count` |
| `\| no-more` | `terminal length 0` |

## 3. Commit: Phần Quan Trọng Nhất

[![Vòng đời cấu hình candidate và active trên Junos](/assets/img/diagrams/junos-commit.svg)](/assets/img/diagrams/junos-commit.svg)

```text
configure        ->  tạo candidate, chép từ active
set / delete     ->  chỉ sửa candidate, mạng chưa đổi
show | compare   ->  xem mình đã sửa gì
commit check     ->  kiểm tra tính hợp lệ
commit confirmed ->  áp dụng, có hẹn giờ tự quay lui
commit           ->  chốt
```

| Lệnh | Làm gì |
| --- | --- |
| `commit check` | Kiểm tra, không áp dụng |
| `commit confirmed 5` | Áp dụng, sau 5 phút tự quay lui nếu không commit lần nữa (mặc định 10 phút) |
| `commit comment "..."` | Ghi chú vào lịch sử |
| `commit and-quit` | Áp dụng rồi thoát |
| `commit synchronize` | Áp dụng trên cả hai RE |
| `rollback 1` | Nạp bản trước vào candidate, **vẫn phải commit** |
| `show system commit` | Xem lịch sử |

Junos giữ tối đa 50 bản: `rollback 0` là bản đang chạy, 1 đến 49 là các bản cũ.

**Tình huống thật.** Bạn SSH vào router cách 300 km và sửa filter trên `lo0`. Dùng `commit confirmed 5`. Nếu filter chặn luôn SSH của bạn, chỉ cần ngồi chờ 5 phút, router tự quay về. Nếu vẫn vào được, gõ `commit` để chốt. Quên bước chốt này thì thay đổi cũng biến mất sau 5 phút.

`commit check` chạy đúng bộ kiểm tra như `commit`: cú pháp, logic và phần còn thiếu (ví dụ gọi tới một policy chưa khai). Nó không biết ý định của bạn: gõ nhầm địa chỉ neighbor BGP thành một địa chỉ hợp lệ khác thì nó vẫn cho qua.

### Nhiều Người Cùng Sửa

- `configure`: mọi người dùng **chung** một candidate. Bạn commit là commit cả phần người khác đang sửa dở.
- `configure private`: mỗi người một bản riêng. Nên dùng khi làm nhóm.
- `configure exclusive`: khóa, chỉ mình bạn sửa. Thoát mà chưa commit thì mất hết.

### Vài Lệnh Hay Mà IOS Không Có

- `deactivate interfaces ge-0/0/1`: tắt tạm một nhánh config nhưng vẫn giữ nội dung. `activate` để bật lại.
- `rename`: đổi tên hoặc sửa địa chỉ mà không phải xóa rồi gõ lại.
- `annotate`: ghi chú vào config.
- `load merge terminal`, `load set terminal`: dán config từ clipboard, kết thúc bằng Ctrl+D.
- `request system configuration rescue save`: lưu một bản cứu hộ. Khi cần thì `rollback rescue` rồi commit.

## 4. Cấu Hình Lần Đầu

Thiết bị mới có user `root` không mật khẩu. Junos **không cho commit** khi chưa đặt mật khẩu root.

```text
set system host-name PE1
set system root-authentication plain-text-password
set system login user admin class super-user
set system login user admin authentication plain-text-password
set system services ssh
set system ntp server 192.0.2.10
set system syslog host 192.0.2.20 any notice
set routing-options static route 192.0.2.0/24 next-hop 198.51.100.1 no-readvertise
```

`plain-text-password` sẽ hỏi mật khẩu rồi lưu dạng băm. `no-readvertise` ngăn route quản trị lọt vào giao thức định tuyến. Cũng vì lý do an toàn, đừng dùng default route cho mạng quản trị.

### Interface

Tên interface là `loại-FPC/PIC/port`, đếm từ 0. `ge-0/0/3` là cổng Gigabit thứ tư trên PIC 0 của FPC 0. `xe` là 10G, `et` là 40G trở lên, `ae0` là LAG, `lo0` là loopback, `fxp0` hoặc `me0` thường là cổng quản trị.

Thuộc tính vật lý nằm dưới tên interface, thuộc tính logic nằm dưới `unit`. Không có unit thì không gắn được địa chỉ:

```text
set interfaces ge-0/0/0 mtu 9192
set interfaces ge-0/0/0 unit 0 family inet address 10.1.2.1/30
set interfaces ge-0/0/0 unit 0 family iso
set interfaces ge-0/0/0 unit 0 family mpls
set interfaces lo0 unit 0 family inet address 10.0.0.1/32
set interfaces lo0 unit 0 family iso address 49.0001.0100.0000.0001.00
```

**Bẫy hay gặp:** gõ `address` lần hai là **thêm** địa chỉ, không phải thay. Muốn sửa thì dùng `rename` hoặc `delete` địa chỉ cũ.

### Thứ Tự Xác Thực

Với `authentication-order [ radius tacplus password ]`, Junos thử lần lượt cho tới khi có cái chấp nhận. Chi tiết dễ sai là khi bạn **không** ghi `password`:

- Server có trả lời và từ chối: từ chối luôn, không thử user cục bộ.
- Không server nào trả lời: Junos vẫn thử user cục bộ, để bạn không bị khóa ngoài.

## 5. Bảng Định Tuyến

[![Các bảng định tuyến chính của Junos](/assets/img/diagrams/junos-tables.svg)](/assets/img/diagrams/junos-tables.svg)

| Bảng | Chứa |
| --- | --- |
| `inet.0` | IPv4 unicast |
| `inet6.0` | IPv6 unicast |
| `inet.2` | Route cho RPF của multicast |
| `inet.3` | Đích tới được qua LSP (LDP, RSVP) |
| `mpls.0` | Bảng chuyển label |
| `CUST-A.inet.0` | IPv4 của VRF tên CUST-A |
| `bgp.l3vpn.0` | Route VPNv4 nhận từ PE khác |

`inet.3` là khái niệm quan trọng nhất với người làm MPLS. **BGP dùng nó để tìm next-hop.** Route VPN có next-hop không nằm trong `inet.3` sẽ bị **hidden**. Vì vậy khi VPN không chạy, hãy gõ `show route table inet.3` trước.

### Route Preference

Đây là administrative distance theo cách gọi của Juniper. Số nhỏ thắng, nhưng con số **khác** Cisco:

| Nguồn | Junos | Cisco |
| --- | --- | --- |
| Direct | 0 | 0 |
| Static | 5 | 1 |
| OSPF internal | 10 | 110 |
| IS-IS L1 / L2 internal | 15 / 18 | 115 |
| OSPF external | 150 | 110 |
| BGP | 170 | 20 eBGP, 200 iBGP |

Hai hệ quả khi chạy lẫn hai hãng. Thứ nhất, một prefix có cả OSPF và eBGP: Cisco chọn eBGP, Junos chọn OSPF. Thứ hai, Junos tách OSPF internal và external, nên route external thua cả IS-IS.

### Static Route

- `discard` bỏ gói im lặng, `reject` bỏ gói và gửi ICMP về nguồn.
- Next-hop mặc định phải nối trực tiếp. Muốn tra đệ quy thì thêm `resolve`.
- `qualified-next-hop` cho floating static:

```text
set routing-options static route 0.0.0.0/0 next-hop 203.0.113.1
set routing-options static route 0.0.0.0/0 qualified-next-hop 203.0.113.5 preference 7
```

## 6. Routing Policy

Redistribute, route-map và prefix-list của Cisco gom lại thành một thứ: **policy**.

- **Import** lọc route **vào** routing table.
- **Export** lọc route từ routing table **ra** giao thức. Chỉ route đang **active** mới được export.

```text
policy-statement TÊN {
    term A { from { điều kiện } then { hành động } }
    term B { ... }
}
```

Quy tắc ghép điều kiện: nhiều giá trị của **cùng một loại** là OR, các **loại khác nhau** là AND. `from { protocol [ static direct ]; route-filter 10.0.0.0/8 orlonger; }` nghĩa là "(static hoặc direct) **và** nằm trong 10/8".

### Mặc Định Của Từng Giao Thức

| Giao thức | Import mặc định | Export mặc định |
| --- | --- | --- |
| BGP | Nhận hết | Quảng bá mọi route BGP active (iBGP không chuyển tiếp cho iBGP) |
| OSPF, IS-IS | Nhận hết | Không đưa route từ nguồn khác vào |
| RIP | Nhận từ neighbor đã khai | **Không gửi gì**, kể cả route RIP |

Với eBGP, Junos cho qua khi không có policy. IOS XR thì ngược lại: không có policy là không nhận, không gửi. Chép thiết kế từ XR sang mà quên điều này dễ thành rò route.

### Route Filter

Với `192.168.0.0/16`:

| Kiểu | Khớp |
| --- | --- |
| `exact` | Chỉ /16 |
| `orlonger` | /16 tới /32 |
| `longer` | /17 tới /32 |
| `upto /24` | /16 tới /24 |
| `prefix-length-range /20-/24` | /20 tới /24 |

**Bẫy:** khi một term có nhiều route-filter, Junos chọn dòng có prefix **dài nhất** bao được route, rồi chỉ xét kiểu khớp của dòng đó. Không khớp là trượt luôn, dù một dòng ngắn hơn có thể khớp.

Ví dụ một term có `10.0.0.0/8 orlonger` và `10.1.0.0/16 exact`. Route `10.1.5.0/24` nằm trong cả hai, nhưng dòng dài hơn là `10.1.0.0/16 exact`. Nó không phải /16 nên **không khớp**.

### Ví Dụ: Đưa Default Vào OSPF

```text
set policy-options policy-statement DEFAULT-TO-OSPF term 1 from protocol static
set policy-options policy-statement DEFAULT-TO-OSPF term 1 from route-filter 0.0.0.0/0 exact
set policy-options policy-statement DEFAULT-TO-OSPF term 1 then accept
set protocols ospf export DEFAULT-TO-OSPF
```

Viết policy xong mà không gắn vào giao thức thì nó không làm gì cả.

Nếu gắn policy ở nhiều cấp của BGP (protocol, group, neighbor), Junos chỉ dùng cấp **cụ thể nhất**, không cộng dồn.

## 7. Firewall Filter

Đây là ACL của Juniper: xét từng gói, không nhớ kết nối. Cấu trúc `term / from / then` giống policy. Cuối filter có một dòng ẩn: **discard** tất cả.

```text
set policy-options prefix-list MGMT 192.0.2.0/24

set firewall family inet filter PROTECT-RE term ssh-ok from source-prefix-list MGMT
set firewall family inet filter PROTECT-RE term ssh-ok from protocol tcp
set firewall family inet filter PROTECT-RE term ssh-ok from destination-port ssh
set firewall family inet filter PROTECT-RE term ssh-ok then accept
set firewall family inet filter PROTECT-RE term ssh-no from protocol tcp
set firewall family inet filter PROTECT-RE term ssh-no from destination-port ssh
set firewall family inet filter PROTECT-RE term ssh-no then count ssh-blocked
set firewall family inet filter PROTECT-RE term ssh-no then discard
set firewall family inet filter PROTECT-RE term rest then accept

set interfaces lo0 unit 0 family inet filter input PROTECT-RE
```

Gắn vào `lo0` là lọc mọi gói gửi tới chính router, bất kể vào từ cổng nào. Quên term `rest` thì OSPF, BGP, LDP chết theo, nên luôn dùng `commit confirmed` ở đây. Bản dùng thật nên cho phép từng giao thức rồi chặn phần còn lại.

Ba điểm cần nhớ:

- Luôn ghi `protocol tcp` khi khớp port. Filter không tự kiểm tra gói có phải TCP hay không.
- `then count` không kèm hành động dừng thì được hiểu là **accept**.
- `reject` gửi ICMP về nguồn, `discard` thì im lặng.

**uRPF** chống giả địa chỉ nguồn: `family inet rpf-check`. Mặc định là strict. Đường đi và về khác nhau thì thêm `set routing-options forwarding-table unicast-reverse-path feasible-paths`.

## 8. Dựng Một PE Bằng Junos

Topology nhỏ: PE1 nối P1, khách CUST-A nối `ge-0/0/1`. Interface core đã có `family iso` và `family mpls` ở mục 4.

```text
# IGP
set protocols isis interface ge-0/0/0.0 point-to-point
set protocols isis interface lo0.0 passive
set protocols isis level 1 disable
set protocols isis level 2 wide-metrics-only

# MPLS và LDP
set protocols mpls interface ge-0/0/0.0
set protocols ldp interface ge-0/0/0.0

# BGP tới route reflector
set routing-options autonomous-system 65000
set routing-options router-id 10.0.0.1
set protocols bgp group RR type internal
set protocols bgp group RR local-address 10.0.0.1
set protocols bgp group RR family inet-vpn unicast
set protocols bgp group RR neighbor 10.0.0.9

# VRF khách
set interfaces ge-0/0/1 unit 0 family inet address 172.16.1.1/30
set routing-instances CUST-A instance-type vrf
set routing-instances CUST-A interface ge-0/0/1.0
set routing-instances CUST-A route-distinguisher 10.0.0.1:100
set routing-instances CUST-A vrf-target target:65000:100
set routing-instances CUST-A vrf-table-label
set routing-instances CUST-A protocols bgp group CE type external
set routing-instances CUST-A protocols bgp group CE peer-as 65101
set routing-instances CUST-A protocols bgp group CE neighbor 172.16.1.2
```

Điểm khác Cisco:

- MPLS cần **ba chỗ**: `family mpls` trên interface, `protocols mpls`, `protocols ldp`. Thiếu `family mpls` là lỗi phổ biến nhất.
- Mặc định LDP của Junos chỉ quảng bá label cho loopback của chính nó, không cho mọi prefix như IOS XE.
- `vrf-target` lo cả import lẫn export, không cần viết policy.
- `vrf-table-label` cho PE tra IP trong VRF sau khi gỡ label. Không có nó, ping tới địa chỉ phía PE trong VRF dễ thất bại.

### Đối Chiếu Lệnh Kiểm Tra

| Muốn xem | Junos | IOS XE |
| --- | --- | --- |
| Interface | `show interfaces terse` | `show ip interface brief` |
| Neighbor IS-IS | `show isis adjacency` | `show isis neighbors` |
| Neighbor OSPF | `show ospf neighbor` | `show ip ospf neighbor` |
| LDP | `show ldp session` | `show mpls ldp neighbor` |
| Label | `show route table mpls.0` | `show mpls forwarding-table` |
| BGP | `show bgp summary` | `show bgp all summary` |
| Route VRF | `show route table CUST-A.inet.0` | `show ip route vrf CUST-A` |
| Route gửi đi | `show route advertising-protocol bgp X` | `show bgp ... neighbors X advertised-routes` |
| Route nhận về | `show route receive-protocol bgp X` | `show bgp ... neighbors X received-routes` (cần `soft-reconfiguration inbound`) |
| Config | `show configuration` | `show running-config` |
| Ping trong VRF | `ping X routing-instance CUST-A` | `ping vrf CUST-A X` |

`show route` đánh dấu `*` cho route active và `>` cho next-hop đang dùng. `receive-protocol` cho thấy route **trước** import policy, rất tiện để biết policy có chặn hay không.

## 9. Bảo Trì

- `show system alarms`, `show chassis alarms`, `show chassis hardware`: ba lệnh nên gõ đầu tiên.
- `monitor interface ge-0/0/0`: xem lưu lượng theo thời gian thực.
- `monitor traffic interface ge-0/0/0`: giống tcpdump, nhưng chỉ thấy gói **tới hoặc đi từ RE**, không thấy transit.
- `show log messages | match ge-0/0/0`: tìm trong log.
- `traceoptions` thay cho `debug`: ghi vào file trong `/var/log`. Nhớ xóa sau khi dùng.
- `request system software add /var/tmp/<file> reboot`: nâng cấp. Kiểm tra chỗ trống bằng `show system storage` trước.
- Tắt máy bằng `request system halt`, đừng rút điện ngay.

## 10. Xử Lý Sự Cố

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Gõ `set` xong, không có gì xảy ra | Chưa `commit` |
| Thay đổi tự biến mất | `commit confirmed` mà không chốt |
| Commit báo thiếu root authentication | Chưa đặt mật khẩu root |
| Interface có hai địa chỉ | `set` lần hai là thêm, không phải thay |
| IS-IS không lên | Thiếu `family iso`, hoặc `lo0` chưa có địa chỉ NET |
| LDP không lên | Thiếu `family mpls`, hoặc chưa khai interface trong `protocols ldp` |
| Route VPN bị hidden | Next-hop không có trong `inet.3` |
| Static route không vào bảng | Next-hop không nối trực tiếp, thiếu `resolve` |
| Policy không có tác dụng | Chưa gắn `import`/`export`, hoặc cấp neighbor đã ghi đè |
| Mất hết routing sau khi thêm filter | Filter trên `lo0` thiếu term cho phép giao thức |

Với route hidden, `show route hidden extensive` cho biết lý do.

## 11. Câu Hỏi Tự Kiểm Tra

1. Sau `rollback 1`, config đang chạy đã đổi chưa?
2. Vì sao nên dùng `configure private` khi làm nhóm?
3. Một prefix có cả OSPF internal và eBGP. Junos chọn đường nào? Cisco thì sao?
4. `from { protocol [ static bgp ]; community X; }` khớp route nào?
5. Term có `10.0.0.0/8 orlonger` và `10.2.0.0/16 exact`. Route `10.2.9.0/24` có khớp không?
6. BGP VPN lên, route có trong `show route hidden`. Xem bảng nào tiếp theo?
7. Vì sao filter trên `lo0` không ảnh hưởng tới traffic đi xuyên qua router?
8. `monitor traffic` không thấy gói của khách đi qua. Router có hỏng không?

<details markdown="1"><summary>Xem đáp án</summary>

1. Chưa. Nó mới nạp vào candidate, phải `commit`.
2. Để không commit nhầm phần người khác đang sửa dở.
3. Junos chọn OSPF (10 so với 170). Cisco chọn eBGP (20 so với 110).
4. Route là static hoặc BGP, đồng thời mang community X.
5. Không. Dòng dài nhất bao được nó là `10.2.0.0/16 exact`, và nó không phải /16.
6. `inet.3`.
7. Vì `lo0` chỉ lọc gói gửi lên RE, còn transit nằm lại ở PFE.
8. Không. Lệnh này chỉ thấy gói tới hoặc đi từ RE.

</details>

## Nguồn Tham Khảo

- JNCIA-Junos Study Guide, phần 1 và 2, Juniper Networks, 2012 (đọc để hiểu, không trích). Tài liệu viết cho Junos 12.1, nên hãy đối chiếu với bản bạn đang dùng
- Phần dựng PE ở mục 8 không nằm trong hai cuốn này, mình viết theo kiến thức chung về Junos và chưa chạy thử

## Tài nguyên

- [Juniper TechLibrary](https://www.juniper.net/documentation/): tài liệu chính thức, tra theo phiên bản Junos.
- [Juniper vLabs](https://jlabs.juniper.net/vlabs/): lab ảo chạy trên trình duyệt, cần tài khoản Juniper.

## Bài tự soạn

1. **Commit an toàn.** Đổi hostname bằng `commit confirmed 2`, không chốt, chờ xem nó tự quay về. Làm lại và chốt. Xem khác biệt trong `show system commit`.
2. **Policy.** Tạo ba static route `10.1.0.0/16`, `10.1.5.0/24`, `10.2.0.0/16`. Viết policy chỉ đưa `10.1.5.0/24` vào OSPF. Kiểm tra ở router bên kia.
3. **Bảo vệ RE.** Viết filter `lo0` cho phép OSPF, BGP, LDP, ICMP và SSH từ mạng quản trị, còn lại bỏ và đếm. Đạt khi mọi neighbor vẫn lên và bộ đếm tăng khi thử SSH từ chỗ khác.
4. **PE hai hãng.** Dựng một PE Junos và một PE IOS XE cho cùng một khách. Đạt khi hai CE ping được nhau, và bạn chỉ ra được route next-hop trong `inet.3`.

## Bài Liên Quan Trên Blog

- [MPLS và LDP](/writeups/ccnp/mpls/)
- [L3VPN](/writeups/ccnp/l3vpn/)
- [BGP](/writeups/ccnp/bgp/)
