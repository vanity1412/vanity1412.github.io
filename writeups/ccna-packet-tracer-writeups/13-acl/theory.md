---
layout: page-toc
title: "CCNA 13 - Lý thuyết tổng hợp ACL"
permalink: /writeups/ccna-packet-tracer-writeups/13-acl/theory/
toc: true
---

Những điều cần nắm trước khi làm các lab ACL (IPv4) trong track.

## 1. ACL Làm Gì

ACL là một danh sách dòng `permit` hoặc `deny` mà router so với từng gói tin. Router đọc từ trên xuống, **khớp dòng nào thì dừng ở dòng đó**. Không khớp dòng nào thì gói bị chặn bởi `deny` ngầm ở cuối.

Hai hệ quả hay quên:

- Dòng cụ thể phải đứng trước dòng rộng.
- ACL chỉ có `deny` thì chặn sạch. Cần ít nhất một dòng `permit`.

## 2. Standard Và Extended

| | Standard | Extended |
| --- | --- | --- |
| So theo | IP nguồn | Protocol, IP nguồn, IP đích, port |
| Số hiệu | 1-99, 1300-1999 | 100-199, 2000-2699 |
| Nên đặt | Gần **đích** | Gần **nguồn** |

Standard chỉ biết nguồn, đặt sát nguồn sẽ chặn luôn các đích khác. Extended biết rõ đích, đặt sát nguồn để gói bị bỏ sớm.

## 3. Wildcard Mask

Bit `0` là phải khớp, bit `1` là bỏ qua. Với một subnet, lấy `255.255.255.255` trừ subnet mask.

| Cách viết | Nghĩa |
| --- | --- |
| `host 192.168.1.10` | Đúng một địa chỉ (`0.0.0.0`) |
| `any` | Mọi địa chỉ (`255.255.255.255`) |
| `172.22.34.64 0.0.0.31` | Cả subnet `/27` |

## 4. Cấu Hình

Numbered standard:

```text
access-list 1 deny 192.168.11.0 0.0.0.255
access-list 1 permit any
interface g0/0
 ip access-group 1 out
```

Named extended:

```text
ip access-list extended HTTP_ONLY
 permit tcp 172.22.34.96 0.0.0.15 host 172.22.34.62 eq www
 permit icmp 172.22.34.96 0.0.0.15 host 172.22.34.62
interface g0/1
 ip access-group HTTP_ONLY in
```

`in` là lọc gói đi **vào** router qua cổng đó, `out` là gói đi **ra**. Mỗi cổng chỉ có một ACL IPv4 cho mỗi chiều.

ACL đặt chiều `out` không lọc gói do chính router tạo ra.

## 5. Sửa ACL Không Cần Xóa

Named ACL (và numbered khi sửa trong `ip access-list`) cho chèn theo số thứ tự:

```text
ip access-list standard BRANCH-OFFICE-POLICY
 30 permit 209.165.200.224 0.0.0.31
 no 20
```

## 6. Lệnh Kiểm Tra

| Lệnh | Cho biết |
| --- | --- |
| `show access-lists` | Nội dung và số gói khớp từng dòng |
| `show ip interface g0/0` | ACL nào đang gắn, chiều nào |
| `clear access-list counters` | Đưa bộ đếm về 0 |

## 7. Khi ACL Không Chạy Như Ý

1. Đúng router, đúng cổng, đúng chiều chưa.
2. Thứ tự dòng: có dòng rộng nào ăn mất gói không.
3. Có `permit` cho chiều trả về không. Gói reply cũng bị lọc.
4. Xem bộ đếm: dòng nào không tăng là gói không đi qua dòng đó.

## 8. Tham Khảo

- Đề bài Packet Tracer 5.1 – 5.4 của Cisco Networking Academy.
