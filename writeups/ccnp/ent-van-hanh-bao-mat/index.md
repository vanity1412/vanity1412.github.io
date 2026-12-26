---
layout: page-toc
title: "CCNP Enterprise - Switching, Giám Sát Và Bảo Mật Hạ Tầng"
permalink: /writeups/ccnp/ent-van-hanh-bao-mat/
toc: true
---

Phục vụ phần Infrastructure, Assurance, Security và Automation của đề ENCOR, cùng mục Infrastructure Services của ENARSI. Cấu hình **chưa được chạy trên thiết bị**.

## 1. MST

Rapid PVST+ chạy một cây cho mỗi VLAN. **MST** gom nhiều VLAN vào vài instance.

```text
spanning-tree mode mst
spanning-tree mst configuration
 name CAMPUS
 revision 1
 instance 1 vlan 10,20
 instance 2 vlan 30,40
spanning-tree mst 1 root primary
```

Các switch cùng region phải giống **tên, revision và bảng VLAN-instance**.

## 2. SPAN, RSPAN, ERSPAN

[![SPAN, RSPAN và ERSPAN](/assets/img/diagrams/ent-span.svg)](/assets/img/diagrams/ent-span.svg)

| Loại | Chép traffic tới |
| --- | --- |
| SPAN | Cổng trên cùng switch |
| RSPAN | Switch khác, qua một VLAN RSPAN |
| ERSPAN | Máy ở xa qua IP, bọc trong GRE |

```text
monitor session 1 source vlan 10 rx
monitor session 1 destination interface GigabitEthernet1/0/24
```

## 3. IP SLA Và Object Tracking

```text
ip sla 1
 icmp-echo 203.0.113.1 source-interface GigabitEthernet0/0
 frequency 5
ip sla schedule 1 life forever start-time now
track 1 ip sla 1 reachability
!
ip route 0.0.0.0 0.0.0.0 203.0.113.1 track 1
ip route 0.0.0.0 0.0.0.0 198.51.100.1 10
```

Probe chết thì route chính bị rút, route AD 10 thay vào. Loại `udp-jitter` đo jitter và loss, cần `ip sla responder` ở đầu kia. Kiểm tra: `show ip sla statistics`, `show track`.

## 4. Flexible NetFlow

```text
flow record REC
 match ipv4 source address
 match ipv4 destination address
 match transport destination-port
 collect counter bytes
flow exporter EXP
 destination 192.0.2.50
 transport udp 2055
flow monitor MON
 record REC
 exporter EXP
interface GigabitEthernet0/1
 ip flow monitor MON input
```

`match` là khóa để tách flow, `collect` là thứ đếm thêm.

## 5. EEM

Router tự làm một việc khi có sự kiện.

```text
event manager applet IF-DOWN
 event syslog pattern "Interface GigabitEthernet0/1, changed state to down"
 action 1.0 cli command "enable"
 action 2.0 cli command "show interfaces GigabitEthernet0/1 | append flash:ifdown.txt"
 action 3.0 syslog msg "Da luu trang thai cong"
```

## 6. NTP Và PTP

NTP đủ cho log, sai số cỡ mili giây. **PTP** (IEEE 1588) đóng dấu thời gian bằng phần cứng, chính xác dưới micro giây, dùng cho viễn thông và công nghiệp.

## 7. AAA Và CoPP

Bản đầy đủ có cấu hình: [đọc bài riêng](/writeups/ccnp/bao-mat-control-plane/).

```text
aaa new-model
tacacs server T1
 address ipv4 192.0.2.10
 key <khoa-bi-mat>
aaa authentication login default group tacacs+ local
aaa authorization exec default group tacacs+ local
```

**CoPP** giới hạn traffic đi vào CPU để một trận flood không làm router đơ.

```text
ip access-list extended MGMT
 permit tcp 192.0.2.0 0.0.0.255 any eq 22
class-map match-all MGMT
 match access-group name MGMT
policy-map COPP
 class MGMT
  police 128000 conform-action transmit exceed-action drop
 class class-default
  police 64000 conform-action transmit exceed-action drop
control-plane
 service-policy input COPP
```

Trước khi áp, liệt kê đủ giao thức điều khiển (OSPF, BGP, SNMP...) thành class riêng. Thiếu là chúng rơi vào `class-default` và neighbor có thể rớt. Lab với hành động `transmit` cả hai nhánh trước, xem bộ đếm rồi mới `drop`.

## 8. MACsec Và TrustSec

- **MACsec (802.1AE):** mã hóa frame trên **từng link**, khóa thương lượng bằng MKA.
- **TrustSec:** gắn **SGT** cho người dùng khi vào mạng, chính sách viết theo nhóm (SGACL) thay vì theo địa chỉ IP.
- **NGFW:** firewall nhận biết ứng dụng và người dùng, kèm IPS và lọc URL.
- **Endpoint security:** bảo vệ ngay trên máy trạm, phát hiện và phản ứng.

## 9. Lập Trình Và API

| Giao thức | Vận chuyển | Dữ liệu |
| --- | --- | --- |
| NETCONF | SSH, cổng 830 | XML |
| RESTCONF | HTTPS | JSON hoặc XML |

**YANG** là mô hình mô tả dữ liệu cả hai dùng. Bảo vệ REST API: HTTPS, xác thực bằng token, phân quyền tối thiểu, giới hạn tốc độ. Mã trả về: 200 OK, 201 tạo xong, 204 xong không có nội dung, 401 chưa xác thực, 403 không đủ quyền, 404 không có.

Công cụ **agentless** (Ansible) kết nối qua SSH hoặc API; **agent-based** (Puppet, Chef) cài tác tử trên đích. Chi tiết ở [trang Automation](/writeups/ccnp/automation/).

## Tự Kiểm Tra

1. Ba thứ phải trùng để switch cùng MST region?
2. SPAN khác ERSPAN ở đâu?
3. Track kết hợp static route để làm gì?
4. Vì sao CoPP dễ làm rớt neighbor?

<details markdown="1">
<summary>Đáp án</summary>

1. Tên, revision, bảng VLAN-instance.
2. SPAN trong một switch, ERSPAN đi qua mạng IP.
3. Tự rút route khi đường thật sự chết dù cổng vẫn up.
4. Giao thức không được xếp class sẽ rơi vào class-default bị giới hạn.

</details>
