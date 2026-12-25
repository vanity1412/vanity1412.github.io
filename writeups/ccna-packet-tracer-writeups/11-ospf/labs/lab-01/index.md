---
layout: page-toc
title: "CCNA 11.01 - 2.2.13 Packet Tracer - Point-to-Point Single-Area OSPFv2 Configuration"
permalink: /writeups/ccna-packet-tracer-writeups/11-ospf/lab-01/
toc: true
---

[← Quay lại danh sách OSPF](/writeups/ccna-packet-tracer-writeups/11-ospf/)

| File lab | Môi trường | Kết quả |
| --- | --- | --- |
| 2.2.13 Point-to-Point Single-Area OSPFv2 (`.pka`) | Packet Tracer 9.0, ISR4321 | Check Results 18/18 |

> Ba router nối tam giác, mỗi router giữ một LAN. Điểm hay của bài là bắt bật OSPF bằng **ba cách khác nhau** trên ba router, rồi so xem chúng hiện ra khác nhau thế nào trong `show ip protocols`.

## 1. Mục Tiêu Bài Lab

- Chạy OSPF process `10` trên R1, R2, R3 và đặt router ID thủ công.
- R1: khai báo bằng địa chỉ mạng và wildcard mask.
- R2: khai báo bằng IP của interface và wildcard `0.0.0.0`.
- R3: bật OSPF trực tiếp trên interface, không dùng lệnh `network`.
- Chặn gói Hello đi vào LAN bằng `passive-interface`.
- Kiểm tra neighbor, bảng định tuyến và ping giữa các LAN.

![Topology lab 2.2.13](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-01/topology.png)

## 2. Bảng Địa Chỉ IP

| Device | Interface | IP Address | Subnet Mask | Nối tới |
| --- | --- | --- | --- | --- |
| R1 | G0/0/0 | 192.168.10.1 | 255.255.255.0 | LAN 1 |
| R1 | S0/1/0 | 10.1.1.1 | 255.255.255.252 | R2 |
| R1 | S0/1/1 | 10.1.1.5 | 255.255.255.252 | R3 |
| R2 | G0/0/0 | 192.168.20.1 | 255.255.255.0 | LAN 2 |
| R2 | S0/1/0 | 10.1.1.2 | 255.255.255.252 | R1 |
| R2 | S0/1/1 | 10.1.1.9 | 255.255.255.252 | R3 |
| R3 | G0/0/0 | 192.168.30.1 | 255.255.255.0 | LAN 3 |
| R3 | S0/1/0 | 10.1.1.10 | 255.255.255.252 | R2 |
| R3 | S0/1/1 | 10.1.1.6 | 255.255.255.252 | R1 |
| PC1 | NIC | 192.168.10.10 | 255.255.255.0 | LAN 1 |
| PC2 | NIC | 192.168.20.10 | 255.255.255.0 | LAN 2 |
| PC3 | NIC | 192.168.30.10 | 255.255.255.0 | LAN 3 |

> **Lưu ý:** Trong file lab, ba PC có tên `PC0`, `Test Host 1` và `Test Host 2`, không trùng tên PC1, PC2, PC3 trong đề. Cứ đối chiếu theo IP.

## 3. Trước Khi Cấu Hình

IP đã được đặt sẵn, nhưng R1 mới chỉ biết những mạng cắm trực tiếp vào nó:

```text
R1# show ip route
Gateway of last resort is not set

C       10.1.1.0/30 is directly connected, Serial0/1/0
L       10.1.1.1/32 is directly connected, Serial0/1/0
C       10.1.1.4/30 is directly connected, Serial0/1/1
L       10.1.1.5/32 is directly connected, Serial0/1/1
C       192.168.10.0/24 is directly connected, GigabitEthernet0/0/0
L       192.168.10.1/32 is directly connected, GigabitEthernet0/0/0
```

Không có đường tới `192.168.20.0/24`, nên ping từ PC1 sang PC2 hỏng hoàn toàn. Dòng cuối do chính gateway R1 trả về:

