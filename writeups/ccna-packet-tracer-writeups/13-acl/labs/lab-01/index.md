---
layout: page-toc
title: "CCNA 13.01 - 5.1.8 Packet Tracer - Configure Numbered Standard IPv4 ACLs"
permalink: /writeups/ccna-packet-tracer-writeups/13-acl/lab-01/
toc: true
---

[← Quay lại danh sách ACL](/writeups/ccna-packet-tracer-writeups/13-acl/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 5.1.8 Configure Numbered Standard IPv4 ACLs | Cisco Packet Tracer 9.0 | 100/100 |

> Ba router đã định tuyến thông nhau. Việc cần làm là chặn hai luồng bằng ACL standard đánh số, mỗi luồng đặt ở một router.

## 1. Mục Tiêu Bài Lab

- LAN `192.168.11.0/24` không được vào mạng WebServer `192.168.20.0/24`.
- LAN `192.168.10.0/24` không được vào LAN `192.168.30.0/24`.
- Mọi luồng khác vẫn đi được.

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-01/topology.png)

## 2. Chọn Chỗ Đặt ACL

ACL standard chỉ so địa chỉ nguồn, nên đặt gần đích: chính sách 1 trên R2, chính sách 2 trên R3, đều ở `g0/0` chiều `out`.

## 3. Cấu Hình

R2:

```text
access-list 1 deny 192.168.11.0 0.0.0.255
access-list 1 permit any
interface g0/0
 ip access-group 1 out
```

R3:

```text
access-list 1 deny 192.168.10.0 0.0.0.255
access-list 1 permit any
interface g0/0
 ip access-group 1 out
```

Thiếu `permit any` thì `deny` ngầm sẽ chặn luôn mọi mạng còn lại.

## 4. Kiểm Tra

| Từ | Đến | Kết quả |
| --- | --- | --- |
| PC1 | `192.168.11.10` | Thông |
| PC1 | WebServer `192.168.20.254` | Thông |
| PC2 | WebServer | Bị chặn |
| PC1 | PC3 `192.168.30.10` | Bị chặn |
| PC2 | PC3 | Thông |
| PC3 | WebServer | Thông |

PC2 đến WebServer:

![PC2 bị chặn](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-01/pc2-web-blocked.png)

PC1 đến PC3:

![PC1 bị chặn](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-01/pc1-pc3-blocked.png)

`Destination host unreachable` do router có ACL trả về, nên địa chỉ trong dòng `Reply from` cho biết gói bị chặn ở đâu.

Bộ đếm trên hai router:

![ACL trên R2](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-01/r2-acl.png)

![ACL trên R3](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-01/r3-acl.png)

## 5. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Chặn hết mọi thứ | Thiếu `permit any` | Thêm dòng `access-list 1 permit any` |
| Không chặn gì | Gắn sai chiều | Kiểm tra bằng `show ip interface g0/0` |
| LAN bị mất đường đến nhiều nơi | Đặt ACL standard gần nguồn | Chuyển ACL về gần đích |

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-01/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><span></span></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/13-acl/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-02/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 2 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 5 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><strong>→ Lab 1: 5.1.8 Packet Tracer - Configure Numbered Standard IPv4 ACLs (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-02/">Lab 2: 5.1.9 Packet Tracer - Configure Named Standard IPv4 ACLs</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-03/">Lab 3: 5.2.7 Packet Tracer - Configure and Modify Standard IPv4 ACLs</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-04/">Lab 4: 5.4.12 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 1</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-05/">Lab 5: 5.4.13 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 2</a></li>
    </ul>
  </details>
</div>
