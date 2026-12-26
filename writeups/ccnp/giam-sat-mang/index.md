---
layout: page-toc
title: "CCNP - Giám Sát Mạng: SNMP, NetFlow, NETCONF, RESTCONF, Telemetry"
permalink: /writeups/ccnp/giam-sat-mang/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Liên quan: [Network Automation](/writeups/ccnp/automation/).

Config và lệnh trong trang này **chưa được chạy trên thiết bị**. Chuỗi trong `<...>` là chỗ để bạn điền.

## Hiểu Nhanh Trước Khi Đọc

SNMP hỏi "thiết bị đang thế nào", syslog kể "vừa có chuyện gì", NetFlow cho biết "ai nói chuyện với ai", telemetry đẩy số liệu liên tục mà không đợi hỏi. NETCONF và RESTCONF là cách đọc và **sửa** cấu hình bằng dữ liệu có cấu trúc.

## 1. SNMP

| Bản tin | Chiều | Cổng UDP |
| --- | --- | --- |
| Get, GetNext, GetBulk, Set | Manager tới agent | 161 |
| Trap, Inform | Agent tới manager | 162 |

Inform được xác nhận, trap thì không. GetBulk có từ v2c.

| Mức của v3 | Xác thực | Mã hóa |
| --- | --- | --- |
| noAuthNoPriv | Không | Không |
| authNoPriv | Có | Không |
| authPriv | Có | Có |

```text
snmp-server group NMS v3 priv
snmp-server user mon NMS v3 auth sha <mat-khau-1> priv aes 128 <mat-khau-2>
snmp-server host 10.0.0.9 version 3 priv mon
snmp-server enable traps
```

v1 và v2c gửi community dạng rõ. **MIB** là cây định nghĩa, **OID** là địa chỉ của một đối tượng.

### Siết quyền SNMP

[![NMS học Engine ID trước khi gửi request SNMPv3](/assets/img/diagrams/mon-snmp-engineid.svg)](/assets/img/diagrams/mon-snmp-engineid.svg)

SNMPv3 ghép **group** (mức bảo mật tối thiểu, được xem gì, từ đâu) với **user** (mật khẩu xác thực và mã hóa). User được dùng mức cao hơn group, không được thấp hơn.

```text
ip access-list standard NMS-ONLY
 permit 10.0.0.9
snmp-server view RO-VIEW mib-2 included
snmp-server group NMS v3 priv read RO-VIEW access NMS-ONLY
snmp ifmib ifindex persist
```

- **View** giới hạn nhánh MIB mà NMS đọc được. Community của v2c cũng gắn được view và ACL.
- **Engine ID** là định danh của agent, mật khẩu v3 được băm cùng với nó. Đổi Engine ID thì phải tạo lại user. NMS hỏi một câu rỗng trước để học Engine ID rồi mới gửi request có xác thực.
- `snmp ifmib ifindex persist` giữ số thứ tự interface qua lần khởi động lại, nếu không đồ thị lịch sử trên NMS có thể ghép nhầm cổng.
- User v3 không hiện trong running-config. Xem bằng `show snmp user`.

## 2. Flexible NetFlow

[![Bốn khối cấu hình của Flexible NetFlow](/assets/img/diagrams/mon-netflow-parts.svg)](/assets/img/diagrams/mon-netflow-parts.svg)

Một flow mặc định được nhận diện bởi nguồn, đích, cổng, protocol, ToS và interface vào. Flexible NetFlow cho tự chọn khóa (`match`) và số liệu thu (`collect`).

```text
flow record REC
 match ipv4 source address
 match ipv4 destination address
 match transport destination-port
 collect counter bytes long
 collect counter packets long
flow exporter EXP
 destination 10.0.0.9
 transport udp 2055
 export-protocol netflow-v9
flow monitor MON
 record REC
 exporter EXP
 cache timeout active 60
interface GigabitEthernet1
 ip flow monitor MON input
```

```text
show flow monitor MON cache
show flow exporter EXP statistics
```

IPFIX là bản chuẩn IETF dựa trên NetFlow v9.

