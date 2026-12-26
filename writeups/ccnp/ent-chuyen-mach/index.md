---
layout: page-toc
title: "CCNP Enterprise - CEF, TCAM, StackWise, vPC, Bảo Mật IPv6 Layer 2"
permalink: /writeups/ccnp/ent-chuyen-mach/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Đi cùng [Layer 2](/writeups/ccnp/ent-layer2/).

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

Switch và router có hai phần: **bộ não** (control plane) lập bảng, và **tay chân** (data plane) chuyển gói theo bảng đã lập. Phần cứng chuyển gói nhanh vì không phải hỏi bộ não cho từng gói.

## 1. Cách Chuyển Gói

[![Control plane lập bảng, data plane chuyển gói](/assets/img/diagrams/sw-cef-planes.svg)](/assets/img/diagrams/sw-cef-planes.svg)

| Cách | Mỗi gói | Ghi chú |
| --- | --- | --- |
| Process switching | CPU tra bảng | Chậm |
| Fast switching | Gói đầu lên CPU, sau đó dùng cache | Cũ |
| CEF | Bảng dựng sẵn từ RIB và ARP | Mặc định |

CEF gồm **FIB** (bản sao tối ưu của bảng route) và **adjacency table** (header layer 2 viết sẵn).

| Bộ nhớ | Tra theo | Dùng cho |
| --- | --- | --- |
| CAM | Khớp chính xác (0/1) | Bảng MAC |
| TCAM | 0, 1 và "bất kỳ" | ACL, QoS, longest match |

TCAM có giới hạn; **SDM template** chia phần cho MAC, route, ACL.

```text
show ip cef 10.1.1.0/24 detail
show adjacency detail
show sdm prefer
```

Gói bị đẩy lên CPU (**punt**): TTL hết, có IP option, đích là chính thiết bị, adjacency chưa có (glean), hoặc TCAM đầy.

## 2. Gộp Thiết Bị Và Dự Phòng

[![Sơ đồ vPC](/assets/img/diagrams/sw-vpc.svg)](/assets/img/diagrams/sw-vpc.svg)

| Công nghệ | Control plane | Ghi chú |
| --- | --- | --- |
| StackWise | Một (active + standby) | Switch chồng bằng cáp stack |
| StackWise Virtual | Một | Hai switch phân phối thành một, thay cho VSS |
| vPC (Nexus) | **Hai** độc lập | Chỉ gộp ở layer 2 |

Trong stack, **priority cao nhất** (1-15) làm active, hòa thì MAC thấp nhất; bầu chọn không tự đổi khi thêm switch priority cao hơn.

```text
switch 1 priority 15
show switch
show redundancy
```

**SSO** giữ trạng thái ở standby để chuyển đổi không rớt cổng; thêm [NSF hoặc NSR](/writeups/ccnp/hoi-tu-nhanh/) để routing không rớt.

### vPC

| Thành phần | Vai trò |
| --- | --- |
| Peer-link | Đồng bộ MAC và chở traffic khi cần |
| Peer keepalive | Kiểm tra đối phương còn sống, đi đường riêng |
| vPC member port | Cổng gộp xuống thiết bị dưới |

```text
feature vpc
feature lacp
vpc domain 10
 peer-keepalive destination 192.168.0.2 source 192.168.0.1
interface port-channel1
 switchport mode trunk
 vpc peer-link
interface port-channel20
 switchport mode trunk
 vpc 20
```

| Hỏng | Kết quả |
| --- | --- |
| Peer-link đứt, keepalive còn | Switch secondary tắt các vPC port |
| Keepalive đứt, peer-link còn | Vẫn chạy bình thường |
| Cả hai đứt | Cả hai tự coi là primary (split brain) |

## 3. Bảo Mật Cổng Access Cho IPv6

| Tính năng | Chặn |
| --- | --- |
| RA Guard | Router Advertisement giả |
| DHCPv6 Guard | DHCPv6 server giả |
| IPv6 ND Inspection | Giả mạo neighbor (tương đương DAI) |
| IPv6 Source Guard | Giả địa chỉ nguồn |

```text
ipv6 nd raguard policy HOST
 device-role host
interface GigabitEthernet1/0/5
 ipv6 nd raguard attach-policy HOST
```

### Cấp Địa Chỉ IPv6

| Cờ trong RA | Máy trạm lấy |
| --- | --- |
| Mặc định | Địa chỉ bằng SLAAC |
| O | SLAAC, thêm DNS từ DHCPv6 (stateless) |
| M | Địa chỉ từ DHCPv6 (stateful) |

Default gateway luôn học từ RA, DHCPv6 không cấp.

## 4. Câu Hỏi Tự Kiểm Tra

1. Vì sao ACL chạy được ở tốc độ đường truyền?
2. Peer-link vPC đứt, switch nào tắt cổng?
3. Bật cờ M mà chặn mất RA thì máy có default gateway không?

<details markdown="1">
<summary>Đáp án</summary>

1. ACL được nạp vào TCAM, tra một lần trong phần cứng.
2. Secondary.
3. Không.

</details>
