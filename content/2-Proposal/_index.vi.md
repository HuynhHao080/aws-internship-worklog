---
title: "Bản đề xuất"
date: 2026-10-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# PolicyOS AI — Trợ lý tra cứu chính sách cho shop phụ kiện

## 1. Tóm tắt đề xuất

PolicyOS AI giúp khách tra cứu điều khoản đổi trả, bảo hành, giao hàng và thanh toán. Khi trả lời, ứng dụng đính kèm đoạn trích từ chính sách hoặc PDF để khách đối chiếu. Quản trị viên có thể soạn bản nháp, công bố chính sách và xử lý yêu cầu hỗ trợ.

[Mở ứng dụng PolicyOS AI](https://djreo5eptvwk5.cloudfront.net/) · [Xem workshop cuối kỳ]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

### 1.1. Mục tiêu và giá trị sử dụng

- **Với khách hàng** Rút ngắn quá trình tìm điều khoản bằng cách đưa câu trả lời, đoạn trích và đường dẫn đến nguồn vào cùng một màn hình. Khách có thể mở trang gốc để xem điều kiện áp dụng và ngoại lệ.
- **Với quản trị viên** Chuẩn bị thay đổi trong bản nháp, đối chiếu với bản đang công bố và chọn thời điểm áp dụng. Khi câu hỏi cần kiểm tra đơn hàng, nhân viên tiếp nhận yêu cầu có nội dung do khách xem lại trước khi gửi.
- **Với người vận hành** Theo dõi lỗi, trạng thái tài liệu và mức sử dụng theo từng bước để biết nên kiểm tra giao diện, API, hàng đợi hay dịch vụ AI.

## 2. Bài toán và phạm vi

Shop thường nhận các câu hỏi lặp lại như “Đổi hàng trong bao lâu?” hoặc “Điều kiện bảo hành là gì?”. Khi câu trả lời không chỉ ra điều khoản, khách khó tự kiểm tra và dễ áp dụng nhầm nội dung đã hết hiệu lực.

| Người dùng | Nhu cầu | Cách ứng dụng đáp ứng |
| --- | --- | --- |
| Khách hàng | Tìm câu trả lời và kiểm tra căn cứ | Chọn chính sách của shop hoặc PDF thuộc tài khoản, mở đoạn trích và trang nguồn. Khi thiếu căn cứ, có thể gửi yêu cầu để nhân viên xác minh thêm. |
| Quản trị viên | Quản lý nội dung và hỗ trợ khách | Soạn bản nháp, công bố hoặc ngừng công bố, đặt ngày hiệu lực và theo dõi yêu cầu hỗ trợ. |

Phạm vi hiện tại là một shop. Việc xác minh đơn hàng, phê duyệt bảo hành và xử lý hoàn tiền do nhân viên đảm nhiệm.

### 2.1. Các tình huống sử dụng

1. **Tra cứu chính sách chung.** Khách hỏi thời hạn đổi hàng. Ứng dụng chọn trong các chính sách đang công bố và còn hiệu lực, sau đó hiển thị điều khoản để khách tự đối chiếu.
2. **Hỏi từ PDF riêng.** Khách tải tài liệu lên thư viện của mình, chờ xử lý rồi chọn **Chỉ PDF đã chọn**. Khi câu trả lời có nguồn, khách bấm vào dẫn nguồn để mở đúng trang và xem đoạn trích.
3. **Cập nhật chính sách.** Quản trị viên soạn bản nháp và kiểm tra ngày bắt đầu, ngày kết thúc. Sau khi công bố, tài liệu chỉ đi vào truy hồi trong khoảng hiệu lực. Nếu cần dùng lại bản trước, quản trị viên khôi phục nội dung vào bản nháp để rà soát trước.
4. **Yêu cầu nhân viên hỗ trợ.** Khi cần xác minh tình trạng đơn hoặc nguyên nhân hỏng, khách xem lại nội dung yêu cầu và đồng ý gửi. Nhân viên có thể nhận việc, phản hồi hoặc bàn giao cho người xử lý tiếp.

### 2.2. Giả định và giới hạn

Phương án được xây dựng cho một shop. Chính sách dùng khi trình bày cần có người phụ trách nội dung rà duyệt. Phạm vi bàn giao tập trung vào tài liệu, tra cứu và hỗ trợ trong ứng dụng. Đồng bộ đơn hàng, thanh toán, xác định quyền lợi bảo hành và tự hoàn tiền nằm ngoài phạm vi.

## 3. Kiến trúc giải pháp

### 3.1. Sơ đồ kiến trúc

*Vị trí chèn sơ đồ kiến trúc PolicyOS AI.*

### 3.2. Các lớp dịch vụ

| Luồng | Dịch vụ và vai trò |
| --- | --- |
| Mở ứng dụng và đăng nhập | CloudFront phục vụ giao diện từ bucket S3 riêng qua OAC. Cognito xác thực tài khoản, API Gateway kiểm tra JWT và Lambda kiểm tra quyền nghiệp vụ. |
| Tải và xử lý PDF | Trình duyệt tải PDF trực tiếp lên S3 qua biểu mẫu có chữ ký. DynamoDB theo dõi tài liệu và phiên bản. SQS chuyển tác vụ cho Lambda worker. Textract hỗ trợ nhận dạng văn bản trên bản scan đủ điều kiện. |
| Hỏi đáp và dẫn nguồn | Ứng dụng xếp hạng các đoạn theo từ khóa trong phạm vi đã chọn. Ở chế độ AI, Amazon Bedrock tạo câu trả lời từ các đoạn được đưa vào. Ứng dụng kiểm tra nguồn trước khi lưu và liên kết tới trang PDF tương ứng. |
| Giám sát và xử lý lỗi | CloudWatch ghi log và theo dõi chỉ số. SQS dùng hàng đợi lỗi để giữ tác vụ cần điều tra. EventBridge lên lịch kiểm tra tác vụ bị kẹt. |

### 3.3. Luồng PDF từ tải lên đến dẫn nguồn

1. **Tạo phiên tải.** Trình duyệt gửi yêu cầu tới API. Lambda gắn phiên tải với tài khoản đang đăng nhập và trả biểu mẫu tải có chữ ký. Trình duyệt dùng biểu mẫu để gửi PDF vào bucket tài liệu riêng.
2. **Xác nhận phiên bản.** Sau khi tải xong, trình duyệt báo đã gửi tệp. API ghi nhận phiên bản đối tượng S3 cùng trạng thái tài liệu trong DynamoDB. DynamoDB Streams đưa thay đổi tới dispatcher, rồi dispatcher gửi việc vào SQS.
3. **Xử lý nền.** Worker đọc đúng phiên bản PDF, trích văn bản theo trang và lưu kết quả để thư viện hiển thị. PDF scan đủ điều kiện có thể đi qua Textract. Tác vụ lỗi kéo dài được giữ trong hàng đợi lỗi. Lịch EventBridge kiểm tra việc bị kẹt để có thể khôi phục xử lý.
4. **Chọn nguồn và trả lời.** Người dùng chọn chính sách chung, PDF riêng hoặc cả hai. Hệ thống ưu tiên các đoạn khớp từ khóa trong nguồn được phép. Ở chế độ AI, Bedrock dùng đoạn đã chọn để tạo câu trả lời. API đối chiếu các nguồn trước khi lưu lịch sử. Khi bấm nguồn PDF, ứng dụng mở trang sau khi kiểm tra quyền của tài khoản.

### 3.4. Triển khai và vận hành

AWS SAM mô tả hạ tầng ứng dụng để có thể kiểm tra template và build các Lambda cùng mã nguồn. Hồ sơ phát hành đối chiếu tệp giao diện và gói Lambda trước khi cập nhật bản công khai. Bản công khai và staging R3 có stack riêng. Backend và lưu trữ đặt ở Singapore. Hồ sơ workshop ghi nhận một lượt suy luận Bedrock dùng hồ sơ Global được xử lý ở vùng ngoài Singapore. [Hướng dẫn triển khai và kiểm thử]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

## 4. Bảo mật và tiêu chí nghiệm thu

- **Quyền truy cập PDF** Dùng tài khoản khác để kiểm tra tài liệu riêng bị từ chối. Backend đối chiếu danh tính từ JWT với chủ sở hữu đã lưu.
- **Nguồn chính sách hợp lệ** Kiểm tra tra cứu chỉ dùng bản đã công bố và còn hiệu lực. Lưu bản nháp riêng để quản trị viên rà trước khi công bố.
- **Câu trả lời kiểm tra được** Đối chiếu điều khoản, đoạn trích và số trang. Khi nguồn không đủ, ứng dụng cần báo thiếu căn cứ.

Ngày **27/11/2026**, một câu hỏi AI trên bản công khai dẫn đúng **trang 2** của PDF chính sách 11 trang. Ngày 28/11, câu trả lời đã lưu mở được đoạn đánh dấu và toàn bộ trang nguồn. [Hồ sơ kiểm chứng]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

### 4.1. Ca kiểm tra và dấu hiệu đạt

| Ca kiểm tra | Dấu hiệu đạt | Căn cứ |
| --- | --- | --- |
| Đăng nhập và API | Người dùng quay về ứng dụng sau khi đăng nhập. Route hồ sơ trả `401` khi thiếu phiên. | Kiểm tra kết nối trong workshop. |
| Cách ly tài liệu | Tài khoản A mở được PDF của mình. PDF của A không xuất hiện với B và truy cập trực tiếp bị từ chối. | Có ca kiểm thử theo quyền sở hữu. Cần xác nhận lại với hai tài khoản được cấp phép trên bản công khai. |
| Tra cứu trong phạm vi | Chế độ chỉ dùng PDF đã chọn lấy nguồn từ tài liệu đó. Câu hỏi ngoài nội dung báo thiếu căn cứ. | Bài thực hành PDF mẫu và chế độ trích nguồn. |
| Hiệu lực chính sách | Bản nháp, bản đã hết hạn hoặc chưa đến ngày áp dụng được loại khỏi nguồn tra cứu. | [Hồ sơ kiểm tra ngày hiệu lực]({{< relref "/5-Workshop/5.7-PolicyAssistant/PolicyValidity" >}}). |
| Dẫn nguồn và lịch sử | Trang và đoạn trích khớp tài liệu. Câu trả lời đã lưu mở lại được nguồn. | Lượt xác nhận ngày 27–28/11. |

Đợt 28–29/11 ghi **490 kiểm thử Python và 123 kiểm thử giao diện đạt trên máy**, cùng kết quả SAM build sáu hàm. Hồ sơ ghi 11 ca kiểm thử trực tiếp được bỏ qua trong đợt này.

## 5. Dự toán chi phí

Bảng dự toán ghi **7,10 USD/tháng ở tải cơ sở** và **11,97 USD/tháng ở tải tăng**, theo giả định 30 ngày trước ưu đãi và thuế. Các đầu vào gồm số người dùng, số lượt hỏi, lượng token, số trang OCR và dung lượng lưu trữ. Ngưỡng kế hoạch là **50 USD/tháng**. Hồ sơ ngày 29/11 ghi cấu hình cảnh báo cấp tài khoản là **100 USD/tháng**. [Bảng dự toán và giả định]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}})

