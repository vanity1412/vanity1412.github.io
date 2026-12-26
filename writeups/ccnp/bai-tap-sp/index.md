---
layout: page-toc
title: "CCNP SP - Bộ Bài Tập Đủ Dạng"
permalink: /writeups/ccnp/bai-tap-sp/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/)

Câu hỏi **tự soạn** theo các mục của đề SPRI 300-510 và phần lõi SP, không lấy từ đề thi. Các khối output là **mô phỏng để luyện đọc**, không chụp từ thiết bị.

Năm dạng: **A** trắc nghiệm, **B** chọn nhiều, **C** ghép cặp, **D** đọc output tìm lỗi, **E** viết cấu hình.

## A. Trắc Nghiệm

**A1.** Hai router nối P2P chạy IS-IS, một bên `level-1`, một bên `level-2-only`. Kết quả?
a) Adjacency L1 b) Adjacency L2 c) Không lên d) Lên L1/L2

**A2.** OSPF NSSA, route ngoài redistribute trong area là LSA nào?
a) Type 3 b) Type 4 c) Type 5 d) Type 7

**A3.** Hai path BGP cùng weight, local preference, đều không tự sinh. Path X: AS_PATH 2, MED 100. Path Y: AS_PATH 3, MED 10. Chọn?
a) X b) Y c) Theo router ID d) Cả hai

**A4.** Lệnh nào giúp ASBR Inter-AS Option B giữ route VPNv4?
a) `next-hop-self` b) `no bgp default route-target filter` c) `send-label` d) `as-override`

**A5.** Regex khớp mọi route do AS 65010 sinh ra?
a) `^65010_` b) `_65010$` c) `^$` d) `_65010_`

**A6.** SRGB 16000-23999, prefix SID index 42. Label?
a) 42 b) 16042 c) 24042 d) 23958

**A7.** Hai router PIM cùng forward một luồng vào LAN. Cơ chế chọn một?
a) DR election b) Assert c) Register d) Join

**A8.** BFD `interval 100 min_rx 100 multiplier 5`. Phát hiện sau?
a) 100 ms b) 300 ms c) 500 ms d) 1 s

<details markdown="1">
<summary>Đáp án A</summary>

1. **c**: không có loại adjacency chung.
2. **d**.
3. **a**: AS_PATH xét trước MED.
4. **b**.
5. **b**.
6. **b**.
7. **b**.
8. **c**.

</details>

## B. Chọn Nhiều

**B1.** Chọn **hai** nguyên nhân làm OSPF không lên Full trên link broadcast.
a) Lệch hello timer b) Khác process ID c) Lệch MTU d) Khác cost

**B2.** Chọn **hai** cách giúp PE biết đường dự phòng khi dùng route reflector.
a) Add-Path b) Tăng MED c) RD khác nhau trên mỗi PE d) `maximum-prefix`

**B3.** Chọn **hai** đặc điểm của PIM BiDir.
a) Có (S,G) b) Bầu DF trên mỗi link c) Không dùng Register d) Không cần RP

**B4.** Chọn **ba** thành phần định danh SR-TE policy.
a) Head-end b) Color c) Preference d) Endpoint e) BSID

**B5.** Chọn **hai** phát biểu đúng về LDP.
a) Mặc định chỉ phát label khi được xin b) Giữ label của mọi neighbor c) Phiên chạy TCP 646 d) Hello dùng TCP

<details markdown="1">
<summary>Đáp án B</summary>

1. a, c · 2. a, c · 3. b, c · 4. a, b, d · 5. b, c

</details>

## C. Ghép Cặp

**C1.** Route type EVPN (1) 1, (2) 2, (3) 3, (4) 4, (5) 5 với: a) IP prefix, b) Ethernet segment, bầu DF, c) MAC/IP, d) Ethernet auto-discovery, e) inclusive multicast (BUM).

**C2.** Bảng Junos (1) `inet.3`, (2) `mpls.0`, (3) `bgp.l3vpn.0` với: a) chuyển label, b) LSP tới next hop BGP, c) route VPNv4.

**C3.** (1) LDP-IGP sync, (2) session protection, (3) NSR, (4) TI-LFA với: a) giữ binding khi link chớp, b) đường dự phòng tính sẵn, c) max metric tới khi LDP xong, d) đồng bộ phiên sang RP dự phòng.

<details markdown="1">
<summary>Đáp án C</summary>

- C1: 1-d, 2-c, 3-e, 4-b, 5-a.
- C2: 1-b, 2-a, 3-c.
- C3: 1-c, 2-a, 3-d, 4-b.

</details>

## D. Đọc Output, Tìm Lỗi

### D1. OSPF

