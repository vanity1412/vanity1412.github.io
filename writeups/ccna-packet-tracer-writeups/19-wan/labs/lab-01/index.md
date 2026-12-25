---
layout: page-toc
title: "CCNA 19.01 - 7.6.1 Packet Tracer - WAN Concepts"
permalink: /writeups/ccna-packet-tracer-writeups/19-wan/lab-01/
toc: true
---

[← Quay lại danh sách WAN](/writeups/ccna-packet-tracer-writeups/19-wan/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 7.6.1 WAN Concepts | Cisco Packet Tracer 9.0 | Bài quan sát, đề ghi rõ không chấm điểm |

> Không cấu hình gì. Việc cần làm là nhận ra từng công nghệ WAN trên sơ đồ và thử xem máy nào đến được máy nào.

## 1. Sơ Đồ

![Sơ đồ lab](/writeups/ccna-packet-tracer-writeups/19-wan/labs/lab-01/topology.png)

## 2. Công Nghệ WAN Trong Bài

| Nơi | Công nghệ | Thiết bị phía khách hàng | Đường truyền tới ISP |
| --- | --- | --- | --- |
| Home Cable Network | Cable | Splitter, cable modem, router không dây | Cáp đồng trục |
| Home DSL Network | DSL | DSL modem, router không dây | Đường điện thoại |
| Cellular Network | Di động | Smartphone | Sóng vô tuyến qua cell tower |
| Business WAN | Leased line serial | Router Business Headquarters | Serial đến router ISP |
| Store 1 đến 3 | Metro Ethernet bằng cáp quang | Multilayer switch | Fiber về StoreNet |

Splitter tách tín hiệu trên cùng một sợi cáp cho TV và cable modem. Các cửa hàng dùng cáp quang vì đi được xa và băng thông cao.

## 3. Kiểm Tra Kết Nối

Từ Store 1-1 đến web server `209.165.200.226` và server ở trụ sở:

![Store ping web](/writeups/ccna-packet-tracer-writeups/19-wan/labs/lab-01/store-ping-web.png)

![Store ping server trụ sở](/writeups/ccna-packet-tracer-writeups/19-wan/labs/lab-01/store-ping-hq.png)

![Store mở web](/writeups/ccna-packet-tracer-writeups/19-wan/labs/lab-01/store-web.png)

Từ Laptop 2 ở nhà:

![Laptop ping web](/writeups/ccna-packet-tracer-writeups/19-wan/labs/lab-01/home-ping-web.png)

![Laptop mở web](/writeups/ccna-packet-tracer-writeups/19-wan/labs/lab-01/home-web.png)

![Laptop ping server trụ sở](/writeups/ccna-packet-tracer-writeups/19-wan/labs/lab-01/home-ping-hq.png)

Chiều ngược lại, từ cửa hàng vào máy ở nhà, không đi được:

![Store không đến được máy ở nhà](/writeups/ccna-packet-tracer-writeups/19-wan/labs/lab-01/store-ping-home.png)

## 4. Trả Lời Câu Hỏi Cuối

Không phải máy nào cũng đến được nhau. Máy ở nhà nằm sau router không dây nên bên ngoài không gọi vào được, điều này bình thường. Đáng lo là Laptop 2 ở mạng nhà ping được server nội bộ `192.168.101.100` của công ty. Mạng thật cần chặn bằng ACL hoặc firewall, và cho nhân viên từ xa đi qua VPN.

## 5. Kết Quả

![Check Results](/writeups/ccna-packet-tracer-writeups/19-wan/labs/lab-01/check-results.png)

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><span></span></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/19-wan/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><span></span></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 1 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><strong>→ Lab 1: 7.6.1 Packet Tracer - WAN Concepts (Đang đọc)</strong></li>
    </ul>
  </details>
</div>
