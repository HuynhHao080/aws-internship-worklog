---
title: "Nhật ký Tuần 15"
menuTitle: "Nhật ký Tuần 15"
date: 2026-10-11
weight: 15
chapter: false
pre: " <b> 1.15. </b> "
---

### Mục tiêu Tuần 15:

- Phác thảo luồng đăng nhập bằng Cognito và cách API xác thực yêu cầu.
- Phân định quyền người dùng, quản trị viên và chủ sở hữu PDF để lập ca kiểm thử.

### Công việc trong tuần:

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Luồng đăng nhập bằng Cognito** <br> - Vẽ đường đi từ nút đăng nhập đến Cognito, rồi theo callback trở về ứng dụng. <br> - Đánh dấu nơi trình duyệt gửi JWT và nơi API Gateway kiểm tra token trước khi chuyển yêu cầu tới Lambda. | 05/10/2026 | 05/10/2026 | [Luồng đăng nhập và phân quyền]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 3 | **Quyền của khách và quản trị viên** <br> - Lập bảng quyền theo thao tác: khách tra cứu chính sách và thao tác trên PDF của mình, quản trị viên quản lý việc công bố chính sách. <br> - Xác định các thao tác cần kiểm tra vai trò ở backend ngay cả khi giao diện đã ẩn nút quản trị. | 06/10/2026 | 06/10/2026 | [Luồng đăng nhập và phân quyền]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 4 | **Kiểm tra quyền sở hữu PDF** <br> - Dùng hai tài khoản A và B để mô tả tình huống truy cập. A được phép mở tài liệu của mình, còn B bị từ chối khi yêu cầu cùng tài liệu. <br> - Xác định dữ liệu dùng để kiểm quyền: danh tính từ JWT và chủ sở hữu đã lưu của tài liệu. | 07/10/2026 | 07/10/2026 | [Luồng đăng nhập và phân quyền]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 5 | **AWS for Software & Financial Services Companies Day** <br> - Tham dự sự kiện tại Sheraton Saigon Grand Opera Hotel. Chương trình giới thiệu các ứng dụng AI trong phát triển phần mềm và workshop về Kiro, Amazon Bedrock AgentCore. | 08/10/2026 | 08/10/2026 | [Bài thu hoạch và ảnh sự kiện]({{< relref "/4-EventParticipated/4.4-Event4" >}}) |
| 6 | **Lập bảng ca kiểm thử phân quyền** <br> - Ghi kết quả mong đợi khi gọi API thiếu phiên đăng nhập, khi khách gọi chức năng quản trị và khi tài khoản yêu cầu PDF của người khác. <br> - Thêm ca đối chứng cho người dùng hợp lệ truy cập PDF của mình để kiểm tra cả luồng được phép. | 09/10/2026 | 09/10/2026 | [Luồng đăng nhập và phân quyền]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |

### Kết quả Tuần 15:

#### Thứ Hai (05/10/2026)

- Lần theo luồng trình duyệt chuyển sang Cognito và nhận callback về ứng dụng.
- Xác định bước API Gateway kiểm tra JWT trước khi yêu cầu tới Lambda.

#### Thứ Ba (06/10/2026)

- Phân quyền theo thao tác, gồm tra cứu và quản lý PDF của khách, cùng cập nhật và công bố chính sách của quản trị viên.
- Xác định các điểm backend phải kiểm vai trò ngay cả khi giao diện ẩn thao tác quản trị.

#### Thứ Tư (07/10/2026)

- So sánh hai tình huống tài khoản A mở PDF của mình và tài khoản B yêu cầu cùng tài liệu.
- Dùng danh tính từ JWT và thông tin chủ sở hữu đã lưu để xác định kết quả cần thấy.

#### Thứ Năm (08/10/2026)

- Tham dự sự kiện AWS dành cho doanh nghiệp phần mềm và dịch vụ tài chính tại Sheraton Saigon.
- Đối chiếu nội dung chương trình về Kiro và Bedrock AgentCore với các bước xây dựng và vận hành ứng dụng AI.

#### Thứ Sáu (09/10/2026)

- Lập ca thiếu phiên, sai vai trò và yêu cầu tài liệu của người khác.
- Thêm ca đối chứng với tài khoản hợp lệ truy cập tài liệu của mình để kiểm tra cả luồng được phép.
