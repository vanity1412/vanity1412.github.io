---
layout: page-toc
title: "CCNP - Bảo Vệ Control Plane: CoPP, LPTS, uRPF"
permalink: /writeups/ccnp/bao-mat-control-plane/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Liên quan: [QoS](/writeups/ccnp/qos-ha/), [Bảo mật BGP](/writeups/ccnp/bgp-bao-mat/).

Config và lệnh trong trang này **chưa được chạy trên thiết bị**.

## Hiểu Nhanh Trước Khi Đọc

Router chuyển hàng triệu gói mỗi giây bằng chip chuyên dụng, nhưng CPU của nó chỉ xử lý được một phần rất nhỏ. Gói **đi qua** router không làm phiền CPU. Gói **gửi cho** router thì có. Kẻ tấn công chỉ cần dội gói vào chính địa chỉ của router là OSPF và BGP không còn được xử lý, dù băng thông vẫn còn nhiều.

## 1. Ba Mặt Phẳng

[![Data plane đi thẳng, gói gửi cho router phải qua CoPP lên CPU](/assets/img/diagrams/cp-planes.svg)](/assets/img/diagrams/cp-planes.svg)

| Plane | Làm gì | Ví dụ traffic |
| --- | --- | --- |
| Data | Chuyển gói đi qua | Traffic của khách |
| Control | Xây bảng chuyển | OSPF, IS-IS, BGP, LDP, RSVP, BFD, ARP |
| Management | Quản trị thiết bị | SSH, SNMP, NETCONF, syslog, NTP |

Với CoPP, control và management giống nhau: đều là gói đẩy lên CPU. Những gói data cũng bị đẩy lên CPU gồm: TTL hết hạn, có IP option, hoặc cần sinh ICMP.

## 2. CoPP Trên IOS XE

CoPP là một QoS policy (MQC) gắn vào interface ảo `control-plane`.

```text
ip access-list extended CP-ROUTING
 permit tcp any any eq bgp
 permit tcp any eq bgp any
 permit ospf any any
ip access-list extended CP-MGMT
 permit tcp 10.0.99.0 0.0.0.255 any eq 22
 permit udp 10.0.99.0 0.0.0.255 any eq snmp
ip access-list extended CP-ICMP
 permit icmp any any
!
class-map match-all CM-ROUTING
 match access-group name CP-ROUTING
class-map match-all CM-MGMT
 match access-group name CP-MGMT
class-map match-all CM-ICMP
 match access-group name CP-ICMP
!
policy-map PM-COPP
 class CM-ROUTING
  police 2000000 conform-action transmit exceed-action transmit
 class CM-MGMT
  police 1000000 conform-action transmit exceed-action drop
 class CM-ICMP
  police 64000 conform-action transmit exceed-action drop
 class class-default
  police 500000 conform-action transmit exceed-action drop
!
control-plane
 service-policy input PM-COPP
```

Trong ACL của CoPP, `permit` nghĩa là **khớp vào class**, `deny` nghĩa là **không khớp**. Chúng không trực tiếp cho qua hay chặn; hành động do `police` quyết định.

### Triển khai cho an toàn

1. Đầu tiên đặt mọi class `exceed-action transmit`, chỉ đếm.
2. Xem `show policy-map control-plane` vài ngày để biết mức bình thường.
3. Đặt ngưỡng cao hơn mức đỉnh, rồi mới đổi sang `drop`.
4. Cẩn thận `class-default`: giao thức bị quên (LDP, BFD, NTP, ARP) sẽ rơi vào đó.

## 3. LPTS Trên IOS XR

IOS XR không dùng CoPP. **LPTS** (Local Packet Transport Services) chạy sẵn trên từng line card: nó biết router đang chạy những giao thức nào, gói nào phải đẩy lên CPU nào, và đã có **policer mặc định theo từng loại luồng**. Ví dụ BGP được chia ba mức: phiên đã established được ưu tiên cao nhất, peer đã cấu hình nhưng chưa lên thấp hơn, còn kết nối TCP 179 lạ thấp nhất.

```text
show lpts pifib hardware police location 0/0/CPU0
```

Muốn đổi ngưỡng:

```text
lpts pifib hardware police
 flow icmp default rate 500
```

Mặc định đã hợp lý, chỉ chỉnh khi có lý do đo được.

## 4. MPP Và ACL Quản Trị

LPTS và CoPP giới hạn tốc độ. Muốn giới hạn **ai được vào** thì dùng thêm:

```text
! IOS XR: Management Plane Protection
control-plane
 management-plane
  inband
   interface GigabitEthernet0/0/0/0
    allow SSH peer
     address ipv4 10.0.99.0/24
```

```text
! IOS XE
ip access-list standard MGMT-ONLY
 permit 10.0.99.0 0.0.0.255
line vty 0 4
 access-class MGMT-ONLY in
 transport input ssh
```

## 5. uRPF: Chặn Nguồn Giả

uRPF kiểm tra địa chỉ **nguồn** của gói có route hợp lệ không.

| Chế độ | Điều kiện nhận | Dùng ở |
| --- | --- | --- |
| Strict (`reachable-via rx`) | Route về nguồn phải ra đúng interface nhận | Cổng nối khách một đường |
| Loose (`reachable-via any`) | Có route về nguồn là được, trừ route `Null0` | Biên multihomed, source RTBH |

```text
interface GigabitEthernet1
 ip verify unicast source reachable-via rx
```

Strict trên link có định tuyến bất đối xứng sẽ vứt traffic hợp lệ.

## 6. iACL: Che Địa Chỉ Hạ Tầng

**Infrastructure ACL** đặt ở mọi cổng biên, chặn traffic từ ngoài gửi **tới dải địa chỉ của router lõi**, chỉ chừa lại những gì cần (phiên eBGP, ICMP có giới hạn). Traffic đi xuyên qua mạng không bị ảnh hưởng.

Thứ tự phòng thủ từ ngoài vào: **iACL** ở biên, **uRPF** chống nguồn giả, **CoPP/LPTS** bảo vệ CPU, **MPP/ACL vty** giới hạn quản trị, rồi **xác thực** giao thức định tuyến.

## 7. Sửa Lỗi

```text
show policy-map control-plane
show processes cpu sorted
show platform hardware qfp active statistics drop
show lpts pifib hardware police location 0/0/CPU0
```

| Triệu chứng | Nghi ngờ |
| --- | --- |
| Neighbor OSPF/BGP chớp sau khi bật CoPP | Giao thức rơi vào class bị drop |
| SSH chậm hoặc không vào được | Class management quá thấp, hoặc nguồn không có trong ACL |
| CPU cao, không thấy gì trên data | Gói TTL hết hạn hoặc traffic gửi thẳng tới router |

## 8. Câu Hỏi Tự Kiểm Tra

1. `deny` trong ACL dùng cho CoPP có nghĩa là gói bị chặn không?
2. IOS XR dùng cơ chế gì thay CoPP?
3. Khi nào không được dùng uRPF strict?

<details markdown="1">
<summary>Đáp án</summary>

1. Không. Nó chỉ nghĩa là gói không khớp class đó và được xét tiếp ở class sau.
2. LPTS.
3. Khi đường đi và đường về khác interface, ví dụ khách multihomed.

</details>

## Nguồn Tham Khảo

Cisco IOS XE QoS / CoPP configuration guide; Cisco IOS XR LPTS và MPP configuration guide; RFC 3704 (uRPF), RFC 6192 (bảo vệ control plane). Đọc thêm: [CCNP-SP Study Guide, mục Security](https://ccnp-sp.gitbook.io/studyguide/security).
