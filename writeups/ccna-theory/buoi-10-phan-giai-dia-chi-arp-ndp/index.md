---
layout: page-toc
title: "Buổi 10: Phân giải địa chỉ ARP và NDP"
permalink: /writeups/ccna-theory/buoi-10-phan-giai-dia-chi-arp-ndp/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Bạn ping `192.168.1.104`. Máy bạn biết IP đó, nhưng card mạng không gửi frame theo IP được, nó cần địa chỉ MAC. Vậy trước khi ping, máy phải đứng giữa mạng mà hỏi: "Ai giữ IP này, cho tôi xin MAC?"

Học xong, bạn sẽ:

- Phân biệt vai trò của IP và MAC.
- Mô tả được ARP trong IPv4 và NDP trong IPv6.
- Giải thích vì sao gửi ra Internet chỉ cần MAC của gateway.
- Biết điểm yếu của ARP và cách phòng.

Nguồn bài giảng: [video Buổi 10 trên YouTube](https://www.youtube.com/watch?v=7IFgoV6ZSoo).

## IP và MAC

| | MAC | IP |
| --- | --- | --- |
| Tầng | 2 | 3 |
| Độ dài | 48 bit | 32 bit (IPv4), 128 bit (IPv6) |
| Phạm vi | Trong một liên kết, một LAN | Từ đầu đến cuối |
| Do đâu có | Gắn với card mạng | Cấu hình hoặc cấp phát theo mạng |

Laptop ở nhà nhận `192.168.1.107`, đến trường nhận IP khác, còn card Wi-Fi vẫn là card đó. (Điện thoại và máy tính đời mới có thể dùng MAC ngẫu nhiên cho từng mạng Wi-Fi để bảo vệ riêng tư, nên đừng coi MAC là thứ không bao giờ đổi.)

**Phân giải địa chỉ** là tìm địa chỉ tầng 2 ứng với một địa chỉ tầng 3.

## ARP trong IPv4

[![ARP request broadcast và ARP reply unicast](/assets/img/diagrams/ccna10-arp.svg)](/assets/img/diagrams/ccna10-arp.svg)

**ARP** (RFC 826) chỉ hoạt động trong mạng cục bộ. Giống hỏi giữa xóm:

| | ARP Request | ARP Reply |
| --- | --- | --- |
| Nội dung | "Ai có `192.168.1.104`? Báo cho `192.168.1.10`" | "`192.168.1.104` là `aa:bb:cc:dd:ee:ff`" |
| MAC đích | `FF:FF:FF:FF:FF:FF` (broadcast) | MAC của người hỏi (unicast) |
| EtherType | `0x0806` | `0x0806` |

Kết quả được lưu tạm trong **ARP cache** để khỏi hỏi lại mỗi gói. Máy tính giữ trong vài phút; router Cisco mặc định giữ 4 giờ.

```text
arp -a                 Windows: cột Internet Address và Physical Address
arp -d *               xóa cache (cần quyền admin)
ip neigh               Linux
show ip arp            router Cisco
clear arp-cache        router Cisco
```

## Đích ở mạng khác

[![Khi đích ở mạng khác, máy hỏi ARP của default gateway](/assets/img/diagrams/ccna10-arp-gateway.svg)](/assets/img/diagrams/ccna10-arp-gateway.svg)

Máy lấy IP đích so với subnet mask của mình:

- **Cùng mạng:** ARP hỏi MAC của chính máy đích.
- **Khác mạng:** ARP hỏi MAC của **default gateway**.

Muốn đi xa mà không biết đường thì cứ ra cổng chính trước. Ping `8.8.8.8` xong, bạn xem `arp -a` sẽ không thấy MAC của `8.8.8.8`, chỉ có MAC của gateway, ví dụ `192.168.1.1`. Đến chặng sau, router lại tự phân giải MAC của chặng tiếp theo.

### Theo chân một gói qua hai lần ARP

PC1 (`192.168.1.10`) ping PC2 (`172.16.1.10`), giữa là router:

| Đoạn | Ai hỏi ARP | Hỏi MAC của | Frame gửi đi mang IP đích |
| --- | --- | --- | --- |
| PC1 → router | PC1 | `192.168.1.1` (gateway) | `172.16.1.10` |
| Router → PC2 | Router | `172.16.1.10` | `172.16.1.10` |

PC1 **không bao giờ** biết MAC của PC2, và cũng không cần biết. Broadcast của ARP dừng lại ở router, nên có hỏi thẳng `172.16.1.10` thì PC2 cũng không nghe thấy.

Vì phải hỏi hai lần nên lần ping đầu tiên sang mạng khác hay mất một, hai gói rồi mới thông.

## NDP trong IPv6

[![Neighbor Solicitation và Neighbor Advertisement](/assets/img/diagrams/ccna10-ndp.svg)](/assets/img/diagrams/ccna10-ndp.svg)

IPv6 không có ARP và không có broadcast. Thay vào đó là **Neighbor Discovery Protocol** (NDP, RFC 4861), chạy trên ICMPv6.

| Thông điệp | ICMPv6 type | Việc |
| --- | --- | --- |
| Router Solicitation (RS) | 133 | Máy hỏi: có router nào không? |
| Router Advertisement (RA) | 134 | Router báo prefix, gateway |
| Neighbor Solicitation (NS) | 135 | Hỏi MAC của một địa chỉ (như ARP Request) |
| Neighbor Advertisement (NA) | 136 | Trả lời MAC (như ARP Reply) |
| Redirect | 137 | Chỉ đường tốt hơn |

NS không gửi cho cả mạng mà gửi tới **solicited-node multicast**: `ff02::1:ff` ghép với 24 bit cuối của địa chỉ đích. Chỉ những máy có 24 bit cuối trùng mới phải xử lý, nên đỡ làm phiền máy khác.

NS còn được dùng để **DAD** (Duplicate Address Detection): trước khi dùng một địa chỉ, máy hỏi xem đã có ai dùng chưa.

```text
show ipv6 neighbors                        router Cisco
netsh interface ipv6 show neighbors        Windows
ip -6 neigh                                Linux
```

## Điểm yếu của ARP

- **Không xác thực.** Ai trả lời cũng được tin, kể cả khi không ai hỏi. Kẻ tấn công gửi ARP Reply giả, nhận mình là gateway, thế là lưu lượng của nạn nhân đi qua máy họ (**ARP spoofing / poisoning**, dẫn đến man-in-the-middle).
- **Tốn broadcast.** LAN càng lớn càng nhiều ARP Request làm phiền mọi máy.

Cách phòng: **Dynamic ARP Inspection** kết hợp **DHCP snooping** trên switch, chia VLAN để thu nhỏ broadcast domain, và dùng giao thức mã hóa (HTTPS, SSH). NDP cũng có vấn đề tương tự; đối ứng gồm RA Guard và các tính năng bảo vệ IPv6 first-hop. Xem [Buổi 27](/writeups/ccna-theory/buoi-27-layer2-attacks-port-security/).

## Thực hành

1. Hai PC cùng mạng, một router, một PC ở mạng khác.
2. Vào Simulation Mode, lọc ARP và ICMP.
3. Ping cùng mạng: quan sát Request broadcast, Reply unicast, rồi mới đến ICMP.
4. Ping khác mạng: mở ARP Request và đọc trường Target IP. Nó là IP gateway.
5. Ping lại lần hai: không còn ARP.

## Kinh nghiệm thực tế

- Đổi card mạng hoặc thay thiết bị mà giữ IP cũ, máy khác vẫn nhớ MAC cũ. Xóa ARP cache là xong.
- Hai máy trùng IP thì kết nối chập chờn, và `arp -a` cho thấy MAC của IP đó nhảy qua lại.
- Ping không thông nhưng `arp -a` vẫn hiện MAC của đích: tầng 2 ổn, máy đích nhiều khả năng đang chặn ICMP bằng firewall.

## Tự kiểm tra

1. Vì sao ARP Request phải broadcast?
2. Máy gửi đến `8.8.8.8` thì ARP hỏi IP nào?
3. NDP dùng thông điệp nào thay cho ARP Request và Reply?
4. Kỹ thuật nào trên switch chống ARP giả?

<details markdown="1">
<summary>Đáp án</summary>

1. Vì chưa biết MAC của máy cần tìm.
2. IP của default gateway.
3. Neighbor Solicitation và Neighbor Advertisement.
4. Dynamic ARP Inspection.

</details>

[← Buổi 9](/writeups/ccna-theory/buoi-9-network-layer-routing/) · [Buổi 11: IPv4 subnetting →](/writeups/ccna-theory/buoi-11-ipv4-subnetting/)
