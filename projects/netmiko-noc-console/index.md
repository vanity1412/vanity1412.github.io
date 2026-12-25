---
layout: page-toc
title: "Netmiko NOC Console: Thu Thập Thông Tin Nhiều Thiết Bị Mạng"
permalink: /projects/netmiko-noc-console/
toc: true
---

Netmiko NOC Console là ứng dụng web xây trên [Netmiko MCP Server](/projects/netmiko-mcp-server/). Người trực chọn thiết bị, nhập lệnh, bấm chạy; console SSH song song tới các thiết bị đã chọn và gom kết quả về một chỗ.

- **Công nghệ:** React, TypeScript, FastAPI, SQLite, MCP
- **Hãng có sẵn bộ lệnh:** Cisco IOS và IOS XR, Juniper Junos, Huawei VRP, Vertiv, Linux
- **Phạm vi:** công cụ nội bộ, chỉ chạy trên máy người dùng (`127.0.0.1`)

![Danh sách thiết bị và bộ lọc của Netmiko NOC Console](/assets/img/posts/projects/noc-console-inventory.png)

_Ảnh trong bài đều dùng thiết bị giả lập._

## Bài toán

Kiểm tra một lệnh trên vài router thì SSH tay vẫn ổn. Với vài trăm thiết bị của nhiều hãng, làm tay vừa chậm vừa dễ sót, và cuối cùng khó trả lời: máy nào đã lấy đủ dữ liệu, máy nào lỗi, lỗi vì sao.

## Thu thập từ nhiều thiết bị

1. **Lọc:** theo hãng, chức năng, POP, zone hoặc tìm theo tên và IP.
2. **Chọn:** từng máy, cả trang, hoặc toàn bộ kết quả lọc.
3. **Nhập lệnh:** gõ tay hoặc dùng bộ lệnh chỉ đọc có sẵn theo hãng.
4. **Chạy:** tối đa 1.000 thiết bị và 30 lệnh mỗi lượt, 1 đến 16 luồng song song.
5. **Xuất:** TXT, CSV, JSON hoặc ZIP, kèm output gốc của từng máy.

Giao diện đã được thử với inventory hơn 3.000 thiết bị. Mỗi trang chỉ tải phần đang xem nên bảng không bị nặng.

![Kết quả một lượt chạy với trạng thái Success, Partial và Error](/assets/img/posts/projects/noc-console-run.png)

Mỗi thiết bị có trạng thái riêng:

| Trạng thái | Ý nghĩa |
| --- | --- |
| `SUCCESS` | Mọi lệnh chạy xong, output đầy đủ |
| `PARTIAL` | Có lệnh thành công, có lệnh lỗi |
| `ERROR` | Không lấy được dữ liệu, kèm lý do như sai xác thực hoặc timeout |

Nút **Retry failed** chỉ chạy lại những máy `PARTIAL` và `ERROR`, không phải làm lại cả lượt.

## Route Trace: lần đường đi hai chiều

Dán nội dung ticket hoặc nhập IP nguồn và đích. Console kiểm tra route từng chặng, đi tiếp theo next-hop, rồi làm lại theo chiều về.

![Kết luận của Route Trace cho luồng thử nghiệm](/assets/img/posts/projects/noc-console-route-result.png)

![Đường đi và đường về qua ba thiết bị lab](/assets/img/posts/projects/noc-console-route-topology.png)

Trong ảnh, kết luận là `FORWARDING_VERIFIED`, nhưng ô reachability vẫn ghi `NOT TESTED` vì người dùng chưa cho phép ping. Có route không đồng nghĩa dịch vụ đã thông, nên hai điều này được báo riêng.

## LSP ViewPath: xem đường MPLS

Với mạng Juniper, console đọc LSP rồi vẽ đường đi đang dùng và đường dự phòng. Link chỉ được vẽ là link vật lý khi LLDP hoặc IS-IS xác nhận; phần chưa chắc được đánh dấu `UNVERIFIED`. Có thể lưu ảnh chụp trước và sau thay đổi để so sánh.

## Kiến trúc

```text
Trình duyệt (React + TypeScript)
   │  JSON + SSE
   ▼
FastAPI: inventory, lượt chạy, lịch sử, xuất file
   │  JSON-RPC qua stdio
   ▼
Netmiko MCP Server
   │  SSH
   ▼
Thiết bị mạng
```

Console không tự viết lại phần SSH mà gọi tool của MCP server. Nhờ vậy, AI agent và giao diện web dùng chung một cách kết nối, đọc output và báo lỗi.

## Giữ an toàn

- Hỏi xác nhận trước khi chạy lệnh có thể đổi cấu hình; console không tự thêm lệnh hay tự `commit`.
- API yêu cầu token được tạo mới mỗi lần khởi động.
- Output gốc được lưu kèm mã SHA-256 để đối chiếu.

## Kiểm thử và giới hạn

- Lượt test gần nhất ghi trong repo: 60 test unit/integration và 6 test giao diện Playwright đều đạt.
- Test tự động dùng MCP giả lập, chưa phủ hết các phiên bản hệ điều hành trên thiết bị thật.
- Con số hơn 3.000 thiết bị là quy mô inventory đã hiển thị, không phải số thiết bị đã SSH cùng lúc.
- Chưa có phân quyền nhiều người dùng.
