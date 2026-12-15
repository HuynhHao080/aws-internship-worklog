---
title: "Workshop"
lastmod: 2026-12-13
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## PolicyOS AI · Từ PDF đến câu trả lời có dẫn nguồn

Trong bài thực hành này, bạn đóng vai khách của một shop phụ kiện. Bạn tải PDF bảo hành mẫu, hỏi về thời hạn gửi yêu cầu, rồi mở đúng trang chứa điều khoản để đối chiếu câu trả lời.

- **Thời lượng:** Khoảng 20 phút.
- **Chuẩn bị:** Trình duyệt, một tài khoản thử được cấp quyền và [PDF bảo hành mẫu](/aws-internship-worklog/workshop/policyos-warranty-sample.pdf).
- **Kết quả:** Tìm được điều khoản **30 ngày ở trang 1** trong PDF mẫu và nhận phản hồi thiếu căn cứ khi hỏi phí giao hàng qua đêm.

[Bắt đầu từ phần chuẩn bị]({{< relref "/5-Workshop/5.2-Preparation" >}}) · [Mở bản công khai R7-RC2](https://djreo5eptvwk5.cloudfront.net/#assistant)

![Màn hình Trợ lý chính sách trước khi đăng nhập](/aws-internship-worklog/images/policy-assistant/fcaj-final-public-start.png)

## Cách đi qua Workshop

- **Thực hành với một PDF:** Xem mục 5.2, làm lần lượt 5.5.1 và 5.5.2, rồi dọn dữ liệu ở 5.7. Mục tiêu là tự mở được đúng trang và đọc lại điều khoản.
- **Tìm hiểu cách dựng hệ thống:** Đọc kiến trúc ở 5.3, đối chiếu bản triển khai ở 5.4 và theo dấu sự cố ở 5.6.
- **Trình bày bằng hồ sơ đã lưu:** Mở 5.8 để chọn ảnh giao diện, ảnh Console và kết quả đúng môi trường. [Video demo với hai PDF gốc]({{< relref "/5-Workshop/5.8-Evidence#video-demo-ss1" >}}) · [Kịch bản demo]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}})

## Xem sản phẩm và số liệu

- [Bản ghi nghiệm thu trên AWS · 30 giây](/aws-internship-worklog/workshop/policyos-ss1-demo.webm) cho thấy thao tác mở điều khoản tại trang 1 từ câu trả lời. [Video hướng dẫn · 6 phút 33 giây]({{< relref "/5-Workshop/5.8-Evidence#video-demo-ss1" >}}) đi qua các tình huống Samsung và AppleCare+ trong bài mô phỏng.
- [Sơ đồ và ảnh AWS Console]({{< relref "/5-Workshop/5.3-Architecture" >}}) cho biết các dịch vụ phối hợp ra sao. [Dự toán AWS Pricing Calculator]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}}) ghi mức **4,40 USD/tháng** theo giả định 20.000 lượt API và 200 trang OCR mỗi tháng.

## Nội dung Workshop

1. [5.1 Tổng quan PolicyOS AI]({{< relref "/5-Workshop/5.7-PolicyAssistant" >}}) — Bài thực hành đầy đủ, bản bàn giao, demo và hồ sơ nộp.
2. [5.2 Chuẩn bị môi trường]({{< relref "/5-Workshop/5.2-Preparation" >}}) — Tài khoản, PDF mẫu và cách chọn chế độ thực hành.
3. [5.3 Kiến trúc và luồng dữ liệu]({{< relref "/5-Workshop/5.3-Architecture" >}}) — Cognito, tải PDF, xử lý nền và mở dẫn nguồn.
4. [5.4 Build và triển khai bằng AWS SAM]({{< relref "/5-Workshop/5.4-Deployment" >}}) — Tạo gói từ mã nguồn, đọc Change Set và kiểm tra sau phát hành.
5. [5.5 Thực hành trên ứng dụng]({{< relref "/5-Workshop/5.5-Exercises" >}}) — Tải PDF, hỏi và kiểm nguồn, rồi thực hành các luồng của khách và quản trị.
   - [5.5.1 Tải PDF và đọc văn bản]({{< relref "/5-Workshop/5.5-Exercises/UploadPdf" >}})
   - [5.5.2 Hỏi và mở trang dẫn nguồn]({{< relref "/5-Workshop/5.5-Exercises/Citations" >}})
   - [5.5.3 Kiểm tra quyền và chế độ AI]({{< relref "/5-Workshop/5.5-Exercises/Validation" >}})
   - [5.5.4 Đánh giá câu trả lời]({{< relref "/5-Workshop/5.5-Exercises/Feedback" >}})
   - [5.5.5 Gửi yêu cầu hỗ trợ]({{< relref "/5-Workshop/5.5-Exercises/Support" >}})
   - [5.5.6 Soạn, duyệt và công bố chính sách]({{< relref "/5-Workshop/5.5-Exercises/Publication" >}})
6. [5.6 Giám sát và xử lý sự cố]({{< relref "/5-Workshop/5.6-Operations" >}}) — Lần lỗi qua SQS, Worker, CloudWatch và SNS.
7. [5.7 Chi phí và dọn dẹp]({{< relref "/5-Workshop/5.7-CostCleanup" >}}) — Giả định dự toán và các bước dọn dữ liệu thử.
8. [5.8 Kết quả và minh chứng]({{< relref "/5-Workshop/5.8-Evidence" >}}) — Kết quả theo môi trường và kịch bản demo.

Bài chính dùng **Trích nguồn không dùng AI**. Bạn có thể xem toàn bộ tài liệu và ảnh mà không cần tài khoản AWS. Chỉ đăng nhập hoặc tải tệp trong môi trường đã được duyệt cho bài thực hành.

[Tài liệu tham khảo về S3 và VPC Endpoint](5.1-workshop-overview/)
