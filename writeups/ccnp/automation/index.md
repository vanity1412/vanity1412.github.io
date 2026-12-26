---
layout: page-toc
title: "CCNP - Network Automation"
permalink: /writeups/ccnp/automation/
toc: true
---

Config và lệnh trong trang này **chưa được chạy trên thiết bị**; hãy thử trong lab trước. Ý nghĩa các ghi chú trong bảng tài nguyên nằm ở [trang lộ trình](/writeups/ccnp/lo-trinh/#quy-ước-đánh-dấu).

## Hiểu Nhanh Trước Khi Đọc

Sửa một dòng config trên một router thì gõ tay là xong. Làm trên 200 router thì dễ sót và khó biết đã sót ở đâu. Automation trước hết là để máy đọc, so sánh và báo chỗ lệch, sau đó mới tới chuyện để máy sửa.

## 1. Đi Theo Mức Rủi Ro

| Bước | Việc | Rủi ro |
| --- | --- | --- |
| 1 | Đọc trạng thái | Gần như không |
| 2 | So với trạng thái mong đợi | Không |
| 3 | Sinh config, chưa đẩy | Không |
| 4 | Đẩy config có diff và rollback | Cao |
| 5 | Pipeline tự động | Cần kiểm thử tốt |

Phần lớn giá trị nằm ở bước 1 và 2.

## 2. Bộ Công Cụ

| Công cụ | Dùng để |
| --- | --- |
| Python | Ngôn ngữ nền |
| Netmiko | SSH và chạy lệnh CLI |
| Genie, ntc-templates (TextFSM) | Biến output `show` thành dữ liệu |
| YAML | Nguồn sự thật |
| Jinja2 | Template config |
| Nornir | Chạy song song nhiều thiết bị |
| NAPALM | API chung, xem diff, rollback |
| Ansible | Playbook, không cần agent |
| ncclient, gnmic | NETCONF và gNMI |
| Git | Lịch sử và review |

Ansible, SaltStack, Puppet và Chef đều **idempotent**: chạy lần hai mà không có gì lệch thì không đổi gì.

| | Ansible | SaltStack | Puppet, Chef |
| --- | --- | --- | --- |
| Agent trên thiết bị | Không | Có hoặc không | Thường có |
| Ngôn ngữ viết | YAML | YAML + Jinja2 | Ruby DSL |
| Kiểu | Push | Push | Pull |
| Tên gọi | Playbook, inventory | Master, minion | Manifest; recipe, cookbook |

Với router, Ansible dễ bắt đầu nhất vì chỉ cần SSH hoặc NETCONF.

### Netmiko: Các Hàm Dùng Nhiều

| Hàm | Dùng khi |
| --- | --- |
| `send_command` | Lệnh `show` |
| `send_config_set` | Đẩy một danh sách lệnh config |
| `send_config_from_file` | Đẩy config từ file |
| `save_config` | Lưu config trên IOS |
| `commit` | Bắt buộc với IOS XR và Junos |

Quên `commit` trên IOS XR là lỗi kinh điển: script báo chạy xong mà router không đổi gì.

## 3. Đọc Trạng Thái Và So Với Nguồn Sự Thật

```yaml
# expected.yaml
R1:
  host: 192.0.2.11
  isis_neighbors: [R2, R3]
```

```python
import os, sys, yaml
from netmiko import ConnectHandler

expected = yaml.safe_load(open("expected.yaml"))
failed = False

for name, device in expected.items():
    try:
        with ConnectHandler(device_type="cisco_ios", host=device["host"],
                            username=os.environ["NET_USER"],
                            password=os.environ["NET_PASS"]) as conn:
            rows = conn.send_command("show isis neighbors", use_textfsm=True)
    except Exception as error:
        print(f"{name}: không đọc được ({error})")
        failed = True
        continue

    if not isinstance(rows, list):
        print(f"{name}: parser không hiểu output")
        failed = True
        continue

    up = {r["system_id"] for r in rows if r["state"] == "UP"}
    missing = set(device["isis_neighbors"]) - up
    if missing:
        print(f"{name}: thiếu neighbor {sorted(missing)}")
        failed = True

sys.exit(1 if failed else 0)
```

Đoạn này là ví dụ, **chưa chạy với thiết bị**. Tên trường phụ thuộc template của parser, hãy in `rows` ra xem trước. Ba điểm nên giữ: mật khẩu lấy từ biến môi trường, không đọc được phải tính là lỗi, và mã thoát khác 0 để pipeline bắt được.

## 4. Sinh Config Bằng Jinja2

```text
{% raw %}{% for i in interfaces %}
interface {{ i.name }}
 ip address {{ i.ip }} {{ i.mask }}
 ip router isis CORE
 isis network point-to-point
 isis metric {{ i.metric | default(10) }}
{% endfor %}{% endraw %}
```

Dữ liệu (địa chỉ, metric) nằm trong YAML, hình dạng config nằm trong template.

File dữ liệu đi kèm:

```yaml
interfaces:
  - {name: GigabitEthernet1, ip: 10.1.2.1, mask: 255.255.255.252}
  - {name: GigabitEthernet2, ip: 10.1.3.1, mask: 255.255.255.252, metric: 50}
```

Thêm router mới chỉ là thêm file YAML. Đổi chuẩn cấu hình chỉ là sửa một template. Lưu cả hai trong Git thì mỗi thay đổi đều có người review.

### Playbook Ansible

```yaml
- name: NTP chuẩn cho router
  hosts: core
  gather_facts: false
  connection: ansible.netcommon.network_cli
  tasks:
    - name: Khai NTP server
      cisco.ios.ios_config:
        lines:
          - ntp server 192.0.2.10
          - ntp server 192.0.2.11
        save_when: modified
```

Chạy thử bằng `ansible-playbook ntp.yml --check --diff` để xem sẽ đổi gì mà chưa đổi. Mật khẩu để trong Ansible Vault, không để trong inventory.

## 5. NETCONF, RESTCONF Và gNMI

[![NETCONF, RESTCONF và gNMI cùng dựa trên mô hình YANG](/assets/img/diagrams/auto-api.svg)](/assets/img/diagrams/auto-api.svg)

| | NETCONF | RESTCONF | gNMI |
| --- | --- | --- | --- |
| Truyền qua | SSH 830 | HTTPS 443 | gRPC |
| Mã hóa | XML | JSON, XML | Protobuf, JSON |
| Mạnh về | Candidate, commit, lock | Đơn giản | Telemetry dạng stream |

Cả ba dùng chung mô hình **YANG**. Nhớ vai trò: YANG nói dữ liệu **có hình gì**, XML hay JSON là cách **viết ra**, NETCONF hay RESTCONF là cách **chở đi**.

### Đọc Một Mô Hình YANG

```text
module: cua-hang
  +--rw cua-hang
     +--rw router* [ten]
        +--rw ten         string
        +--rw loopback    inet:ipv4-address
        +--rw mtu?        uint16
        +--ro uptime?     uint32
```

- `container` gom nhóm, `list` là danh sách, `leaf` là một giá trị.
- `*` là danh sách, `[ten]` là khóa của nó, `?` là không bắt buộc.
- `rw` là config, `ro` là trạng thái chỉ đọc.
- Kiểu dữ liệu tự chặn lỗi: gửi `mtu: abc` thì bị từ chối trước khi đụng tới router.

Có ba nguồn mô hình: **native** của hãng (đủ tính năng nhất), **IETF**, và **OpenConfig** (dùng chung nhiều hãng, nhưng thiếu tính năng riêng). Công cụ `pyang -f tree` in ra dạng cây như trên.

### NETCONF Từng Bước

1. Mở SSH tới port 830, hai bên gửi `hello` kèm danh sách mô hình hỗ trợ.
2. `lock` kho config để không ai sửa cùng lúc.
3. `edit-config` vào **candidate**.
4. `validate`, rồi `commit`. Hỏng thì `discard-changes`.
5. `unlock`.

Trong lúc bị lock, người khác gõ `configure terminal` sẽ bị từ chối.

```python
import os
from ncclient import manager

config = """
<config>
 <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
  <interface>
   <name>GigabitEthernet2</name>
   <description>to-P1</description>
  </interface>
 </interfaces>
</config>
"""

with manager.connect(host="192.0.2.11", port=830,
                     username=os.environ["NET_USER"],
                     password=os.environ["NET_PASS"]) as m:
    with m.locked("candidate"):
        m.edit_config(target="candidate", config=config)
        m.validate(source="candidate")
        m.commit()
```

IOS XE mặc định không có candidate, phải bật `netconf-yang feature candidate-datastore`. IOS XR và Junos có sẵn. Ví dụ này cũng chưa chạy với thiết bị.

### RESTCONF

Đường dẫn chính là đường đi trong cây YANG:

```text
https://192.0.2.11/restconf/data/ietf-interfaces:interfaces/interface=Loopback99
```

| HTTP | Làm gì |
| --- | --- |
| GET | Đọc |
| POST | Tạo mới |
| PATCH | **Thêm vào** cái đang có |
| PUT | **Thay hẳn** cái đang có |
| DELETE | Xóa |

PUT và PATCH dễ nhầm và nhầm thì đau. Loopback99 đang có địa chỉ A. PATCH địa chỉ IPv6 B thì có cả A lẫn B. PUT địa chỉ B thì chỉ còn B.

RESTCONF không có lock, candidate hay commit. Thay đổi lớn trên nhiều thiết bị nên dùng NETCONF.

```text
! Bật trên IOS XE
netconf-yang
restconf
ip http secure-server
```

```text
! Bật NETCONF trên IOS XR
ssh server v2
ssh server netconf
netconf-yang agent ssh
```

## 6. SNMP Và Telemetry

| | SNMP polling | Model-driven telemetry |
| --- | --- | --- |
| Kiểu | Hỏi định kỳ (pull) | Thiết bị đẩy (push) |
| Chu kỳ | Thường vài phút | Vài giây |
| Dữ liệu | MIB, OID | Đường dẫn YANG |

Polling 5 phút dễ bỏ lỡ một đợt nghẽn 20 giây. Đó là lý do chính để chuyển sang telemetry.

- **Dial-out:** subscription khai sẵn trên router, router tự gọi tới collector. Còn nguyên sau reload.
- **Dial-in:** collector gọi vào router để đăng ký. Mất phiên là mất subscription.

Cả hai kiểu đều do **router đẩy** dữ liệu. Chúng chỉ khác ở bên nào mở kết nối.

- **Periodic** hợp với số đếm như lưu lượng, CPU.
- **On-change** hợp với trạng thái như interface, neighbor.

```text
! IOS XE, dial-out, 5 giây một lần
telemetry ietf subscription 101
 encoding encode-kvgpb
 filter xpath /process-cpu-ios-xe-oper:cpu-usage/cpu-utilization/five-seconds
 stream yang-push
 update-policy periodic 500
 receiver ip address 192.0.2.50 57500 protocol grpc-tcp
```

Đơn vị của `periodic` là 1/100 giây, nên 500 là 5 giây.

**NetFlow/IPFIX** cho biết ai nói chuyện với ai. Bảy trường xác định một flow: IP nguồn, IP đích, port nguồn, port đích, giao thức, ToS, interface vào. Flow chỉ có một chiều, nên một phiên TCP là hai flow. **Syslog** cho biết sự kiện.

## 7. NSO: Quản Lý Cả Mạng Như Một Thiết Bị

[![NSO quản lý thiết bị qua NED và giữ bản sao cấu hình](/assets/img/diagrams/auto-nso.svg)](/assets/img/diagrams/auto-nso.svg)

Script và Ansible làm việc với từng router. **Cisco NSO** nhìn theo **dịch vụ**.

```text
"L3VPN cho khách A, 3 site"
        |
       NSO  -- giữ config mọi thiết bị trong CDB, mô hình YANG
     /  |  \
   NED NED NED   -- driver cho từng hãng
   XE   XR  Junos
```

- **Service:** bạn khai ý định, NSO tính ra config cho từng PE.
- **Transaction:** một router lỗi thì toàn bộ được trả lại, không có cảnh hai PE xong, một PE chưa.
- **Gỡ dịch vụ sạch:** NSO nhớ dịch vụ đã sinh ra dòng nào.
- Sửa tay trên router thì CDB bị lệch, phải `sync-from`.

## 8. Pipeline

```text
sửa YAML -> commit Git -> kiểm tra cú pháp -> sinh config
   -> thử trong lab ảo -> người duyệt -> đẩy từng nhóm nhỏ
   -> kiểm tra sau thay đổi -> sai thì rollback
```

Đẩy vài router trước, kiểm tra, rồi mới đẩy tiếp. Script chạy đúng mà dữ liệu sai thì nó làm hỏng 200 router rất nhanh và rất đều.

## Theo Đề AUTOCOR: Terraform, CI/CD, Kiểm Chứng, MCP

Các ví dụ trong mục này **chưa được chạy**. Đối chiếu tên resource và tham số với tài liệu của đúng phiên bản provider, thư viện bạn cài.

### Terraform

Terraform mô tả **trạng thái muốn có**. Nó so với **state file**, in ra kế hoạch thay đổi, rồi mới áp dụng.

```hcl
terraform {
  required_providers {
    iosxe = {
      source = "CiscoDevNet/iosxe"
    }
  }
}

variable "password" {
  type      = string
  sensitive = true
}

provider "iosxe" {
  url      = "https://192.0.2.10"
  username = "automation"
  password = var.password
}

resource "iosxe_vlan" "users" {
  vlan_id = 10
  name    = "USERS"
}
```

```bash
terraform init      # tải provider
terraform plan      # xem sẽ đổi gì
terraform apply     # áp dụng
terraform destroy   # gỡ những gì Terraform đã tạo
```

State file có thể chứa bí mật: không commit, nên để ở backend có khóa. Ai đó sửa tay trên thiết bị thì `plan` sẽ lộ ra phần **drift**.

| | Ansible | Terraform |
| --- | --- | --- |
| Kiểu | Chạy task theo thứ tự | Khai báo trạng thái |
| Trạng thái | Không lưu | Có state file |
| Hợp với | Cấu hình, thao tác vận hành | Tạo và quản lý vòng đời tài nguyên |

### Git cần thuộc

| Lệnh | Làm gì |
| --- | --- |
| `git merge --squash feature` | Gộp mọi commit của nhánh thành một thay đổi |
| `git cherry-pick <sha>` | Lấy riêng một commit sang nhánh hiện tại |
| `git reset` | Dời con trỏ nhánh, viết lại lịch sử cục bộ |
| `git revert <sha>` | Tạo commit mới đảo ngược, an toàn cho nhánh đã push |

### Pipeline GitLab CI

```yaml
stages: [build, prevalidate, deploy, postvalidate]

build:
  stage: build
  script:
    - pip install -r requirements.txt
    - python render.py
  artifacts:
    paths: [configs/]

prevalidate:
  stage: prevalidate
  script:
    - ansible-playbook site.yml --check --diff

deploy:
  stage: deploy
  script:
    - ansible-playbook site.yml
  when: manual
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

postvalidate:
  stage: postvalidate
  script:
    - python verify.py
```

Pipeline đỏ thì đọc log của **job đầu tiên** bị lỗi: thiếu thư viện, sai phiên bản, hay test không đạt. Mật khẩu để trong CI/CD variables, không ghi vào file.

### Docker Compose

```yaml
services:
  netbox-proxy:
    image: nginx:stable
    ports: ["8080:80"]
    networks: [front]
  worker:
    build: .
    volumes: ["./configs:/app/configs"]
    networks: [front]
    depends_on: [netbox-proxy]
networks:
  front:
```

`services` là các container, `ports` là `máy_chủ:container`, `volumes` giữ dữ liệu ngoài container, các service chung `networks` gọi nhau bằng **tên service**.

### Source of truth

Một nơi ghi **mạng phải như thế nào** (NetBox, Nautobot, hoặc YAML trong Git). Script đọc từ đó để sinh config, rồi so thiết bị thật với nó. Sửa thiết bị mà không sửa nguồn thì lần chạy sau sẽ ghi đè.

### Kiểm chứng bằng pyATS

```bash
pyats learn ospf interface --testbed-file testbed.yaml --output before
# ... thay đổi ...
pyats learn ospf interface --testbed-file testbed.yaml --output after
pyats diff before after
```

Chụp trước, chụp sau, so sánh. Kết quả diff là bằng chứng thay đổi chỉ làm đúng việc mong muốn.

### REST API: những thứ dễ quên

- **Phân trang:** đọc hết các trang theo `offset`/`limit` hoặc link `next`.
- **Giới hạn tốc độ:** gặp `429` thì chờ theo `Retry-After`.
- **Xác thực:** token hết hạn thì xin lại; dùng `requests.Session` để giữ kết nối.
- **TLS:** không tắt kiểm chứng chỉ. Tạo key và CSR, gửi CA ký, cài chứng chỉ kèm chuỗi CA.

```python
def get_all(session, url):
    while url:
        r = session.get(url, timeout=30)
        if r.status_code == 429:
            time.sleep(int(r.headers.get("Retry-After", 5)))
            continue
        r.raise_for_status()
        data = r.json()
        yield from data["results"]
        url = data["next"]
```

### MCP server với FastMCP

**MCP** cho AI agent gọi công cụ của bạn theo một chuẩn chung.

```python
from fastmcp import FastMCP

mcp = FastMCP("network-info")

DEVICES = {"r1": "192.0.2.1", "r2": "192.0.2.2"}

@mcp.tool()
def get_device_ip(name: str) -> str:
    """Trả về địa chỉ quản trị của một thiết bị."""
    return DEVICES.get(name, "không tìm thấy")

if __name__ == "__main__":
    mcp.run()
```

Công cụ cho agent nên **chỉ đọc** lúc đầu, kiểm tra đầu vào, không nhận lệnh CLI tùy ý, và không trả bí mật. Log và cấu hình đưa vào model có thể chứa câu chữ cài sẵn để lái agent (prompt injection), nên thao tác ghi cần người duyệt.

## 9. Câu Hỏi Tự Kiểm Tra

1. Vì sao nên bắt đầu bằng script chỉ đọc?
2. Parser trả về rỗng có thể do những gì?
3. Idempotent nghĩa là gì?
4. NETCONF hơn CLI ở đâu?
5. Interface có hai địa chỉ IPv6. Bạn PUT một địa chỉ mới. Còn lại mấy địa chỉ?
6. Dial-in và dial-out khác nhau ở điểm nào? Bên nào đẩy dữ liệu?
7. Script Netmiko với IOS XR chạy không lỗi nhưng config không đổi. Vì sao?
8. Vì sao NSO an toàn hơn vòng lặp script khi triển khai VPN trên ba PE?

<details markdown="1"><summary>Xem đáp án</summary>

1. Sai cũng không làm hỏng mạng, mà đã có giá trị ngay.
2. Sai platform, release có output khác, hoặc thật sự không có neighbor.
3. Chạy nhiều lần cho cùng một trạng thái.
4. Dữ liệu có cấu trúc, có lỗi rõ ràng, có candidate và commit nếu thiết bị hỗ trợ.
5. Một, vì PUT thay hẳn.
6. Bên nào mở kết nối. Router luôn là bên đẩy.
7. Thiếu `commit()`.
8. Một PE lỗi thì cả thay đổi được trả lại.

</details>

## Nguồn Tham Khảo

- CCNP SP Study Guide: [YANG](https://ccnp-sp.gitbook.io/studyguide/misc/automation-and-assurance/yang-in-depth), [NETCONF](https://ccnp-sp.gitbook.io/studyguide/misc/automation-and-assurance/netconf-in-depth), [RESTCONF](https://ccnp-sp.gitbook.io/studyguide/misc/automation-and-assurance/restconf), [Telemetry](https://ccnp-sp.gitbook.io/studyguide/misc/automation-and-assurance/model-driven-telemetry), [NSO](https://ccnp-sp.gitbook.io/studyguide/misc/automation-and-assurance/nso), [So sánh công cụ](https://ccnp-sp.gitbook.io/studyguide/misc/automation-and-assurance/automation-tool-comparison)
- [Netmiko](https://github.com/ktbyers/netmiko), [ntc-templates](https://github.com/networktocode/ntc-templates), [Python for network engineers](https://pyneng.readthedocs.io/en/latest/)
- Đọc thêm: [RFC 6241](https://www.rfc-editor.org/rfc/rfc6241), [RFC 8040](https://www.rfc-editor.org/rfc/rfc8040)

## Tài nguyên

| Nhóm | Link | Hợp để | Lời giải | Lưu ý |
|---|---|---|---|---|
| Lý thuyết | [Python for network engineers](https://pyneng.readthedocs.io/en/latest/) | **Giáo trình trục**, 25 chương; ưu tiên SSH, chạy song song, Jinja2, TextFSM | Có, xem dòng bài tập | Viết cho Python 3.7, cập nhật cuối 5/2023 |
| Lý thuyết | [Netmiko README](https://raw.githubusercontent.com/ktbyers/netmiko/develop/README.md), [ví dụ](https://github.com/ktbyers/netmiko/blob/develop/EXAMPLES.md) (ví dụ theo mục lục) | Bắt đầu SSH tới router | Có script mẫu | |
| Lý thuyết | [Ansible Network Getting Started](https://docs.ansible.com/projects/ansible/latest/network/getting_started/index.html) | Playbook, inventory, vault | Có ví dụ | |
| Lý thuyết | [NAPALM tutorial](https://napalm.readthedocs.io/en/stable/tutorials/outline.html), [Nornir docs](https://nornir.readthedocs.io/), [Jinja docs](https://jinja.palletsprojects.com/) (hai link sau theo mục lục) | Đổi config có diff; chạy nhiều thiết bị; template | Có ví dụ | Từ Nornir 3.0.0, plugin cài riêng |
| Lý thuyết | [ncclient](http://ncclient.readthedocs.org), [gnmic](https://gnmic.openconfig.net/basic_usage/) (theo mục lục), [YANG Suite](https://developer.cisco.com/docs/yangsuite/), [OpenConfig By Example](https://www.openconfig.net/docs/guides/oc_by_example/) (chưa mở kiểm tra) | NETCONF, gNMI, YANG | Có ví dụ ở gnmic | Ví dụ gnmic dùng `--insecure`, chỉ hợp cho lab |
| Lý thuyết | [Chọn Paramiko, Netmiko, NAPALM, Ansible hay Nornir](https://blog.apnic.net/2023/02/13/automation-tools-paramiko-netmiko-napalm-ansible-nornir-or) (chưa mở kiểm tra) | Chọn công cụ | Không áp dụng | Bài năm 2023 |
| Video | [Cisco NetDevOps Live](https://developer.cisco.com/netdevops/live/) | 3 mùa miễn phí, có slide và code. Xem S1E1 Python, S1E3 NETCONF/YANG, S1E8 pyATS, S1E9 NAPALM/Nornir, S2E4 template | Có code | Bắt đầu từ 2018: học ý tưởng, không chép cú pháp |
| Bài tập | [Đề pyneng](https://github.com/natenka/pyneng-examples-exercises-en), [đáp án](https://github.com/natenka/pyneng-answers-en) | 108 bài, có test tự động | **Đủ 108 đáp án** | Test trên Python 3.7/3.8 |
| Bài tập | [Ví dụ pyATS của Cisco](https://github.com/CiscoTestAutomation/examples), [trang pyATS](https://developer.cisco.com/docs/pyats/) | Chạy với thiết bị giả lập | Có code mẫu | Trang pyATS chỉ là tổng quan |
| Lab | [DevNet Sandbox FAQ](https://developer.cisco.com/docs/sandbox/faqs.md), [danh mục](https://developer.cisco.com/site/devnet/sandbox/) (danh mục chưa mở kiểm tra) | Thiết bị Cisco miễn phí | Không áp dụng | Phải đặt lịch, mỗi lần một sandbox; chưa rõ hiện có XE/XR không |

## Bài tự soạn

1. **Lab dạng code.** Bốn router FRR chạy IS-IS và LDP bằng netlab, topology trong Git. Đạt khi xóa sạch rồi dựng lại, mọi adjacency tự lên.
2. **Kiểm tra neighbor.** Đọc IS-IS, LDP và PIM neighbor, so với file YAML, thoát với mã khác 0 khi lệch. Bắt buộc báo riêng trường hợp IS-IS up nhưng LDP down.
3. **Chạy song song và sinh config.** Chuyển script sang Nornir. Sinh config interface IS-IS + LDP bằng Jinja2, hiện diff trước khi áp dụng, và chứng minh rollback được. Chỉ làm trong lab.
4. **Test trước và sau thay đổi.** Snapshot, đổi một metric, snapshot lại, so sánh, tất cả chạy từ Git pipeline. Đạt khi pipeline fail đúng lúc bạn cố ý tắt LDP.

## Bài Liên Quan Trên Blog

- [Tự động hóa và lập trình mạng (CCNA)](/writeups/ccna-theory/tu-dong-hoa-va-ai/)
- [SNMP và streaming telemetry](/writeups/network-operations-portfolio/research-notes/snmp-vs-streaming-telemetry/)
