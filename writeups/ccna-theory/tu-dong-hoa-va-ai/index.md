---
layout: page-toc
title: "CCNA - Tự động hóa và lập trình mạng"
permalink: /writeups/ccna-theory/tu-dong-hoa-va-ai/
toc: true
---

Bài này ứng với mục 6 của đề cương CCNA v1.1 (Automation and Programmability) và mục 5 của v2.0. Phần này chiếm khoảng 10% đề, chủ yếu hỏi khái niệm, đọc JSON và phân biệt công cụ. Blog chưa có lab Packet Tracer cho phần này, các đoạn lệnh bên dưới là ví dụ minh họa, chưa chạy trên thiết bị thật.

## 1. Vì Sao Cần Tự Động Hóa

Cấu hình tay từng thiết bị bằng CLI có bốn vấn đề: chậm, dễ gõ sai, các thiết bị dần lệch cấu hình với nhau (**configuration drift**) và khó biết ai đổi gì. Tự động hóa giải quyết bằng cách mô tả cấu hình một lần rồi áp dụng lặp lại.

| Thủ công | Tự động hóa |
| --- | --- |
| Đăng nhập từng máy | Chạy một lần cho cả nhóm |
| Mỗi người một kiểu | Dùng template chung |
| Kiểm tra bằng mắt | Script so với cấu hình chuẩn |
| Lỗi phát hiện muộn | Kiểm tra trước và sau khi đổi |

## 2. Ba Mặt Phẳng Của Thiết Bị Mạng

| Plane | Việc | Ví dụ |
| --- | --- | --- |
| Data (forwarding) | Chuyển frame, gói tin | Tra bảng MAC, bảng route, NAT, ACL, gắn tag 802.1Q |
| Control | Xây dựng thông tin để data plane dùng | OSPF, STP, ARP, học MAC |
| Management | Quản trị thiết bị | SSH, Telnet, SNMP, syslog, NETCONF, REST API |

Data plane chạy bằng phần cứng (ASIC, bảng TCAM) nên nhanh. Control plane chạy trên CPU.

## 3. Mạng Truyền Thống Và Mạng Dùng Controller

| | Truyền thống | Dùng controller |
| --- | --- | --- |
| Control plane | Nằm trên từng thiết bị | Tập trung một phần hoặc toàn bộ |
| Cấu hình | CLI từng thiết bị | Đặt ý định (intent) tại controller |
| Cái nhìn toàn mạng | Ghép từ nhiều nguồn | Controller có sẵn |
| Thay đổi | Chậm, dễ lệch | Nhất quán |
| Rủi ro mới | | Controller thành điểm quan trọng, cần dự phòng |

**Intent-based networking:** người quản trị nói muốn gì ("nhóm kế toán không được vào máy chủ phát triển"), controller tự sinh cấu hình và kiểm tra mạng có làm đúng không.

## 4. SDN Và Kiến Trúc Controller

```text
  Ứng dụng, script, hệ thống ticket
              │  Northbound API (REST, JSON)
        ┌─────┴──────┐
        │ Controller │
        └─────┬──────┘
              │  Southbound API (NETCONF, RESTCONF, SSH, SNMP, OpenFlow)
     Switch, router, AP, WLC
```

- **Northbound API (NBI):** ứng dụng nói chuyện với controller.
- **Southbound API (SBI):** controller nói chuyện với thiết bị.

Mẹo nhớ: nhìn controller ở giữa, hướng "bắc" là phía ứng dụng, hướng "nam" là phía thiết bị.

### Underlay, Overlay Và Fabric

- **Underlay:** mạng vật lý và định tuyến IP giữa các thiết bị. Nhiệm vụ là để mọi switch đến được nhau.
- **Overlay:** mạng ảo dựng bằng tunnel chạy trên underlay. Người dùng và chính sách nằm ở đây.
- **Fabric:** underlay và overlay được quản lý như một khối.

### Cisco SD-Access

| Phần | Công nghệ |
| --- | --- |
| Controller | Catalyst Center (tên cũ DNA Center) |
| Control plane của fabric | **LISP**: tra thiết bị đầu cuối đang nằm sau switch nào |
| Data plane | **VXLAN**: đóng gói frame trong UDP để tạo tunnel |
| Chính sách | **SGT** (Scalable Group Tag): phân quyền theo nhóm thay vì theo IP |

