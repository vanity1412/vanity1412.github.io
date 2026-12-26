---
layout: page-toc
title: "Buổi 19: Trunk, native VLAN và DTP"
permalink: /writeups/ccna-theory/buoi-19-vlan-trunk-native-dtp/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Bạn nối hai switch, không gõ gì về trunk, đôi khi nó tự thành trunk, đôi khi không. Và trên trunk có một VLAN đi "không mang thẻ tên". Hai chuyện đó, **DTP** và **native VLAN**, là nguồn gốc của rất nhiều lỗi khó hiểu và cả vài lỗ hổng bảo mật.

Học xong, bạn sẽ:

- Phân biệt default, data, management, voice và native VLAN.
- Giới hạn VLAN được đi qua trunk.
- Đoán được hai cổng DTP sẽ thành trunk hay access.

## Ôn lại

| Khái niệm | Lệnh |
| --- | --- |
| VLAN: mạng LAN ảo, một broadcast domain | `vlan 2` |
| Access port: thuộc một VLAN | `switchport mode access` |
| Trunk port: nhiều VLAN trên một link | `switchport mode trunk` |
| Kiểm tra | `show vlan brief` |

## Các loại VLAN

**Default VLAN.** Switch Cisco mới bật, mọi cổng nằm trong **VLAN 1**. VLAN 1 không xóa và không đổi tên được. Đừng để nó chở dữ liệu quan trọng.

**Data VLAN.** Lưu lượng người dùng: web, email, truyền file. Ví dụ VLAN 10 cho sinh viên.

**Management VLAN.** Chứa IP quản trị của switch, router, dùng cho SSH. Tách ra để người dùng thường không chạm được.

**Voice VLAN.** Cho IP phone, cần trễ thấp và ổn định. Một cổng có thể vừa là data vừa là voice: điện thoại cắm vào switch, PC cắm vào điện thoại.

```text
vlan 150
 name VOICE
interface fa0/5
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 150
```

VLAN là cách **phân vùng theo mục đích**, không chỉ là câu lệnh chia cổng.

## Trunk và tag

[![Thẻ 802.1Q được chèn vào Ethernet frame](/assets/img/diagrams/ccna19-dot1q.svg)](/assets/img/diagrams/ccna19-dot1q.svg)

Nhiều VLAN mà mỗi VLAN một sợi dây thì không chịu nổi, nên dùng trunk. Switch gắn **tag 802.1Q** mang VLAN ID:

| Frame | Switch xử lý | Kết quả |
| --- | --- | --- |
| Từ VLAN 2 đi vào trunk | Gắn tag 2 | Bên kia trả về VLAN 2 |
| Từ VLAN 3 đi vào trunk | Gắn tag 3 | Bên kia trả về VLAN 3 |
| Đi ra access port | Gỡ tag | PC không cần biết |

## Native VLAN

**Native VLAN** là VLAN đi trên trunk **không gắn tag**. Frame không tag nhận vào trunk được xếp vào VLAN này. Mặc định là VLAN 1.

Hai đầu trunk **phải giống nhau**. Lệch thì traffic của VLAN này rò sang VLAN kia, và CDP sẽ cảnh báo `Native VLAN mismatch`.

```text
vlan 999
 name NATIVE-UNUSED
interface g0/1
 switchport mode trunk
 switchport trunk native vlan 999
```

Đổi native VLAN sang một VLAN không dùng là thói quen tốt, chống kiểu tấn công **VLAN hopping** bằng hai lớp tag.

### Lệch native VLAN thì chuyện gì xảy ra?

SW1 để native là VLAN 1, SW2 để native là VLAN 99.

1. Máy ở VLAN 1 trên SW1 gửi broadcast.
2. VLAN 1 là native nên SW1 đẩy ra trunk **không tag**.
3. SW2 nhận frame không tag, tra native của mình và xếp nó vào **VLAN 99**.

Frame vừa nhảy từ VLAN người dùng sang VLAN quản trị mà không qua router hay ACL nào. Hai đầu dây hiểu cùng một sự im lặng theo hai cách khác nhau. Trên switch Cisco, STP thường phát hiện sự lệch này và chặn VLAN liên quan, nên biểu hiện bạn thấy có thể là "một VLAN tự nhiên mất mạng" thay vì rò dữ liệu.

