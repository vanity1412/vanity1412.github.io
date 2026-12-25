---
layout: page-toc
title: "CCNP - Lộ trình học và dựng lab"
permalink: /writeups/ccnp/lo-trinh/
toc: true
---

Lộ trình này đi theo hướng **CCNP Service Provider (SPCOR và SPRI)**, lấy CCNP Enterprise làm phần bổ sung. Blueprint SPCOR v1.1 có IS-IS, LDP, Segment Routing, L3VPN, multicast và mVPN ([Cisco SPCOR](https://www.cisco.com/c/dam/global/ja_jp/training-events/training-certifications/exam-topics/350-501-SPCOR.pdf)).

Tài liệu miễn phí dùng làm trục: [CCNP SP Study Guide](https://ccnp-sp.gitbook.io/studyguide) để đọc lý thuyết, [IS-IS labs](https://isis.bgplabs.net/) và [BGP labs](https://bgplabs.net/) để thực hành, [CCIE SP v5.1 Labs](https://ccie-sp.gitbook.io/ccie-spv5.1-labs) cho MPLS, VPN, SR và multicast.

## Bắt Đầu Trong Buổi Học Đầu Tiên

1. Mở [hướng dẫn Codespaces của IS-IS labs](https://isis.bgplabs.net/4-codespaces/) (theo mục lục) để thử lab trên trình duyệt. Nếu muốn chạy trên máy mình, xem [hướng dẫn cài đặt](https://isis.bgplabs.net/1-setup/) (theo mục lục).
2. Làm bài [Explore IS-IS data structures](https://isis.bgplabs.net/basic/2-explore/) (theo mục lục). Nếu đã quen IS-IS, bài này chủ yếu để làm quen với công cụ lab.
3. Đọc [Troubleshooting IS-IS adjacencies](https://ccnp-sp.gitbook.io/studyguide/routing/isis/troubleshooting-isis-adjacencies.md), rồi làm bài tự soạn IS-IS số 2 trong [trang IS-IS](/writeups/ccnp/isis/#bài-tự-soạn).
4. Tạo một Git repo và lưu topology cùng config của lab này. Repo đó sẽ là nền cho phần automation.

## Quy Ước Đánh Dấu

| Ký hiệu | Ý nghĩa |
|---|---|
| (chưa kiểm chứng) | Lý thuyết hoặc lệnh chưa được đối chiếu với trang Cisco/RFC nào. Không có nghĩa là sai, nhưng cần tra lại trước khi dùng. Trong khối config, ghi chú này áp dụng cho cả khối hoặc cho dòng ngay sau nó |
| (chưa mở kiểm tra) | Link chỉ biết qua kết quả tìm kiếm, mới thấy tiêu đề và địa chỉ |
| (theo mục lục) | Link lấy từ trang mục lục chính thức của tài liệu. Đã mở mục lục, chưa mở trang con |
| (chỉ xác nhận tên và kênh) | Playlist YouTube đã xác nhận tiêu đề và kênh, chưa xem nội dung, số video hay ngôn ngữ |
| Không có ký hiệu | Đã mở trang, nhưng với tài liệu dài có thể chỉ đọc một phần |

Các link được kiểm tra ngày 25/12/2026. Một số trang được đọc qua bản lưu từ tháng 10 đến tháng 12/2026, nên có thể đã đổi hoặc không còn truy cập được.

**Không có config nào trong tài liệu này được chạy trên thiết bị.** Các đoạn config được ghép từ những dòng lệnh có trong tài liệu, với tên và địa chỉ ví dụ. Cú pháp phụ thuộc platform và release, vì vậy hãy thử trong lab và dùng `?` để kiểm tra. Tuyệt đối không dán thẳng vào mạng thật.

## Thứ Tự Học

Mỗi tầng dựa trên tầng trước. IGP đưa loopback của PE đi khắp core, LDP hoặc SR gắn label cho loopback đó, BGP mang route khách hàng, còn VPN ghép các phần này lại. Học sai thứ tự sẽ khiến bạn không biết lỗi nằm ở tầng nào.

Nhịp dưới đây **chỉ là gợi ý**, giả định 8-10 giờ mỗi tuần. Phần nào đã làm hằng ngày thì làm thẳng bài tự soạn. Nếu đạt thì bỏ qua lý thuyết.

| Tuần (gợi ý) | Chủ đề | Automation song song | Xong khi |
|---|---|---|---|
| 1-2 | Dựng lab, IS-IS | Git, topology dạng file, ôn Python | Đọc được LSPDB và tự vẽ lại topology |
| 3 | OSPF, lướt EIGRP | Netmiko: lấy output `show` | Giải thích được lỗi kẹt ở từng state |
| 4-6 | BGP | Parse output, so với YAML | Đoán đúng best path trước khi gõ lệnh |
| 7-8 | MPLS, LDP, [RSVP-TE](/writeups/ccnp/mpls-te/) | Script kiểm tra IS-IS và LDP | Vẽ được label ở từng hop |
| 9-10 | L3VPN, Inter-AS | Jinja2 sinh config PE | Tách được lỗi RT khỏi lỗi LSP |
| 11-12 | Multicast, PIM | Thêm PIM vào script | Vẽ được cây trước và sau SPT switchover |
| 13 | mVPN | Chuyển script sang Nornir | Nói được mỗi profile dùng gì ở core |
| 14-16 | SR-MPLS, TI-LFA, Flex-Algo, SRv6 | pyATS: snapshot trước/sau | Tự tính được P space và Q space |
| 17-18 | EVPN, L2VPN | NETCONF, gNMI | Giải thích được EVPN type 1-4 |
| 19 | [QoS và High Availability](/writeups/ccnp/qos-ha/) | Telemetry, dashboard | Tính được Bc, Tc và thời gian phát hiện lỗi |
| 20-21 | Ôn theo blueprint, lab tổng hợp | Pipeline CI | Dựng lại toàn bộ lab từ repo trống |

[Junos](/writeups/ccnp/junos/) không bắt buộc cho kỳ thi Cisco. Hãy đọc khi mạng của bạn có thiết bị Juniper, tốt nhất là sau khi xong L3VPN.

Quy trình cho mỗi chủ đề: đọc digest, đọc trang lý thuyết tương ứng, làm lab có hướng dẫn, làm bài tự soạn, rồi mới mở RFC cho điểm còn mơ hồ. Lưu ý với CCIE SP Labs: bài đã mở kiểm tra có đề, đáp án và giải thích trên cùng một trang ([ví dụ](https://ccie-sp.gitbook.io/ccie-spv5.1-labs/labs/ldp/ldp-transport-address-troubleshooting)), nên hãy dừng lại trước phần đáp án.

## Nền Tảng Lab: containerlab Trước, CML Free Khi Cần CLI Cisco

Hãy bắt đầu bằng **containerlab + netlab + FRR**, vì FRR có đủ IS-IS, LDP, SR-MPLS, L3VPN ([netlab platforms](https://netlab.tools/platforms/), [netlab MPLS](https://netlab.tools/module/mpls/)) và PIM ([FRR docs](https://docs.frrouting.org/en/stable-10.6/about.html)). netlab sinh topology và config, containerlab chạy chúng.

| Nền tảng | Giới hạn bản miễn phí | Máy cần | Khi nào chọn |
|---|---|---|---|
| containerlab ([Windows](https://containerlab.dev/windows/), [macOS](https://containerlab.dev/macos/)) | Không thấy giới hạn trên trang đã đọc | Linux; Windows qua WSL2; macOS qua Linux VM. RAM tùy image | **Mặc định**, hợp với Git và automation |
| [CML Free](https://developer.cisco.com/docs/modeling-labs/cml-free.md) | 5 thiết bị mạng **và** 5 node phụ (từ 2.11) | 4 core, 8 GB RAM, 32 GB đĩa, VT-x; **không chạy trên Apple Silicon** ([yêu cầu](https://developer.cisco.com/docs/modeling-labs/system-requirements/)) | Cần CLI IOS thật, có sẵn IOL |
| [EVE-NG](https://www.eve-ng.net/index.php/features-compare/) bản miễn phí | **7 node chạy cùng lúc** | Ubuntu 24.04 hoặc VM ([hệ thống hỗ trợ](https://www.eve-ng.net/index.php/supported-hardware-and-software-systems/)); chưa rõ CPU/RAM | Đã có sẵn, hoặc làm lab bosamart |
| [GNS3](https://docs.gns3.com/docs/getting-started/installation/windows) | Chưa kiểm tra | Khuyến nghị 4 core, 16 GB RAM, 35 GB SSD (trang viết khoảng 2019) | Quen dùng từ trước |

Các hướng dẫn nói EVE-NG miễn phí chạy 63 node là thông tin cũ. Yêu cầu CML ở trên không nói riêng về bản Free, nên coi là mức tham khảo. CCIE SP Labs khuyên máy 16 vCPU và 128 GB RAM ([trang cài đặt](https://ccie-sp.gitbook.io/ccie-spv5.1-labs)); đó là khuyến nghị cho cả bộ, nên với máy nhỏ hãy tự rút gọn từng lab còn vài node. Bộ đó có một số thư mục mang tên khóa học của bên khác; tài liệu này không dùng chúng vì chưa rõ quyền.

| Image | Cách lấy hợp lệ | Lưu ý |
|---|---|---|
| FRR | Mã nguồn mở | Cần kernel 4.5+ cho LDP/MPLS và 4.19+ cho PIM ([FRR](https://docs.frrouting.org/en/stable-10.6/about.html)); không leak được L2 xuống L1 trong lab IS-IS |
| Nokia SR Linux | Tải công khai, không cần tài khoản | Bản không license giới hạn 1000 gói/giây ([containerlab](https://github.com/srl-labs/containerlab)); 7220 IXR-Dx không hỗ trợ SPT switchover ([Nokia](https://documentation.nokia.com/srlinux/26-7/books/multicast/pim.html)) |
| Arista cEOS | Đăng ký và tải tại arista.com | Chưa xác nhận PIM chạy trong container |
| Cisco XRd | Cần service contract còn hiệu lực ([xrdocs](https://xrdocs.io/virtual-routing/tutorials/2022-08-22-xrd-images-where-can-one-get-them/)) | Hỏi công ty; quyền dùng ở nhà tùy hợp đồng |
| Cisco IOL | Có sẵn trong CML Free | **License chỉ cho dùng trong CML**, không chép sang nền tảng khác ([CML Free](https://developer.cisco.com/docs/modeling-labs/cml-free.md)) |

Năm thiết bị của CML Free đủ cho một PE-P-PE và hai CE. Dùng node phụ Linux làm nguồn và receiver multicast. XR là khoảng trống lớn nhất khi học ở nhà, vì cách lấy XRd hợp lệ thường đi qua hợp đồng doanh nghiệp.

## Cách Học Cho Người Đã Đi Làm

Với người đã vận hành core, phần khó của CCNP SP là giải thích được hành vi trước khi gõ lệnh, không phải nhớ thêm lệnh. Vì vậy phần lớn bài tự soạn bắt bạn ghi dự đoán trước. Bài nào đoán sai là chỗ cần đọc lại RFC hoặc tài liệu Cisco, và đó là cách phân bổ thời gian tốt hơn mọi lịch tuần.

Automation cũng nên phục vụ mục tiêu này. Một script báo "IS-IS up nhưng LDP down" buộc bạn phát biểu rõ thế nào là một core khỏe mạnh. Khi viết được điều đó thành dữ liệu và test cho từng chủ đề ở trên, bạn vừa có công cụ dùng được trong công việc, vừa có bộ đề ôn thi của riêng mình.
