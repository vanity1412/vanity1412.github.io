---
layout: page-toc
title: "CCNA - Tự động hóa, controller và AI"
permalink: /writeups/ccna-theory/tu-dong-hoa-va-ai/
toc: true
---

Phần này ứng với mục 6 của đề cương CCNA v1.1 và mục 5 của v2.0. Các lab Packet Tracer trong blog không có bài nào cho phần này.

## 1. Vì Sao Tự Động Hóa

Cấu hình tay từng thiết bị thì chậm, dễ lệch nhau và khó kiểm soát thay đổi. Tự động hóa cho cấu hình nhất quán, làm nhanh trên nhiều thiết bị và lưu được lịch sử.

## 2. Cách Quản Lý Mạng

| Cách | Đặc điểm |
| --- | --- |
| Device-based | SSH vào từng thiết bị |
| Cloud-based | Quản lý qua dịch vụ trên cloud |
| Controller-based | Controller ra lệnh cho toàn mạng |
| Automation-based | Script, playbook chạy lặp lại được |
| Infrastructure as code | Mạng được mô tả bằng file, quản lý phiên bản như mã nguồn |

## 3. SDN Và Controller

| Plane | Việc |
| --- | --- |
| Data | Chuyển gói |
| Control | Quyết định đường đi: định tuyến, STP, ARP |
| Management | SSH, SNMP, API |

SDN gom một phần control plane về controller.

- **Northbound API:** ứng dụng nói chuyện với controller, thường là REST.
- **Southbound API:** controller nói chuyện với thiết bị: NETCONF, RESTCONF, OpenFlow, SSH.
- **Underlay:** mạng vật lý lo kết nối IP. **Overlay:** mạng ảo dựng bằng tunnel, ví dụ VXLAN. **Fabric:** cả hai được quản lý như một khối.

Cisco SD-Access dùng LISP cho control plane, VXLAN cho data plane, do Catalyst Center quản lý.

## 4. REST API

| CRUD | HTTP verb |
| --- | --- |
| Create | POST |
| Read | GET |
| Update | PUT, PATCH |
| Delete | DELETE |

REST không lưu trạng thái giữa các request. Xác thực hay dùng: basic, API key, bearer token, OAuth. Mã trả về: `200` thành công, `201` đã tạo, `401` chưa xác thực, `403` không đủ quyền, `404` không thấy, `500` lỗi phía server.

## 5. JSON

```json
{
  "hostname": "R1",
  "interfaces": [
    { "name": "GigabitEthernet0/0", "ip": "192.168.1.1", "enabled": true }
  ],
  "uptime": 3600
}
```

`{}` là object gồm các cặp key và value, `[]` là mảng. Key luôn là chuỗi trong nháy kép. Value là chuỗi, số, `true`, `false`, `null`, object hoặc mảng. Không được có dấu phẩy thừa và không có chú thích.

## 6. Ansible Và Terraform

| | Ansible | Terraform |
| --- | --- | --- |
| Mạnh về | Cấu hình thiết bị đã có | Tạo và quản lý hạ tầng |
| Cách viết | Playbook YAML | HCL, khai báo trạng thái mong muốn |
| Kết nối | Không cần agent, qua SSH hoặc API | Qua API của provider |
| Trạng thái | Không giữ file state | Giữ file state |

```yaml
- name: Xem cong tren router
  hosts: routers
  gather_facts: false
  tasks:
    - cisco.ios.ios_command:
        commands:
          - show ip interface brief
      register: ket_qua
    - ansible.builtin.debug:
        var: ket_qua.stdout_lines
```

## 7. AI Trong Vận Hành Mạng

| Loại | Làm gì |
| --- | --- |
| Machine learning | Học từ dữ liệu, ví dụ tìm bất thường trong traffic |
| Predictive AI | Dự đoán, ví dụ link sắp đầy |
| Generative AI | Sinh văn bản, cấu hình, giải thích log |
| Agentic AI | Tự lập kế hoạch, gọi công cụ và làm nhiều bước theo mục tiêu |

Agentic AI cần giới hạn quyền, ghi lại hành động và người duyệt trước khi đổi cấu hình thật.

## 8. Viết Prompt Cho Công Việc Mạng

| Thành phần | Ví dụ |
| --- | --- |
| Persona | "Bạn là kỹ sư mạng vận hành Cisco IOS XE" |
| Instructions | "Tìm lý do OSPF không lên neighbor" |
| Context | Output `show`, sơ đồ, thay đổi gần đây |
| Output format | "Trả lời bằng bảng: nguyên nhân, lệnh kiểm tra, cách sửa" |
| Data classification | Xác định dữ liệu được phép gửi đi |

Trước khi dán cấu hình vào công cụ AI công cộng, xóa mật khẩu, community string, khóa và địa chỉ nhạy cảm. Kết quả AI trả về phải được kiểm tra rồi mới áp dụng.

## 9. Tham Khảo

- [Cisco: thời điểm đổi sang CCNA v2.0](https://blogs.cisco.com/learning/stay-on-track-get-certified-before-the-ccna-refresh)
