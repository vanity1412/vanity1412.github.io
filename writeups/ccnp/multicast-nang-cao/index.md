---
layout: page-toc
title: "CCNP - Multicast Nâng Cao: RP, Assert, BiDir, SSM, MSDP"
permalink: /writeups/ccnp/multicast-nang-cao/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Học [Multicast và PIM](/writeups/ccnp/multicast/) trước.

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

PIM sparse mode cần một điểm hẹn (RP). Phần lớn sự cố: router không biết RP, các router biết **RP khác nhau**, hoặc kiểm tra RPF thất bại.

## 1. Địa Chỉ IP Và MAC

[![Ánh xạ địa chỉ multicast sang MAC](/assets/img/diagrams/mc-mac-map.svg)](/assets/img/diagrams/mc-mac-map.svg)

MAC multicast IPv4 = `01:00:5E` + 23 bit cuối của địa chỉ nhóm. Nhóm có 28 bit biến đổi nên **32 địa chỉ IP dùng chung một MAC**: `224.1.1.1`, `225.1.1.1`, `224.129.1.1` đều ra `01:00:5E:01:01:01`.

| Dải | Dùng cho |
| --- | --- |
| 224.0.0.0/24 | Link local: .5 OSPF, .13 PIM, .22 IGMPv3 |
| 232.0.0.0/8 | SSM |
| 233.0.0.0/8 | GLOP |
| 239.0.0.0/8 | Nội bộ |

## 2. IGMP Và MLD

| Phiên bản | Điểm mới |
| --- | --- |
| IGMPv1 | Join; rời nhóm bằng cách im lặng |
| IGMPv2 | Leave, group-specific query, bầu querier (IP thấp nhất) |
| IGMPv3 | Chọn nguồn, cần cho SSM |
| MLDv1 / v2 | Bản IPv6 tương đương IGMPv2 / v3 |

**IGMP snooping** để switch chỉ gửi ra cổng có người nghe. Có snooping mà VLAN không có querier thì nhóm hết hạn.

## 3. DR Và Assert

- **DR** (priority cao nhất, rồi IP cao nhất) gửi Register thay cho nguồn và Join thay cho receiver.
- **Assert** xảy ra khi hai router cùng đẩy một luồng vào LAN. Thắng theo: AD thấp hơn, metric thấp hơn, IP cao hơn.

DR và assert winner có thể là hai router khác nhau.

## 4. Tìm RP

| Cách | Hoạt động | Điểm hay hỏi |
| --- | --- | --- |
| Static | Khai trên mọi router | `override` để thắng thông tin động |
| Auto-RP (Cisco) | C-RP báo tới 224.0.1.39, Mapping Agent phát ở 224.0.1.40 | Cần `ip pim autorp listener` hoặc sparse-dense |
| BSR (chuẩn) | C-RP gửi unicast tới BSR; BSR phát trong bản tin PIM | Lan từng hop, chịu RPF về BSR |

```text
ip pim bsr-candidate Loopback0 32 100
ip pim rp-candidate Loopback0 group-list MCAST priority 10
```

**Priority C-RP thấp hơn thắng**; priority C-BSR **cao hơn** thắng. Chọn RP cho nhóm: dải khớp dài nhất, priority, rồi hash.

## 5. Anycast RP, Phantom RP, MSDP

[![Anycast RP đồng bộ nguồn bằng MSDP](/assets/img/diagrams/mc-anycast-msdp.svg)](/assets/img/diagrams/mc-anycast-msdp.svg)

**Anycast RP**: nhiều router cùng mang một địa chỉ RP; IGP đưa mỗi người tới RP gần nhất. Các RP báo nhau nguồn đang phát bằng **MSDP** (hoặc PIM Anycast RP, RFC 4610).

```text
ip msdp peer 10.0.0.2 connect-source Loopback1
ip msdp originator-id Loopback1
```

MSDP gửi **Source-Active** qua TCP 639, cũng dùng giữa hai AS, kèm **MBGP** để có đường RPF riêng cho multicast:

```text
router bgp 65000
 address-family ipv4 multicast
  neighbor 192.0.2.2 activate
  network 10.1.0.0 mask 255.255.0.0
```

SA được kiểm tra RPF để tránh loop; **mesh group** tắt việc phát lại giữa các peer full mesh.

