---
layout: page-toc
title: "CCNP Enterprise - Kiến Trúc: SD-WAN, SD-Access, LISP, VXLAN"
permalink: /writeups/ccnp/ent-kien-truc/
toc: true
---

Phục vụ phần Architecture và Virtualization của đề ENCOR 350-401 v1.2. Đây là mức hiểu nguyên lý; lệnh **chưa được chạy trên thiết bị**.

## 1. Thiết Kế Campus

| Mô hình | Khi dùng |
| --- | --- |
| Two-tier (collapsed core) | Một tòa nhà, quy mô vừa |
| Three-tier (access, distribution, core) | Nhiều khối distribution cần một core nối lại |
| Spine-leaf, fabric | Cần đường đi đều nhau, mở rộng ngang |

Tính sẵn sàng đến từ đường dự phòng, gateway dự phòng (HSRP, VRRP), nhiều supervisor với **SSO** (chuyển supervisor giữ trạng thái lớp 2) kèm NSF cho định tuyến.

## 2. Catalyst SD-WAN

[![Bốn thành phần của Catalyst SD-WAN](/assets/img/diagrams/ent-sdwan.svg)](/assets/img/diagrams/ent-sdwan.svg)

| Thành phần | Tên cũ | Việc | Mặt phẳng |
| --- | --- | --- | --- |
| SD-WAN Manager | vManage | Giao diện, template, giám sát | Management |
| SD-WAN Controller | vSmart | Phát route và chính sách bằng **OMP** | Control |
| SD-WAN Validator | vBond | Xác thực thiết bị, giới thiệu các bên, hỗ trợ qua NAT | Orchestration |
| WAN Edge | vEdge, cEdge | Chuyển gói, dựng tunnel IPsec | Data |

- **TLOC** = địa chỉ hệ thống + màu (loại đường) + kiểu đóng gói. Nó chỉ ra đầu tunnel.
- **VPN 0** là transport, **VPN 512** là quản trị, các VPN khác cho người dùng.
- Application-aware routing đo loss, latency, jitter bằng BFD trong tunnel và chọn đường đạt SLA.

Lợi: cấu hình tập trung, dùng được nhiều loại đường WAN. Hạn chế: phụ thuộc hệ controller, license, và thêm một lớp phải học để gỡ lỗi.

## 3. SD-Access

Fabric cho campus, do Catalyst Center quản lý.

| Mặt phẳng | Công nghệ |
| --- | --- |
| Control | **LISP** |
| Data | **VXLAN** |
| Policy | **TrustSec** (SGT) |
| Underlay | IP định tuyến, thường là IS-IS |

| Vai trò | Việc |
| --- | --- |
| Control plane node | Giữ bảng "endpoint ở đâu" |
| Edge node | Nối người dùng, bọc VXLAN, anycast gateway |
| Border node | Nối fabric ra mạng ngoài |

**Virtual Network** (VRF) chia mảng lớn, **SGT** chia nhỏ trong cùng VN. Mạng truyền thống nối vào fabric qua border, thường bằng VRF-lite và BGP.

## 4. LISP

Tách địa chỉ thành **EID** (máy là ai) và **RLOC** (đang ở sau router nào).

| Thiết bị | Việc |
| --- | --- |
| ITR | Nhận gói từ site, hỏi RLOC, bọc gói |
| ETR | Mở bọc, đăng ký EID với Map Server |
| Map Server / Map Resolver | Nhận đăng ký / trả lời truy vấn |

Router chỉ hỏi khi cần (**pull**), thay vì được đẩy toàn bộ bảng như BGP.

## 5. VXLAN

[![Đóng gói VXLAN](/assets/img/diagrams/ent-vxlan.svg)](/assets/img/diagrams/ent-vxlan.svg)

Bọc frame lớp 2 trong UDP (cổng **4789**) để kéo VLAN qua mạng IP. **VNI** 24 bit cho khoảng 16 triệu segment, so với 4094 VLAN. Đầu bọc và mở là **VTEP**. Phần bọc thêm khoảng 50 byte, underlay cần tăng MTU.

Control plane có thể là flood-and-learn (multicast), LISP (SD-Access) hoặc BGP EVPN (data center, xem [EVPN](/writeups/ccnp/evpn-l2vpn/)).

## 6. Ảo Hóa Thiết Bị Và Đường Đi

- Hypervisor type 1 và 2, máy ảo, switch ảo: xem [CCNA Buổi 43](/writeups/ccna-theory/buoi-43-kien-truc-mang-ao-hoa-cloud-vrf/).
- **VRF** cho một router nhiều bảng định tuyến.
- **GRE** chở được multicast nhưng không mã hóa; **IPsec** mã hóa. Thường ghép GRE over IPsec.

```text
vrf definition CUST-A
 address-family ipv4
!
interface GigabitEthernet0/1
 vrf forwarding CUST-A
 ip address 10.1.1.1 255.255.255.0
```

## Tự Kiểm Tra

1. Thành phần nào của SD-WAN phát chính sách?
2. SD-Access dùng gì cho control plane và data plane?
3. EID và RLOC khác nhau thế nào?
4. Vì sao VXLAN cần MTU lớn hơn?

<details markdown="1">
<summary>Đáp án</summary>

1. SD-WAN Controller (vSmart) qua OMP.
2. LISP và VXLAN.
3. EID là định danh máy, RLOC là vị trí trên underlay.
4. Vì có thêm header Ethernet, IP, UDP, VXLAN bọc ngoài.

</details>