Vai trò trong fabric: **edge node** nối người dùng, **border node** nối ra ngoài fabric, **control plane node** giữ bảng ánh xạ của LISP.

### Controller Hay Gặp Của Cisco

| Sản phẩm | Quản lý |
| --- | --- |
| Catalyst Center | Mạng campus, SD-Access |
| Catalyst SD-WAN (vManage) | Kết nối WAN giữa các chi nhánh |
| APIC | Data center chạy ACI |
| Meraki Dashboard | Thiết bị Meraki, quản lý trên cloud |
| WLC | Access point |

## 5. REST API

**API** là cách để phần mềm này gọi phần mềm khác. **REST** là kiểu thiết kế API chạy trên HTTP hoặc HTTPS.

Đặc điểm cần nhớ:

- **Client-server:** bên gọi và bên phục vụ tách nhau.
- **Stateless:** server không nhớ request trước, mỗi request phải tự mang đủ thông tin, gồm cả xác thực.
- **Cacheable:** câu trả lời có thể ghi rõ là được lưu đệm hay không.
- **Uniform interface:** mỗi tài nguyên có một URI, thao tác bằng HTTP verb.

### CRUD Và HTTP Verb

| CRUD | Verb | Ví dụ |
| --- | --- | --- |
| Create | POST | Tạo VLAN mới |
| Read | GET | Lấy danh sách thiết bị |
| Update | PUT (thay toàn bộ), PATCH (sửa một phần) | Đổi mô tả cổng |
| Delete | DELETE | Xóa một route |

### Cấu Trúc URI

```text
https://controller.example.com/api/v1/devices?hostname=R1
└─┬─┘   └─────────┬─────────┘└──────┬──────┘ └────┬────┘
scheme         authority           path         query
```

### Xác Thực

| Kiểu | Cách làm |
| --- | --- |
| Basic | Gửi username và password mã hóa Base64 ở header. Base64 không phải mã hóa bảo mật, bắt buộc dùng HTTPS |
| API key | Một chuỗi cố định cấp cho ứng dụng |
| Token (Bearer) | Đăng nhập một lần, nhận token có thời hạn, gửi kèm các request sau |
| OAuth 2.0 | Cấp quyền giới hạn cho ứng dụng thay mặt người dùng |

Ví dụ với Catalyst Center: lấy token rồi dùng token trong header `X-Auth-Token`.

```text
POST https://<controller>/dna/system/api/v1/auth/token      (Basic auth)
GET  https://<controller>/dna/intent/api/v1/network-device  (header X-Auth-Token)
```

### Mã Trả Về

| Mã | Nghĩa |
| --- | --- |
| 200 | Thành công |
| 201 | Đã tạo |
| 204 | Thành công, không có nội dung |
| 400 | Request sai |
| 401 | Chưa xác thực |
| 403 | Đã xác thực nhưng không đủ quyền |
| 404 | Không tìm thấy |
| 500 | Lỗi phía server |

Nhóm `2xx` là thành công, `4xx` lỗi phía client, `5xx` lỗi phía server.

## 6. Định Dạng Dữ Liệu: JSON, YAML, XML

### JSON

```json
{
  "hostname": "R1",
  "uptime": 3600,
  "active": true,
  "vlans": [10, 20],
  "interfaces": [
    { "name": "GigabitEthernet0/0", "ip": "192.168.1.1", "description": null }
  ]
}
```

| Ký hiệu | Tên | Ghi nhớ |
| --- | --- | --- |
| `{ }` | Object | Các cặp `"key": value`, cách nhau bằng dấu phẩy |
| `[ ]` | Array | Danh sách có thứ tự |
| `"..."` | String | Bắt buộc nháy kép |
| `3600`, `true`, `null` | Number, boolean, null | Không đặt trong nháy |

Lỗi hay gặp trong câu hỏi: thiếu ngoặc, thừa dấu phẩy ở phần tử cuối, key không có nháy kép, dùng nháy đơn. JSON không có chú thích và không quan tâm thụt dòng.

Đọc ví dụ trên: `interfaces[0].ip` là `192.168.1.1`. Đoạn này có 5 key ở cấp ngoài cùng.

### YAML

