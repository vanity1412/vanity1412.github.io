---
layout: page-toc
title: "CCNP - Truyền Dẫn Và Truy Nhập: SDH, WDM, OTN, xPON, RAN 4G/5G, NFV"
permalink: /writeups/ccnp/truyen-dan-truy-nhap/
toc: true
---

[← Lộ trình CCNP](/writeups/ccnp/lo-trinh/)

Đây là phần "bên dưới và bên ngoài" mạng IP của nhà mạng. Đề SPCOR hỏi ở mức nhận diện: công nghệ nào, nằm ở đâu, giải quyết gì.

## Hiểu Nhanh Trước Khi Đọc

Hình dung giao thông: **xPON và RAN** là đường ngõ đưa nhà dân và điện thoại ra phố. **Metro Ethernet** là đường quận. **MPLS** là hệ thống biển chỉ đường trên cao tốc. **WDM/OTN** là chính con đường: nhiều làn màu khác nhau trên cùng một sợi quang.

## 1. SONET/SDH

Công nghệ ghép kênh theo thời gian (TDM) đồng bộ: mỗi dịch vụ có khe thời gian cố định, dùng hay không cũng giữ. SONET là chuẩn Bắc Mỹ, SDH là chuẩn quốc tế.

| SDH | SONET | Tốc độ |
| --- | --- | --- |
| STM-1 | OC-3 | 155,52 Mbps |
| STM-4 | OC-12 | 622,08 Mbps |
| STM-16 | OC-48 | 2,488 Gbps |
| STM-64 | OC-192 | 9,953 Gbps |

Điểm mạnh còn được nhắc tới: vòng ring tự phục hồi dưới **50 ms** (APS) và giám sát lỗi rất đầy đủ. Đó là mốc mà TI-LFA, FRR và G.8032 ngày nay nhắm tới. Để chở gói trên SDH có **POS** (Packet over SONET).

## 2. WDM Và OTN

[![Một tuyến DWDM với transponder, mux, khuếch đại và ROADM](/assets/img/diagrams/td-dwdm.svg)](/assets/img/diagrams/td-dwdm.svg)

**WDM** gửi nhiều bước sóng, mỗi bước sóng là một kênh độc lập, trên cùng một sợi.

| | CWDM | DWDM |
| --- | --- | --- |
| Khoảng cách kênh | 20 nm | 100 GHz, 50 GHz hoặc linh hoạt |
| Số kênh | Tối đa 18 | 40, 80 trở lên |
| Khuếch đại bằng EDFA | Không phù hợp | Được (băng C, L) |
| Dùng cho | Đô thị, ngân sách thấp | Đường trục, khoảng cách dài |

Thiết bị hay gặp:

- **Transponder**: đổi tín hiệu từ router thành bước sóng DWDM.
- **Mux/demux**: gộp và tách bước sóng.
- **ROADM**: rẽ hoặc chèn bước sóng tại một trạm bằng cấu hình từ xa.
- **EDFA**: khuếch đại trực tiếp ánh sáng, không đổi sang điện.

**OTN** (ITU-T G.709) là lớp "phong bì số" trên WDM: đóng Ethernet, SDH vào khung ODU/OTU, có giám sát và **sửa lỗi FEC**. Xu hướng **IP over DWDM** đưa module quang coherent (như 400ZR) cắm thẳng vào router, bỏ bớt transponder.

Đo đạc cơ bản: công suất tính bằng **dBm**, suy hao bằng **dB**. Sợi single-mode mất khoảng 0,2 dB/km ở bước sóng 1550 nm. Công suất nhận phải nằm trong dải của module, **quá mạnh cũng hỏng**.

## 3. xPON: Quang Tới Nhà

[![Mạng PON với OLT, splitter thụ động và ONT](/assets/img/diagrams/td-pon.svg)](/assets/img/diagrams/td-pon.svg)

**PON** là mạng quang thụ động: từ **OLT** ở trạm, một sợi đi ra, qua **splitter không cần điện**, chia cho nhiều **ONT/ONU** ở nhà khách.

| Chuẩn | Tổ chức | Xuống / Lên |
| --- | --- | --- |
| GPON | ITU-T G.984 | 2,5 / 1,25 Gbps |
| EPON | IEEE 802.3ah | 1 / 1 Gbps |
| XG-PON | ITU-T G.987 | 10 / 2,5 Gbps |
| XGS-PON | ITU-T G.9807 | 10 / 10 Gbps |

