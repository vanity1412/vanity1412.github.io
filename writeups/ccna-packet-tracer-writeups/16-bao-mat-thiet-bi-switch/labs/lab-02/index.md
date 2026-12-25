---
layout: page-toc
title: "CCNA 16.02 - 11.1.10 Packet Tracer - Implement Port Security"
permalink: /writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/lab-02/
toc: true
---

[← Quay lại danh sách Bảo Mật Thiết Bị Và Switch](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 11.1.10 Implement Port Security | Cisco Packet Tracer 9.0 | 100/100 |

> Mỗi cổng chỉ nhận đúng một máy. Cắm laptop lạ vào thì gói bị bỏ và switch ghi lại vi phạm, nhưng cổng không bị tắt.

## 1. Mục Tiêu Bài Lab

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-02/topology.png)

## 2. Cấu Hình Trên S1

```text
interface range f0/1 - 2
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
interface range f0/3 - 24 , g0/1 - 2
 shutdown
```

`sticky` tự ghi MAC học được vào running-config. `restrict` bỏ gói và đếm vi phạm, khác với `shutdown` là đưa cổng vào `err-disabled`.

## 3. Cho Switch Học MAC

PC1 ping PC2 để switch thấy MAC của cả hai:

![PC1 ping PC2](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-02/pc1-pc2.png)

![show port-security](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-02/ps-summary.png)

![show port-security address](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-02/ps-address.png)

## 4. Thử Với Laptop Lạ

Cắm Rogue Laptop vào `f0/3` rồi `no shutdown` cổng đó thì nó ping được, vì `f0/3` không bật port security. Thử xong phải tắt lại cổng:

![Rogue Laptop ping được qua f0/3](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-02/rogue-ok.png)

Rút PC2, cắm laptop vào `f0/2`. Lần này ping không đi:

![Rogue Laptop bị chặn](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-02/rogue-blocked.png)

![Vi phạm trên f0/2](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-02/ps-violation.png)

Cổng vẫn `Secure-up`, `Security Violation Count` là 5. Cắm PC2 trở lại là chạy ngay vì đúng MAC đã ghi:

![PC2 hoạt động lại](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-02/pc2-back.png)

## 5. Lỗi Thường Gặp Và Cách Sửa

| Triệu chứng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Lệnh port-security bị từ chối | Cổng đang dynamic | `switchport mode access` trước |
| Máy đúng vẫn bị chặn | Sticky đã giữ MAC cũ | Xóa dòng sticky rồi để học lại |
| Cổng tắt hẳn | Violation mode là `shutdown` | `shutdown` rồi `no shutdown` sau khi sửa |

## 6. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/labs/lab-02/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/lab-01/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 1</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/lab-03/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 3 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 4 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/lab-01/">Lab 1: 1.3.6 Packet Tracer - Configure SSH</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 2: 11.1.10 Packet Tracer - Implement Port Security (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/lab-03/">Lab 3: 11.6.1 Packet Tracer - Switch Security Configuration</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/16-bao-mat-thiet-bi-switch/lab-06/">Lab 6: 16.5.1 Packet Tracer - Secure Network Devices</a></li>
    </ul>
  </details>
</div>
