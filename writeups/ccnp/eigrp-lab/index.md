---
layout: page-toc
title: "CCNP - Lab EIGRP: Cấu Hình, Variance, Summary, Xác Thực, Stub"
permalink: /writeups/ccnp/eigrp-lab/
toc: true
---

Bài lab tự soạn, đi theo các chủ đề của loạt lab ROUTE nhưng dùng sơ đồ và địa chỉ riêng. **Chưa chạy trên thiết bị**, nên chưa có ảnh và output. Dựng được trên CML, EVE-NG hoặc GNS3. Lý thuyết: [EIGRP](/writeups/ccnp/eigrp/).

## Sơ Đồ

```text
            10.0.12.0/30
   R1 ---------------------- R2 --- Lo: 172.16.0-3.0/24
     \                       /
      \ 10.0.13.0/30        / 10.0.23.0/30
       \                   /
        ------- R3 --------
                 |
              Lo: 192.168.3.0/24
```

R1 có `Loopback0 1.1.1.1/32`, R2 `2.2.2.2/32`, R3 `3.3.3.3/32`.

## Phần 1: EIGRP Cơ Bản

```text
! R1
interface GigabitEthernet0/0
 ip address 10.0.12.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 ip address 10.0.13.1 255.255.255.252
 no shutdown
router eigrp 100
 eigrp router-id 1.1.1.1
 network 10.0.0.0
 network 1.1.1.1 0.0.0.0
 no auto-summary
```

R2 và R3 làm tương tự; R2 thêm bốn loopback `172.16.0.1` đến `172.16.3.1` và `network 172.16.0.0`.

Kiểm tra: `show ip eigrp neighbors` phải thấy hai neighbor trên mỗi router; R1 ping được `172.16.3.1`.

## Phần 2: Feasible Successor Và Variance

1. Trên R1, `show ip eigrp topology 3.3.3.3/32`. Ghi FD và RD của từng đường.
2. Tăng delay link trực tiếp: `interface g0/1`, `delay 100`. Xem best path có chuyển qua R2 không.
3. Tìm đường còn lại có đạt `RD < FD` không.
4. Nếu đạt, bật `variance` đủ lớn và xác nhận `show ip route 3.3.3.3` có hai đường.

Câu hỏi: tính tay metric của hai đường rồi so với output.

## Phần 3: Summarization

```text
! R2, trên cả hai cổng nối R1 và R3
ip summary-address eigrp 100 172.16.0.0 255.255.252.0
```

Đạt khi R1 chỉ thấy `172.16.0.0/22`, còn R2 có route `/22` về Null0. Tắt một loopback: R1 có nhận Query không? Dùng `debug eigrp packets query reply`.

## Phần 4: Xác Thực

Cấu hình key chain trên cả ba router, áp MD5 lên từng cổng. Thử đặt sai chuỗi ở R3: neighbor nào rớt, log báo gì? Sửa lại.

## Phần 5: Stub

Trên R3: `eigrp stub connected summary`. Trên R1 dùng `show ip eigrp neighbors detail` để thấy R3 là stub. Sau đó ngắt link R1–R2: R1 còn tới được `172.16.0.0/22` qua R3 không? Giải thích vì sao stub không làm trung chuyển.

## Phần 6: Tự Phá Rồi Sửa

Nhờ người khác (hoặc làm rồi để hôm sau) cài một trong các lỗi, tìm bằng lệnh `show`:

| Lỗi cài vào | Lệnh chỉ ra |
| --- | --- |
| R2 đổi sang AS 101 | `show ip protocols` |
| `passive-interface` nhầm cổng | `show ip eigrp interfaces` |
| `metric weights` khác nhau | log `K-value mismatch` |
| Sai key ID | `debug eigrp packets` |
| distribute-list lọc `3.3.3.3` | `show ip protocols`, `show ip prefix-list` |

## Tiêu Chí Hoàn Thành

- Ping full giữa mọi loopback.
- Giải thích được vì sao mỗi đường là hoặc không là feasible successor.
- Bảng route R1 gọn nhờ summary.
- Sửa được cả năm lỗi mà không xem cấu hình đáp án.
