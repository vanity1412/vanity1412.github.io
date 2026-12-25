---
layout: page-toc
title: "CCNA 13.02 - 5.1.9 Packet Tracer - Configure Named Standard IPv4 ACLs"
permalink: /writeups/ccna-packet-tracer-writeups/13-acl/lab-02/
toc: true
---

[← Quay lại danh sách ACL](/writeups/ccna-packet-tracer-writeups/13-acl/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 5.1.9 Configure Named Standard IPv4 ACLs | Cisco Packet Tracer 9.0 | 100/100 |

> Chỉ Web Manager và Web Server được vào File Server. Cả bài là một ACL standard có tên, gắn trên một cổng.

## 1. Mục Tiêu Bài Lab

- Cho phép PC1 (Web Manager, `192.168.20.4`) và Web Server `192.168.100.100` vào File Server `192.168.200.100`.
- Chặn mọi máy khác đến File Server.
- Không làm ảnh hưởng đường đến Web Server.

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-02/topology.png)

## 2. Cấu Hình Trên R1

```text
ip access-list standard File_Server_Restrictions
 permit host 192.168.20.4
 permit host 192.168.100.100
 deny any
interface f0/1
 ip access-group File_Server_Restrictions out
end
copy running-config startup-config
```

`f0/1` là cổng nối về phía File Server. Gắn chiều `out` ở đây thì ACL chỉ lọc gói đi vào mạng File Server, các hướng khác không bị đụng tới. Tên ACL phân biệt chữ hoa chữ thường và trình chấm so đúng tên.

`deny any` đã có sẵn ở cuối mọi ACL. Viết hẳn ra để đếm được số gói bị chặn.

## 3. Kiểm Tra

| Từ | Web Server | File Server |
| --- | --- | --- |
| PC0 | Thông | Bị chặn |
| PC1 | Thông | Thông |
| PC2 | Thông | Bị chặn |
| Web Server | | Thông |

PC0 đến File Server:

![PC0 bị chặn](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-02/pc0-file-blocked.png)

PC1 đến File Server:

![PC1 vào được](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-02/pc1-file-ok.png)

Bộ đếm cho thấy đủ ba nhánh đều có gói đi qua:

![show access-lists](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-02/r1-acl.png)

## 4. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Web Server không vào được File Server | Thiếu dòng permit cho `192.168.100.100` | Thêm vào trước `deny any` |
| PC vẫn vào được File Server | ACL tạo rồi nhưng chưa gắn | `ip access-group ... out` trên `f0/1` |
| Trình chấm báo sai dù ping đúng | Tên ACL hoặc thứ tự dòng khác đề | Xóa ACL và gõ lại đúng tên, đúng thứ tự |

## 5. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/13-acl/labs/lab-02/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-01/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 1</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/13-acl/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-03/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 3 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 5 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-01/">Lab 1: 5.1.8 Packet Tracer - Configure Numbered Standard IPv4 ACLs</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 2: 5.1.9 Packet Tracer - Configure Named Standard IPv4 ACLs (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-03/">Lab 3: 5.2.7 Packet Tracer - Configure and Modify Standard IPv4 ACLs</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-04/">Lab 4: 5.4.12 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 1</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/13-acl/lab-05/">Lab 5: 5.4.13 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 2</a></li>
    </ul>
  </details>
</div>