```text
C:\> ping 192.168.20.10

Request timed out.
Request timed out.
Request timed out.
Reply from 192.168.10.1: Destination host unreachable.

    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

Nên ping một lần trước khi sửa. Lúc sau ping thông thì biết chắc là nhờ OSPF.

## 4. Part 1 - Router ID

| Router | Process ID | Router ID |
| --- | --- | --- |
| R1 | 10 | 1.1.1.1 |
| R2 | 10 | 2.2.2.2 |
| R3 | 10 | 3.3.3.3 |

Router chọn router ID theo thứ tự:

1. Giá trị đặt bằng lệnh `router-id`.
2. IP lớn nhất trên interface loopback.
3. IP lớn nhất trên các interface còn lại.

Đặt tay thì nhìn neighbor `2.2.2.2` là biết ngay R2. Router ID được chốt lúc process khởi động, nên nếu OSPF đang chạy mà đổi giá trị thì phải dùng thêm `clear ip ospf process`. Lệnh này làm rớt neighbor, đừng gõ bừa trên mạng thật.

> **Process ID `10` chỉ có ý nghĩa trên chính router đó.** Hai router khác process ID vẫn lên neighbor được. Thứ phải khớp giữa hai đầu là area, subnet, hello/dead timer và xác thực.

## 5. Part 2 - Bật OSPF Bằng Ba Cách

### Tính wildcard mask

Lấy `255.255.255.255` trừ subnet mask:

| Prefix | Subnet mask | Wildcard mask |
| --- | --- | --- |
| /24 | 255.255.255.0 | 0.0.0.255 |
| /30 | 255.255.255.252 | 0.0.0.3 |

R1 có ba mạng kết nối trực tiếp nên cần ba lệnh `network`.

### Cách 1: R1 dùng địa chỉ mạng và wildcard

```text
R1> enable
R1# configure terminal
R1(config)# router ospf 10
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 192.168.10.0 0.0.0.255 area 0
R1(config-router)# network 10.1.1.0 0.0.0.3 area 0
R1(config-router)# network 10.1.1.4 0.0.0.3 area 0
```

Lệnh `network` hay bị hiểu nhầm là "quảng bá mạng này". Thực ra nó đi tìm những interface có IP nằm trong dải đã khai báo, rồi bật OSPF trên các interface đó. Subnet của interface được quảng bá là kết quả kéo theo.

### Cách 2: R2 dùng IP interface và wildcard `0.0.0.0`

```text
R2> enable
R2# configure terminal
R2(config)# router ospf 10
R2(config-router)# router-id 2.2.2.2
R2(config-router)# network 192.168.20.1 0.0.0.0 area 0
R2(config-router)# network 10.1.1.2 0.0.0.0 area 0
R2(config-router)# network 10.1.1.9 0.0.0.0 area 0
```

Wildcard `0.0.0.0` buộc cả 32 bit phải khớp, tức mỗi dòng chọn đúng một interface. Không phải tính wildcard và khó bật nhầm. Đổi lại, sửa IP của interface thì phải sửa luôn dòng `network`.

### Cách 3: R3 bật thẳng trên interface

```text
R3> enable
R3# configure terminal
R3(config)# router ospf 10
R3(config-router)# router-id 3.3.3.3
R3(config-router)# exit
R3(config)# interface g0/0/0
R3(config-if)# ip ospf 10 area 0
R3(config-if)# interface s0/1/0
R3(config-if)# ip ospf 10 area 0
R3(config-if)# interface s0/1/1
R3(config-if)# ip ospf 10 area 0
```

Cách này đọc cấu hình interface là biết nó thuộc area nào. Nếu một interface dính cả `network` lẫn `ip ospf` với hai area khác nhau, IOS lấy area trong lệnh `ip ospf`.

### Nên chọn cách nào

| Cách | Hợp khi | Cần để ý |
| --- | --- | --- |
| `network` + wildcard | Nhiều interface nằm chung một dải | Wildcard rộng quá sẽ bật OSPF ở cổng không mong muốn |
| `network` + `0.0.0.0` | Muốn chỉ định chính xác từng cổng | Đổi IP phải sửa theo |
| `ip ospf` trên interface | Muốn cấu hình nằm ngay tại cổng | Không thấy gì trong mục `Routing for Networks` |

## 6. Part 3 - Passive Interface

Phía LAN chỉ có switch và PC, không có router nào để kết nối neighbor. Gửi Hello ra đó vừa thừa vừa mở cửa cho một router lạ cắm vào LAN và tham gia OSPF.

Làm giống nhau trên cả R1, R2 và R3:

```text
R1(config)# router ospf 10
R1(config-router)# passive-interface g0/0/0
```

> **Không đặt passive trên cổng serial.** Hello bị chặn thì neighbor không lên, kéo theo mất route.

`passive-interface` chỉ chặn Hello, mạng LAN vẫn được quảng bá. Lab này cho thấy cả hai vế. Cổng G0/0/0 của R3 báo:

```text
R3# show ip ospf interface g0/0/0
GigabitEthernet0/0/0 is up, line protocol is up
  Internet address is 192.168.30.1/24, Area 0
  ...
    No Hellos (Passive interface)
