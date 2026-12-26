---
layout: page-toc
title: "CCNP SP - Lab Thử Thách (Tự Làm, Có Đáp Án)"
permalink: /writeups/ccnp/lab-thu-thach-sp/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/)

Mười bài tự soạn trên **một topology chung**. Mỗi bài có yêu cầu, tiêu chí đạt và gợi ý đáp án. Đáp án **chưa được chạy trên thiết bị**, nên tiêu chí đạt mới là thước đo.

## Topology Chung

[![Topology chung cho mười lab thử thách](/assets/img/diagrams/lab-sp-challenge.svg)](/assets/img/diagrams/lab-sp-challenge.svg)

| Thiết bị | Loopback0 | Vai trò |
| --- | --- | --- |
| PE1, PE2 | 10.0.0.1, 10.0.0.2 | Biên nhà mạng, AS 65000 |
| P1, P2 | 10.0.0.11, 10.0.0.12 | Lõi |
| CE-A1, CE-A2 | 192.0.2.1, 192.0.2.2 | Khách A, AS 65001 |
| CE-B1, CE-B2 | 192.0.2.11, 192.0.2.12 | Khách B |

Link lõi: PE1-P1-PE2 và PE1-P2-PE2 (hai đường song song), thêm P1-P2. Địa chỉ link lấy trong 10.1.0.0/16.

## Lab 1: IGP Lõi

**Yêu cầu:** IS-IS L2, area 49.0001, metric wide, link point-to-point, có xác thực. Chỉ quảng bá loopback như passive.

**Đạt khi:** mọi loopback ping được nhau; `show clns neighbors` toàn L2.

## Lab 2: LDP

**Yêu cầu:** LDP trên link lõi, router ID là loopback, chỉ cấp label cho /32, bật LDP-IGP sync và session protection.

**Đạt khi:** `traceroute mpls ipv4 10.0.0.2/32` thành công; LFIB không có label cho subnet link.

## Lab 3: L3VPN Và Extranet

**Yêu cầu:** VRF A và B; thêm VRF `SHARED` trên PE2 mà cả A và B đều tới được, nhưng A không tới được B.

**Đạt khi:** `ping vrf A` tới server trong SHARED được, tới loopback khách B thì không.

## Lab 4: BGP PE-CE Và Bảo Mật

**Yêu cầu:** eBGP với khách A (hai site cùng AS 65001), TTL security, maximum-prefix 100, xác thực.

**Đạt khi:** hai site thấy route của nhau; thử quảng bá quá 100 prefix thì phiên bị hạ.

## Lab 5: Điều Khiển Đường Đi

**Yêu cầu:** PE1 nối CE-A1 hai link; ép traffic vào AS khách qua link 1 bằng thuộc tính mà chính khách không cần đổi cấu hình best path.

**Đạt khi:** CE chọn link 1, rút link 1 thì chuyển link 2.

## Lab 6: Segment Routing Và TI-LFA

**Yêu cầu:** bật SR cạnh LDP, chuyển ưu tiên sang SR, gỡ LDP, bật TI-LFA.

**Đạt khi:** `show cef 10.0.0.2/32 detail` có đường backup; ping liên tục qua lúc rút link mất rất ít gói.

## Lab 7: SR-TE

**Yêu cầu:** traffic của VRF B từ PE1 đi qua P2 bằng policy gắn color; VRF A giữ đường IGP.

**Đạt khi:** traceroute VRF B đi P2, VRF A theo IGP.

## Lab 8: QoS Trong Lõi

**Yêu cầu:** CE đánh dấu ICMP IPP2, SSH IPP4. Lõi cho EXP4 vào LLQ 10 Mbps, EXP2 bị police 256 kbps, PE giữ hợp đồng 100 Mbps.

**Đạt khi:** counter của từng class tăng đúng loại traffic.

## Lab 9: Bảo Vệ Control Plane

**Yêu cầu:** trên PE chỉ cho phép BGP từ neighbor đã cấu hình, SSH từ một subnet quản trị, giới hạn ICMP.

**Đạt khi:** routing không rớt; ping flood bị drop trong `show policy-map control-plane`.

## Lab 10: Multicast Trong VPN

**Yêu cầu:** nguồn ở CE-A1, receiver ở CE-A2, mVPN default MDT bằng mLDP, RP của khách nằm ở CE-A1.

**Đạt khi:** receiver join nhóm 239.1.1.1 và ping multicast có trả lời.

## Đáp Án Gợi Ý

<details markdown="1">
<summary>Lab 1 và 2</summary>

```text
key chain ISIS-KEY
 key 1
  key-string <khoa>
router isis CORE
 net 49.0001.0100.0000.0001.00
 is-type level-2-only
 metric-style wide
 passive-interface Loopback0
 authentication mode md5 level-2
 authentication key-chain ISIS-KEY level-2
 mpls ldp sync
interface GigabitEthernet1
 ip router isis CORE
 isis network point-to-point
 mpls ip
!
mpls ldp router-id Loopback0 force
mpls ldp label
 allocate global host-routes
mpls ldp session protection
```

</details>

<details markdown="1">
<summary>Lab 3</summary>

SHARED export `65000:99`, import RT của A và B; A và B mỗi bên import thêm `65000:99`. Không import chéo giữa A và B. Địa chỉ trong ba VRF không được trùng.

</details>

<details markdown="1">
<summary>Lab 4 và 5</summary>

Hai site cùng AS cần `as-override` trên PE (hoặc `allowas-in` ở CE).

```text
router bgp 65000
 address-family ipv4 vrf A
  neighbor 10.1.101.2 remote-as 65001
  neighbor 10.1.101.2 activate
  neighbor 10.1.101.2 as-override
  neighbor 10.1.101.2 ttl-security hops 1
  neighbor 10.1.101.2 password <khoa>
  neighbor 10.1.101.2 maximum-prefix 100
```

Lab 5: PE quảng bá MED thấp trên link 1 (hoặc prepend trên link 2).

</details>

<details markdown="1">
<summary>Lab 6 và 7</summary>

Theo [SR-TE nâng cao](/writeups/ccnp/sr-te-nang-cao/): prefix SID cho mỗi loopback, `sr-label-preferred`, gỡ `mpls ip`; policy color 10 với segment list qua SID của P2 rồi PE2; gắn color lên route VRF B ở PE2.

</details>

<details markdown="1">
<summary>Lab 8, 9, 10</summary>

Lab 8: xem [QoS nâng cao](/writeups/ccnp/qos-nang-cao/). Lab 9: xem [bảo vệ control plane](/writeups/ccnp/bao-mat-control-plane/). Lab 10: xem [mVPN](/writeups/ccnp/mvpn/); nhớ `ip multicast-routing vrf A`, PIM trên interface VRF và loopback của PE.

</details>
