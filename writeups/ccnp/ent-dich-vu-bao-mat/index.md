---
layout: page-toc
title: "CCNP Enterprise - FHRP, NAT, Tunnel IPsec, AAA, CoPP"
permalink: /writeups/ccnp/ent-dich-vu-bao-mat/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/) · Đi cùng [Vận hành và bảo mật](/writeups/ccnp/ent-van-hanh-bao-mat/). Tương ứng mục 2.2, 3.3 và 5 của đề ENCOR 350-401 v1.2.

Config và lệnh trong trang này **chưa được chạy trên thiết bị**. Mật khẩu viết trong `<...>` là chỗ để bạn điền.

## 1. HSRP Và VRRP

[![HSRP với gateway ảo](/assets/img/diagrams/ent-hsrp.svg)](/assets/img/diagrams/ent-hsrp.svg)

| | HSRP | VRRP |
| --- | --- | --- |
| Chuẩn | Cisco | IETF (RFC 5798) |
| Vai trò | Active, Standby | Master, Backup |
| Địa chỉ ảo | Khác địa chỉ interface | Được phép trùng địa chỉ thật của master |
| Priority mặc định | 100 | 100 |
| Preempt mặc định | Tắt | Bật |
| Multicast | 224.0.0.2 (v1), 224.0.0.102 (v2) | 224.0.0.18 |
| MAC ảo | v1 `0000.0c07.acXX`, v2 `0000.0c9f.fXXX` | `0000.5e00.01XX` |

```text
track 1 interface GigabitEthernet0/0 line-protocol
interface Vlan10
 ip address 10.1.10.2 255.255.255.0
 standby version 2
 standby 10 ip 10.1.10.1
 standby 10 priority 110
 standby 10 preempt delay minimum 60
 standby 10 track 1 decrement 20
```

Tracking chỉ có tác dụng khi priority sau khi trừ **thấp hơn** đối tác và đối tác **bật preempt**. Trong campus, root của STP nên trùng với active gateway của VLAN đó.

## 2. NAT Và PAT

| Thuật ngữ | Nghĩa |
| --- | --- |
| Inside local | Địa chỉ thật của máy trong |
| Inside global | Địa chỉ máy trong sau khi dịch |
| Outside global | Địa chỉ thật của máy ngoài |
| Outside local | Máy ngoài trông thế nào từ phía trong |

```text
ip nat inside source static tcp 192.168.1.10 80 203.0.113.5 8080
ip nat pool P 203.0.113.10 203.0.113.20 netmask 255.255.255.0
ip nat inside source list 1 pool P overload
```

```text
show ip nat translations
show ip nat statistics
clear ip nat translation *
```

Không dịch được: kiểm tra `ip nat inside/outside`, ACL có khớp nguồn, và đường về tới địa chỉ global.

## 3. GRE Và IPsec

[![Cấu trúc gói GRE over IPsec ở transport mode](/assets/img/diagrams/ent-gre-ipsec.svg)](/assets/img/diagrams/ent-gre-ipsec.svg)

GRE bọc được multicast nên chạy được OSPF/EIGRP, nhưng không mã hóa. IPsec mã hóa nhưng dạng policy-based không chở multicast. Ghép hai thứ lại.

```text
interface Tunnel0
 ip address 172.16.0.1 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/0
 tunnel destination 198.51.100.2
```

**Recursive routing**: nếu router học đường tới địa chỉ tunnel destination **qua chính tunnel**, tunnel sẽ rớt và log báo recursive routing. Đừng quảng bá mạng underlay vào routing của overlay.

### IKEv2 và VTI

```text
crypto ikev2 keyring KR
 peer SITE-B
  address 198.51.100.2
  pre-shared-key <khoa-chung>
crypto ikev2 profile IKEP
 match identity remote address 198.51.100.2 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KR
crypto ipsec transform-set TS esp-gcm 256
 mode transport
crypto ipsec profile IPP
 set transform-set TS
 set ikev2-profile IKEP
interface Tunnel0
 tunnel protection ipsec profile IPP
```

Thêm `tunnel mode ipsec ipv4` thì thành **VTI**: bớt header GRE, chỉ chở IPv4.

| | AH | ESP |
| --- | --- | --- |
| Toàn vẹn, xác thực | Có | Có |
| Mã hóa | Không | Có |
| Đi qua NAT | Không | Được, với NAT-T (UDP 4500) |

