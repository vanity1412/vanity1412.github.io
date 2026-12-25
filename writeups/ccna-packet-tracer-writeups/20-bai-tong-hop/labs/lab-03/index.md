---
layout: page-toc
title: "CCNA 20.03 - BaiTap_Cuoi_KyLop37 (1)"
permalink: /writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-03/
toc: true
---

[← Quay lại danh sách Bài Tổng Hợp](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| BaiTap_Cuoi_KyLop37 (1).pkt | Cisco Packet Tracer 9.0 | Bài tự luyện, không có bảng chấm |

> File `.pkt` cuối kỳ có cùng đề, cùng danh sách thiết bị và địa chỉ với bài 17.8.2 Skills Integration Challenge. Khác ở chỗ `.pkt` không chấm điểm.

Cách làm, bảng chia subnet và ảnh kiểm tra nằm ở [bài 17.8.2](/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-02/).

## Tự Kiểm Tra Khi Không Có Trình Chấm

1. `show ip interface brief` trên R1: ba cổng Gigabit đều `up/up`.
2. Từ mỗi PC, ping hai PC còn lại.
3. Mở `www.cisco.pka` và `www.cisco6.pka` trên cả ba PC.
4. `show running-config` trên R1 và ba switch, so từng dòng với đề.

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><a href="/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-02/" style="padding: 0.5rem 1rem; background: #e2e8f0; color: #1e293b; border-radius: 6px; text-decoration: none; display: inline-block;">← Lab 2</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><span></span></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 3 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-01/">Lab 1: 1.6.1 Packet Tracer - Implement a Small Network</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/20-bai-tong-hop/lab-02/">Lab 2: 17.8.2 Packet Tracer - Skills Integration Challenge</a></li>
  <li style="margin: 0.5rem 0;"><strong>→ Lab 3: BaiTap_Cuoi_KyLop37 (1) (Đang đọc)</strong></li>
    </ul>
  </details>
</div>
