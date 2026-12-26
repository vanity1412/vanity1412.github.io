---
layout: page-toc
title: "CCNP Enterprise - Bộ Bài Tập Đủ Dạng"
permalink: /writeups/ccnp/bai-tap-enterprise/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/)

Câu hỏi **tự soạn** theo đề ENCOR 350-401 v1.2, không lấy từ đề thi. Output là **mô phỏng để luyện đọc**.

## A. Trắc Nghiệm

**A1.** Trong SD-Access, control plane dùng gì? a) OMP b) LISP c) VXLAN d) TrustSec

**A2.** VNI trong VXLAN dài bao nhiêu bit? a) 12 b) 16 c) 24 d) 32

**A3.** Hai switch cùng MST region cần trùng gì? a) Tên, revision, bảng VLAN-instance b) Priority c) Hostname d) VTP domain

**A4.** BGP trên Cisco, cái nào xét trước? a) MED b) Weight c) AS_PATH d) Origin

**A5.** SPAN qua mạng L3 dùng? a) SPAN b) RSPAN c) ERSPAN d) NetFlow

**A6.** CoPP bảo vệ cái gì? a) Data plane b) CPU c) Bảng MAC d) Cổng access

**A7.** REST trả 401 nghĩa là? a) Không tìm thấy b) Chưa xác thực c) Không đủ quyền d) Lỗi server

**A8.** Công cụ nào mặc định agentless? a) Ansible b) Puppet c) Chef

<details markdown="1">
<summary>Đáp án A</summary>

1-b, 2-c, 3-a, 4-b, 5-c, 6-b, 7-b (403 mới là không đủ quyền), 8-a.

</details>

## B. Chọn Nhiều

**B1.** Chọn **hai** thành phần thuộc control/management của Catalyst SD-WAN. a) Controller b) WAN Edge c) Manager d) Access point

**B2.** Chọn **hai** đúng về hypervisor type 1. a) Chạy trực tiếp trên phần cứng b) Cần OS host c) ESXi là ví dụ d) VirtualBox là ví dụ

**B3.** Chọn **hai** đúng về NETCONF. a) Chạy trên SSH port 830 b) Dữ liệu JSON c) Có thể có candidate datastore d) Dùng HTTP verb

**B4.** Chọn **hai** tổ hợp tạo được LACP EtherChannel. a) active-active b) passive-passive c) active-passive d) on-active

<details markdown="1">
<summary>Đáp án B</summary>

B1: a, c · B2: a, c · B3: a, c · B4: a, c

</details>

## C. Ghép Cặp

**C1.** (1) HSRP (2) VRRP (3) GLBP với: a) chuẩn mở b) chia tải bằng nhiều MAC ảo c) Active/Standby của Cisco.

**C2.** (1) GET (2) POST (3) PATCH (4) DELETE với: a) Create b) Read c) Delete d) Update một phần.

**C3.** (1) NTP (2) PTP (3) IP SLA (4) EEM với: a) đồng bộ dưới micro giây b) đo chất lượng đường c) tự phản ứng theo sự kiện d) đồng bộ cỡ mili giây.

<details markdown="1">
<summary>Đáp án C</summary>

C1: 1-c, 2-a, 3-b · C2: 1-b, 2-a, 3-d, 4-c · C3: 1-d, 2-a, 3-b, 4-c

</details>

## D. Đọc Output, Tìm Lỗi

### D1. EtherChannel

```text
SW1#show etherchannel summary
1      Po1(SD)         LACP      Gi0/1(I)    Gi0/2(I)
```

### D2. EIGRP

```text
%DUAL-5-NBRCHANGE: EIGRP-IPv4 100: Neighbor 10.0.12.2 is down: K-value mismatch
```

### D3. Trunk

```text
SW1#show interfaces trunk
Port     Mode    Encapsulation  Status    Native vlan
Gi0/1    on      802.1q         trunking  1
Port     Vlans allowed on trunk
Gi0/1    10,20
```

PC ở VLAN 30 trên hai switch không thấy nhau.

### D4. JSON

```text
{ "interface": "Gi1", "vlans": [10, 20,], 'up': True }
```

Tìm ba lỗi cú pháp.

### D5. Python

```python
data = {"devices": [{"name": "R1", "up": True}, {"name": "R2", "up": False}]}
print([d["name"] for d in data["devices"] if not d["up"]])
```

In ra gì?

<details markdown="1">
<summary>Đáp án D</summary>

1. Cổng không nhận LACP từ đầu kia (chưa cấu hình channel, hoặc dùng `on`). Đặt `channel-group 1 mode active` hoặc `passive` ở đầu kia.
2. K-value hai bên khác nhau, đặt `metric weights` giống nhau.
3. Thêm VLAN: `switchport trunk allowed vlan add 30` trên cả hai đầu.
4. Dấu phẩy thừa sau `20`; nháy đơn ở `up`; `True` phải là `true`.
5. `['R2']`.

</details>

## E. Viết Cấu Hình

**E1.** PAT cho LAN 192.168.10.0/24 (Gi1) ra interface Gi2.

**E2.** Default route chỉ tồn tại khi ping được 203.0.113.1.

**E3.** EEM: khi log báo interface down thì ghi `show ip interface brief` vào file.

**E4.** Bật NETCONF và RESTCONF trên IOS XE.

<details markdown="1">
<summary>Đáp án E</summary>

```text
! E1
access-list 1 permit 192.168.10.0 0.0.0.255
interface GigabitEthernet1
 ip nat inside
interface GigabitEthernet2
 ip nat outside
ip nat inside source list 1 interface GigabitEthernet2 overload
```

```text
! E2
ip sla 1
 icmp-echo 203.0.113.1
 frequency 5
ip sla schedule 1 life forever start-time now
track 1 ip sla 1 reachability
ip route 0.0.0.0 0.0.0.0 203.0.113.1 track 1
```

```text
! E3
event manager applet IF-DOWN
 event syslog pattern "changed state to down"
 action 1.0 cli command "enable"
 action 2.0 cli command "show ip interface brief | append flash:if-down.txt"
```

```text
! E4
username auto privilege 15 secret <mat-khau>
netconf-yang
restconf
ip http secure-server
ip http authentication local
```

</details>

## Ôn Thêm

[Kiến trúc](/writeups/ccnp/ent-kien-truc/) · [Layer 2](/writeups/ccnp/ent-layer2/) · [Định tuyến và VPN](/writeups/ccnp/ent-routing-vpn/) · [FHRP, NAT, IPsec, AAA](/writeups/ccnp/ent-dich-vu-bao-mat/) · [Vận hành và bảo mật](/writeups/ccnp/ent-van-hanh-bao-mat/)