| Kiểm tra | Lệnh |
| --- | --- |
| IKE SA | `show crypto ikev2 sa` |
| Gói mã hóa / giải mã | `show crypto ipsec sa` |

Thấy `encaps` tăng mà `decaps` đứng yên: chiều về bị chặn (ESP, UDP 500/4500) hoặc đầu kia không gửi.

## 4. Quản Lý Truy Cập Thiết Bị

```text
username admin privilege 15 algorithm-type scrypt secret <mat-khau>
ip domain name lab.local
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 15
 transport input ssh
 access-class MGMT in
 exec-timeout 10 0
```

`service password-encryption` chỉ tạo type 7, giải ngược được. Dùng `secret` (type 8 hoặc 9).

### AAA

| | TACACS+ | RADIUS |
| --- | --- | --- |
| Cổng | TCP 49 | UDP 1812/1813 |
| Mã hóa | Toàn bộ payload | Chỉ mật khẩu |
| Tách Authentication / Authorization | Có | Gộp |
| Phân quyền theo từng lệnh | Có | Không |
| Hợp với | Quản trị thiết bị | Truy cập mạng (802.1X) |

```text
aaa new-model
tacacs server ISE1
 address ipv4 10.0.0.50
 key <khoa-chung>
aaa group server tacacs+ TAC
 server name ISE1
aaa authentication login default group TAC local
aaa authorization exec default group TAC local if-authenticated
aaa accounting commands 15 default start-stop group TAC
```

`local` chỉ được dùng khi **server không trả lời**, không dùng khi server từ chối. Giữ một phiên đang mở khi bật AAA để khỏi tự khóa mình.

## 5. CoPP

CoPP giới hạn traffic đi **vào CPU**.

```text
ip access-list extended COPP-ROUTING
 permit ospf any any
 permit tcp any any eq bgp
 permit tcp any eq bgp any
class-map match-all CM-ROUTING
 match access-group name COPP-ROUTING
policy-map PM-COPP
 class CM-ROUTING
  police 1000000 conform-action transmit exceed-action transmit
 class class-default
  police 128000 conform-action transmit exceed-action drop
control-plane
 service-policy input PM-COPP
```

Triển khai lần đầu để `exceed-action transmit`, đọc `show policy-map control-plane`, rồi mới siết. `permit` trong ACL ở đây nghĩa là **thuộc class**, không phải cho qua.

## 6. Thiết Kế An Ninh Mạng

| Thành phần | Vai trò |
| --- | --- |
| NGFW | Lọc theo ứng dụng và người dùng, kèm IPS |
| Endpoint security | Phát hiện và chặn trên máy trạm |
| TrustSec | Gắn **SGT** cho người dùng, lọc theo nhóm thay vì IP (SGACL) |
| MACsec (802.1AE) | Mã hóa ở layer 2 theo từng chặng |
| 802.1X | Xác thực trước khi cổng cho traffic đi |

### Bảo mật REST API

Dùng HTTPS, xác thực bằng **token có hạn** (thay vì gửi mật khẩu mỗi lần), phân quyền theo vai trò, giới hạn tần suất, không để token trong URL hay mã nguồn.

## 7. Bài Tập

**1.** HSRP: R1 priority 110 track decrement 5, R2 priority 100 có preempt. Uplink R1 đứt, ai active?

**2.** Tunnel GRE cứ up rồi down vài giây một lần kèm log recursive routing. Sửa thế nào?

**3.** TACACS+ trả "access denied" cho user có trong `local`. User có vào được không?

<details markdown="1">
<summary>Đáp án</summary>

1. R1 vẫn active: 110 - 5 = 105 > 100. Cần decrement ít nhất 11.
2. Lọc để subnet chứa tunnel destination không được học qua tunnel, hoặc dùng static route qua underlay.
3. Không. `local` chỉ dùng khi server không phản hồi.

</details>

## Nguồn Tham Khảo

- RFC 5798 (VRRP), RFC 2784 (GRE), RFC 4303 (ESP), RFC 7296 (IKEv2), RFC 8907 (TACACS+), RFC 2865 (RADIUS)
- [Đề cương ENCOR 350-401 v1.2](https://learningcontent.cisco.com/documents/marketing/exam-topics/350-401-ENCORE-v1.2.pdf)