```text
R1#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   EXSTART/DR      00:00:37    10.0.12.2       GigabitEthernet1
```

Trạng thái này đứng mãi. Nguyên nhân khả dĩ nhất?

### D2. BGP

```text
R1#show bgp ipv4 unicast 203.0.113.0/24
  Paths: (1 available, no best path)
    10.0.0.4 (inaccessible) from 10.0.0.9
      Origin IGP, localpref 100, valid, internal
```

Vì sao không có best path?

### D3. MPLS

```text
P1#show mpls forwarding-table 10.0.0.2
Local      Outgoing   Prefix           Outgoing     Next Hop
Label      Label      or Tunnel Id     interface
24         No Label   10.0.0.2/32      Gi2          10.0.23.3
```

Ping global tới 10.0.0.2 vẫn được, khách L3VPN mất kết nối. Giải thích.

### D4. L3VPN

```text
PE1#show bgp vpnv4 unicast all 10.2.0.0/16
BGP routing table entry for 65000:2:10.2.0.0/16
      Extended Community: RT:65000:200
PE1#show run vrf CUST-A
 route-target import 65000:100
```

`show ip route vrf CUST-A` không có 10.2.0.0/16. Vì sao?

### D5. Multicast

```text
R3#show ip mroute 239.1.1.1
(10.1.1.10, 239.1.1.1), flags: T
  Incoming interface: Null, RPF nbr 0.0.0.0
```

10.1.1.10 không nối trực tiếp R3. Vấn đề là gì?

### D6. BGP

```text
%BGP-3-NOTIFICATION: received from neighbor 192.0.2.2 6/1 (Maximum Number of Prefixes Reached)
R1#show bgp ipv4 unicast summary
Neighbor    V     AS   ...  State/PfxRcd
192.0.2.2   4  65002   ...  Idle
```

Ai đang giới hạn ai, và làm gì?

<details markdown="1">
<summary>Đáp án D</summary>

1. Lệch MTU hai đầu (trùng router ID cũng nên kiểm tra).
2. Next hop 10.0.0.4 không có trong RIB. Đưa vào IGP hoặc `next-hop-self` ở router biên.
3. Next hop 10.0.23.3 không phát label. Ping global đi bằng IP; gói VPN tới P tiếp theo chỉ còn label VPN mà nó không hiểu nên bị bỏ.
4. Route mang RT 65000:200, VRF chỉ import 65000:100.
5. Không có đường unicast về nguồn qua interface chạy PIM.
6. Chữ `received` cho thấy **neighbor** gửi thông báo: mình quảng bá quá giới hạn của họ. Kiểm tra `advertised-routes`, sửa policy chiều ra (thường là lỡ quảng bá cả bảng), rồi báo bên kia clear phiên.

</details>

## E. Viết Cấu Hình

**E1.** IOS XE: VRF `CUST-A`, RD 65000:1, RT 65000:1 hai chiều, gắn `Gi2` địa chỉ 192.168.1.1/24.

**E2.** IOS XR: policy chiều vào chỉ nhận prefix trong 203.0.113.0/24 (dài tối đa /28), đặt local preference 200.

**E3.** IOS XE: TTL security và maximum-prefix 200 (cảnh báo 80%) cho neighbor 192.0.2.2.

**E4.** IOS XR: ODN cho color 20, tối ưu theo delay.

<details markdown="1">
<summary>Đáp án E</summary>

```text
! E1
vrf definition CUST-A
 rd 65000:1
 address-family ipv4
  route-target both 65000:1
interface GigabitEthernet2
 vrf forwarding CUST-A
 ip address 192.168.1.1 255.255.255.0
```

Gán VRF **trước** rồi mới đặt địa chỉ, vì `vrf forwarding` xóa địa chỉ đang có.

```text
! E2
prefix-set CUST
  203.0.113.0/24 le 28
end-set
route-policy CUST-IN
  if destination in CUST then
    set local-preference 200
  endif
end-policy
```

```text
! E3
router bgp 65000
 neighbor 192.0.2.2 ttl-security hops 1
 address-family ipv4
  neighbor 192.0.2.2 maximum-prefix 200 80
```

```text
! E4
segment-routing
 traffic-eng
  on-demand color 20
   dynamic
    metric
     type delay
```

</details>

## Ôn Thêm

- [Câu hỏi ôn MPLS và L3VPN](/writeups/ccnp/on-tap-mpls/)
- Lab: [OSPF](/writeups/ccnp/ospf-lab/), [BGP](/writeups/ccnp/bgp-lab/), [MPLS L3VPN](/writeups/ccnp/lab-mpls-l3vpn/), [Redistribution](/writeups/ccnp/redistribution-lab/)
