---
title: "Nhật ký Tuần 2"
menuTitle: "Nhật ký Tuần 2"
date: 2026-07-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-2}

- Phân biệt hạ tầng tại chỗ với điện toán đám mây và nhận biết ba mô hình IaaS, PaaS, SaaS.
- Tìm hiểu hạ tầng toàn cầu, các nhóm dịch vụ chính và mô hình trách nhiệm chia sẻ của AWS.
- Làm quen với AWS Management Console, Free Tier, quản lý chi phí và bảo mật tài khoản.

## Công việc trong tuần {#công-việc-triển-khai-trong-tuần}

| Thứ | Nội dung công việc | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Điện toán đám mây** <br> - So sánh hạ tầng tại chỗ với điện toán đám mây và phân biệt ba mô hình dịch vụ IaaS, PaaS và SaaS. | [06/07/2026](#thứ-hai-06072026) | 06/07/2026 | [Tổng quan điện toán đám mây](https://aws.amazon.com/what-is-cloud-computing/) |
| 3 | **Hạ tầng toàn cầu AWS** <br> - Tìm hiểu cách các Availability Zone trong một Region được tách biệt để giảm ảnh hưởng khi có sự cố ở một vùng. <br> - Xem cách các Region kết nối qua mạng AWS và vì sao dữ liệu, dịch vụ ở các Region thường độc lập với nhau. <br> - Đối chiếu vai trò của edge location qua ba dịch vụ mà bài giới thiệu đề cập, gồm CloudFront, AWS WAF và Route 53. | [07/07/2026](#thứ-ba-07072026) | 07/07/2026 | [Hạ tầng toàn cầu AWS](https://000092.awsfcaj.com/vi/1-introduce/) |
| 4 | **Các nhóm dịch vụ AWS** <br> - Xác định các bài nhập môn theo nhóm như EC2 cho tính toán, S3 cho lưu trữ, RDS cho cơ sở dữ liệu và VPC cho mạng. <br> - Tìm bài IAM để học về quyền truy cập và bài CloudWatch để học về giám sát hệ thống. | [08/07/2026](#thứ-tư-08072026) | 08/07/2026 | [Khám phá các dịch vụ AWS](https://cloudjourney.awsfcaj.com/vi/1-explore/) |
| 5 | **Mô hình trách nhiệm chia sẻ** <br> - Tìm hiểu mô hình trách nhiệm chia sẻ và phân biệt phần AWS chịu trách nhiệm với phần khách hàng cần bảo vệ hoặc cấu hình. | [09/07/2026](#thứ-năm-09072026) | 09/07/2026 | [Mô hình trách nhiệm chia sẻ](https://aws.amazon.com/compliance/shared-responsibility-model/) |
| 6 | **AWS Console và quản lý tài khoản** <br> - Ôn cách truy cập AWS bằng Management Console và xem điều kiện Free Tier dựa trên credit. <br> - Đọc cách mở Billing and Cost Management, chọn mẫu ngân sách tháng và đặt ngưỡng cảnh báo trong AWS Budgets. <br> - Xem lại khuyến nghị dùng MFA cho tài khoản gốc và giới hạn dùng tài khoản này cho công việc hằng ngày. | [10/07/2026](#thứ-sáu-10072026) | 10/07/2026 | [Tạo tài khoản AWS và tìm hiểu Free Tier](https://000001.awsfcaj.com/vi/1-aws-free-tier-2025-revolution/) <br> [Billing và AWS Budgets](https://000007.awsfcaj.com/vi/1-create-budget/) <br> [Giới thiệu IAM và MFA](https://000002.awsfcaj.com/vi/1-introduction/) |

## Kết quả trong tuần {#kết-quả-tuần-2}

- Phác thảo bốn phần của ứng dụng web gồm nơi chạy ứng dụng, lưu tệp, lưu dữ liệu và kết nối mạng.
- Dùng ví dụ EC2 để xác định những việc người dùng chịu trách nhiệm, gồm quản lý hệ điều hành và quyền truy cập.

**Đọc thêm** · [Khái niệm điện toán đám mây của AWS](https://aws.amazon.com/what-is-cloud-computing/) · [Mô hình trách nhiệm chia sẻ](https://aws.amazon.com/compliance/shared-responsibility-model/)

### Ghi chép theo ngày

#### Thứ Hai (06/07/2026)

Tôi lấy một ứng dụng web làm ví dụ để so hạ tầng tự chuẩn bị với tài nguyên được cấp theo nhu cầu. Khi gặp IaaS, PaaS và SaaS, tôi xem người dùng còn phải tự quản lý những phần nào.

Tôi nhớ ba mô hình qua phần việc người dùng còn phải lo. Có cách mình xem cả hệ điều hành, có cách chỉ đưa ứng dụng lên nền tảng, và có cách chỉ vào dùng phần mềm.

#### Thứ Ba (07/07/2026)

Tôi đọc Region là khu vực triển khai, còn Availability Zone giúp phân tán tài nguyên trong khu vực đó. Edge location là chỗ tiếp nhận lưu lượng hoặc phục vụ nội dung gần người dùng hơn.

Nếu hai máy trên sơ đồ nằm ở hai Availability Zone trong cùng Region, tôi đọc đó là cách phân bố tài nguyên trong một khu vực. Điểm biên là phần tôi dùng để giải thích cách nội dung đến gần người dùng hơn.

#### Thứ Tư (08/07/2026)

Tôi ghép phần chạy ứng dụng, lưu tệp, dữ liệu quan hệ và đường mạng lần lượt với EC2, S3, RDS và VPC. Tôi đặt IAM ở phần quyền truy cập và CloudWatch ở chỗ theo dõi hệ thống.

Khi xem một ứng dụng web, tôi nhìn việc đang cần làm trước rồi mới tìm dịch vụ. Chẳng hạn câu hỏi tệp nằm ở đâu đưa tôi tới S3, còn câu hỏi ai được mở nó đưa tôi tới phần quyền.

#### Thứ Năm (09/07/2026)

Ví dụ EC2 giúp tôi thấy AWS quản lý hạ tầng vật lý, còn mình quản lý hệ điều hành và quyền truy cập. Khi đổi dịch vụ, tôi xem lại phần nào vẫn do người dùng phụ trách.

Với EC2, bản cập nhật của hệ điều hành khách nằm trong phần người dùng quản lý. Ví dụ này giúp tôi hiểu vì sao khi qua một dịch vụ khác, mình nên đọc lại phần trách nhiệm tương ứng.

#### Thứ Sáu (10/07/2026)

Tôi xem cách đặt ngưỡng gửi cảnh báo trong ví dụ ngân sách theo tháng. Với tài khoản, tôi ghi nhớ việc bảo vệ danh tính gốc và dùng quyền phù hợp cho việc thường ngày.

Tôi để ý mỗi cảnh báo có ngưỡng, chu kỳ và người nhận. Khi xem lại cấu hình mẫu, tôi sẽ đối chiếu cả ba để hiểu cảnh báo đang áp dụng ở phạm vi nào.

### Ghi chú thực hành

#### Các thành phần của một ứng dụng web {#chia-một-ứng-dụng-web-ra-từng-phần}

Tôi đặt chỗ chạy ứng dụng, chỗ giữ tệp và chỗ giữ dữ liệu thành ba ô. Khi nhìn sơ đồ, tôi tìm thêm đường kết nối, quyền truy cập và nơi theo dõi lỗi. Tới [bài ôn kiến trúc ở Tuần 13]({{< relref "/1-Worklog/1.13-Week13" >}}), tôi dùng lại cách chia này để đọc sơ đồ nhiều dịch vụ hơn.

#### Ví dụ đọc sơ đồ một website nhỏ {#ví-dụ-ôn-tập--chia-một-website-nhỏ-ra-để-đọc-sơ-đồ}

Tôi giả sử website cần chạy ứng dụng, giữ hình và lưu thông tin người dùng. Tôi đặt EC2, S3 và RDS vào ba vị trí tương ứng. Sau đó tôi vẽ VPC cho đường kết nối, đặt IAM ở chỗ cấp quyền và CloudWatch ở chỗ cần xem log. Làm từng bước giúp tôi thấy mỗi tên dịch vụ trên sơ đồ gắn với một việc.

Nếu được hỏi hình lưu vào đâu, tôi nhìn theo phần tệp của website. Nếu được hỏi ai có quyền sửa dữ liệu, tôi quay lại phần tài khoản và quyền ứng dụng. Cách tôi nhớ bài là đi từ câu hỏi cụ thể tới chỗ cần đọc trong sơ đồ.

{{< worklog-navigation >}}