**Phantom RP** (cho BiDir): hai router quảng bá cùng subnet chứa địa chỉ RP với **mask khác nhau**, mask dài hơn là chính.

## 6. BiDir Và SSM

| | PIM-SM | BiDir | SSM |
| --- | --- | --- | --- |
| RP | Cần | Cần (gốc logic) | Không |
| State | (*,G) và (S,G) | Chỉ (*,G) | Chỉ (S,G) |
| Register | Có | Không | Không |
| Hợp với | Đa dụng | Rất nhiều nguồn | Một nguồn nhiều người xem |

BiDir bầu **DF** trên mỗi link, là router duy nhất được đẩy traffic về phía RP.

```text
ip pim bidir-enable
ip pim rp-address 10.0.0.100 10 bidir
ip pim ssm default
interface GigabitEthernet1
 ip igmp version 3
```

## 7. Trên IOS XR

```text
multicast-routing
 address-family ipv4
  interface all enable
router pim
 address-family ipv4
  rp-address 10.0.0.100
```

XR tách hai việc mà IOS XE gộp trong `ip pim sparse-mode`:

| Stanza | Bật trên | Việc làm |
| --- | --- | --- |
| `multicast-routing` | Mọi interface có nguồn, receiver hoặc neighbor | Chuyển tiếp multicast, IGMP (mặc định v3) |
| `router pim` | Interface nối router PIM khác | Lập neighbor, dựng cây |

XR không có dense mode. Bật PIM là có sparse mode, SSM và BiDir.

| Muốn xem | IOS XE | IOS XR |
| --- | --- | --- |
| Bảng cây multicast | `show ip mroute` | `show mrib route`, `show pim topology` |
| Bảng chuyển tiếp | `show ip mfib` | `show mfib route` |
| Neighbor | `show ip pim neighbor` | `show pim neighbor` |
| RP | `show ip pim rp mapping` | `show pim rp mapping` |
| Nhóm đã join | `show ip igmp groups` | `show igmp groups` |

## 8. Phá Án

```text
show ip pim rp mapping
show ip mroute 239.1.1.1
show ip rpf 10.1.1.10
show ip igmp groups
show ip msdp sa-cache
```

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| `RPF nbr 0.0.0.0` | Không có đường về nguồn/RP qua interface chạy PIM (trừ nguồn nối trực tiếp) |
| OIL `Null` | Không ai join phía dưới |
| Chỉ có (*,G) | Chưa có traffic từ nguồn tới đây |
| Register liên tục | Register-Stop không về được, hoặc RP không dựng được (S,G) |

## Thêm: Dense Mode, SPT Switchover, IPv6, mVPN Profile

- **PIM dense mode** đẩy traffic ra mọi nơi rồi nhận **prune** từ nhánh không cần; trạng thái prune hết hạn thì đẩy lại. Join lại sớm bằng **graft**.
- **SPT switchover**: mặc định router phía receiver chuyển từ cây RP `(*,G)` sang cây nguồn `(S,G)` ngay khi nhận gói đầu. Giữ ở cây RP: `ip pim spt-threshold infinity`.
- **Register tunnel**: IOS tự tạo interface Tunnel để bọc gói Register gửi về RP, nên thấy Tunnel lạ trong `show ip interface brief` là bình thường.
- **IPv6 multicast**: dải `ff00::/8`, nibble thứ tư là scope (2 link, 5 site, e global); dùng MLD thay IGMP; không có MSDP, liên miền dùng **embedded RP** (địa chỉ RP nằm trong địa chỉ nhóm, `ff70::/12`) hoặc SSM.

| mVPN | Default MDT trong lõi | Báo hiệu multicast của khách |
| --- | --- | --- |
| Profile 0 | GRE, PIM trong lõi | PIM |
| Profile 1 | mLDP MP2MP, lõi không cần PIM | PIM |

## 9. Câu Hỏi Tự Kiểm Tra

1. `224.2.2.2` và `239.130.2.2` có chung MAC không?
2. Assert thắng theo tiêu chí nào đầu tiên?
3. Vì sao SSM không cần MSDP?

<details markdown="1">
<summary>Đáp án</summary>

1. Có: cùng 23 bit cuối, MAC `01:00:5E:02:02:02`.
2. AD thấp hơn về nguồn.
3. Receiver đã biết nguồn nên join thẳng.

</details>
