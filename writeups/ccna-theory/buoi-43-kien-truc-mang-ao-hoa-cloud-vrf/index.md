---
layout: page-toc
title: "Buổi 43: Kiến trúc mạng, ảo hóa, cloud và VRF"
permalink: /writeups/ccna-theory/buoi-43-kien-truc-mang-ao-hoa-cloud-vrf/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Bạn đã biết cấu hình từng con switch, router. Nhưng nếu ai đó đưa bạn một tòa nhà trống và hỏi "đặt bao nhiêu switch, nối thế nào?" thì sao? Buổi này lùi ra xa để nhìn cả bức tranh: mạng được **xếp hình** ra sao, và vì sao một máy chủ vật lý lại chứa được hai mươi máy chủ.

Học xong, bạn sẽ:

- Vẽ và giải thích được two-tier, three-tier, spine-leaf, SOHO.
- Phân biệt máy ảo với container, hypervisor type 1 với type 2.
- Hiểu IaaS, PaaS, SaaS khác nhau ở chỗ ai lo phần nào.
- Dùng VRF để tách một router thành nhiều router.

## Vì sao phải chia tầng?

[![Kiến trúc ba tầng access, distribution, core](/assets/img/diagrams/ccna43-three-tier.svg)](/assets/img/diagrams/ccna43-three-tier.svg)

[![Kiến trúc spine-leaf trong data center](/assets/img/diagrams/ccna43-spine-leaf.svg)](/assets/img/diagrams/ccna43-spine-leaf.svg)

Cứ hết cổng lại cắm thêm một switch vào switch gần nhất. Sau ba năm, bạn có một mớ mà không ai dám đụng vào. Chia tầng là cách giữ cho mạng **lớn lên mà không rối**.

| Tầng | Việc | Tính năng thường đặt ở đây |
| --- | --- | --- |
| Access | Cho người dùng cắm vào | VLAN, PoE, port security, PortFast |
| Distribution | Gom các switch access, định tuyến | Inter-VLAN routing, ACL, HSRP |
| Core | Nối các tòa nhà, thật nhanh | Càng ít tính năng càng tốt |

Giống giao thông: hẻm, đường quận, cao tốc. Không ai mở quán ăn giữa cao tốc, cũng như không ai đặt ACL dài hàng trăm dòng ở core.

### Three-tier và two-tier

```text
Three-tier                      Two-tier (collapsed core)

      CORE1 ═ CORE2                 CORE/DIST1 ═ CORE/DIST2
      /  \    /  \                    /    \     /    \
  DIST1═DIST2 DIST3═DIST4           ACC1  ACC2  ACC3  ACC4
   /  \        /  \
 ACC1 ACC2   ACC3 ACC4               (mỗi ACC nối cả hai switch trên)
```

**Two-tier** gộp core và distribution làm một, hợp với một tòa nhà. Khi có nhiều tòa nhà, nối từng cặp distribution với nhau sẽ tốn rất nhiều dây: 6 khối cần 15 mối nối. Thêm **core** ở giữa thì mỗi khối chỉ cần nối về core. Đó là lúc nên dùng **three-tier**.

### Spine-leaf cho data center

Trong văn phòng, dữ liệu chủ yếu đi **lên xuống**: từ máy người dùng ra Internet (north-south). Trong data center, máy chủ web hỏi máy chủ ứng dụng, máy chủ ứng dụng hỏi cơ sở dữ liệu. Dữ liệu chủ yếu đi **ngang** (east-west).

```text
   SPINE1      SPINE2
    / | \  \  /  / | \
 LEAF1   LEAF2   LEAF3      mỗi leaf nối với MỌI spine
   |       |       |
 server  server  server
```

Ba quy tắc:

- Mỗi leaf nối với mọi spine.
- Leaf **không** nối leaf, spine **không** nối spine.
- Server chỉ cắm vào leaf.

Kết quả: từ server này sang server ở leaf khác luôn đi đúng leaf → spine → leaf, độ trễ dễ đoán. Thiếu băng thông thì thêm spine, thiếu cổng thì thêm leaf. Các link này thường chạy Layer 3 và dùng đồng thời mọi đường (ECMP), nên không có cổng nào bị STP chặn bỏ phí.

### SOHO và WAN

**SOHO** (văn phòng nhỏ, nhà riêng): một thiết bị kiêm router, switch, AP, firewall và DHCP. Rẻ, dễ, và hỏng một cái là mất hết. Phần WAN xem ở [Buổi 37](/writeups/ccna-theory/buoi-37-nat-pat-wan-concepts/).

## Cắm gì vào cổng nào?

Đề CCNA v2.0 hỏi khá kỹ về cổng ở rìa mạng. Mỗi loại thiết bị cần một kiểu cổng khác nhau:

| Thiết bị | Cổng | Ghi chú |
| --- | --- | --- |
| PC, máy in | Access, PortFast, BPDU guard | |
| Điện thoại IP có PC cắm phía sau | Access VLAN + voice VLAN | Cần PoE |
| AP local mode | Access | Cần PoE, xem [Buổi 42](/writeups/ccna-theory/buoi-42-wifi-doanh-nghiep-wlc-ap/) |
| Máy chủ ảo hóa | **Trunk**, thường gộp LACP | Bên trong có nhiều máy ảo ở nhiều VLAN |
| Firewall, WLC | Trunk, thường gộp LACP hoặc `on` | Tùy thiết bị hỗ trợ gì |

