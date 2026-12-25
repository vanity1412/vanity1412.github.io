---
layout: page-toc
title: "CCNA 16.03 - 11.6.1 Packet Tracer - Switch Security Configuration"
permalink: /writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/lab-03/
toc: true
---

[← Quay lại danh sách Bảo Mật Thiết Bị Và Switch](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 11.6.1 Switch Security Configuration | Cisco Packet Tracer 9.0 | 134/134 |

> Bài tổng hợp bảo mật lớp 2 trên hai access switch: trunk, cổng không dùng, port security, DHCP snooping, PortFast và BPDU Guard.

## 1. Mục Tiêu Bài Lab

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-03/topology.png)

| VLAN | Tên | Cổng trên SW-1 |
| --- | --- | --- |
| 10 | Admin | `f0/1`, `f0/2` |
| 20 | Sales | `f0/10` |
| 99 | Management | `f0/24` |
| 100 | Native | `g0/1`, `g0/2` |
| 999 | BlackHole | mọi cổng không dùng |

## 2. Trunk (Cả Hai Switch)

Nối `g0/2` của SW-1 với `g0/2` của SW-2 bằng cáp chéo.

```text
vlan 100
 name Native
interface range g0/1 - 2
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 100
```

## 3. SW-1

```text
vlan 999
 name BlackHole
interface range f0/3 - 9 , f0/11 - 23
 switchport access vlan 999
 shutdown
interface range f0/1 - 2 , f0/10 , f0/24
 switchport mode access
 switchport port-security
 switchport port-security maximum 4
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 spanning-tree portfast
 spanning-tree bpduguard enable
 ip dhcp snooping limit rate 5
interface f0/2
 switchport access vlan 10
interface f0/1
 switchport port-security mac-address <MAC của PC1>
interface range g0/1 - 2
 ip dhcp snooping trust
```

Lấy MAC của PC1 bằng `ipconfig /all`.

Ban đầu `f0/2` trên SW-1 đang là trunk. Phải đổi lại thành access VLAN 10 thì port security mới đúng yêu cầu.

## 4. SW-2

```text
ip dhcp snooping
ip dhcp snooping vlan 10,20,99
spanning-tree portfast default
```

## 5. Kiểm Tra

![show interfaces trunk](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-03/sw1-trunk.png)

`g0/2` chỉ forward VLAN 999 vì STP chặn đường dự phòng cho các VLAN còn lại.

![show vlan brief](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-03/sw1-vlan.png)

![show port-security](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-03/sw1-ps.png)

`show ip dhcp snooping` trên SW-2:

```text
Switch DHCP snooping is enabled
DHCP snooping is configured on following VLANs:
10,20,99
```

PC1 ping được PC2 cùng VLAN, PC3 ping được PC6. PC1 không ping được sang VLAN khác: `ipconfig` cho thấy PC1 đang để trống default gateway trong file lab, và phần đó không thuộc yêu cầu chấm.

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-03/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/lab-02/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 2</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/lab-06/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 6 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 4 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/lab-01/">Lab 1: 1.3.6 Packet Tracer - Configure SSH</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/lab-02/">Lab 2: 11.1.10 Packet Tracer - Implement Port Security</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 3: 11.6.1 Packet Tracer - Switch Security Configuration (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/lab-06/">Lab 6: 16.5.1 Packet Tracer - Secure Network Devices</a></li>
    </ul>
  </details>
</div>