### 5.1. Giả định tính chi phí

| Đầu vào trong 30 ngày | Tải cơ sở | Tải tăng |
| --- | ---: | ---: |
| Người dùng hoạt động | 50 | 150 |
| PDF tải lên | 100 | 300 |
| Trang qua OCR | 200 | 600 |
| Lượt hỏi dùng AI | 1.000 | 2.000 |
| Token trên mỗi lượt hỏi | 8.000 vào / 900 ra | 8.000 vào / 900 ra |

Mô hình còn tính API, Lambda xử lý nền, hàng đợi, tệp và phiên bản lưu trên S3, DynamoDB, CloudFront, log và cảnh báo. Khi có số liệu dùng thật, đối chiếu riêng số trang OCR, lượt gọi mô hình và dung lượng log với các giả định trên. Cảnh báo ngân sách có thể đến trễ so với thời điểm phát sinh chi phí.

## 6. Bàn giao và rủi ro

| Hạng mục | Nội dung bàn giao |
| --- | --- |
| Ứng dụng và mã nguồn | Bản công khai, hướng dẫn tái lập và kiểm tra theo phạm vi từng bản phát hành. |
| Workshop Việt–Anh | Thực hành tải PDF, hỏi đáp, mở nguồn, rà quyền truy cập và xử lý tình huống lỗi. |
| Hồ sơ nghiệm thu | Báo cáo kiểm thử, bằng chứng dẫn nguồn đã lọc thông tin riêng và bảng dự toán. |

