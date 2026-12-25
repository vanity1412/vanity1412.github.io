---
layout: page-toc
title: "CCNA 08 - Lý thuyết tổng hợp Inter-VLAN Routing và Layer 3 Switching"
permalink: /writeups/ccna-packet-tracer-writeups/08-inter-vlan-layer-3-switching/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab định tuyến giữa VLAN.

## 1. Ba Cách

| Cách | Mô tả |
| --- | --- |
| Mỗi VLAN một cổng router | Tốn cổng |
| Router-on-a-stick | Một cổng trunk, nhiều subinterface |
| Layer 3 switch | SVI cho từng VLAN, chuyển mạch bằng phần cứng |

## 2. Router-on-a-stick

```text
interface g0/0
 no shutdown
interface g0/0.10
 encapsulation dot1q 10
 ip address 172.17.10.1 255.255.255.0
```

Lệnh `encapsulation` phải đứng trước `ip address`. Cổng switch nối router đặt trunk.

## 3. Layer 3 Switch

```text
ip routing
interface vlan 10
 ip address 192.168.10.254 255.255.255.0
 no shutdown
interface g0/2
 no switchport
 ip address 209.165.200.225 255.255.255.252
```

SVI chỉ `up` khi VLAN tồn tại và có ít nhất một cổng đang lên thuộc VLAN đó.

## 4. Khi Không Thông

1. Gateway của PC đúng IP subinterface hoặc SVI chưa.
2. VLAN ID trong `encapsulation` khớp chưa.
3. Trunk có cho VLAN đó đi qua không.
4. Đã bật `ip routing` trên Layer 3 switch chưa.

## 5. Tham Khảo

- Đề bài Packet Tracer 4.x của Cisco Networking Academy.
