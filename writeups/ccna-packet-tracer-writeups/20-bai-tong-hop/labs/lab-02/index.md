---
layout: page-toc
title: "CCNA 20.02 - 17.8.2 Packet Tracer - Skills Integration Challenge"
permalink: /writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-02/
toc: true
---

[← Quay lại danh sách Bài Tổng Hợp](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 17.8.2 Skills Integration Challenge | Cisco Packet Tracer 9.0 | 115/128, chưa đặt mật khẩu |

> Tự chia `192.168.0.0/24` cho ba phòng ban, cấu hình router, ba switch và ba PC chạy cả IPv4 lẫn IPv6.

## 1. Sơ Đồ

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/labs/lab-02/topology.png)

## 2. Chia Subnet

Chia từ mạng lớn nhất xuống:

| Mạng | Cần | Subnet | Gateway | Switch | PC |
| --- | --- | --- | --- | --- | --- |
| Staff | 100 host | `192.168.0.0/25` | `.1` | `.2` | `.10` |
| Sales | 50 host | `192.168.0.128/26` | `.129` | `.130` | `.140` |
| IT | 25 host | `192.168.0.192/27` | `.193` | `.194` | `.200` |
| Guest (sau này) | 25 host | `192.168.0.224/27` | | | |

Staff ở `g0/0`, Sales ở `g0/1`, IT ở `g0/2`. PC dùng DNS `64.100.0.2`.

## 3. Cấu Hình R1

```text
hostname R1
no ip domain-lookup
security passwords min-length 10
service password-encryption
banner motd #Chi nguoi duoc phep moi truy cap#
ipv6 unicast-routing
interface g0/0
 ip address 192.168.0.1 255.255.255.128
 ipv6 address 2001:db8:acad::1/64
 ipv6 address fe80::1 link-local
 no shutdown
! g0/1 và g0/2 tương tự
interface s0/0/1
 ipv6 address 2001:db8:2::1/64
 ipv6 address fe80::1 link-local
ip domain-name CCNA-lab.com
crypto key generate rsa
! trả lời 1024
line console 0
 exec-timeout 5 0
line vty 0 4
 exec-timeout 5 0
 transport input ssh
 login local
login block-for 180 attempts 4 within 120
```

Switch cần `hostname`, `interface vlan 1`, `ip default-gateway`, `no ip domain-lookup`, `exec-timeout` và `service password-encryption`.

## 4. Kiểm Tra

![IPv4 trên R1](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/labs/lab-02/r1-brief.png)

![IPv6 trên R1](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/labs/lab-02/r1-v6-brief.png)

![Staff ping Web server](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/labs/lab-02/staff-ping.png)

![IT ping Sales](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/labs/lab-02/it-ping.png)

![Web IPv4](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/labs/lab-02/staff-web.png)

![Web IPv6](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/labs/lab-02/staff-web6.png)

## 5. Phần Cần Làm Tay

Thay `<mật-khẩu>` bằng giá trị trong đề:

```text
enable secret <mật-khẩu>
line console 0
 password <mật-khẩu>
 login
username Admin1 privilege 15 secret <mật-khẩu>
```

Hai lệnh đầu làm trên cả R1 và ba switch, lệnh `username` chỉ trên R1. Trên ba PC, mở Desktop > IP Configuration và nhập IPv6 link-local `FE80::2`, gateway `FE80::1`. Công cụ mình dùng không đặt được link-local, còn gateway đặt rồi vẫn bị chấm sai ở ít nhất một PC.

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/labs/lab-02/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-01/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 1</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-03/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 3 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 3 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-01/">Lab 1: 1.6.1 Packet Tracer - Implement a Small Network</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 2: 17.8.2 Packet Tracer - Skills Integration Challenge (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-03/">Lab 3: BaiTap_Cuoi_KyLop37 (1)</a></li>
    </ul>
  </details>
</div>
