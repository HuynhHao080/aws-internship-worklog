---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## PolicyOS AI – Trợ lý tra cứu chính sách có dẫn nguồn trên AWS

### Tổng quan

Một khách hàng muốn biết mình còn bao nhiêu ngày để gửi yêu cầu bảo hành. Câu trả lời cần chỉ ra điều khoản và đúng trang trong tài liệu để khách hàng tự kiểm tra. Trong workshop **First Cloud AI Journey (FCAJ)** này, bạn sẽ đăng nhập vào PolicyOS AI, tải một PDF mẫu và đi hết luồng từ lúc gửi tài liệu đến khi mở đoạn trích đã được đánh dấu.

**Thời lượng khoảng 20 phút.** Cần trình duyệt, tài khoản được phép truy cập và PDF mẫu một trang. Bật **Trích nguồn không dùng AI** cho bài thực hành chính. Phần gọi mô hình là bài mở rộng dành cho người đã được duyệt chi phí.

**[Bắt đầu bài thực hành]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})** · [Tải PDF mẫu](/aws-internship-worklog/workshop/policyos-warranty-sample.pdf) · [Mở ứng dụng PolicyOS AI](https://djreo5eptvwk5.cloudfront.net/#assistant)

![Màn hình bắt đầu của PolicyOS AI trước khi đăng nhập](/aws-internship-worklog/images/policy-assistant/fcaj-final-public-start.png)

*Màn hình bắt đầu của ứng dụng trên CloudFront. Sau khi xác thực bằng Cognito, người học quay về trang Trợ lý chính sách.*

### Kiến trúc bạn sẽ gặp

| Thành phần | Vai trò trong bài thực hành |
| --- | --- |
| **CloudFront và Amazon S3** | Phân phối giao diện từ bucket riêng. Trình duyệt tải PDF trực tiếp lên bucket tài liệu bằng biểu mẫu có chữ ký. |
| **Amazon Cognito, API Gateway và AWS Lambda** | Xác thực phiên đăng nhập, tiếp nhận yêu cầu và kiểm tra quyền trên tài liệu. |
| **Amazon DynamoDB, Amazon SQS và AWS Lambda** | Theo dõi trạng thái tài liệu và chuyển công việc trích xuất văn bản cho worker xử lý nền. |
| **Amazon Bedrock và Amazon CloudWatch** | Bedrock hỗ trợ tạo câu trả lời ở chế độ AI. CloudWatch cung cấp log và chỉ số để kiểm tra khi tác vụ gặp lỗi. |

### Nội dung workshop

1. [Chuẩn bị tài khoản và PDF mẫu]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#2-chuẩn-bị" >}})
2. [Đọc luồng kiến trúc từ trình duyệt đến worker]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#3-kiến-trúc-và-luồng-dữ-liệu" >}})
3. [Tải PDF và kiểm tra văn bản trích xuất]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#bài-1--tải-tài-liệu-và-kiểm-tra-văn-bản-đã-trích" >}})
4. [Hỏi từ PDF đã chọn và mở đúng trang nguồn]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#bài-2--tìm-điều-khoản-và-mở-đúng-trang-nguồn" >}})
5. [Thử chế độ AI và đối chiếu quyền tài khoản khi đủ điều kiện]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#bài-3--kiểm-tra-ai-và-phân-quyền" >}})
6. [Xử lý sự cố, đối chiếu chi phí và dọn dữ liệu thực hành]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#6-giám-sát-và-xử-lý-sự-cố" >}})

### Kết quả mong đợi

| Điểm kiểm tra | Kết quả trên PDF mẫu |
| --- | --- |
| Tải và xử lý tệp | Tài liệu hiện **Sẵn sàng**, đọc được nội dung một trang. |
| Hỏi thời hạn bảo hành | Câu trả lời trích được **30 ngày** với dẫn nguồn đến **trang 1**. |
| Mở dẫn nguồn | Giao diện hiển thị đoạn liên quan và cho phép đọc toàn bộ trang. |
| Hỏi phí giao hàng qua đêm | Ứng dụng báo thiếu căn cứ trong PDF đã chọn. |

**Minh chứng đã ghi nhận.** Ngày 27/11/2026, một lượt hỏi AI trên bản AWS công khai dẫn đúng **trang 2** của một tài liệu chính sách 11 trang. Ngày 28/11, câu trả lời đã lưu được mở lại để kiểm tra đoạn tô nổi bật và toàn văn trang. [Xem bảng minh chứng]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#9-bằng-chứng-để-đối-chiếu" >}})

### Tái lập và bàn giao

- [Build và kiểm thử mã nguồn]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#4-bản-triển-khai" >}}) khi cần tái lập trên máy.
- [Xem bản bàn giao]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) để đối chiếu các mốc kiểm thử và phát hành.
- [Đọc bộ hồ sơ nộp]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) để tìm đề xuất, workshop và bằng chứng kỹ thuật.
- [Tham khảo bài học S3 và VPC Endpoint của FCAJ](5.1-workshop-overview/) để đọc thêm về cách truy cập S3 từ mạng riêng.