- **Chiều xuống** là broadcast: mọi ONT nhận hết, dữ liệu được mã hóa nên mỗi ONT chỉ đọc phần của mình.
- **Chiều lên** là TDMA: OLT cấp khe thời gian cho từng ONT để không đụng nhau, chia động bằng **DBA**.
- Một cổng GPON thường chia 1:32 hoặc 1:64. Chia càng nhiều thì suy hao càng lớn và băng thông mỗi nhà càng ít.

Phía người dùng thường là **PPPoE** hoặc IPoE, kết thúc tại **BNG**, nơi xác thực bằng RADIUS và áp gói cước.

## 4. RAN Và Transport Cho 4G, 5G

[![Fronthaul, midhaul và backhaul trong mạng 5G](/assets/img/diagrams/td-ran.svg)](/assets/img/diagrams/td-ran.svg)

Trạm phát sóng gồm antenna, khối vô tuyến (RU) và khối xử lý băng gốc (BBU).

| | 4G (LTE) | 5G |
| --- | --- | --- |
| Trạm | eNodeB | gNodeB, tách thành **RU, DU, CU** |
| Lõi | EPC: MME, SGW, PGW | 5GC: AMF, SMF, **UPF** |
| Tách control/user | Một phần (CUPS) | Từ thiết kế |

Mạng IP của nhà mạng chở ba đoạn:

| Đoạn | Nối | Yêu cầu |
| --- | --- | --- |
| Fronthaul | RU ↔ DU | Trễ cực thấp, đồng bộ chặt; CPRI hoặc eCPRI |
| Midhaul | DU ↔ CU | Vừa phải |
| Backhaul | CU ↔ lõi | Giống mạng IP/MPLS thông thường |

Vì vậy router mạng di động cần **đồng bộ thời gian**: **SyncE** truyền tần số qua lớp vật lý, **PTP (IEEE 1588)** truyền thời gian và pha. **Network slicing** chia một mạng vật lý thành nhiều mạng logic với cam kết khác nhau; ở lớp transport hay dùng [Flex-Algo](/writeups/ccnp/segment-routing/) và QoS.

## 5. NFV Và Ảo Hóa

**NFV** chuyển chức năng mạng (router, firewall, BNG) từ hộp chuyên dụng sang phần mềm trên server thường.

| Thành phần (ETSI) | Vai trò |
| --- | --- |
| NFVI | Server, storage, mạng và hypervisor |
| VNF / CNF | Chức năng mạng chạy trong VM hoặc container |
| VIM | Quản lý hạ tầng, ví dụ OpenStack hoặc Kubernetes |
| VNFM | Quản lý vòng đời từng VNF |
| NFVO | Ghép nhiều VNF thành dịch vụ (service chain) |

Gói đi vào máy ảo phải qua vSwitch trên host, đó là nút thắt. **SR-IOV** cho VM dùng thẳng một phần card mạng; **DPDK** xử lý gói ngay ở user space, bỏ qua ngắt của kernel.

Trong OpenStack: **Nova** lo máy ảo, **Neutron** lo mạng, **Cinder** lo đĩa, **Glance** lo image, **Keystone** lo danh tính.

## 6. Câu Hỏi Tự Kiểm Tra

1. DWDM khác CWDM ở điểm nào quan trọng nhất cho đường dài?
2. Chiều lên của GPON tránh đụng độ bằng cách nào?
3. Đoạn nào trong RAN đòi trễ thấp nhất?
4. SR-IOV giải quyết vấn đề gì?

<details markdown="1">
<summary>Đáp án</summary>

1. Kênh dày và nằm trong băng khuếch đại được bằng EDFA.
2. OLT cấp khe thời gian cho từng ONT (TDMA, DBA).
3. Fronthaul.
4. Bỏ qua vSwitch để VM đạt thông lượng gần phần cứng.

</details>

## Nguồn Tham Khảo

ITU-T G.707 (SDH), G.694.1/G.694.2 (lưới bước sóng), G.709 (OTN), G.984/G.987/G.9807 (PON); 3GPP TS 23.501; ETSI GS NFV 002. Đọc thêm: [CCNP-SP Study Guide, mục Transport](https://ccnp-sp.gitbook.io/studyguide/misc/transport).
