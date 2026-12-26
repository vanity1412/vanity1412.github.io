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
| 15 | [Bảo mật BGP](/writeups/ccnp/bgp-bao-mat/) | TTL security, max-prefix, RPKI, RTBH, Flowspec |
| 16 | [Carrier Ethernet](/writeups/ccnp/carrier-ethernet/) | EVC, service instance, CFM, REP, G.8032 |
| 17 | [Bảo vệ control plane](/writeups/ccnp/bao-mat-control-plane/) | CoPP, LPTS, uRPF, iACL |
| 18 | [Truyền dẫn và truy nhập](/writeups/ccnp/truyen-dan-truy-nhap/) | SDH, DWDM, OTN, xPON, RAN 4G/5G, NFV |
| 19 | [Routing policy](/writeups/ccnp/routing-policy/) | Prefix list, regex, community, route map, RPL |
| 20 | [Hội tụ nhanh](/writeups/ccnp/hoi-tu-nhanh/) | BFD, LFA, BGP PIC, NSF, NSR |
| 21 | [LDP nâng cao và MPLS OAM](/writeups/ccnp/ldp-nang-cao/) | IGP sync, session protection, LSP ping |
| 22 | [SR-TE nâng cao](/writeups/ccnp/sr-te-nang-cao/) | Chuyển từ LDP, TI-LFA, ODN, PCE |
| 23 | [L3VPN nâng cao](/writeups/ccnp/l3vpn-nang-cao/) | Extranet, Inter-AS, CSC, Unified MPLS |
| 24 | [Multicast nâng cao](/writeups/ccnp/multicast-nang-cao/) | RP, BiDir, SSM, MSDP |
| 25 | [QoS nâng cao](/writeups/ccnp/qos-nang-cao/) | MQC, LLQ, shaping, MPLS QoS, DS-TE, CBTS |
| 26 | [Xử lý sự cố định tuyến](/writeups/ccnp/xu-ly-su-co-dinh-tuyen/) | State OSPF, IS-IS, multipath, dampening |
| 27 | [Giám sát mạng](/writeups/ccnp/giam-sat-mang/) | SNMP, NetFlow, NETCONF, RESTCONF, telemetry |
| 28 | [MPLS-TE nâng cao](/writeups/ccnp/mpls-te-nang-cao/) | TED, RSVP, CSPF, autoroute, FRR |
| 29 | [EVPN nâng cao](/writeups/ccnp/evpn-nang-cao/) | Multihoming, DF, mass withdraw, IRB |

## Phần Enterprise (ENCOR, ENARSI)

- [Kiến trúc: SD-WAN, SD-Access, LISP, VXLAN](/writeups/ccnp/ent-kien-truc/)
- [Layer 2: trunk, EtherChannel, RSTP, MST](/writeups/ccnp/ent-layer2/)
- [CEF, TCAM, StackWise, vPC, bảo mật IPv6](/writeups/ccnp/ent-chuyen-mach/)
- [Phương pháp xử lý sự cố (TSHOOT, ENARSI)](/writeups/ccnp/ent-xu-ly-su-co/)
- [FHRP, NAT, tunnel IPsec, AAA, CoPP](/writeups/ccnp/ent-dich-vu-bao-mat/)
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
- [Mười lab thử thách SP](/writeups/ccnp/lab-thu-thach-sp/): một topology chung, có tiêu chí đạt và đáp án
- [Thư viện lab và repo trên GitHub](/writeups/ccnp/thu-vien-lab/)
- [Blog và tài liệu đọc thêm](/writeups/ccnp/nguon-doc/)
- [Bộ bài tập SP đủ dạng](/writeups/ccnp/bai-tap-sp/): trắc nghiệm, ghép cặp, đọc output, viết cấu hình
- [Bộ bài tập Enterprise đủ dạng](/writeups/ccnp/bai-tap-enterprise/)

## Thi Và Tài Liệu

- [Thông tin thi CCNP SP và Enterprise, khóa học, nguồn tiếng Việt](/writeups/ccnp/thi-va-tai-lieu/)
