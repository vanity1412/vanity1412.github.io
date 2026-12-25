---
layout: page-toc
title: "CCNA v7: Tài liệu buổi 1-38"
permalink: /writeups/ccna-theory/ccna-v7-tai-lieu-hoan-chinh-buoi-1-38-bo-buoi-30/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Trang tra cứu nhanh: quên một lệnh thì tìm ở đây, cần hiểu thì bấm sang bài. Loạt bài không có buổi 30. Muốn học theo thứ tự, xem [bản sáu phần](/writeups/ccna-theory/ccna-v7-sach-hoc-hoan-chinh-6-phan/).

## Lệnh cơ bản

| Việc | Lệnh | Bài |
| --- | --- | --- |
| Vào chế độ cấu hình | `enable`, `configure terminal` | [2](/writeups/ccna-theory/buoi-2-cisco-ios/) |
| Lưu cấu hình | `copy running-config startup-config` | [2](/writeups/ccna-theory/buoi-2-cisco-ios/) |
| Xem cổng | `show ip interface brief` | [17](/writeups/ccna-theory/buoi-17-switching-basic-device-config/) |
| Bảng MAC, ARP | `show mac address-table`, `show ip arp` | [8](/writeups/ccna-theory/buoi-8-switch-mac-arp-ssh/) |

## Switching

| Việc | Lệnh | Bài |
| --- | --- | --- |
| VLAN | `show vlan brief` | [18](/writeups/ccna-theory/buoi-18-switching-vlan-trunk/) |
| Trunk | `show interfaces trunk` | [19](/writeups/ccna-theory/buoi-19-vlan-trunk-native-dtp/) |
| Router-on-a-stick | `encapsulation dot1q <vlan>` | [20](/writeups/ccna-theory/buoi-20-intervlan-routing/) |
| STP | `show spanning-tree` | [21](/writeups/ccna-theory/buoi-21-stp-spanning-tree-protocol/) |
| EtherChannel | `show etherchannel summary` | [22](/writeups/ccna-theory/buoi-22-stp-tuning-etherchannel/) |

## Dịch vụ và bảo mật

| Việc | Lệnh | Bài |
| --- | --- | --- |
| DHCP | `show ip dhcp binding`, `ip helper-address` | [23](/writeups/ccna-theory/buoi-23-dhcpv4-router-pool-relay/) |
| HSRP | `show standby brief` | [24](/writeups/ccna-theory/buoi-24-fhrp-hsrp-default-gateway-redundancy/) |
| Port security | `show port-security` | [27](/writeups/ccna-theory/buoi-27-layer2-attacks-port-security/) |
| DHCP snooping, DAI | `show ip dhcp snooping binding`, `show ip arp inspection` | [28](/writeups/ccna-theory/buoi-28-l2-mitigation-wireless-lan/) |

## Routing và biên mạng

| Việc | Lệnh | Bài |
| --- | --- | --- |
| Bảng định tuyến | `show ip route` | [31](/writeups/ccna-theory/buoi-31-routing-static-route-ipv4-ipv6/) |
| OSPF | `show ip ospf neighbor` | [33](/writeups/ccna-theory/buoi-33-single-area-ospf-dynamic-routing/) |
| ACL | `show access-lists` | [35](/writeups/ccna-theory/buoi-35-acl-access-control-list/) |
| NAT | `show ip nat translations` | [36](/writeups/ccna-theory/buoi-36-nat-ipv4-static-dynamic-pat/) |

## Con số hay quên

| Mục | Giá trị |
| --- | --- |
| AD: connected, static, OSPF, RIP | 0, 1, 110, 120 |
| STP cost: 10M, 100M, 1G, 10G | 100, 19, 4, 2 |
| STP priority mặc định | 32768 |
| HSRP priority mặc định | 100 |
| OSPF hello / dead trên Ethernet | 10 / 40 giây |
| ACL standard / extended | 1–99 / 100–199 |
| Port | SSH 22, Telnet 23, DNS 53, DHCP 67/68, HTTP 80, HTTPS 443 |