```yaml
---
hostname: R1
active: true
vlans:
  - 10
  - 20
interfaces:
  - name: GigabitEthernet0/0
    ip: 192.168.1.1
```

YAML dùng **thụt dòng bằng dấu cách** để thể hiện cấp, không dùng tab. Danh sách bắt đầu bằng `- `. Có chú thích bằng `#`. Đây là định dạng của Ansible playbook.

### XML

```xml
<device>
  <hostname>R1</hostname>
  <vlan>10</vlan>
  <vlan>20</vlan>
</device>
```

XML dùng thẻ mở và đóng, là định dạng của NETCONF.

## 7. NETCONF, RESTCONF Và YANG

| | NETCONF | RESTCONF |
| --- | --- | --- |
| Truyền qua | SSH, TCP 830 | HTTPS, TCP 443 |
| Dữ liệu | XML | JSON hoặc XML |
| Thao tác | RPC: `get`, `get-config`, `edit-config`, `commit`, `lock` | GET, POST, PUT, PATCH, DELETE |

**YANG** là ngôn ngữ mô tả cấu trúc dữ liệu: cấu hình nào tồn tại, kiểu gì, lồng nhau ra sao. NETCONF và RESTCONF vận chuyển dữ liệu theo mô hình YANG. Nhờ vậy script đọc được dữ liệu có cấu trúc, không phải cắt chữ từ output của `show`.

## 8. Ansible, Puppet, Chef Và Terraform

Đề cương v1.1 gọi tên **Ansible và Terraform**, v2.0 gọi tên **Ansible**. Puppet và Chef thuộc đề cương cũ, nên biết để phân biệt.

| | Ansible | Puppet | Chef | Terraform |
| --- | --- | --- | --- | --- |
| Agent | Không cần | Thường cần | Thường cần | Không cần |
| Mô hình | Push | Pull | Pull | Push |
| File mô tả | Playbook | Manifest | Recipe, cookbook | File cấu hình |
| Ngôn ngữ | YAML | Puppet DSL | Ruby | HCL |
| Kết nối | SSH, NETCONF, API | HTTPS, TCP 8140 | HTTPS | API của provider |
| Mạnh về | Cấu hình thiết bị | Giữ máy đúng trạng thái | Giữ máy đúng trạng thái | Tạo và quản lý hạ tầng |

- **Push:** máy điều khiển chủ động đẩy xuống thiết bị.
- **Pull:** agent trên thiết bị định kỳ hỏi server để lấy cấu hình.
- **Agentless** hợp với thiết bị mạng vì nhiều thiết bị không cài được phần mềm.
- **Idempotent:** chạy nhiều lần cho cùng kết quả. Nếu cấu hình đã đúng thì không đổi gì.

### Thành Phần Của Ansible

| Thành phần | Là gì |
| --- | --- |
| Control node | Máy cài Ansible và chạy playbook |
| Inventory | Danh sách thiết bị, chia nhóm |
| Module | Đơn vị làm một việc, ví dụ `cisco.ios.ios_config` |
| Task | Một lần gọi module |
| Play | Danh sách task cho một nhóm thiết bị |
| Playbook | File YAML chứa một hoặc nhiều play |
| Variable, template | Giá trị thay đổi theo thiết bị, template viết bằng Jinja2 |

```ini
# inventory.ini
[routers]
R1 ansible_host=192.168.1.1
R2 ansible_host=192.168.1.2

[routers:vars]
ansible_network_os=cisco.ios.ios
ansible_connection=ansible.netcommon.network_cli
```

```yaml
# ntp.yml
- name: Dat NTP server cho router
  hosts: routers
  gather_facts: false
  tasks:
    - name: Cau hinh NTP
      cisco.ios.ios_config:
        lines:
          - ntp server 192.168.20.254
        save_when: modified
```

```text
ansible-playbook -i inventory.ini ntp.yml --check    (chạy thử)
ansible-playbook -i inventory.ini ntp.yml            (chạy thật)
```

Không ghi mật khẩu vào file. Dùng `ansible-vault` hoặc nhập lúc chạy bằng `--ask-pass`.

### Terraform

Quy trình ba bước: `terraform init` tải provider, `terraform plan` xem sẽ thay đổi gì, `terraform apply` thực hiện. File **state** ghi lại những gì Terraform đang quản lý.

