---
title: "Cho AI SSH Vào Router: Netmiko MCP Và NOC Console"
date: 2026-12-25 20:00:00 +0700
categories: [Network Operations, Automation]
tags: [netmiko, mcp, ai, automation, noc, python, ssh, juniper, cisco, huawei]
description: "Hai tool mình làm: một cái cho AI đọc thiết bị mạng, phân tích sự cố và soạn cấu hình; một cái để lấy thông tin từ rất nhiều thiết bị trên giao diện web."
image:
  path: /assets/img/posts/projects/noc-console-run.png
  alt: Netmiko NOC Console sau một lượt chạy
pin: false
---

Có những việc trong nghề mạng không khó, chỉ là lặp lại quá nhiều. SSH vào con này gõ `show version`, copy ra. Sang con khác, gõ lại, copy tiếp. Mười con thì chịu được. Vài trăm con thì thôi.

Mình làm hai tool để đỡ phần đó:

- **Netmiko MCP Server:** cho AI SSH vào thiết bị, đọc output rồi phân tích sự cố, soạn cấu hình.
- **Netmiko NOC Console:** trang web dùng chính MCP đó để lấy thông tin từ rất nhiều thiết bị một lúc.

## Vì sao không copy output cho AI là xong?

Cách đó vẫn dùng được với lỗi đơn giản. Nhưng AI chỉ biết đúng phần mình dán vào. Dán thiếu thì nó đoán, và nó đoán rất tự tin.

Để AI tự đọc thiết bị thì khác. Thấy interface vẫn up, nó tra tiếp bảng định tuyến. Thấy route có next-hop, nó sang con next-hop xem tiếp. Khá giống cách một người trực NOC đi tìm lỗi.

MCP là chuẩn để AI gọi được tool bên ngoài. Server của mình đưa ra 10 tool, đại loại như: tìm thiết bị, chạy lệnh, chạy song song nhiều máy, tìm trong output dài. Phần SSH bên dưới do Netmiko lo.

```text
AI  →  Netmiko MCP Server  →  SSH  →  Cisco / Juniper / Huawei / Linux
```

## AI phân tích sự cố ra sao?

Lấy một ca mô phỏng trong bộ test. Khách hàng báo không vào được một địa chỉ. Kiểm tra bảng định tuyến thì có route đàng hoàng:

1. Bảng global có route tới đích. Nhìn tới đây rất dễ kết luận mạng vẫn ổn.
2. Nhưng interface của khách lại nằm trong VRF `BLUE`.
3. Tra đúng trong `BLUE` thì thiết bị trả về `Network not in table`.

Vậy là route có thật, nhưng nằm ở bảng khác với bảng khách đang dùng. Bước tiếp theo là tìm xem `BLUE` đáng lẽ học route này từ đâu, chứ không vội thêm một static route cho xong.

Đó cũng là điều mình yêu cầu ở AI: nói gì cũng phải kèm output chứng minh, chưa đủ dữ liệu thì nói là chưa biết.

## Rồi để AI cấu hình luôn?

Không. AI soạn, người duyệt.

Ví dụ cần tăng MTU cho một khách trên Junos. Giá trị hiện tại lấy từ một group dùng chung cho nhiều dịch vụ. Sửa trong group thì nhanh, nhưng các dịch vụ khác cũng bị đổi theo. Đề xuất hợp lý là chỉ ghi đè ở đúng unit của khách, kèm sẵn đường lui:

```text
# Thay đổi
set interfaces xe-0/0/0 unit 100 family inet mtu 9000

# Rollback
delete interfaces xe-0/0/0 unit 100 family inet mtu
```

Mặc định server chạy ở chế độ `read_only`, từ chối các nhóm lệnh cấu hình mà nó nhận ra. Dù vậy, chắc ăn nhất vẫn là đưa cho nó một tài khoản SSH chỉ có quyền đọc.

## NOC Console: khi cần hỏi cả trăm thiết bị

Không phải lúc nào cũng cần AI. Nhiều khi chỉ cần chạy một lệnh trên thật nhiều máy rồi lấy kết quả. NOC Console làm việc này trên trình duyệt.

![Danh sách thiết bị của NOC Console](/assets/img/posts/projects/noc-console-inventory.png)

Lọc theo hãng hoặc khu vực, tick chọn thiết bị, nhập lệnh, bấm **RUN**. Mỗi lượt chọn được tối đa 1.000 thiết bị, và mình đã thử giao diện với danh sách hơn 3.000 thiết bị.

Chạy nhiều máy thì chắc chắn có máy lỗi, nên mỗi máy có trạng thái riêng:

- **SUCCESS:** lấy đủ.
- **PARTIAL:** được một phần, có lệnh bị lỗi.
- **ERROR:** không lấy được, kèm lý do.

![Kết quả một lượt chạy có cả thành công lẫn lỗi](/assets/img/posts/projects/noc-console-run.png)

Máy nào lỗi thì bấm **Retry failed**, khỏi chạy lại từ đầu. Xong thì xuất ra TXT, CSV, JSON hoặc ZIP.

## Dán ticket vào, xem đường đi

Console còn có Route Trace. Dán nội dung ticket vào, tool tự tách IP nguồn và IP đích, lần theo từng next-hop rồi kiểm tra luôn chiều về.

![Đường đi và đường về giữa hai địa chỉ trong lab](/assets/img/posts/projects/noc-console-route-topology.png)

Chiều về hay bị quên. Gói tin đi tới nơi mà không có đường quay lại thì với người dùng, mạng vẫn là hỏng.

## Còn gì chưa ổn?

- Test tự động chủ yếu chạy trên thiết bị giả lập, chưa phủ hết các phiên bản hệ điều hành ngoài thực tế.
- Console chạy trên máy cá nhân, chưa có phân quyền cho nhiều người dùng.
- AI vẫn có thể kết luận sai. Tool giúp nó có đủ dữ liệu hơn, còn người trực vẫn phải đọc lại bằng chứng.

## Xem thêm

- [Chi tiết Netmiko MCP Server](/projects/netmiko-mcp-server/) và [mã nguồn](https://github.com/vanity1412/Netmiko-MCP-Sever)
- [Chi tiết Netmiko NOC Console](/projects/netmiko-noc-console/) và [mã nguồn](https://github.com/vanity1412/netmiko-noc-console)

_Ảnh trong bài đều dùng thiết bị giả lập._
