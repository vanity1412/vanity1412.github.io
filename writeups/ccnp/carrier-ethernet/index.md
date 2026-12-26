---
layout: page-toc
title: "CCNP - Carrier Ethernet: EVC, Service Instance, OAM Và Bảo Vệ Vòng Ring"
permalink: /writeups/ccnp/carrier-ethernet/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Liên quan: [EVPN và L2VPN](/writeups/ccnp/evpn-l2vpn/).

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

Khách thuê nhà mạng một "sợi dây Ethernet" giữa các văn phòng. Họ cắm vào và thấy như cùng một switch hoặc một cáp nối thẳng. Bên trong, nhà mạng phải làm ba việc: **tách khách này với khách kia**, **biết dịch vụ hỏng trước khi khách gọi**, và **tự chuyển đường khi đứt cáp**.

## 1. Từ Vựng Của MEF

[![Mô hình UNI, EVC và NNI của Carrier Ethernet](/assets/img/diagrams/ce-mef.svg)](/assets/img/diagrams/ce-mef.svg)

[![E-Line, E-LAN và E-Tree](/assets/img/diagrams/ce-dich-vu.svg)](/assets/img/diagrams/ce-dich-vu.svg)

| Từ | Nghĩa |
| --- | --- |
| CE | Thiết bị của khách |
| UNI | Cổng bàn giao giữa khách và nhà mạng |
| NNI | Cổng nối giữa các thiết bị hoặc nhà mạng |
| EVC | Một kết nối Ethernet ảo nối các UNI |

| Dịch vụ | Hình dạng | Công nghệ hay dùng |
| --- | --- | --- |
| E-Line | Điểm - điểm | Pseudowire, EVPN VPWS |
| E-LAN | Nhiều điểm, ai cũng nói với ai | VPLS, EVPN |
| E-Tree | Root nói với mọi leaf, leaf không nói với nhau | VPLS/EVPN có đánh dấu leaf |
| E-Access | Nhà mạng bán đoạn cuối cho nhà mạng khác | EVC tới một ENNI |

Mỗi loại có hai biến thể: **port-based** (cả cổng là một dịch vụ, gọi là Private) và **VLAN-based** (chia cổng theo VLAN cho nhiều dịch vụ, gọi là Virtual Private).

## 2. Service Instance (EFP) Trên IOS XE

Trên router nhà mạng, subinterface là quá cứng. **Service instance** khớp frame theo tag rồi quyết định xử lý, và VLAN chỉ có ý nghĩa trên cổng đó.

```text
interface GigabitEthernet1
 service instance 100 ethernet
  encapsulation dot1q 100
  rewrite ingress tag pop 1 symmetric
  bridge-domain 100
 !
 service instance 200 ethernet
  encapsulation dot1q 200 second-dot1q 10-20
  xconnect 10.0.0.2 200 encapsulation mpls
!
interface BDI100
 ip address 10.100.0.1 255.255.255.0
```

- `encapsulation` là **điều kiện khớp**, không phải lệnh gắn tag. `untagged`, `default` và `any` dùng cho các trường hợp còn lại.
- `rewrite ingress tag pop 1 symmetric`: bóc tag ngoài khi vào, gắn lại khi ra.
- `bridge-domain` gom các EFP vào một miền L2; `BDI` là interface L3 của miền đó, giống SVI.

Trên IOS XR khái niệm tương đương là **l2transport subinterface** đưa vào **bridge group / bridge domain**.

## 3. QinQ Và PBB

[![So sánh frame 802.1Q, QinQ và PBB](/assets/img/diagrams/ce-qinq-pbb.svg)](/assets/img/diagrams/ce-qinq-pbb.svg)

Một trunk chỉ có 4094 VLAN, mà khách nào cũng muốn dùng VLAN của riêng họ.

- **802.1ad (QinQ)**: nhà mạng chèn thêm **S-tag** bên ngoài **C-tag** của khách (TPID `0x88a8`, thiết bị cũ dùng `0x8100`). Khách giữ nguyên VLAN. Nhược điểm: switch lõi vẫn phải học MAC của mọi khách.
- **802.1ah (PBB, MAC-in-MAC)**: bọc cả frame của khách trong một frame mới với MAC của thiết bị biên nhà mạng và mã dịch vụ **I-SID 24 bit**. Lõi chỉ học MAC của thiết bị biên.