```text
! Điện thoại và PC
interface g1/0/5
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 110
 spanning-tree portfast
 spanning-tree bpduguard enable

! Máy chủ ảo hóa, hai dây
interface range g1/0/21 - 22
 channel-group 1 mode active
interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 20,30
 spanning-tree portfast trunk
```

`portfast trunk` chỉ dùng khi đầu bên kia là máy chủ. Đặt nhầm lên cổng nối switch là mở đường cho loop.

**PoE** cấp điện qua chính sợi cáp mạng:

| Chuẩn | Switch cấp tối đa mỗi cổng | Ví dụ |
| --- | --- | --- |
| 802.3af (PoE) | 15,4 W | Điện thoại IP |
| 802.3at (PoE+) | 30 W | AP, camera xoay |
| 802.3bt | 60 W hoặc 90 W | AP cao cấp, màn hình |

Coi chừng **tổng công suất** của switch. 48 cổng không có nghĩa là đủ điện cho 48 thiết bị 30 W: chừng đó cần 1.440 W. Xem bằng `show power inline`.

## Ảo hóa

[![So sánh máy ảo và container](/assets/img/diagrams/ccna43-vm-container.svg)](/assets/img/diagrams/ccna43-vm-container.svg)

### Vấn đề ban đầu

Ngày trước, mỗi dịch vụ một máy chủ: một cho web, một cho mail, một cho file. Mỗi máy thường chỉ dùng một phần nhỏ sức mạnh, còn lại ngồi chơi mà vẫn ăn điện.

**Hypervisor** cho phép chia một máy thật thành nhiều **máy ảo (VM)**. Mỗi VM tưởng mình là một máy riêng, có CPU, RAM, card mạng và hệ điều hành riêng.

| | Type 1 (bare-metal) | Type 2 (hosted) |
| --- | --- | --- |
| Chạy trên | Thẳng phần cứng | Một hệ điều hành có sẵn |
| Dùng ở | Data center | Máy cá nhân để học, thử |
| Ví dụ | VMware ESXi, Microsoft Hyper-V | VirtualBox, VMware Workstation |

### Máy ảo và container

| | Máy ảo | Container |
| --- | --- | --- |
| Chứa | Cả hệ điều hành | Ứng dụng và thư viện |
| Nhân hệ điều hành | Riêng từng máy | **Dùng chung** với máy chủ |
| Dung lượng | Cỡ GB | Thường cỡ MB |
| Khởi động | Vài chục giây trở lên | Thường dưới vài giây |
| Cách ly | Mạnh hơn | Yếu hơn |

Máy ảo như các căn **nhà riêng**: mỗi nhà có móng, điện, nước riêng. Container như các **căn hộ** trong một chung cư: dùng chung móng và đường ống, xây nhanh và rẻ, nhưng móng có vấn đề thì cả tòa bị ảnh hưởng.

Hai thứ không loại trừ nhau. Rất nhiều nơi chạy container **bên trong** máy ảo.

### Mạng bên trong máy chủ

Hai VM trên cùng máy chủ, cùng VLAN, nói chuyện với nhau thế nào? Hypervisor có một **switch ảo**. Frame đi từ VM1 qua switch ảo tới VM2 và **không bao giờ ra tới switch vật lý**.

Hệ quả khi bắt lỗi: bạn bắt gói trên switch Cisco mà không thấy gì, dù hai VM đang trao đổi ầm ầm. Còn hai VM khác VLAN thì vẫn phải ra ngoài gặp gateway rồi quay lại, trừ khi có router ảo bên trong.

## Cloud

Cloud là thuê máy của người khác qua mạng, dùng bao nhiêu trả bấy nhiêu. Khác nhau ở chỗ **bạn tự lo phần nào**:

| Lớp | On-premises | IaaS | PaaS | SaaS |
| --- | --- | --- | --- | --- |
| Ứng dụng | Bạn | Bạn | Bạn | Nhà cung cấp |
| Môi trường chạy | Bạn | Bạn | Nhà cung cấp | Nhà cung cấp |
| Hệ điều hành | Bạn | Bạn | Nhà cung cấp | Nhà cung cấp |
| Phần cứng, điện, nhà | Bạn | Nhà cung cấp | Nhà cung cấp | Nhà cung cấp |
| Ví dụ | Phòng máy công ty | Amazon EC2 | Google App Engine | Gmail, Microsoft 365 |

Ví như ăn pizza: tự làm từ đầu (on-prem), mua đế bánh và bếp có sẵn (IaaS), gọi giao tận nhà (PaaS), ra tiệm ngồi ăn (SaaS). Càng về cuối càng nhàn, nhưng cũng càng ít quyền thay đổi.

Dù ở cột nào, **dữ liệu và tài khoản vẫn là trách nhiệm của bạn**. Nhà cung cấp không cứu được mật khẩu `123456`.

