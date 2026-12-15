---
title: "Kiến trúc và luồng dữ liệu"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

[![Sơ đồ kiến trúc SS1 của PolicyOS AI](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png)](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png)

## Theo dấu một PDF

1. **Đăng nhập.** CloudFront phân phối giao diện từ bucket S3 riêng qua OAC. Cognito xác thực người dùng. API Gateway kiểm JWT và Lambda kiểm quyền theo vai trò, chủ sở hữu.
2. **Tải tệp.** API cấp phiên tải có chữ ký. Trình duyệt gửi PDF thẳng vào S3. Bước xác nhận nộp tài liệu ghi phiên bản và metadata cần xử lý.
3. **Xử lý nền.** DynamoDB Streams phát thay đổi sang Dispatcher. Dispatcher đưa việc vào SQS cho Worker. Worker đọc phiên bản đã ghi, trích xuất văn bản và chỉ dùng Textract khi PDF scan phù hợp và cấu hình cho phép.
4. **Hỏi và mở nguồn.** API tìm nguồn trong phạm vi được phép. Chế độ AI gửi đoạn chọn được đến Bedrock. Khi người dùng mở một dẫn nguồn riêng tư, API kiểm quyền tài liệu lần nữa.

HTTP tải tệp thành công cho thấy S3 đã nhận tệp. Mốc **Sẵn sàng** cho thấy Worker đã hoàn tất và giao diện có thể đọc văn bản.

## Từ phiên tải đến đúng phiên bản PDF

1. Trong luồng trên trình duyệt, `POST /documents/upload-session` tạo phiên và cấp biểu mẫu tải có chữ ký. Sau khi S3 nhận tệp, giao diện gửi mã tài liệu và khóa đối tượng đến `POST /documents/submit`. Xác nhận nộp thành công là mốc để công việc xử lý nền bắt đầu.
2. Trên SS1, API kiểm người sở hữu, khóa của phiên tải và tính toàn vẹn của tệp. Bản ghi sau khi nộp gồm phiên bản S3 và SHA-256. Worker xử lý phiên bản đã ghi, nên một lần tải khác có cùng tên hiển thị không đổi nguồn của tác vụ đã nộp.
3. Luồng QA kiểm phiên bản chặt hơn bằng cách yêu cầu phiên tải có ràng buộc và gửi trước `expected_version_id` cùng `expected_sha256`. SS1 dùng chung tuyến `/documents/submit` cho hai chế độ. R7-RC2 còn tuyến tương thích `/documents/submit-versioned`. Bài tải trên giao diện dùng luồng trình duyệt ở bước 1.

## Lý do chọn dịch vụ theo Well-Architected

| Trụ cột | Quyết định và chỗ đối chiếu |
| --- | --- |
| Vận hành | Dùng CloudWatch để theo dõi chỉ số và nhật ký, SNS để gửi cảnh báo. Mục 5.6 chỉ cách đối chiếu cùng một tác vụ qua các dịch vụ. |
| Bảo mật | Cognito xác thực, API Gateway kiểm JWT và API kiểm chủ sở hữu. Bucket tài liệu riêng tư. Ảnh cấu hình ở dưới và ca truy cập chéo trong ma trận kiểm hai phần khác nhau. |
| Độ tin cậy | SQS giữ tác vụ chờ, hàng đợi lỗi giữ các tác vụ không xử lý được, Recovery tìm lại tác vụ quá hạn. Hồ sơ SS1 có ca hết thời gian chạy và chuyển tác vụ sang hàng đợi lỗi. |
| Hiệu năng | Tệp đi thẳng từ trình duyệt lên S3, còn Lambda xử lý nền sau khi nộp. Cách này giảm dữ liệu đi qua API và cho phép người dùng theo dõi trạng thái trong lúc chờ. |
| Chi phí | Ưu tiên xử lý PDF có lớp chữ trước khi cần Textract, chỉ gọi Bedrock khi dùng chế độ AI, và giới hạn số lượt hỏi. Xem giả định và cách dọn tài nguyên ở mục 5.7. |

## Ảnh Console để đối chiếu

![API Gateway gắn bộ xác thực JWT vào POST documents submit](/aws-internship-worklog/images/policy-assistant/ss1-console/a2-api-jwt.jpg)

Ảnh của môi trường **SS1 nghiệm thu tại Singapore** cho thấy tuyến nộp tài liệu bắt buộc JWT. Kết quả cấp quyền giữa hai chủ tài liệu nằm trong [ma trận nghiệm thu](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv). SS1 có **56 tuyến, 55 tuyến JWT**. Bản công khai R7-RC2 ghi **57 tuyến, 56 tuyến JWT** trong biên bản riêng.

## Đối chiếu từng ranh giới của luồng

| Điểm kiểm | Điều cần đọc |
| --- | --- |
| Danh tính → API | Cognito xác thực tài khoản, API Gateway kiểm JWT và API gọi kiểm quyền nghiệp vụ. Hai tài khoản thử là ca đối chứng cho quyền sở hữu. |
| Phiên tải → S3 | Bucket tài liệu bật versioning. Hồ sơ nộp gắn với phiên bản, để Worker đọc đúng lượt tải khi tên hiển thị giống nhau. |
| Metadata → hàng đợi | Stream của bảng metadata lưu ảnh cũ và mới. Dispatcher nhận thay đổi rồi chuyển công việc vào Document Queue. |
| Hỏi → mở lại trang | Kết quả cần khớp **tệp, trang và điều khoản**. Khi tài liệu không đủ căn cứ, phản hồi cần cho biết phần còn thiếu. |

### Ảnh cấu hình bổ sung

- [Cognito · Extensions](/aws-internship-worklog/images/policy-assistant/ss1-console/a7-cognito-trigger.jpg) cho thấy Signup Guard được gắn với trigger Pre sign-up.
- [S3 · Properties](/aws-internship-worklog/images/policy-assistant/ss1-console/a5-s3-versioning.jpg) cho thấy Bucket Versioning ở trạng thái **Enabled**.
- [DynamoDB · Exports and streams](/aws-internship-worklog/images/policy-assistant/ss1-console/a6-dynamodb-stream.jpg) cho thấy Stream **On**, kiểu xem **New and old images**.

Ba ảnh này ghi cấu hình SS1. Hành vi đăng ký, xử lý đúng phiên bản và chuyển tác vụ được đối chiếu trong ma trận nghiệm thu.

[Tiếp theo · Build và triển khai]({{< relref "/5-Workshop/5.4-Deployment" >}})