MTU phải tăng theo số tag, nếu không gói lớn bị rớt âm thầm còn ping nhỏ vẫn chạy.

## 4. OAM: Biết Hỏng Trước Khi Khách Gọi

Ba công cụ nằm ở ba phạm vi khác nhau.

| Chuẩn | Phạm vi | Trả lời câu hỏi |
| --- | --- | --- |
| IEEE 802.3ah | Một đoạn link | Sợi cáp này có lỗi không? |
| IEEE 802.1ag (CFM) | Cả dịch vụ, xuyên nhiều switch | Frame có đi từ đầu tới cuối không, đứt ở đâu? |
| ITU-T Y.1731 | Cả dịch vụ | Trễ, jitter, mất gói bao nhiêu? |

### 802.3ah: OAM trên một link

[![Discovery của 802.3ah trên một link](/assets/img/diagrams/ce-oam-discovery.svg)](/assets/img/diagrams/ce-oam-discovery.svg)

Chạy giữa PE và thiết bị ở nhà khách, chỉ trên link điểm - điểm full duplex. Phát hiện lỗi đầu xa, giám sát ngưỡng lỗi, và đặt đầu xa vào **loopback** để đo từ xa.

```text
interface GigabitEthernet1
 ethernet oam
 ethernet oam mode passive
```

Một đầu phải ở active; hai đầu cùng passive thì không bao giờ bắt đầu.

OAM của 802.3ah đi trong frame "slow protocol", cùng họ với LACP: MAC đích `0180.C200.0002`, EtherType `0x8809`, tối đa 10 frame mỗi giây. Frame này không được switch chuyển tiếp, nên chỉ nói chuyện được với đầu bên kia của đúng đoạn link đó.

Hai đầu trước hết làm **discovery**: mỗi bên gửi khả năng của mình, chờ đối phương xác nhận đã thấy, rồi phiên mới ổn định. Mặc định cổng ở mode active, gửi mỗi giây một bản tin, mất liên lạc 5 giây thì coi là hỏng.

| Tính năng | Dùng để |
| --- | --- |
| Link monitoring | Đếm frame lỗi; vượt ngưỡng thấp thì báo đầu kia, vượt ngưỡng cao có thể err-disable cổng |
| Remote failure indication | Báo lỗi cho đầu kia, gồm **dying gasp** khi thiết bị sắp tắt |
| Remote loopback | Bắt đầu kia phản lại frame để đo từ xa, khách mất dịch vụ trong lúc đo |

```text
interface GigabitEthernet1
 ethernet oam
 ethernet oam remote-loopback supported
 ethernet oam link-monitor high-threshold action error-disable-interface
 ethernet oam remote-failure dying-gasp action error-disable-interface
!
show ethernet oam summary
show ethernet oam status interface GigabitEthernet1
```

### CFM: ping và traceroute tầng 2

[![Các maintenance domain của CFM lồng nhau](/assets/img/diagrams/ce-cfm-level.svg)](/assets/img/diagrams/ce-cfm-level.svg)

- **MD (Maintenance Domain)** có level 0-7. Level cao bao rộng hơn: khách dùng 5-7, nhà cung cấp dịch vụ 3-4, đơn vị vận hành 0-2.
- **MEP** là điểm đầu cuối của một miền, chủ động gửi và trả lời. **MIP** ở giữa, chỉ trả lời.
- Ba loại bản tin: **CCM** (nhịp tim), **Loopback** (ping), **Linktrace** (traceroute).

```text
ethernet cfm ieee
ethernet cfm global
ethernet cfm domain PROVIDER level 4
 service CUST-A evc CUST-A
  continuity-check
```

```text
show ethernet cfm maintenance-points remote
ping ethernet mpid 2 domain PROVIDER service CUST-A
traceroute ethernet mpid 2 domain PROVIDER service CUST-A
```

Pseudowire báo up chỉ chứng minh control plane sống. CCM đi đúng con đường của dữ liệu khách, nên nó mới chứng minh data plane chạy.

### MEP hướng nào: Up hay Down

[![Down MEP ở CPE, Up MEP ở PE](/assets/img/diagrams/ce-mep-direction.svg)](/assets/img/diagrams/ce-mep-direction.svg)

Hướng của MEP nói frame CFM rời thiết bị bằng đường nào so với cổng được cấu hình.

