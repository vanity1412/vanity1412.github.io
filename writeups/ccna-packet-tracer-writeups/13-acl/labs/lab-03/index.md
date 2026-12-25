---
layout: page-toc
title: "CCNA 13.03 - 5.2.7 Packet Tracer - Configure and Modify Standard IPv4 ACLs"
permalink: /writeups/ccna-packet-tracer-writeups/13-acl/lab-03/
toc: true
---

[← Quay lại danh sách ACL](/writeups/ccna-packet-tracer-writeups/13-acl/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 5.2.7 Configure and Modify Standard IPv4 ACLs | Cisco Packet Tracer 9.0 | 40/40 |

> Tạo một ACL đánh số trên R3, một ACL có tên trên R1, rồi sửa ACL thứ hai mà không xóa nó.

## 1. Mục Tiêu Bài Lab

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-03/topology.png)

- Hai LAN của Office 1 (`192.168.10.0/24`, `192.168.20.0/24`) được vào LAN của PC-C, còn lại bị chặn.
- Vào Office 1 chỉ cho PC-C `192.168.30.3` và LAN `192.168.40.0/24`, sau đó mở thêm dải server `209.165.200.224/27`.

Trước khi cấu hình ACL, PC-A ping được PC-C, PC-D và server `209.165.200.254`.

## 2. ACL Đánh Số Trên R3

```text
access-list 1 remark Allow R1 LANs Access
access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.255
access-list 1 deny any
interface g0/0/0
 ip access-group 1 out
```

Sau bước này PC-A và PC-B vẫn ping được PC-C, còn PC-D thì không:

![PC-D bị chặn](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-03/pcd-pcc-blocked.png)

R1 ping PC-C cũng bị chặn. Gói do router tạo ra mang địa chỉ của cổng đi ra, không thuộc hai LAN được phép:

![R1 bị chặn](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-03/r1-ping-blocked.png)

![ACL 1 trên R3](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-03/r3-acl.png)

## 3. ACL Có Tên Trên R1

```text
ip access-list standard BRANCH-OFFICE-POLICY
 permit host 192.168.30.3
 permit 192.168.40.0 0.0.0.255
interface g0/0/0
 ip access-group BRANCH-OFFICE-POLICY out
```

PC-C và PC-D ping được PC-A. Nhưng PC-A ping server thì mất, vì gói reply từ `209.165.200.254` đi ra `g0/0/0` và bị `deny` ngầm:

![Trước khi sửa ACL](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-03/pca-server-blocked.png)

## 4. Sửa ACL

```text
ip access-list standard BRANCH-OFFICE-POLICY
 30 permit 209.165.200.224 0.0.0.31
 40 deny any
```

Vào lại đúng tên ACL, ghi số thứ tự rồi thêm dòng. Không cần gỡ ACL khỏi cổng.

![Sau khi sửa ACL](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-03/pca-server-ok.png)

![ACL trên R1](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-03/r1-acl.png)

## 5. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Request đi được nhưng không có reply | ACL lọc mất chiều về | Permit địa chỉ nguồn của gói reply |
| Dòng mới không có tác dụng | Nằm sau `deny any` | Chèn bằng số thứ tự nhỏ hơn |
| Trình chấm không nhận ACL | Sai tên `BRANCH-OFFICE-POLICY` | Gõ đúng chữ hoa và dấu gạch |

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-03/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-02/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 2</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/13-acl/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-04/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 4 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 5 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-01/">Lab 1: 5.1.8 Packet Tracer - Configure Numbered Standard IPv4 ACLs</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-02/">Lab 2: 5.1.9 Packet Tracer - Configure Named Standard IPv4 ACLs</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 3: 5.2.7 Packet Tracer - Configure and Modify Standard IPv4 ACLs (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-04/">Lab 4: 5.4.12 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 1</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-05/">Lab 5: 5.4.13 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 2</a></li>
    </ul>
  </details>
</div>
