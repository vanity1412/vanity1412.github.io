---
layout: page-toc
title: "Netmiko MCP Server: Cho AI Đọc Thiết Bị Mạng Qua SSH"
permalink: /projects/netmiko-mcp-server/
toc: true
---

Netmiko MCP Server là cầu nối giữa AI agent và thiết bị mạng. Agent gọi tool, server mở SSH bằng Netmiko, chạy lệnh rồi trả lại output đầy đủ để agent phân tích sự cố và soạn đề xuất cấu hình.

- **Mã nguồn:** [github.com/vanity1412/Netmiko-MCP-Sever](https://github.com/vanity1412/Netmiko-MCP-Sever)
- **Công nghệ:** Python, Netmiko, MCP (stdio, JSON-RPC)
- **Ứng dụng xây trên server này:** [Netmiko NOC Console](/projects/netmiko-noc-console/)

## Bài toán

Khi có ticket, người trực NOC thường phải SSH vào từng thiết bị, gõ lệnh `show`, copy output ra ngoài rồi mới bắt đầu suy luận. Nếu hỏi AI bằng output copy tay, câu trả lời dễ sai vì dữ liệu bị cắt, thiếu ngữ cảnh hoặc đã cũ.

Server này để agent tự lấy đúng dữ liệu nó cần, trong phạm vi quyền được cấp.

## Cách hoạt động

```text
AI agent (MCP client)
   │  tools/call qua stdio
   ▼
Netmiko MCP Server
   ├── inventory + credential profile
   ├── policy: read_only / read_write
   ├── session pool, tự nhận driver
   └── lưu output gốc theo output_id
   │  SSH
   ▼
Junos · Cisco IOS / IOS XR / NX-OS · Huawei · Linux
```

Server không chứa model AI. Nó lo phần thu thập dữ liệu, còn phần suy luận thuộc về agent.

## 10 tool

| Nhóm | Tool | Dùng để |
| --- | --- | --- |
| Tra cứu | `ssh_inventory`, `ssh_status` | Tìm thiết bị, xem phiên và giới hạn hiện tại |
| Chạy lệnh | `ssh_execute`, `ssh_execute_many` | Một hoặc nhiều lệnh trên một thiết bị |
| Song song | `ssh_parallel` | Tối đa 100 tác vụ mỗi lần gọi, trên nhiều thiết bị |
| Tương tác | `ssh_interact` | Trả lời khi thiết bị hỏi xác nhận |
| Đọc lại output | `ssh_read_output`, `ssh_read_output_bytes`, `ssh_search_output` | Đọc từng phần hoặc tìm trong output dài |
| Dọn phiên | `ssh_close` | Đóng phiên SSH |

Với danh sách thiết bị lớn, repo có thêm `scan.py`: chạy theo plan, lưu tiến độ, dừng giữa chừng rồi chạy tiếp, và chỉ chạy lại những thiết bị bị lỗi.

## AI phân tích sự cố thế nào

Repo có tài liệu quy trình cho agent. Agent phải bám theo luồng bị lỗi, dẫn nguồn cho từng nhận định và tìm cả bằng chứng phản bác giả thuyết của chính nó.

Ví dụ một ca mô phỏng trong bộ test, khách hàng nằm trong VRF `BLUE`:

| Bằng chứng | Nói lên điều gì |
| --- | --- |
| `Gi0/1` thuộc VRF `BLUE` | Phải tra bảng định tuyến của `BLUE` |
| Bảng global có route tới đích | Dễ kết luận nhầm là đường vẫn tốt |
| Tra trong `BLUE`: `Network not in table` | Luồng của khách thực sự không có đường |

Kết luận đúng là `BLUE` thiếu route. Agent chưa được đề xuất thêm static route hay sửa route target ngay, vì chưa biết route đó đáng lẽ học từ đâu.

## AI hỗ trợ soạn cấu hình thế nào

Agent soạn phần thay đổi nhỏ nhất, kèm lệnh rollback và các bước kiểm tra trước, sau. Ví dụ trong một ca mô phỏng trên Junos, interface đang kế thừa MTU 1500 từ một group dùng chung cho nhiều dịch vụ:

```text
# Đề xuất: chỉ ghi đè tại đúng unit
set interfaces xe-0/0/0 unit 100 family inet mtu 9000

# Rollback: quay về giá trị kế thừa
delete interfaces xe-0/0/0 unit 100 family inet mtu
```

Sửa trong group sẽ ảnh hưởng mọi dịch vụ khác, nên đề xuất chỉ đụng tới đúng unit của khách. Người vận hành vẫn là người duyệt và quyết định áp dụng.

## Giữ an toàn

- **Mặc định `read_only`:** các nhóm lệnh cấu hình, `clear`, `debug` đã nhận diện sẽ bị từ chối. Muốn ghi phải bật `read_write` rõ ràng.
- **Không tự trả lời thay người dùng:** thiết bị hỏi `yes/no` thì phiên dừng lại chờ.
- **Không chạy lại lệnh có rủi ro:** nếu lệnh cấu hình bị timeout, server báo chưa rõ kết quả thay vì tự gửi lần nữa.
- **Không giấu dữ liệu thiếu:** output dở dang được đánh dấu `PARTIAL`, không tính là thành công.

Blacklist chỉ chặn được những dạng lệnh đã biết. Lớp bảo vệ chính vẫn là tài khoản SSH chỉ có quyền đọc.

## Kiểm thử và giới hạn

- Lượt chạy đầy đủ được ghi trong repo ngày 17/11/2026 đạt 418/418 test.
- Stress test chạy ở mức 500 và 2.500 thiết bị ảo, có kiểm tra để dữ liệu không lẫn giữa các thiết bị.
- Bộ test dùng SSH giả lập. Kết quả này chưa thay được việc đo trên hàng nghìn thiết bị thật.
- Test kiểm tra phần thu thập bằng chứng, không chứng nhận kết luận của model AI luôn đúng.
