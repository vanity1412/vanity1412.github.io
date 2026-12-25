---
title: "CCNP Service Provider: Lộ Trình Và Lý Thuyết"
date: 2026-12-25 00:10:00 +0700
categories: [CCNP, Service Provider]
tags: [ccnp, service-provider, is-is, ospf, bgp, mpls, l3vpn, multicast, segment-routing, evpn, qos, automation, junos]
description: "Bộ ghi chú học CCNP hướng Service Provider: IS-IS, OSPF, BGP, MPLS, L3VPN, multicast, Segment Routing, EVPN, QoS, automation và Junos, kèm tài nguyên và bài tập."
pin: true
---

## Overview

Phần tiếp theo sau [CCNA](/writeups/ccna-theory/). Mỗi chủ đề có lý thuyết cốt lõi, lệnh chính, lỗi thường gặp, tài nguyên và bài tự soạn kèm đáp án. Đây là ghi chú tổng hợp từ tài liệu công khai, có dẫn nguồn. Config và lệnh **mình chưa chạy trên thiết bị**, và chưa có ảnh lab.

**Bắt đầu ở đây:** [Lộ trình học và dựng lab](/writeups/ccnp/lo-trinh/)

## Chủ Đề

Đi theo số thứ tự, vì mỗi tầng dựa trên tầng trước.

| # | Chủ đề | Nội dung chính |
| --- | --- | --- |
| 1 | [IS-IS](/writeups/ccnp/isis/) | Link-state chạy trên Layer 2: NET, level, DIS, metric |
| 2 | [OSPF và EIGRP](/writeups/ccnp/ospf-eigrp/) | State, LSA, điều kiện feasible successor |
| 3 | [BGP](/writeups/ccnp/bgp/) | Thứ tự chọn best path, route reflector, RPKI |
| 4 | [MPLS và LDP](/writeups/ccnp/mpls/) | Push, swap, pop, PHP, LDP-IGP sync |
| 5 | [MPLS Traffic Engineering](/writeups/ccnp/mpls-te/) | RSVP-TE, CSPF, Fast Reroute |
| 6 | [L3VPN](/writeups/ccnp/l3vpn/) | RD, RT, hai lớp label, Inter-AS |
| 7 | [EVPN và L2VPN](/writeups/ccnp/evpn-l2vpn/) | VPWS, VPLS, EVPN route type, Carrier Ethernet |
| 8 | [Multicast và PIM](/writeups/ccnp/multicast/) | RPF, PIM sparse mode, SSM, RP |
| 9 | [mVPN](/writeups/ccnp/mvpn/) | Chở multicast của khách qua core |
| 10 | [Segment Routing và SRv6](/writeups/ccnp/segment-routing/) | SID, TI-LFA, SR-TE, Flex-Algo, SRv6 |
| 11 | [QoS và High Availability](/writeups/ccnp/qos-ha/) | Shaping, hàng đợi, BFD, GR, NSR |
| 12 | [Network Automation](/writeups/ccnp/automation/) | YANG, NETCONF, telemetry, NSO |
| 13 | [Junos cho người quen Cisco](/writeups/ccnp/junos/) | Commit, policy, filter, dựng PE |
| 14 | [Chuyển đổi sang IPv6](/writeups/ccnp/ipv6-chuyen-doi/) | Tunnel, 6PE, NAT64, MAP-T |

## Phần Enterprise (ENCOR, ENARSI)

- [Kiến trúc: SD-WAN, SD-Access, LISP, VXLAN](/writeups/ccnp/ent-kien-truc/)
- [EIGRP đầy đủ](/writeups/ccnp/eigrp/) và [lab EIGRP](/writeups/ccnp/eigrp-lab/)
- [Lab OSPF](/writeups/ccnp/ospf-lab/)
- [Redistribution, AD, PBR, IP SLA](/writeups/ccnp/redistribution-path-control/) và [lab](/writeups/ccnp/redistribution-lab/)
- [Lab BGP](/writeups/ccnp/bgp-lab/)
- [Lab chi nhánh và IPv6](/writeups/ccnp/branch-ipv6-lab/)
- [Redistribution, PBR, DMVPN](/writeups/ccnp/ent-routing-vpn/)
- [Switching, giám sát, bảo mật hạ tầng](/writeups/ccnp/ent-van-hanh-bao-mat/)

## Lab Và Ôn Tập

- [Lab MPLS L3VPN](/writeups/ccnp/lab-mpls-l3vpn/): hai khách hàng trùng địa chỉ, xem hai lớp label trong capture
- [Câu hỏi ôn MPLS và L3VPN](/writeups/ccnp/on-tap-mpls/)

## Thi Và Tài Liệu

- [Thông tin thi CCNP SP và Enterprise, khóa học, nguồn tiếng Việt](/writeups/ccnp/thi-va-tai-lieu/)
