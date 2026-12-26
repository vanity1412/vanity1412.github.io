---
layout: page-toc
title: "Buổi 6: Hệ cơ số, Packet Tracer và ICMP trên Wireshark"
permalink: /writeups/ccna-theory/buoi-6-he-co-so-packet-tracer-va-wireshark-icmp/
toc: true
---

[← Quay lại CCNA Theory](/writeups/ccna-theory/)

Bạn gõ `192.168.1.1`. Máy tính không thấy số 192, nó thấy `11000000`. Muốn sau này chia subnet mà không phải đoán, bạn cần đổi qua lại giữa hai cách viết này thật nhanh. Buổi này luyện đúng việc đó, rồi quay lại với Packet Tracer và Wireshark.

Học xong, bạn sẽ:

- Đổi được giữa nhị phân, thập phân và thập lục phân.
- Đọc được bản chất nhị phân của một địa chỉ IPv4.
- Gắn thêm module, chọn cáp và kiểm tra interface trong Packet Tracer.
- Đọc được gói ICMP khi ping trong Wireshark.

Nguồn bài giảng: [video Buổi 6 trên YouTube](https://www.youtube.com/watch?v=v_ZmHOhM720).

Buổi trước nói rằng [tầng vật lý](/writeups/ccna-theory/buoi-5-physical-layer/) chỉ truyền bit 0 và 1, không quan tâm nội dung. Vậy trước hết hãy làm quen với các con số đó.

## Bốn hệ cơ số

| Hệ | Chữ số | Dùng trong mạng để |
| --- | --- | --- |
| Binary (cơ số 2) | 0, 1 | Biểu diễn dữ liệu thật, bit của địa chỉ IP, subnet mask |
| Octal (cơ số 8) | 0–7 | Ít gặp trong CCNA, mỗi chữ số gom 3 bit |
| Decimal (cơ số 10) | 0–9 | Cách người đọc, ví dụ `192.168.1.1` |
| Hexadecimal (cơ số 16) | 0–9, A–F | Địa chỉ MAC, IPv6, viết byte cho gọn |

## Binary sang decimal

[![Trọng số của tám bit trong một octet](/assets/img/diagrams/ccna06-trong-so-bit.svg)](/assets/img/diagrams/ccna06-trong-so-bit.svg)

Mỗi octet IPv4 có 8 bit, mỗi vị trí mang một trọng số. Thuộc hàng này là xong một nửa:

| Vị trí | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Trọng số | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

Đổi bằng cách cộng trọng số ở những ô có bit 1. Với `10101000`: 128 + 32 + 8 = **168**.

Viết thành công thức: giá trị = b7×2⁷ + b6×2⁶ + … + b1×2¹ + b0×2⁰.

## Decimal sang binary

Đi từ trái sang phải. Ở mỗi trọng số, nếu số còn lại đủ lớn thì ghi 1 và trừ đi, không thì ghi 0. Làm đến trọng số 1.

Ví dụ 178:

| Trọng số | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ghi | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 0 |
| Còn lại | 50 | 50 | 18 | 2 | 2 | 2 | 0 | 0 |

| Decimal | Cách nhẩm | Binary |
| --- | --- | --- |
| 192 | 128 + 64 | `11000000` |
| 178 | 128 + 32 + 16 + 2 | `10110010` |
| 100 | 64 + 32 + 4 | `01100100` |
| 255 | cộng cả tám trọng số | `11111111` |

Một octet lớn nhất là 255. Số 256 cần đến 9 bit, nên địa chỉ kiểu `192.168.1.300` không tồn tại.

Vài giá trị nên thuộc vì chúng là subnet mask:

| Số bit 1 liên tiếp | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Giá trị | 128 | 192 | 224 | 240 | 248 | 252 | 254 | 255 |

## Hexadecimal

Hex có 16 chữ số, sau 9 là A=10, B=11, C=12, D=13, E=14, F=15. Một chữ số hex đúng bằng **4 bit**, nên đổi hex và binary chỉ là tách nhóm.

- Binary sang hex: `11000000` → `1100` `0000` → **C0**.
- Hex sang binary: **A8** → `1010` `1000`.
- Hex sang decimal: **A8** = 10×16 + 8 = 168.
- Decimal sang hex: 192 chia 16 được 12 dư 0 → **C0**.

Để khỏi nhầm, người ta viết hex kèm tiền tố, ví dụ `0x0800`. Địa chỉ MAC `00:1A:2B:3C:4D:5E` là 48 bit viết bằng 12 chữ số hex.

## IPv4 nhìn bằng con mắt máy tính

```text
192      .168      .1        .1
11000000 .10101000 .00000001 .00000001
```

Địa chỉ 32 bit, chia bốn octet. Dạng thập phân có dấu chấm chỉ để người đọc.

## Module, cáp và interface trong Packet Tracer

Một số router chưa có sẵn loại cổng bạn cần, ví dụ cổng serial. Bạn gắn module:

1. Bấm vào router, mở tab **Physical**.
2. **Tắt nguồn** bằng công tắc trên hình thiết bị. Không tắt thì không gắn được.
3. Kéo module (ví dụ HWIC-2T cho serial) vào khe trống.
4. Bật nguồn lại và đợi khởi động.

Chọn cáp: straight-through cho thiết bị khác loại, cross-over cho cùng loại, console cho cấu hình, serial DCE/DTE cho router nối router qua cổng serial, fiber cho cổng quang.

Kiểm tra cổng:

```text
show ip interface brief
show interfaces
```

## ICMP trên Wireshark

**ICMP** là giao thức báo lỗi và kiểm tra kết nối của tầng Network. Lệnh `ping` gửi **Echo Request** và chờ **Echo Reply**.

1. Mở Wireshark, bắt trên card mạng đang dùng.
2. Gõ `ping 8.8.8.8`.
3. Lọc `icmp`.

| Trường | Echo Request | Echo Reply |
| --- | --- | --- |
| Type | 8 | 0 |
| Code | 0 | 0 |
| IP nguồn | Máy bạn | 8.8.8.8 |
| IP đích | 8.8.8.8 | Máy bạn |
| Identifier, Sequence | Một cặp giá trị | Giống hệt request tương ứng |

Bấm vào phần dữ liệu trong cây gói tin, khung byte phía dưới hiện cùng nội dung bằng hex. Đây là lúc bảng đổi hex ở trên có ích. Windows gửi mặc định 4 request, mỗi request 32 byte dữ liệu.

Không thấy reply chưa chắc máy đích đã tắt: nhiều firewall chặn ICMP.

## Kinh nghiệm thực tế

- Đừng chỉ đọc bảng đổi số. Mỗi ngày đổi tay năm, mười số thì sau một tuần sẽ thuộc.
- Mẹo nhẩm: các số mask đều bằng 256 trừ đi một lũy thừa của 2, ví dụ 224 = 256 − 32.

## Luyện tập

1. Đổi `11100000`, `01111111`, `00001010` sang decimal.
2. Đổi 10, 172, 240 sang binary.
3. Đổi `FF`, `2F` sang decimal và `11011110` sang hex.
4. Echo Reply có Type bằng mấy?

<details markdown="1">
<summary>Đáp án</summary>

1. 224, 127, 10.
2. `00001010`, `10101100`, `11110000`.
3. 255, 47, `DE`.
4. 0.

</details>

[← Buổi 5](/writeups/ccna-theory/buoi-5-physical-layer/) · [Buổi 7: Data Link và Ethernet switching →](/writeups/ccna-theory/buoi-7-data-link-ethernet-switching-tai-lieu-hoc-tap/)
