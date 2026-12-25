---
layout: page-toc
title: "CCNP - Lab BGP: eBGP, iBGP, Policy, Route Reflector"
permalink: /writeups/ccnp/bgp-lab/
toc: true
---

Bài lab tự soạn với sơ đồ và địa chỉ riêng. **Chưa chạy trên thiết bị**, nên chưa có ảnh và output. Lý thuyết: [BGP](/writeups/ccnp/bgp/).

## Sơ Đồ

```text
        AS 65100 (ISP1)                 AS 65200 (ISP2)
             I1                              I2
             |  203.0.113.0/30               |  198.51.100.0/30
             R1 ----------- R3 ------------- R2
                   AS 65000 (IGP: EIGRP hoặc OSPF)
```

## Phần 1: eBGP

```text
! R1
router bgp 65000
 neighbor 203.0.113.1 remote-as 65100
 network 192.0.2.0 mask 255.255.255.0
ip route 192.0.2.0 255.255.255.0 Null0
```

Vì sao `network` cần route khớp chính xác trong bảng?

## Phần 2: iBGP Và next-hop-self

Lập iBGP full mesh R1, R2, R3 giữa loopback (`update-source Loopback0`). Xem trên R3 route của ISP có `>` không, rồi thêm `next-hop-self`.

## Phần 3: Chính Sách

1. Ưu tiên ra ISP1 bằng **local preference** 200.
2. Lái chiều vào qua ISP1 bằng **AS_PATH prepend** ở phía ISP2.
3. Lọc để AS 65000 **không thành transit**: chỉ quảng bá route của mình.

```text
ip as-path access-list 1 permit ^$
router bgp 65000
 neighbor 203.0.113.1 filter-list 1 out
```

4. Ở I1 thử `neighbor ... remove-private-as` và xem AS_PATH đổi thế nào.

## Phần 4: Route Reflector Và Aggregate

Bỏ phiên R1–R2, cho R3 làm RR với hai client. Quảng bá thêm hai /25 rồi `aggregate-address ... summary-only`.

## Phần 5: Sự Cố

| Lỗi cài vào | Dấu hiệu |
| --- | --- |
| Sai remote-as | Log "peer in wrong AS" |
| Thiếu update-source | Phiên kẹt Active |
| Thiếu next-hop-self | Route không có `>` |
| Sai password | Log TCP MD5 |

## Tiêu Chí Hoàn Thành

Giải thích được vì sao mỗi prefix chọn đường đó theo thứ tự best path.