| Loại | Frame CFM đi ra | Thường đặt ở |
| --- | --- | --- |
| Down MEP | Thẳng ra sợi cáp của chính cổng đó | CPE của khách, hướng vào mạng nhà cung cấp |
| Up MEP | Được switch nội bộ đẩy sang cổng khác rồi mới ra ngoài | UNI của PE, hướng vào lõi |

Một domain cho qua CCM có level **cao hơn** nó và chặn CCM có level **thấp hơn**. Vì vậy bản tin của khách (level cao) xuyên được mạng nhà cung cấp, còn bản tin nội bộ của nhà cung cấp không lọt ra phía khách.

Cấu hình MEP trên service instance:

```text
ethernet evc CUST-A
interface GigabitEthernet1
 service instance 10 ethernet CUST-A
  encapsulation dot1q 10
  cfm mep domain PROVIDER mpid 1
```

Hai MEP không thấy nhau thì kiểm tra lần lượt: cùng tên domain (phân biệt hoa thường), cùng level, cùng tên service, MPID khác nhau. CCM mặc định gửi mỗi 10 giây nên chờ đủ lâu trước khi kết luận.

## 5. Bảo Vệ Vòng Ring

[![Vòng ring G.8032 với RPL bị chặn](/assets/img/diagrams/ce-g8032.svg)](/assets/img/diagrams/ce-g8032.svg)

Cáp quang đô thị thường đi thành vòng. Vòng cần đúng một điểm chặn; đứt chỗ khác thì mở điểm đó ra. STP làm được nhưng hội tụ chậm và khó đoán.

| | REP (Cisco) | G.8032 ERPS (ITU-T) |
| --- | --- | --- |
| Điểm chặn | Bầu ra, có thể chỉ định bằng cổng primary edge | Chỉ định sẵn: **RPL owner** chặn **RPL** |
| Bản tin | LSL giữa hàng xóm, HFL lan nhanh | R-APS; phát hiện đứt thường nhờ CFM |
| Thời gian chuyển | Khoảng 50-250 ms | Mục tiêu dưới 50 ms |
| Chịu được | Một chỗ đứt trên mỗi segment | Một chỗ đứt trên mỗi ring |

```text
! REP, trên một cổng edge
interface GigabitEthernet0/1
 switchport mode trunk
 rep segment 1 edge primary
```

```text
show rep topology segment 1
show ethernet ring g8032 status
```

Khi link đã sửa, G.8032 ở chế độ **revertive** đợi hết bộ đếm Wait-To-Restore (mặc định 5 phút) rồi mới chặn lại RPL, để tránh chuyển qua chuyển lại khi cáp chập chờn.

## 6. Sửa Lỗi

| Triệu chứng | Nơi xem |
| --- | --- |
| Khách ping được gói nhỏ, gói lớn mất | MTU trên mọi đoạn, tính cả tag và label |
| Pseudowire down | `show mpls l2transport vc detail`: VC ID, MTU hai đầu, LSP tới loopback |
| Sai VLAN khách | `show ethernet service instance detail`: điều kiện encapsulation và rewrite |
| Ring bị loop | Cổng nào đó trong vòng không chạy giao thức ring |

## 7. Câu Hỏi Tự Kiểm Tra

1. `encapsulation dot1q 100` trong service instance làm gì?
2. PBB giải quyết vấn đề nào mà QinQ còn lại?
3. Khác nhau giữa MEP và MIP?
4. Trong G.8032, ai chặn cổng khi ring lành lặn?

<details markdown="1">
<summary>Đáp án</summary>

1. Khớp các frame có tag 100 để đưa vào EFP đó.
2. Lõi không phải học MAC của khách, và số dịch vụ lên tới khoảng 16 triệu.
3. MEP ở đầu cuối, chủ động sinh bản tin; MIP ở giữa, chỉ trả lời.
4. RPL owner chặn đầu RPL của nó.

</details>

## Nguồn Tham Khảo

IEEE 802.1ad, 802.1ah, 802.1ag, 802.3 (mục OAM); ITU-T G.8032, Y.1731; MEF 6. Đọc thêm: [CCNP-SP Study Guide, mục L2VPN & Ethernet](https://ccnp-sp.gitbook.io/studyguide/l2vpn-and-ethernet/carrier-ethernet).