### Sampler, template và IOS XR

Trên link nhiều traffic, **sampler** chỉ xét một phần gói để đỡ tốn CPU. Đổi lại, số liệu là ước lượng, không dùng để đếm chính xác.

```text
sampler SM
 mode random 1 out-of 100
interface GigabitEthernet1
 ip flow monitor MON sampler SM input
```

NetFlow v9 và IPFIX dùng **template**: router gửi bản mô tả "bản ghi số 256 gồm những trường nào, theo thứ tự nào", sau đó mỗi bản ghi chỉ cần trỏ tới số đó. Collector chưa nhận được template thì chưa giải mã được dữ liệu.

IOS XR không cho tự định nghĩa flow record, chỉ chọn loại có sẵn (`ipv4`, `ipv6`, `mpls`), và tên lệnh khác IOS XE:

```text
flow exporter-map EXP
 version v9
 transport udp 2055
 source Loopback0
 destination 10.0.0.9
sampler-map SM
 random 1 out-of 100
flow monitor-map MON
 record ipv4
 exporter EXP
interface GigabitEthernet0/0/0/0
 flow ipv4 monitor MON sampler SM ingress
```

## 3. YANG, NETCONF, RESTCONF

**YANG** mô tả cấu trúc dữ liệu (container, list, leaf, leaf-list), không chở dữ liệu. Có model chuẩn (IETF, OpenConfig) và model riêng của hãng.

| | NETCONF | RESTCONF |
| --- | --- | --- |
| Vận chuyển | SSH, cổng 830 | HTTPS |
| Mã hóa | XML | JSON hoặc XML |
| Thao tác | `get`, `get-config`, `edit-config`, `commit`, `lock` | GET, POST, PUT, PATCH, DELETE |
| Giao dịch, candidate | Có, tùy thiết bị | Không |

```text
netconf-yang
netconf-yang feature candidate-datastore
restconf
ip http secure-server
```

Ví dụ đọc danh sách interface qua RESTCONF:

```text
GET https://<thiet-bi>/restconf/data/ietf-interfaces:interfaces
Accept: application/yang-data+json
```

| Method | Ý nghĩa |
| --- | --- |
| PUT | Thay **toàn bộ** tài nguyên |
| PATCH | Trộn thêm vào |
| POST | Tạo mới |

## 4. Model-Driven Telemetry

Thay vì hỏi định kỳ bằng SNMP, thiết bị **đẩy** dữ liệu YANG.

| Kiểu | Ai mở kết nối | Subscription |
| --- | --- | --- |
| Dial-in | Collector | Tạo khi cần, mất khi đứt phiên |
| Dial-out | Thiết bị | Cấu hình sẵn, tự nối lại |

```text
telemetry ietf subscription 1
 encoding encode-kvgpb
 filter xpath /process-cpu-ios-xe-oper:cpu-usage/cpu-utilization/five-seconds
 stream yang-push
 update-policy periodic 500
 receiver ip address 10.0.0.9 57000 protocol grpc-tcp
```

`periodic 500` tính bằng phần trăm giây, tức 5 giây. Kiểu `on-change` chỉ gửi khi giá trị đổi.

```text
show telemetry ietf subscription all
show netconf-yang status
show platform software yang-management process
```

## 5. NSO

Cisco NSO giữ một bản cấu hình của cả mạng (CDB), nói với thiết bị qua **NED**, và cho định nghĩa **service** để tạo, sửa, xóa một dịch vụ trên nhiều thiết bị trong một giao dịch có rollback.

## 6. Câu Hỏi Tự Kiểm Tra

1. Khác nhau giữa trap và inform?
2. PUT một interface chỉ kèm description thì chuyện gì xảy ra?
3. Thiết bị nằm sau firewall chỉ cho kết nối đi ra. Chọn dial-in hay dial-out?

<details markdown="1">
<summary>Đáp án</summary>

1. Inform được manager xác nhận và gửi lại nếu mất.
2. Phần không gửi kèm có thể bị xóa; muốn chỉ sửa thì dùng PATCH.
3. Dial-out.

</details>