## Allowed VLAN

Mặc định trunk cho mọi VLAN đi qua. Nên chỉ cho phép VLAN cần thiết:

```text
interface g0/1
 switchport trunk allowed vlan 10,20,99
 switchport trunk allowed vlan add 30
 switchport trunk allowed vlan remove 20
```

Cẩn thận: `allowed vlan 30` **không có `add`** sẽ thay cả danh sách bằng đúng VLAN 30. Đây là lỗi kinh điển làm mất mạng cả tòa nhà.

## DTP

[![Kết quả DTP theo mode ở hai đầu link](/assets/img/diagrams/ccna19-dtp.svg)](/assets/img/diagrams/ccna19-dtp.svg)

**Dynamic Trunking Protocol** là giao thức riêng của Cisco để hai đầu thương lượng có làm trunk hay không.

| Chế độ | Hành vi |
| --- | --- |
| `access` | Luôn là access |
| `trunk` | Luôn là trunk, vẫn gửi DTP |
| `dynamic desirable` | Chủ động đề nghị làm trunk |
| `dynamic auto` | Chờ bên kia đề nghị |
| `nonegotiate` | Không gửi DTP (dùng kèm `trunk` hoặc `access`) |

| Đầu A \ Đầu B | auto | desirable | trunk | access |
| --- | --- | --- | --- | --- |
| **auto** | Access | Trunk | Trunk | Access |
| **desirable** | Trunk | Trunk | Trunk | Access |
| **trunk** | Trunk | Trunk | Trunk | Lỗi cấu hình |
| **access** | Access | Access | Lỗi cấu hình | Access |

Nhớ: **auto + auto = access**, vì không ai mở lời. Chế độ mặc định khác nhau theo dòng switch (2960 là `dynamic auto`).

Thực tế nên đặt cứng và tắt DTP:

```text
interface g0/1
 switchport mode trunk
 switchport nonegotiate
interface fa0/1
 switchport mode access
```

Khi nối trunk tới router hoặc thiết bị không phải Cisco, DTP không có ý nghĩa, cứ đặt cứng.

## Kiểm tra

```text
show interfaces trunk
show interfaces g0/1 switchport
show dtp interface g0/1
show vlan brief
```

`show interfaces trunk` cho bốn thông tin: chế độ, native VLAN, VLAN được phép và VLAN đang thật sự hoạt động. Dòng `Administrative Mode` là cái bạn cấu hình, `Operational Mode` là cái đang chạy.

## Gặp lỗi thì xem gì?

| Triệu chứng | Nguyên nhân hay gặp |
| --- | --- |
| Không lên trunk | Auto + auto |
| Một VLAN không qua được | Không nằm trong allowed, hoặc chưa tạo VLAN ở switch bên kia |
| Log `Native VLAN mismatch` | Hai đầu khác native VLAN |

## Kinh nghiệm thực tế

- Sửa allowed list luôn gõ `add` hoặc `remove`, trừ khi thật sự muốn thay cả danh sách.
- Cổng dành cho người dùng phải là `mode access`. Để `dynamic` thì ai cắm laptop giả làm switch cũng có thể xin trunk.
- Cổng trống: cho vào một VLAN "đỗ xe" không dùng rồi `shutdown`.

## Tự kiểm tra

1. Native VLAN mặc định là mấy? Frame của nó có tag không?
2. `desirable` nối với `auto` ra gì?
3. Trunk đang cho 10, 20. Gõ `switchport trunk allowed vlan 30` thì còn gì?

<details markdown="1">
<summary>Đáp án</summary>

1. VLAN 1, không tag.
2. Trunk.
3. Chỉ còn VLAN 30.

</details>

[← Buổi 18](/writeups/ccna-theory/buoi-18-switching-vlan-trunk/) · [Buổi 20: Inter-VLAN routing →](/writeups/ccna-theory/buoi-20-intervlan-routing/)
