---
layout: page-toc
title: "CCNP - EVPN Nâng Cao: Multihoming, DF, IRB"
permalink: /writeups/ccnp/evpn-nang-cao/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Học [EVPN và L2VPN](/writeups/ccnp/evpn-l2vpn/) trước.

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

VPLS học MAC bằng cách xả frame. EVPN báo MAC bằng BGP, và cho một khách cắm hai PE cùng chạy. Phần khó nằm ở câu: hai PE cùng cắm một khách thì **ai gửi**, **ai im**, và hỏng thì **rút thế nào cho nhanh**.

## 1. Ethernet Segment Và ESI

[![CE multihomed all-active vào hai PE cùng ESI](/assets/img/diagrams/evpn-adv-multihome.svg)](/assets/img/diagrams/evpn-adv-multihome.svg)

**ESI** dài 10 byte, gắn cho nhóm link cùng tới một thiết bị. Single-homed dùng ESI toàn 0. Hai PE cùng một segment phải cấu hình **cùng ESI**.

| Chế độ | Hai PE |
| --- | --- |
| All-active | Cùng chuyển traffic; CE thấy một port-channel |
| Single-active | Một PE chạy, một dự phòng |

```text
! IOS XR, cấu hình giống nhau trên PE1 và PE2
lacp system mac 1111.1111.1111
evpn
 interface Bundle-Ether1
  ethernet-segment
   identifier type 0 11.11.11.11.11.11.11.11.11
l2vpn
 xconnect group VPWS
  p2p CUST1
   interface Bundle-Ether1.100
   neighbor evpn evi 100 target 301 source 101
```

`lacp system mac` giống nhau để CE tưởng đang nói chuyện với một switch. Không cần link nối giữa hai PE như MLAG hay vPC.

## 2. Route Type Làm Gì Trong Multihoming

| Route | Vai trò |
| --- | --- |
| Type 4 (ES) | Các PE cùng ESI tìm ra nhau và bầu DF |
| Type 1 per ES | Báo chế độ, chở ESI label; rút một cái là **mass withdraw** |
| Type 1 per EVI | Cho **aliasing**: PE xa chia tải cả tới PE chưa quảng bá MAC đó |

Type 4 mang **ES-Import RT** suy ra từ ESI, nên chỉ PE cùng segment nhận.

## 3. DF Và Split Horizon

- **Designated Forwarder** là PE duy nhất đẩy BUM **từ lõi xuống** segment. Mặc định theo RFC 7432 (service carving): xếp các PE theo địa chỉ, đánh số từ 0, DF của VLAN V là PE số `V mod N`. Nhờ đó tải DF chia giữa các VLAN.
- **Split horizon**: CE gửi broadcast vào PE không phải DF, PE này gửi sang PE kia **kèm ESI label**. PE kia thấy label của chính segment đó thì không gửi ngược về CE.

## 4. Hỏng Link Thì Sao

PE1 mất link tới CE: rút **Type 4** và **Type 1 per ES**. PE ở xa bỏ PE1 cho mọi MAC trong segment đó cùng lúc, không cần rút hàng nghìn Type 2. PE2 bầu lại DF.

## 5. E-LAN

| Route | Chở gì |
| --- | --- |
| Type 2 | MAC (kèm IP nếu có) |
| Type 3 | "Tôi tham gia EVI này, hãy gửi BUM cho tôi" |

```text
! IOS XE
l2vpn evpn
 replication-type ingress
l2vpn evpn instance 1 vlan-based
bridge-domain 1
 member GigabitEthernet2 service-instance 1
 member evpn-instance 1
router bgp 65000
 address-family l2vpn evpn
  neighbor 10.0.0.100 activate
  neighbor 10.0.0.100 send-community both
```

**ARP suppression**: PE đã biết cặp MAC/IP từ Type 2 nên trả lời ARP tại chỗ. MAC di chuyển thì Type 2 mới có **sequence number** cao hơn thắng.

## 6. IRB: Định Tuyến Giữa Các VLAN

| | Asymmetric | Symmetric |
| --- | --- | --- |
| Định tuyến ở | PE vào, rồi bridge ở PE ra | Cả PE vào và PE ra |
| Đi trong lõi bằng | VNI/label của VLAN đích | VNI/label chung của VRF (L3) |
| Yêu cầu | Mọi leaf có mọi VLAN | Leaf chỉ cần VLAN của nó |

**Anycast gateway**: mọi leaf dùng cùng IP và MAC gateway, máy di chuyển không phải đổi gì. Route **Type 5** quảng bá prefix IP không gắn với MAC nào.

## 7. Kiểm Tra

```text
show bgp l2vpn evpn
show l2vpn evpn mac
show l2vpn evpn ethernet-segment
show evpn ethernet-segment detail
show l2route evpn mac all
```

| Triệu chứng | Nghi ngờ |
| --- | --- |
| CE nhận broadcast hai lần | Hai PE không cùng ESI nên cả hai tự coi là DF |
| Port-channel phía CE không lên | `lacp system mac` hai PE khác nhau |
| Không thấy route EVPN | Chưa activate address-family, thiếu `send-community` |

## 8. Câu Hỏi Tự Kiểm Tra

1. Hai PE, DF tính theo service carving, VLAN 101. PE nào là DF?
2. Mass withdraw dùng route nào?
3. Vì sao symmetric IRB mở rộng tốt hơn?

<details markdown="1">
<summary>Đáp án</summary>

1. 101 mod 2 = 1: PE có địa chỉ lớn hơn (số thứ tự 1).
2. Type 1 per Ethernet segment.
3. Leaf không phải mang mọi VLAN và MAC của mạng.

</details>

## Nguồn Tham Khảo

RFC 7432 (EVPN), RFC 8214 (EVPN VPWS), RFC 9135 (IRB), RFC 9136 (Type 5).