| Mô hình | Nghĩa |
| --- | --- |
| Public | Hạ tầng chung cho nhiều khách |
| Private | Riêng cho một tổ chức |
| Hybrid | Kết hợp, ví dụ dữ liệu nhạy cảm để tại chỗ |

Nối từ công ty lên cloud có hai cách chính: **VPN qua Internet** (rẻ, nhanh có, xem [Buổi 41](/writeups/ccna-theory/buoi-41-vpn-ipsec-bao-mat-nang-cao/)) hoặc **đường riêng** tới nhà cung cấp (đắt, ổn định).

## VRF: một router, nhiều bảng định tuyến

VLAN chia một switch thành nhiều switch. **VRF** làm điều tương tự với router: mỗi VRF có **bảng định tuyến riêng**, và mặc định không thấy nhau.

Tình huống: bạn quản lý mạng cho hai công ty trong một tòa nhà. Cả hai đều đang dùng `192.168.1.0/24` và không ai chịu đổi. Bình thường router không cho hai cổng trùng subnet. Với VRF thì được, vì chúng nằm ở hai bảng khác nhau.

```text
vrf definition CTY_A
 address-family ipv4
vrf definition CTY_B
 address-family ipv4
!
interface g0/0
 vrf forwarding CTY_A
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface g0/1
 vrf forwarding CTY_B
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

Gõ `vrf forwarding` **trước** `ip address`. Làm ngược lại, IOS sẽ xóa địa chỉ IP của cổng. Nếu bạn đang SSH qua chính cổng đó thì mất kết nối luôn.

Từ giờ, mọi lệnh phải nói rõ đang hỏi bảng nào:

```text
show ip route                  ! bảng chung: không thấy gì
show ip route vrf CTY_A
ping vrf CTY_A 192.168.1.10
```

Quên chữ `vrf` là lỗi hay gặp nhất: ping thất bại, bảng định tuyến trống, trong khi mạng hoàn toàn bình thường. Nhiều thiết bị cũng đặt cổng quản trị vào một VRF riêng (`Mgmt-vrf` hoặc `Mgmt-intf`), nên bạn sẽ gặp chuyện này ngay cả khi chưa từng tự cấu hình VRF.

## Thử thiết kế

Một công ty có một tòa nhà bốn tầng, mỗi tầng 40 người, cùng 8 AP cho cả tòa. Bạn chọn gì?

<details markdown="1">
<summary>Một đáp án hợp lý</summary>

- **Two-tier.** Một tòa nhà thì chưa cần core riêng.
- Mỗi tầng một switch access 48 cổng có PoE: 40 cổng người dùng, 2 cổng AP, còn 6 cổng dự phòng.
- Hai switch Layer 3 ở trên, chạy HSRP. Mỗi switch access nối cả hai chiếc này.
- VLAN riêng cho nhân viên, thoại, khách, quản trị.
- Nếu mỗi người có thêm máy in hoặc thiết bị riêng thì 48 cổng không đủ, phải tính hai switch mỗi tầng.

</details>

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Một vài VM mất mạng, VM khác bình thường | VLAN của chúng thiếu trên trunk tới máy chủ |
| Ping không được dù cổng `up/up` | Cổng nằm trong VRF mà quên `ping vrf` |
| Cổng bỗng mất IP | Vừa gõ `vrf forwarding` sau khi đặt IP |
| Điện thoại, AP không lên nguồn | Hết công suất PoE: `show power inline` |

## Kinh nghiệm thực tế

- Đừng chọn three-tier chỉ vì trông chuyên nghiệp. Mỗi tầng thêm vào là thêm thiết bị phải mua, vá và trực.
- Hai switch dự phòng cắm chung một ổ điện thì chưa phải dự phòng.
- Đặt tên VRF viết hoa, rõ nghĩa. Tên VRF phân biệt hoa thường, nên `cty_a` và `CTY_A` là hai VRF khác nhau.

## Tự kiểm tra

1. Trong spine-leaf, leaf có nối với leaf không?
2. VirtualBox là hypervisor type mấy?
3. Điểm khác nhau cốt lõi giữa VM và container?
4. Thuê máy ảo rồi tự cài hệ điều hành và ứng dụng là IaaS, PaaS hay SaaS?
5. Vì sao hai cổng cùng IP `192.168.1.1` lại được phép khi dùng VRF?

<details markdown="1">
<summary>Đáp án</summary>

1. Không.
2. Type 2.
3. VM có hệ điều hành riêng, container dùng chung nhân với máy chủ.
4. IaaS.
5. Mỗi cổng thuộc một bảng định tuyến riêng.

</details>

## Tham khảo

- [NIST SP 800-145: Định nghĩa cloud computing](https://csrc.nist.gov/pubs/sp/800/145/final)

[← Buổi 42](/writeups/ccna-theory/buoi-42-wifi-doanh-nghiep-wlc-ap/) · [Buổi 44: QoS và quản lý file IOS →](/writeups/ccna-theory/buoi-44-qos-quan-ly-file-ios/)
