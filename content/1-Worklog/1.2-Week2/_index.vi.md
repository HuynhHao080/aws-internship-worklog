---
title: "Nhật ký Tuần 2"
menuTitle: "Nhật ký Tuần 2"
date: 2026-07-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu Tuần 2:

- Phân biệt hạ tầng tại chỗ với điện toán đám mây và nhận biết ba mô hình IaaS, PaaS, SaaS.
- Tìm hiểu hạ tầng toàn cầu, các nhóm dịch vụ chính và mô hình trách nhiệm chia sẻ của AWS.
- Làm quen với AWS Management Console, Free Tier, quản lý chi phí và bảo mật tài khoản.

### Công việc triển khai trong tuần:

| Thứ | Nội dung công việc | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Điện toán đám mây** <br> - So sánh hạ tầng tại chỗ với điện toán đám mây và phân biệt ba mô hình dịch vụ IaaS, PaaS và SaaS. | 06/07/2026 | 06/07/2026 | |
| 3 | **Hạ tầng toàn cầu AWS** <br> - Tìm hiểu cách các Availability Zone trong một Region được tách biệt để giảm ảnh hưởng khi có sự cố ở một vùng. <br> - Xem cách các Region kết nối qua mạng AWS và vì sao dữ liệu, dịch vụ ở các Region thường độc lập với nhau. <br> - Đối chiếu vai trò của edge location qua ba dịch vụ mà bài giới thiệu đề cập, gồm CloudFront, AWS WAF và Route 53. | 07/07/2026 | 07/07/2026 | [Hạ tầng toàn cầu AWS](https://000092.awsfcaj.com/vi/1-introduce/) |
| 4 | **Các nhóm dịch vụ AWS** <br> - Xác định các bài nhập môn theo nhóm như EC2 cho tính toán, S3 cho lưu trữ, RDS cho cơ sở dữ liệu và VPC cho mạng. <br> - Tìm bài IAM để học về quyền truy cập và bài CloudWatch để học về giám sát hệ thống. | 08/07/2026 | 08/07/2026 | [Khám phá các dịch vụ AWS](https://cloudjourney.awsfcaj.com/vi/1-explore/) |
| 5 | **Mô hình trách nhiệm chia sẻ** <br> - Tìm hiểu mô hình trách nhiệm chia sẻ và phân biệt phần AWS chịu trách nhiệm với phần khách hàng cần bảo vệ hoặc cấu hình. | 09/07/2026 | 09/07/2026 | |
| 6 | **AWS Console và quản lý tài khoản** <br> - Ôn cách truy cập AWS bằng Management Console và xem điều kiện Free Tier dựa trên credit. <br> - Đọc cách mở Billing and Cost Management, chọn mẫu ngân sách tháng và đặt ngưỡng cảnh báo trong AWS Budgets. <br> - Xem lại khuyến nghị dùng MFA cho tài khoản gốc và giới hạn dùng tài khoản này cho công việc hằng ngày. | 10/07/2026 | 10/07/2026 | [Tạo tài khoản AWS và tìm hiểu Free Tier](https://000001.awsfcaj.com/vi/1-aws-free-tier-2025-revolution/) <br> [Billing và AWS Budgets](https://000007.awsfcaj.com/vi/1-create-budget/) <br> [Giới thiệu IAM và MFA](https://000002.awsfcaj.com/vi/1-introduction/) |

### Kết quả Tuần 2:

#### Thứ Hai (06/07/2026)

- Dùng ví dụ một ứng dụng web để so sánh hạ tầng tại chỗ với tài nguyên được cấp theo nhu cầu.
- Phân biệt IaaS, PaaS và SaaS qua phần hệ thống mà người dùng phải tự quản lý.

#### Thứ Ba (07/07/2026)

- Phân biệt Region là khu vực triển khai, còn Availability Zone giúp phân tán tài nguyên trong cùng Region.
- Nhận biết vai trò của các điểm biên khi phục vụ nội dung hoặc tiếp nhận lưu lượng gần người dùng.

#### Thứ Tư (08/07/2026)

- Ghép từng thành phần của một ứng dụng với dịch vụ phù hợp: EC2 chạy ứng dụng, S3 lưu tệp, RDS lưu dữ liệu quan hệ và VPC tổ chức mạng.
- Xác định IAM phụ trách quyền truy cập và CloudWatch cung cấp dữ liệu giám sát.

#### Thứ Năm (09/07/2026)

- Áp dụng mô hình trách nhiệm chia sẻ vào ví dụ EC2: AWS bảo vệ hạ tầng vật lý, còn khách hàng quản lý hệ điều hành khách và quyền truy cập.
- Nhận biết phần việc của khách hàng thay đổi tùy dịch vụ được chọn.

#### Thứ Sáu (10/07/2026)

- Đọc cấu hình ngân sách theo tháng và xác định ngưỡng gửi cảnh báo khi chi phí tăng.
- Ghi nhớ cách bảo vệ tài khoản gốc và dùng danh tính được cấp quyền cho công việc thường ngày.