```

Trong khi R1 vẫn học được `192.168.30.0` ở phần kiểm tra bên dưới.

## 7. Part 4 - Kiểm Tra

### Neighbor và bảng định tuyến trên R1

![R1 show ip ospf neighbor và show ip route ospf](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-01/r1-neighbor-route.png)

**Neighbor:** `FULL` nghĩa là hai router đã đồng bộ xong LSDB. Dấu `-` phía sau cho biết link này không có DR/BDR, đúng với kết nối serial point-to-point.

**Metric `[110/65]`:** 110 là administrative distance của OSPF, 65 là tổng cost. `show ip ospf interface brief` cho thấy cổng serial có cost 64, cổng Gigabit có cost 1, nên đi từ R1 qua serial rồi vào LAN của R2 là 64 + 1 = 65.

**Mạng `10.1.1.8` có hai đường:** đây là link R2–R3, R1 đi vòng bên nào cũng qua hai chặng serial, 64 + 64 = 128. Hai đường bằng cost nên OSPF đưa cả hai vào bảng định tuyến.

> **Chi tiết dễ gây hoang mang:** ở lab này, cột `Nbrs F/C` của `show ip ospf interface brief` hiện `0/0` dù hai neighbor đã `FULL`. Để kết luận về neighbor, hãy tin `show ip ospf neighbor`.

### So sánh ba cách qua `show ip protocols`

R1 liệt kê ba mạng kèm wildcard:

![R1 show ip protocols](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-01/r1-show-ip-protocols.png)

R2 liệt kê ba IP interface với wildcard `0.0.0.0`:

![R2 show ip protocols](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-01/r2-show-ip-protocols.png)

R3 để **trống** mục `Routing for Networks`, dù hai neighbor đều `FULL`:

![R3 show ip protocols và neighbor](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-01/r3-show-ip-protocols.png)

Đây không phải lỗi. R3 không có lệnh `network` nào nên mục đó không có gì để in. Trên IOS thật, các cổng này được liệt kê riêng ở phần "Interfaces Configured Explicitly"; Packet Tracer 9.0 không hiện phần đó. Muốn kiểm tra R3 thì xem `show running-config | section interface`.

### Ping và tracert từ PC1

![PC1 ping sang LAN 2 và LAN 3](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-01/pc-ping-tracert.png)

```text
C:\> tracert 192.168.30.10

  1   1 ms      0 ms      0 ms      192.168.10.1
  2   0 ms      0 ms      4 ms      10.1.1.6
  3   0 ms      0 ms      2 ms      192.168.30.10