**Infrastructure as Code:** hạ tầng được mô tả bằng file, lưu trong Git, có lịch sử, có người duyệt trước khi áp dụng.

## 9. AI Và Machine Learning

| Loại | Làm gì | Ví dụ trong mạng |
| --- | --- | --- |
| Machine learning | Học mẫu từ dữ liệu | Phát hiện traffic bất thường |
| Predictive AI | Dự đoán việc sắp xảy ra | Link sắp đầy, thiết bị sắp lỗi |
| Generative AI | Sinh nội dung mới | Giải thích log, viết nháp cấu hình |
| Agentic AI | Tự lập kế hoạch và gọi công cụ qua nhiều bước | Tự kiểm tra, đề xuất và sửa sự cố |

Ba kiểu học máy: **supervised** (dữ liệu có nhãn), **unsupervised** (không nhãn, tự gom nhóm), **reinforcement** (học qua thưởng phạt).

Rủi ro: AI có thể trả lời sai nhưng nghe rất chắc chắn, và dữ liệu gửi đi có thể lộ. Cần kiểm tra lại, giới hạn quyền và có người duyệt trước khi đổi cấu hình thật.

### Viết Prompt (v2.0)

| Thành phần | Ví dụ |
| --- | --- |
| Persona | "Bạn là kỹ sư mạng vận hành Cisco IOS XE" |
| Instructions | "Tìm lý do OSPF không lên neighbor" |
| Context | Output `show`, sơ đồ, thay đổi gần đây |
| Output format | "Trả lời bằng bảng: nguyên nhân, lệnh kiểm tra, cách sửa" |
| Data classification | Xác định dữ liệu nào được phép gửi đi |

Xóa mật khẩu, community string, khóa và địa chỉ nhạy cảm trước khi dán cấu hình vào công cụ AI công cộng.

## 10. Câu Hỏi Tự Kiểm Tra

1. API giữa ứng dụng và controller gọi là gì?
2. LISP và VXLAN làm việc gì trong SD-Access?
3. Định tuyến OSPF thuộc plane nào? SSH thuộc plane nào?
4. HTTP verb nào tương ứng với Read và Delete?
5. Khác nhau giữa mã 401 và 403?
6. Công cụ nào dùng agentless và push?
7. File mô tả của Puppet và Chef tên gì?
8. NETCONF và RESTCONF dùng port nào?
9. `{"vlans": [10, 20,]}` sai ở đâu?
10. Stateless nghĩa là gì?
11. Underlay và overlay khác nhau thế nào?
12. Idempotent nghĩa là gì?

| Câu | Đáp án |
| --- | --- |
| 1 | Northbound API |
| 2 | LISP làm control plane (tra vị trí), VXLAN làm data plane (đóng gói) |
| 3 | OSPF thuộc control plane, SSH thuộc management plane |
| 4 | GET và DELETE |
| 5 | 401 chưa xác thực, 403 đã xác thực nhưng không có quyền |
| 6 | Ansible |
| 7 | Puppet dùng manifest, Chef dùng recipe và cookbook |
| 8 | NETCONF TCP 830, RESTCONF TCP 443 |
| 9 | Thừa dấu phẩy sau `20` |
| 10 | Server không giữ trạng thái giữa các request |
| 11 | Underlay là mạng vật lý và IP, overlay là mạng ảo chạy bằng tunnel bên trên |
| 12 | Chạy nhiều lần vẫn cho cùng một trạng thái |

## 11. Tham Khảo

- [Cisco Press: công cụ quản lý cấu hình](https://www.ciscopress.com/articles/article.asp?p=3100057&seqNum=3)
- [Cisco: triển khai SD-Access bằng Catalyst Center](https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center/cisco-validated-solution-profiles/validated-profile-sda-deployment.html)
- [Cisco DevNet: nhập môn network programmability](https://blogs.cisco.com/cisco-devnet/intro-to-programmability-3)
- [RFC 6241 - NETCONF](https://www.rfc-editor.org/rfc/rfc6241), [RFC 8040 - RESTCONF](https://www.rfc-editor.org/rfc/rfc8040), [RFC 8259 - JSON](https://www.rfc-editor.org/rfc/rfc8259)
