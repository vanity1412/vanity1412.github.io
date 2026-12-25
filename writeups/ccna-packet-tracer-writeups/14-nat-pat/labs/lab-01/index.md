---
layout: page-toc
title: "CCNA 14.01 - 6.2.7 Packet Tracer - Investigate NAT Operation"
permalink: /writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-01/
toc: true
---

[← Quay lại danh sách NAT Và PAT](/writeups/ccna-packet-tracer-writeups/14-nat-pat/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 6.2.7 Investigate NAT Operation | Cisco Packet Tracer 9.0 | Bài quan sát, trình chấm không có mục tính điểm |

> Không cấu hình gì. Bài này theo dõi địa chỉ IP thay đổi ra sao khi gói đi qua các router đang chạy NAT.

## 1. Mục Tiêu Bài Lab

Xem NAT ở ba nơi: R2 (Central), R4 (Branch) và router không dây ở Home Office.

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-01/topology.png)

Các lệnh `show` bên dưới chạy ở user EXEC, không cần vào privileged mode.

## 2. Đi Qua Intranet

Từ PC1 mở `http://branchserver.pka`:

![PC1 mở Branch Server](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-01/pc1-web.png)

Bảng NAT trên R2:

![NAT trên R2](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-01/r2-nat.png)

Dòng cuối là phiên của PC1: inside local `10.2.0.4:1025` được đổi thành `64.100.100.3`, địa chỉ đầu tiên của pool `R2Pool` (`64.100.100.3` đến `.31`).

Bảng NAT trên R4:

![NAT trên R4](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-01/r4-nat.png)

PC1 gửi đến `64.100.200.1:80`, R4 đổi đích thành Branch Server `172.16.0.3:80`. Nhìn từ R4 thì đầu bên kia là `64.100.100.3:1025`, đúng địa chỉ R2 vừa cấp. Không có địa chỉ private nào đi qua đoạn intranet.

## 3. Đi Qua Internet

Từ HomeDesktop mở `http://centralserver.pka`:

![HomeDesktop mở Central Server](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-01/home-web.png)

![NAT trên R2 sau khi Home Office truy cập](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-01/r2-nat-home.png)

R2 thấy nguồn là `64.104.223.2`, tức địa chỉ cổng Internet của router nhà, không phải `192.168.0.101`. Router nhà đã dịch một lần trước khi gói ra ngoài, R2 dịch tiếp chiều đích về `10.10.10.2`.

## 4. Đọc Bảng NAT

- Dòng có `---` ở hai cột outside là static NAT, có sẵn kể cả khi chưa có ai truy cập.
- Dòng đủ bốn cột là một phiên đang hoặc vừa chạy.
- Một địa chỉ inside global phục vụ được nhiều dịch vụ nhờ phân biệt bằng port.

## 5. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/14-nat-pat/labs/lab-01/check-results.png)

File này không có mục chấm điểm (0/0), nên bằng chứng hoàn thành là các bảng NAT ở trên.

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><span></span></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-02/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 2 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 8 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><strong>→ Lab 1: 6.2.7 Packet Tracer - Investigate NAT Operation (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-02/">Lab 2: 6.4.5 Packet Tracer - Configure Static NAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-03/">Lab 3: 6.5.6 Packet Tracer - Configure Dynamic NAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-04/">Lab 4: 6.6.7 Packet Tracer - Configure PAT</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-05/">Lab 5: 6.8.1 Packet Tracer - Configure NAT for IPv4</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-06/">Lab 6: Dynamic_nat</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-07/">Lab 7: nat_port</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/14-nat-pat/lab-08/">Lab 8: static_nat</a></li>
    </ul>
  </details>
</div>
