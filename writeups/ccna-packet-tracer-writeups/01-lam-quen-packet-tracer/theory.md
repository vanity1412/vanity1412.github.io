---
layout: page-toc
title: "CCNA 01 - Lý thuyết tổng hợp Làm quen Packet Tracer"
permalink: /writeups/ccna-packet-tracer-writeups/01-lam-quen-packet-tracer/theory/
toc: true
---

Những điều cần biết trước khi làm các lab làm quen.

## 1. Hai Không Gian Làm Việc

- **Logical:** sơ đồ kết nối, nơi làm hầu hết bài lab.
- **Physical:** vị trí thiết bị trong tòa nhà, tủ rack, cổng và dây thật.

## 2. Realtime Và Simulation

Realtime chạy như mạng thật. Simulation dừng thời gian, cho bấm từng bước để xem PDU đi qua đâu và được đóng gói thế nào ở từng lớp.

## 3. Cấu Hình Thiết Bị

| Tab | Dùng cho |
| --- | --- |
| Physical | Gắn module, bật tắt nguồn |
| Config | Cấu hình bằng giao diện |
| CLI | Gõ lệnh IOS |
| Desktop | IP, command prompt, trình duyệt trên PC |

## 4. Chấm Bài

File `.pka` có mục **Check Results** so cấu hình của bạn với đáp án. File `.pkt` là mô phỏng thường, không chấm.

## 5. Thành Phần Mạng

| Thiết bị | Làm gì |
| --- | --- |
| Router | Chuyển gói giữa các mạng theo địa chỉ IP |
| Switch Layer 2 | Chuyển frame theo địa chỉ MAC trong một mạng |
| Switch Layer 3 | Vừa chuyển frame, vừa định tuyến giữa VLAN |
| Firewall thế hệ mới, IPS | Lọc theo ứng dụng và người dùng, phát hiện và chặn tấn công |
| Access point | Nối client không dây vào mạng có dây |
| Controller | Quản lý tập trung nhiều thiết bị hoặc AP |
| Endpoint, server | Thiết bị dùng dịch vụ và cung cấp dịch vụ |

**PoE** cấp điện qua cáp mạng cho AP, điện thoại IP, camera: 802.3af (15,4 W), 802.3at (30 W), 802.3bt (60 đến 90 W).

## 6. Kiến Trúc Mạng

| Kiểu | Đặc điểm |
| --- | --- |
| Three-tier | Access, distribution, core. Dùng cho campus lớn |
| Two-tier (collapsed core) | Gộp distribution và core |
| Spine-leaf | Mỗi leaf nối tới mọi spine, hai máy bất kỳ cách nhau số hop như nhau. Dùng trong data center |
| SOHO | Một thiết bị làm router, switch, AP, firewall |
| WAN | Nối các site ở xa nhau |

**On-premises** là tự đặt và vận hành hạ tầng. **Cloud** là thuê: IaaS (máy ảo, mạng), PaaS (nền tảng), SaaS (phần mềm).

## 7. Ảo Hóa

- **Hypervisor** chạy nhiều máy ảo trên một máy thật. Type 1 chạy thẳng trên phần cứng (ESXi, Hyper-V), type 2 chạy trên hệ điều hành (VirtualBox, VMware Workstation).
- **Máy ảo** có hệ điều hành riêng. **Container** dùng chung kernel với máy chủ nên nhẹ và khởi động nhanh hơn.
- **VRF** tách một router thành nhiều bảng định tuyến độc lập, các VRF được dùng trùng địa chỉ.

## 8. Tham Khảo

- Menu Help của Cisco Packet Tracer.
- [Cisco Networking Academy](https://www.netacad.com/)