Trước khi phục vụ khách thật, shop cần duyệt nội dung chính sách và xác nhận các tình huống vận hành còn mở, gồm PDF scan và cách ly tài liệu giữa hai tài khoản trên bản công khai.

### 6.1. Các mốc dự án và chốt hồ sơ

| Mốc | Nội dung |
| --- | --- |
| Tháng 10/2026 | Định hình phạm vi, luồng đăng nhập, quyền sở hữu và xử lý PDF. Nghiệm thu một câu hỏi mẫu trên AI Pilot, sau đó cập nhật quy trình quản trị bản nháp và công bố. |
| Đầu tháng 11/2026 | Đối chiếu các bản phát hành qua CloudFront, kiểm tra chính sách theo ngày hiệu lực và rà luồng hỗ trợ, khôi phục bản nháp, hỏi tiếp từ lịch sử. |
| 25–29/11/2026 | Kiểm tra staging R3, ghi bằng chứng dẫn nguồn PDF trên bản công khai và tổng hợp workshop Việt–Anh. |
| 30/11/2026 | Hạn nộp hồ sơ. Đối chiếu nhật ký, workshop, sơ đồ, dự toán và bằng chứng trước khi nộp. |

### 6.2. Rủi ro và cách xử lý

| Rủi ro | Cách xử lý |
| --- | --- |
| Nguồn thay đổi hoặc không đủ để trả lời | Giới hạn truy hồi theo phạm vi, kiểm tra lại nguồn trước khi lưu và báo thiếu căn cứ khi cần. |
| PDF xử lý chậm hoặc lỗi | Hiển thị trạng thái theo tài liệu, đối chiếu phiên bản S3 và kiểm tra hàng đợi lỗi để tìm bước bị kẹt. |
| Hai quản trị viên sửa cùng lúc | Dùng mã phiên bản chỉnh sửa để từ chối thao tác dựa trên bản cũ. Tải lại nội dung trước khi lưu tiếp. |
| Chi phí tăng khi thêm người dùng hoặc PDF scan | Theo dõi lượng dùng thực tế và ngưỡng cảnh báo trước khi tăng phạm vi. |

[Hồ sơ nộp]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) · [Tài liệu thiết kế chi tiết]({{< relref "/2-Proposal/CurrentSolution" >}}) · [Lịch sử đề xuất]({{< relref "/2-Proposal/History" >}})

<details>
<summary>Ghi chú đồng bộ hồ sơ</summary>

<!-- policy-assistant-managed:begin -->
[Hồ sơ từng bản phát hành]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}})
<!-- policy-assistant-managed:end -->

</details>
