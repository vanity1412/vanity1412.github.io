---
layout: page-toc
title: "CCNP - Thông tin thi và tài liệu"
permalink: /writeups/ccnp/thi-va-tai-lieu/
toc: true
---

## CCNP Service Provider

Cần đỗ SPCOR và một môn concentration ([Cisco CCNP SP](https://bxin.cisco.com/site/us/en/learn/training-certifications/certifications/service-provider/ccnp-service-provider/exams-and-training.html)). SPRI hợp nhất với công việc routing của bạn.

| Môn | Thời gian | Tỷ trọng | Nguồn |
|---|---|---|---|
| **350-501 SPCOR v1.1** | 120 phút | Architecture 15%, Networking 30%, MPLS và SR 20%, Services 20%, Automation và Assurance 15% | [Cisco PDF](https://www.cisco.com/c/dam/global/ja_jp/training-events/training-certifications/exam-topics/350-501-SPCOR.pdf) |
| **300-510 SPRI v1.1** | 90 phút | Unicast 35%, Multicast 15%, Routing Policy 25%, MPLS và SR 25% | [Cisco PDF](https://learningcontent.cisco.com/documents/marketing/exam-topics/300-510_SPRI_v1.1.pdf) |
| 300-515 SPVI | 90 phút (theo v1.0) | **Chỉ có số của v1.0, 2019**: VPN Architecture 25%, L2VPN 30%, L3VPN 35%, IPv6 VPN 10% | [Cisco PDF v1.0](https://bxin.cisco.com/c/dam/global/ja_jp/training-events/training-certifications/exam-topics/300-515-SPVI.pdf) |

SPCOR có giá 400 USD và thi bằng tiếng Anh, theo bản lưu ngày 27/10/2026 ([Cisco SPCOR](https://www.cisco.com/site/us/en/learn/training-certifications/exams/spcor.html)). SPVI hiện được liệt kê là v1.1 nhưng chưa tìm thấy tỷ trọng của bản này. SPAUTO có thông tin mâu thuẫn: tài liệu Cisco Live ghi ngừng từ 2/2/2026 ([CISCOU-2272](https://www.ciscolive.com/c/dam/r/ciscolive/emea/docs/2026/pdf/CISCOU-2272.pdf)), còn trang CCNP SP vẫn liệt kê. Đừng chọn SPAUTO trước khi hỏi lại Cisco.

| Phần trong tài liệu này | SPCOR v1.1 | SPRI v1.1 |
|---|---|---|
| IS-IS, OSPF | IS-IS cho IPv4 và IPv6 | Troubleshooting OSPF multiarea và IS-IS multilevel |
| BGP | Đối chiếu mục Networking trong blueprint | BGP scaling, fast convergence |
| LDP, RSVP-TE | LDP sync, session protection, Unified MPLS | RSVP-TE |
| L3VPN | Inter-AS, CSC | Không phải mảng riêng |
| Multicast, mVPN | PIM-SM/SSM/bidir, mVPN | MSDP; cả mảng multicast chiếm 15% |
| SR, SRv6 | TI-LFA, PCE, Flex-Algo, SRv6 | SR-TE, SRv6 |

## CCNP Enterprise

Cần đỗ ENCOR và một môn trong ENARSI, ENSDWI, ENSLD, ENAUTO, ENCC, ENNA ([Cisco CCNP Enterprise](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccnp-enterprise/exams-and-training.html)).

| Môn | Thời gian | Tỷ trọng | Lưu ý |
|---|---|---|---|
| 350-401 ENCOR v1.2 ([Cisco PDF](https://learningcontent.cisco.com/documents/marketing/exam-topics/350-401-ENCORE-v1.2.pdf)) | 120 phút | Architecture 15%, Virtualization 10%, Infrastructure 30%, Network Assurance 10%, Security 20%, Automation và AI 15% | Không còn wireless, nên bỏ phần đó trong tài liệu cũ |
| 300-410 ENARSI **v1.0, 2019** ([Cisco PDF v1.0](https://bxin.cisco.com/c/dam/global/ja_jp/training-events/training-certifications/exam-topics/300-410-ENARSI.pdf)) | 90 phút | Layer 3 35%, VPN 20%, Infrastructure Security 20%, Infrastructure Services 25% | Không có IS-IS và multicast. Chưa xác nhận phiên bản và tỷ trọng hiện hành |

Wireless đã tách thành track CCNP Wireless riêng với môn core WLCOR, hiệu lực từ 19/3/2026 ([CISCOU-2272](https://www.ciscolive.com/c/dam/r/ciscolive/emea/docs/2026/pdf/CISCOU-2272.pdf)).

Nếu sau này muốn chứng chỉ automation, AUTOCOR v2.0 gồm Network Automation 30%, Infrastructure as Code 30%, Operations 20% và AI in Automation 20% ([Cisco AUTOCOR](https://learningcontent.cisco.com/documents/marketing/exam-topics/350-901-AUTOCOR-v2.0-7-9-2025.pdf)).

## Khóa học và lab theo môn thi

| Môn | Link | Lời giải | Lưu ý |
|---|---|---|---|
| SPCOR, SPRI | [CCNP SP Study Guide](https://ccnp-sp.gitbook.io/studyguide), [mục lục đầy đủ](https://ccnp-sp.gitbook.io/studyguide/llms.txt) | Chưa kiểm tra phần lab | Miễn phí, không chính thức. Chưa tìm thấy khóa video SPCOR miễn phí |
| SPCOR | [Bài IS-IS mẫu của Lammle](https://www.youtube.com/watch?v=rVcp8FO_co8&xstg=CAMSBhUDzO3xHw%3D%3D) (chưa mở kiểm tra) | Không áp dụng | Chỉ một bài, không phải khóa miễn phí |
| ENCOR | [ENCOR v1.2 Training Series 2026](https://www.youtube.com/playlist?list=PLCDpf1W6pOhrjAjLZ0ycQ0tvd18ZXHiGo), NETWORKING WITH H (chỉ xác nhận tên và kênh) | Không áp dụng | **Tiêu đề đúng phiên bản hiện hành** |
| ENCOR | [ENCOR v1.1 Complete Course 2026](https://www.youtube.com/playlist?list=PLxbwE86jKRgOb2uny1CYEzyRy_mc-lE39), Jeremy's IT Lab (chỉ xác nhận tên và kênh) | Không áp dụng | Tiêu đề ghi v1.1, cần bổ sung phần mới của v1.2 |
| ENCOR | [Cisco CCNP Training](https://www.youtube.com/playlist?list=PLDQaRcbiSnqEGTQWDng6O_tV2RkifRDhL), Network Direction (chỉ xác nhận tên và kênh) | Không áp dụng | Tiêu đề không ghi phiên bản |
| ENCOR + ENARSI | [CCNP Enterprise Complete Course](https://www.youtube.com/playlist?list=PLJqb_j53o7BjEZ4JMD6LLxdUFQ7D0OuDU), Sikandar Shaik CCIEx3 (chỉ xác nhận tên và kênh) | Không áp dụng | Tiêu đề không ghi phiên bản |
| ENARSI | [ENARSI Full Course](https://www.youtube.com/playlist?list=PLS0spxc8nUsB59sSpP8a-KRrav9OMDa4f), Shesh Chauhan IT Trainer (chỉ xác nhận tên và kênh) | Không áp dụng | Tiêu đề không ghi phiên bản |
| ENCOR | [CML-STUDY-VAULT](https://github.com/James-Noe/CML-STUDY-VAULT) | **Có**, 78 lab và 5 bài milestone | Cần CML; gần như không có IS-IS, không có MPLS |
| ENCOR | [CCNP-ENCORE-clabs](https://github.com/marbleznet/CCNP-ENCORE-clabs) | Có | Mới xong 2/14 chủ đề, thiên về switching |
| ENARSI | [benpiper/ccnp-enterprise](https://github.com/benpiper/ccnp-enterprise) | Config trước/sau | Đi kèm khóa trả phí |

Chữ "Complete" và "Full" là cách gọi của từng kênh, chưa được kiểm tra. Nếu cần sách trả phí, có [SPCOR Official Cert Guide](https://www.informit.com/store/ccnp-spcor-350-501-official-cert-guide-9780135324806) và [ENCOR Official Cert Guide, 2nd ed.](https://www.ciscopress.com/title/0138216932) (chưa mở kiểm tra).

## Nguồn Tiếng Việt: Tốt Cho L3VPN, Thiếu IS-IS

Hãy dùng tiếng Việt cho lần đọc đầu về L3VPN và OSPF, và dùng tiếng Anh cho IS-IS, PIM, SR và IOS XR. Thứ tự nên làm: khanhvc bài 4, bài 5, rồi lab sham-link của VnPro.

| Nguồn | Hợp để | Lời giải | Lưu ý |
|---|---|---|---|
| [khanhvc bài 4: L3VPN, PE-CE static và OSPF](https://khanhvc.blogspot.com/2019/10/bai-4-mpls-layer-3-vpn-pece-staticospf_30.html) | Lab L3VPN có sơ đồ và output | Có config IOS | 2019; dựa trên bài 3 |
| [khanhvc bài 5: L3VPN, PE-CE BGP và EIGRP](https://khanhvc.blogspot.com/2019/11/bai-5-mpls-layer-3-vpn-pece-bgpeigrp.html) | AS-override, ẩn hop của P | Có config IOS | 2019; tác giả ghi còn cập nhật |
| [VnPro: OSPF PE-CE và sham-link](https://vnpro-vn.vnpro.org/tin-tuc/lab-cau-hinh-dinh-tuyen-ospf-pece-5022.html) | Redistribution, sham-link, 7 router | Có config đầy đủ | Lỗi gõ, lệch process ID 100/101, cú pháp `tag-switching` cũ |
| [VnPro: Python và Netmiko](https://vnpro-vn.vnpro.org/thu-vien/lab-viet-chuong-trinh-dung-ngon-ngu-python-va-thu-vien-netmiko-de-thuc-hien-truy-cap-ssh-vao-thiet-bi-mang-cisco-router-4379.html) | Bài đầu tiên về automation | Có script | **Đừng copy nguyên**: sai dấu nháy, thụt lề, tên biến; mật khẩu nằm trong code. Sửa lỗi script này là một bài tập tốt |
| [khanhvc: multicast IP sang MAC](https://khanhvc.blogspot.com/2019/07/cach-chuyen-oi-ia-chi-multicast-sang_15.html) | Hiểu ánh xạ địa chỉ | Có ví dụ | Không nói về IGMP, PIM |
| [Đại học Duy Tân: DR/BDR/DROther](https://kcntt.duytan.edu.vn/bai-viet-suu-tam/lab-ospf-cau-hinh-dr-bdr-dro) | Ôn OSPF mức CCNA | Có | Phần loopback chưa đầy đủ |
| khanhvc theo nhãn: [OSPF](https://khanhvc.blogspot.com/search/label/OSPF), [EIGRP](https://khanhvc.blogspot.com/search/label/EIGRP), [DMVPN](https://khanhvc.blogspot.com/search/label/DMVPN), [networkautomation](https://khanhvc.blogspot.com/search/label/networkautomation) (theo mục lục) | Tìm thêm bài | Chưa kiểm tra | Có bài đăng trùng |
| [VnPro: Lab MPLS cơ bản](https://www.forum.vnpro.org/forum/ccnp-enterprise/advanced-routing/431055-lab-mpls-cơ-bản), [PIM sparse mode động](https://forum.vnpro.org/forum/cclabpro/ccnp-labpro-ccnp-switching/5999-lab-15-4-cấu-hình-sparse-mode-động), [BGP local-pref và MED](https://www.forum.vnpro.org/forum/cclabpro/ccnp-labpro-ccnp-routing/4075-bgp-ibgp-và-ebgp-session-local-preference-và-med) (chưa mở kiểm tra) | Các đầu mối về MPLS, PIM, BGP | Chưa rõ | Hai link PIM và BGP lỗi khi thử mở tự động; thử bằng trình duyệt thường |
| [VnNet: MPLS VPN L3 (video)](https://www.youtube.com/watch?v=KcygPRY_7w0) (chưa mở kiểm tra) | Video L3VPN | Chưa rõ | Có thể là tiếng Việt, chưa xác nhận |

## Những Gì Còn Thiếu

| Khoảng trống | Tình trạng | Cách bù |
|---|---|---|
| Khóa video SPCOR, SPRI miễn phí | Đã tìm SPCOR, chưa thấy khóa đầy đủ | Dùng CCNP SP Study Guide và video lẻ |
| Video mVPN, EVPN | Chưa tìm kiếm riêng | Tự tìm theo tên profile hoặc route type |
| Video LDP, L3VPN, multicast, SR | Chỉ có vài video lẻ, chưa tìm kiếm riêng | Như trên |
| Ngân hàng câu hỏi hợp lệ | Không xác nhận được bộ nào | Dùng bài tự soạn, milestone của CML-STUDY-VAULT và script chấm của lab |
| Lab EIGRP có lời giải viết đầy đủ | Chưa xác nhận | benpiper để đối chiếu config |
| IS-IS bằng tiếng Việt | Một lượt tìm kiếm không thấy | Đọc tiếng Anh; phạm vi tìm còn hẹp nên có thể vẫn có |
| Tỷ trọng ENARSI hiện hành, SPVI v1.1 | Chưa xác nhận | Kiểm tra trang Cisco trước khi đăng ký thi |
| Lệnh BGP, L3VPN, RSVP-TE, SR, EVPN, mVPN | Phần lớn chưa đối chiếu | Kiểm tra theo configuration guide đúng platform và release |
| APNIC Academy | Chưa rõ khóa nào còn mở; [có bài về thay đổi hoạt động đào tạo, 9/2025](https://blog.apnic.net/2025/09/08/apnic-begins-transition-to-refocused-development-activities/) (chưa mở kiểm tra) | Vào [trang khóa học](https://academy.apnic.net/en/online-courses) xem trực tiếp |

## Nền Tảng, Cloud, Security

Các link này được thêm sau phần trên, chưa đọc hết nội dung.

## Lý thuyết network nền tảng
- [Computer Networks: A Systems Approach](https://book.systemsapproach.org): sách miễn phí của Peterson và Davie (tiếng Anh)

## Cloud
- [Study guide AZ-700 (Azure networking)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-700)
- [AWS: thiết kế mạng nhiều VPC](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/welcome.html)

## Security
- [NIST SP 800-41r1: firewall](https://csrc.nist.gov/pubs/sp/800/41/r1/final) (bản 2009, dùng cho nguyên lý)
- [NIST SP 800-207: Zero Trust](https://doi.org/10.6028/NIST.SP.800-207)

## Xu hướng và lương
- [ITviec: báo cáo lương IT Việt Nam](https://itviec.com/bao-cao/luong-it-va-thi-truong-tuyen-dung-it-vietnam)
- [Cisco: DevNet đổi thành Automation](https://learningnetwork.cisco.com/s/a-new-era-for-cisco-certifications)