Trace complete.
```

Gói đi R1 → R3 thẳng qua link `10.1.1.4/30`, không vòng qua R2.

> Lần ping đầu tiên sau khi cấu hình mất 1 trên 4 gói, thường là do các thiết bị còn đang phân giải ARP. Ping lại lần hai thì đủ 4/4.

## 8. Lỗi Thường Gặp Và Cách Sửa

| Dấu hiệu | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| `show ip ospf neighbor` trống | Khai báo sai `network`, lệch area, hoặc cổng serial bị passive | Xem `show ip protocols` và `show ip ospf interface` ở cả hai đầu |
| Một mạng không lên OSPF trên R1 | Gõ nhầm subnet mask vào chỗ wildcard | Xóa bằng `no network ...` rồi khai báo lại |
| Neighbor `FULL` nhưng thiếu route tới một LAN | Router giữ LAN đó chưa bật OSPF trên G0/0/0 | Thêm `network` hoặc `ip ospf 10 area 0` cho cổng LAN |
| Đổi `router-id` nhưng vẫn hiện ID cũ | Router ID đã chốt lúc process khởi động | Dùng `clear ip ospf process` |
| R3 trống mục `Routing for Networks` | R3 bật OSPF trên interface | Bình thường, không cần sửa |
| Neighbor rớt sau khi đặt passive | Đặt nhầm passive vào cổng serial | `no passive-interface s0/1/x` |

## 9. Kết Quả Cuối

| Hạng mục kiểm tra | Kết quả |
| --- | --- |
| R1, R2, R3 | Mỗi router có 2 neighbor, đều `FULL/ -` |
| Route OSPF | Mỗi router học đủ 2 LAN còn lại và link serial không cắm trực tiếp |
| PC1 → PC2 | 4/4 gói, TTL 126 |
| PC1 → PC3 | 4/4 gói, TTL 126 |
| Check Results | 18/18 |

![Check Results 18/18](/writeups/ccna-packet-tracer-writeups/11-ospf/labs/lab-01/check-results.png)

## 10. Tài Liệu Tham Khảo

- Đề bài gốc: Cisco Networking Academy, Packet Tracer 2.2.13 (nằm trong file lab).
- [Cisco Press - Implementing OSPFv2 Using network Commands](https://www.ciscopress.com/articles/article.asp?p=3197438&seqNum=3): thứ tự chọn router ID, ý nghĩa của `FULL/ -`.
- [Cisco Press - Implementing OSPFv2 Using Interface Subcommands](https://www.ciscopress.com/articles/article.asp?p=3197438&seqNum=4): lệnh `ip ospf` và thứ tự ưu tiên so với `network`.
- [Cisco Press - Configure, Verify, and Troubleshoot Single Area OSPFv2](https://www.ciscopress.com/articles/article.asp?p=3203554&seqNum=3): các loại mạng OSPF và DR/BDR.

---

## Các Lab Khác Trong Dạng Này

<div style="margin: 2rem 0;">
  <div style="display: flex; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem;">
    <div><span></span></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/" style="padding: 0.5rem 1rem; border: 1px solid #cbd5e1; border-radius: 6px; text-decoration: none; display: inline-block;">📋 Xem tất cả</a></div>
    <div><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-02/" style="padding: 0.5rem 1rem; background: #0f766e; color: white; border-radius: 6px; text-decoration: none; display: inline-block;">Lab 2 →</a></div>
  </div>
  
  <details open>
    <summary style="cursor: pointer; font-weight: 600; margin-bottom: 1rem;">Danh sách 7 lab trong dạng này:</summary>
    <ul style="list-style: none; padding-left: 0;">
  <li style="margin: 0.5rem 0;"><strong>→ Lab 1: 2.2.13 Packet Tracer - Point-to-Point Single-Area OSPFv2 Configuration (Đang đọc)</strong></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-02/">Lab 2: 2.3.11 Packet Tracer - Determine the DR and BDR</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-03/">Lab 3: 2.4.11 Packet Tracer - Modify Single-Area OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-04/">Lab 4: 2.5.3 Packet Tracer - Propagate a Default Route in OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-05/">Lab 5: 2.6.6 Packet Tracer - Verify Single-Area OSPFv2</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-06/">Lab 6: 2.7.1 Packet Tracer - Single-Area OSPFv2 Configuration</a></li>
  <li style="margin: 0.5rem 0;"><a href="/writeups/ccna-packet-tracer-writeups/11-ospf/lab-07/">Lab 7: ospf_full</a></li>
    </ul>
  </details>
</div>
