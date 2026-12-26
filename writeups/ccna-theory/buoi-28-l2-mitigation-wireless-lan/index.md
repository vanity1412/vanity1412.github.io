---
layout: page-toc
title: "Buổi 28: Phòng chống tấn công Layer 2 và Wireless LAN"
permalink: /writeups/ccna-theory/buoi-28-l2-mitigation-wireless-lan/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Buổi này có hai nửa. Nửa đầu trả lời các đòn tấn công ở [Buổi 27](/writeups/ccna-theory/buoi-27-layer2-attacks-port-security/). Nửa sau bỏ dây ra: mạng không dây, nơi người ngoài cửa sổ cũng "nghe" được bạn.

Học xong, bạn sẽ:

- Cấu hình DHCP snooping, Dynamic ARP Inspection, BPDU Guard.
- Phân loại mạng không dây và thiết bị WLAN.
- Hiểu BSS, ESS, CSMA/CA và quá trình kết nối.

Nguồn bài giảng: [video Buổi 28 trên YouTube](https://www.youtube.com/watch?v=BRMBdKVW31M).

## Chống VLAN hopping

| Việc | Lệnh | Vì sao |
| --- | --- | --- |
| Cổng người dùng là access | `switchport mode access` | Không để `dynamic` |
| Tắt DTP trên trunk | `switchport nonegotiate` | Không thương lượng |
| Trunk cấu hình tay | `switchport mode trunk` | Chỉ trên link switch–switch, switch–router |
| Native VLAN riêng | `switchport trunk native vlan 999` | Chặn double tagging |
| Tắt cổng trống | `shutdown` | Không ai cắm vào được |

## DHCP snooping

[![DHCP snooping và DAI với cổng trusted và untrusted](/assets/img/diagrams/ccna28-snooping.svg)](/assets/img/diagrams/ccna28-snooping.svg)

Switch chỉ chấp nhận Offer và ACK từ cổng **trusted** (nối đến DHCP server thật hoặc đường lên nó). Mọi cổng khác là **untrusted**.

```text
ip dhcp snooping
ip dhcp snooping vlan 1
interface fa0/3
 ip dhcp snooping trust
interface range fa0/10 - 20
 ip dhcp snooping limit rate 10
```

`fa0/3` là cổng nối server. `limit rate` giới hạn số gói DHCP mỗi giây; vượt quá thì cổng bị `err-disabled`, nên đòn starvation dội nhanh bị chặn. Snooping còn so MAC nguồn của frame với MAC ghi trong bản tin DHCP và bỏ gói không khớp. Switch ghi lại **binding table**: MAC, IP, VLAN, cổng.

```text
show ip dhcp snooping
show ip dhcp snooping binding
```

Sau khi bật mà client không nhận được IP: kiểm tra cổng uplink đã trust chưa. Nếu vẫn hỏng khi server là router, thử `no ip dhcp snooping information option`. Lý do: switch chèn option 82 vào gói nhưng để trống địa chỉ relay (giaddr = 0), và DHCP server trên IOS bỏ những gói như vậy.

Packet Tracer không mô phỏng đầy đủ binding table và việc chặn gói; trên thiết bị thật nguyên tắc vẫn như trên.

### Vì sao binding table quan trọng đến thế?

Đây là một dòng trong bảng đó:

| MAC | IP | VLAN | Cổng |
| --- | --- | --- | --- |
| 00:1A:2B:3C:4D:5E | 192.168.1.50 | 1 | Fa0/10 |

Switch vừa có một thứ nó chưa từng có: **sự thật** về việc ai giữ địa chỉ nào, ở cổng nào, do chính nó chứng kiến lúc DHCP cấp. Từ đây nó có cái để đối chiếu. Máy ở `Fa0/11` hô "tôi là `192.168.1.50`" thì switch biết ngay là nói dối. Tính năng tiếp theo dựa hẳn vào ý này.

## Dynamic ARP Inspection (DAI)

Switch so từng ARP trên cổng untrusted với binding table. MAC và IP không khớp thì bỏ.

```text
ip arp inspection vlan 1
interface g0/1
 ip arp inspection trust
```

Vì dựa vào binding table nên **bật DHCP snooping trước**. Máy đặt IP tĩnh không có trong bảng, cần khai báo ARP ACL.

```text
show ip arp inspection
```

## Chống tấn công STP

```text
interface range fa0/1 - 20
 spanning-tree portfast
 spanning-tree bpduguard enable
```

Cổng người dùng nhận BPDU là bị khóa.

| Cơ chế | Chống | Lệnh |
| --- | --- | --- |
| Port security | MAC flooding, starvation | `switchport port-security` |
| DHCP snooping | DHCP giả | `ip dhcp snooping` |
| DAI | ARP giả | `ip arp inspection vlan` |
| PortFast + BPDU Guard | Tấn công STP | `spanning-tree bpduguard enable` |

## Mạng không dây

Lợi ích: di chuyển tự do, đi dây ít. Đổi lại sóng đi trong không gian mở, cần nhận dạng và mã hóa.

| Loại | Phạm vi | Ví dụ |
| --- | --- | --- |
| WPAN | Vài mét | Bluetooth, tai nghe |
| WLAN | Nhà, văn phòng, trường | Wi-Fi (IEEE 802.11) |
| WMAN | Đô thị | WiMAX |
| WWAN | Rất rộng | 4G/5G, vệ tinh |

Wi-Fi dùng sóng radio, chủ yếu ở 2,4 GHz, 5 GHz (và 6 GHz với Wi-Fi 6E trở lên). IEEE viết chuẩn 802.11, còn Wi-Fi Alliance cấp chứng nhận cho thiết bị.

| Chuẩn | Tên gọi | Băng tần |
| --- | --- | --- |
| 802.11b/g | | 2,4 GHz |
| 802.11a | | 5 GHz |
| 802.11n | Wi-Fi 4 | 2,4 và 5 GHz |
| 802.11ac | Wi-Fi 5 | 5 GHz |
| 802.11ax | Wi-Fi 6/6E | 2,4, 5 (và 6) GHz |

2,4 GHz đi xa, xuyên tường tốt nhưng đông đúc; chỉ kênh **1, 6, 11** không chồng nhau. 5 GHz nhiều kênh, nhanh hơn, tầm ngắn hơn.

## Thiết bị WLAN

| Thiết bị | Đặc điểm |
| --- | --- |
| Wireless NIC | Card không dây trên máy |
| Wireless router | Router, switch và phát Wi-Fi trong một, có cổng Internet |
| Autonomous AP | Cấu hình từng cái, hợp quy mô nhỏ |
| Lightweight AP + WLC | AP quản lý tập trung qua bộ điều khiển bằng CAPWAP, hợp tòa nhà, trường học |

## Mô hình và cách kết nối

| Mô hình | Nghĩa |
| --- | --- |
| Ad-hoc (IBSS) | Hai máy nối thẳng, không AP |
| Infrastructure | Máy nối qua AP |
| Tethering | Điện thoại chia sẻ mạng di động |
| BSS | Một AP và các client, nhận diện bằng BSSID (MAC của AP) |
| ESS | Nhiều BSS cùng SSID, di chuyển giữa các AP (roaming) |

### Vì sao Wi-Fi phải tránh va chạm thay vì phát hiện?

Thử hét thật to và cùng lúc nghe người khác thì thầm: không được. Card Wi-Fi cũng vậy, tín hiệu nó phát ra lấn át tín hiệu yếu nhận về, nên nó khó biết mình vừa va chạm. Vì thế Wi-Fi dùng **CSMA/CA**: nghe trước, thấy trống thì chờ thêm một khoảng ngẫu nhiên rồi mới phát, và chỉ yên tâm khi nhận được **ACK**. Không có ACK thì coi như hỏng và gửi lại.

Nghe trước vẫn chưa đủ. Laptop A ở đầu này nhà, laptop B ở đầu kia, AP ở giữa. A và B đều nghe được AP nhưng **không nghe được nhau**, nên cả hai cùng tưởng sóng đang trống và phát đè lên nhau. Đó là **hidden node**. Cách xử lý tùy chọn là RTS/CTS: A xin phép AP bằng RTS, AP trả CTS, và B nghe được CTS nên biết mà im.

Tất cả sự chờ đợi và xác nhận này tốn thời gian phát sóng. Vì vậy con số trên vỏ hộp router luôn cao hơn nhiều so với tốc độ tải bạn đo được.

Kết nối gồm ba bước: **discover** (nghe beacon hoặc gửi probe) → **authenticate** → **associate**. Với mạng có mật khẩu, sau đó còn bước bắt tay sinh khóa.

| Bảo mật | Trạng thái |
| --- | --- |
| Open | Không mã hóa |
| WEP | Đã bị phá, không dùng |
| WPA | Cũ |
| WPA2 (AES) | Dùng được, phổ biến |
| WPA3 (SAE) | Tốt nhất hiện nay |

**Personal** dùng chung một passphrase, **Enterprise** mỗi người một tài khoản qua [802.1X/RADIUS](/writeups/ccna-theory/buoi-26-lan-security-aaa-radius-8021x/).

Bài cấu hình WRT300N nằm ở [Buổi 29](/writeups/ccna-theory/buoi-29-wireless-lan-wrt300n-packettracer/).

## Kinh nghiệm thực tế

- Bật DHCP snooping ngoài giờ làm, và trust uplink trong cùng một lần cấu hình.
- Ẩn SSID hay lọc MAC không phải bảo mật, cả hai đều vượt qua dễ.
- Wi-Fi chậm ở chung cư thường do kênh 2,4 GHz chồng nhau. Chuyển sang 5 GHz.

## Tự kiểm tra

1. Cổng nào đặt `ip dhcp snooping trust`?
2. DAI cần bảng gì?
3. Ba kênh không chồng nhau ở 2,4 GHz?
4. Wi-Fi dùng CSMA/CD hay CSMA/CA?

<details markdown="1">
<summary>Đáp án</summary>

1. Cổng hướng về DHCP server hợp lệ.
2. DHCP snooping binding table.
3. 1, 6, 11.
4. CSMA/CA.

</details>

[← Buổi 27](/writeups/ccna-theory/buoi-27-layer2-attacks-port-security/) · [Buổi 29: Wireless với WRT300N →](/writeups/ccna-theory/buoi-29-wireless-lan-wrt300n-packettracer/)
