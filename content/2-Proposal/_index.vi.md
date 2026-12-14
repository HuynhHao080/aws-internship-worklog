---
title: "Bản đề xuất"
date: 2026-10-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

<link rel="stylesheet" href="/aws-internship-worklog/css/proposal.css">

## 1. Tóm tắt đề xuất

**PolicyOS AI** là ứng dụng giúp khách của shop phụ kiện tra cứu chính sách đổi trả, bảo hành, giao hàng và thanh toán. Khách có thể hỏi trên chính sách shop đã công bố hoặc trên PDF thuộc tài khoản của mình. Khi có câu trả lời, ứng dụng hiển thị nguồn để khách mở lại điều khoản. Quản trị viên quản lý nội dung công bố và tiếp nhận yêu cầu hỗ trợ.

Tôi thực hiện PolicyOS AI như một **dự án cá nhân**. Tôi xác định bài toán, thiết kế kiến trúc AWS, phát triển ứng dụng, thiết lập quy trình triển khai, kiểm thử và chuẩn bị Workshop Việt–Anh.

[Mở bản công khai](https://djreo5eptvwk5.cloudfront.net/) · [Xem bài thực hành]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

## 2. Bài toán và phạm vi

Một khách hỏi “Tôi còn được đổi hàng không?” có thể nhận được một con số đúng nhưng áp dụng sai nếu câu trả lời bỏ qua loại hàng, ngày hiệu lực hoặc ngoại lệ. Khi chính sách nằm trong nhiều tệp và bản cũ vẫn được lưu, khách khó biết nên tin đoạn nào. Nhân viên cũng phải mất thời gian tìm và giải thích lại điều khoản.

Mục tiêu là đưa câu trả lời, điều khoản gốc và trang nguồn vào cùng một luồng tra cứu. Hệ thống giới hạn nguồn theo quyền của người hỏi và trạng thái công bố. Khi tài liệu thiếu căn cứ, kết quả mong đợi là báo thiếu thông tin để khách có thể hỏi nhân viên.

| Luồng nghiệp vụ | Giá trị trong phạm vi đề xuất |
| --- | --- |
| Tải và xử lý tài liệu | Khách có thư viện PDF riêng, xem được trạng thái xử lý và trang nguồn. |
| Hỏi đáp có dẫn nguồn | Khách chọn phạm vi tra cứu và đối chiếu câu trả lời với điều khoản gốc. |
| Phản hồi câu trả lời | Khách đánh giá câu trả lời, quản trị viên theo dõi phản hồi tổng hợp. |
| Yêu cầu hỗ trợ | Khách xem nội dung sẽ chia sẻ trước khi gửi. Nhân viên tiếp nhận và bàn giao yêu cầu khi cần. |
| Công bố chính sách | Quản trị viên soạn nháp, rà ngày hiệu lực, công bố hoặc ngừng công bố. |

Đề xuất phục vụ **một shop** và dùng chính sách **mẫu** cho demo. Việc kiểm tra đơn hàng, phê duyệt bảo hành, xử lý thanh toán và hoàn tiền thuộc quy trình của shop.

## 3. Kiến trúc giải pháp

### 3.1. Sơ đồ kiến trúc

[![Kiến trúc SS1 của PolicyOS AI, thể hiện đăng nhập, xử lý PDF, hỏi đáp và giám sát](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png)](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png)

Sơ đồ **SS1 trong hồ sơ nộp** mô tả cấu hình mục tiêu có **56 tuyến API**, trong đó **55 tuyến bảo vệ bằng JWT**. Bấm ảnh để mở bản gốc. Phần kết quả bên dưới ghi riêng bản R7-RC2 công khai và môi trường nghiệm thu theo sơ đồ này.

### 3.2. Các lớp dịch vụ

| Phần hệ thống | Cách triển khai và lý do chọn |
| --- | --- |
| Giao diện và xác thực | CloudFront đọc tệp giao diện từ bucket S3 riêng qua OAC. Cognito thực hiện đăng nhập. API Gateway xác thực JWT, sau đó API Lambda kiểm quyền nghiệp vụ và chủ sở hữu. |
| Tải và xử lý PDF | Trình duyệt gửi PDF trực tiếp tới S3 bằng biểu mẫu có chữ ký giới hạn thời hạn. API xác nhận phiên bản tệp và ghi metadata vào DynamoDB. DynamoDB Streams gọi Dispatcher, Dispatcher đưa tác vụ vào SQS cho Worker xử lý. Luồng này tách thời gian tải tệp khỏi thời gian xử lý PDF. |
| Trích xuất và hỏi đáp | Worker dùng PDF Parser để đọc lớp văn bản. Khi đủ điều kiện, Textract nhận dạng văn bản của PDF scan. API xếp hạng đoạn trích theo từ khóa trên nguồn được phép, gọi Amazon Bedrock với Global Claude Haiku 5.5 và kiểm tra dẫn nguồn trước khi lưu. |
| Phục hồi và giám sát | Trong kiến trúc SS1, hai DLQ lưu riêng lỗi xử lý tài liệu và lỗi chuyển tác vụ. EventBridge gọi Recovery mỗi phút. CloudWatch theo dõi log, chỉ số và cảnh báo qua SNS. AWS SAM mô tả hạ tầng triển khai. |

### 3.3. Luồng PDF từ tải lên đến dẫn nguồn

1. Khách đăng nhập, xin phiên tải và gửi PDF tới bucket tài liệu riêng.
2. API xác nhận phiên bản S3, lưu metadata và đưa tài liệu vào luồng xử lý nền. Worker đọc đúng phiên bản, lưu nội dung theo từng trang và cập nhật trạng thái.
3. Khách chọn PDF và đặt câu hỏi. Khi có căn cứ, câu trả lời dẫn tới điều khoản và trang gốc. Khi mở nguồn, API kiểm quyền truy cập tài liệu một lần nữa.

### 3.4. Quyết định thiết kế

- **Tách tải tệp khỏi xử lý.** Tải thẳng lên S3 giúp API điều phối phiên tải và kiểm quyền mà không phải nhận toàn bộ PDF. SQS giữ công việc cho Worker và cho phép theo dõi lại khi xử lý lỗi. Gắn phiên bản S3 vào tác vụ giúp Worker xử lý đúng bản đã gửi, kể cả khi cùng tên tệp có lượt tải mới.
- **Truy hồi trước khi sinh câu trả lời.** Xếp hạng theo từ khóa giúp tôi đối chiếu đoạn nào đã được đưa vào mô hình. Với câu hỏi dùng từ khác tài liệu hoặc thiếu ngữ cảnh, ca kiểm thử cần xác nhận hệ thống báo thiếu căn cứ hoặc trình bày đúng các điều khoản đang mâu thuẫn.
- **Tách nơi lưu dữ liệu khỏi nơi suy luận.** Backend và kho tài liệu chính ở Singapore. Hồ sơ suy luận Global của Bedrock có thể xử lý yêu cầu ở vùng AWS được hỗ trợ khác. Demo dùng dữ liệu mẫu. Chủ shop cần rà yêu cầu dữ liệu trước khi sử dụng PDF của khách thật. [Truyền yêu cầu giữa các vùng AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/global-cross-region-inference.html).

## 4. Kế hoạch triển khai và các mốc

| Mốc | Công việc và đầu ra đã ghi nhận |
| --- | --- |
| Tháng 10/2026 | Xác định phạm vi, vẽ luồng tài liệu và lập ca phân quyền. AI Pilot kiểm một câu trả lời có dẫn nguồn trên AWS TEST. [Nhật ký thiết kế]({{< relref "/1-Worklog/1.14-Week14" >}}) · [Nhật ký AI Pilot]({{< relref "/1-Worklog/1.17-Week17" >}}) |
| Tháng 11/2026 | Hoàn thiện luồng công bố, đối chiếu ngày hiệu lực, thử staging R3 và kiểm một ca mở trang nguồn PDF trên bản công khai. [Nhật ký kiểm dẫn nguồn]({{< relref "/1-Worklog/1.22-Week22" >}}) |
| **30/11/2026** | Tôi nộp sơ đồ kiến trúc PolicyOS AI dạng XML. |
| **08/12/2026** | Bàn giao bản công khai R7-RC2 theo phạm vi đã kiểm. |
| **10–11/12/2026** | Hoàn tất các ca nghiệm thu SS1 trên môi trường riêng và ghi kết quả theo ma trận yêu cầu. [Nhật ký bàn giao]({{< relref "/1-Worklog/1.24-Week24" >}}) |
| **15/12/2026** | Hạn nộp hồ sơ cuối kỳ, gồm tài liệu và liên kết theo yêu cầu của chương trình. |

## 5. Dự toán chi phí

Dự toán 30 ngày của phương án serverless tại Singapore dùng giả định dưới đây. Mức cơ sở là **7,10 USD/tháng** và mức tăng tải là **11,97 USD/tháng**, trước ưu đãi và thuế.

### 5.1. Giả định sử dụng trong 30 ngày

| Đầu vào | Tải cơ sở | Tải tăng |
| --- | ---: | ---: |
| Người dùng hoạt động | 50 | 150 |
| PDF tải lên | 100 | 300 |
| Trang qua OCR | 200 | 600 |
| Lượt hỏi dùng AI | 1.000 | 2.000 |
| Token mỗi lượt hỏi | 8.000 vào, 900 ra | 8.000 vào, 900 ra |

### 5.2. Chi phí ước tính theo dịch vụ

| Nhóm chi phí trong mô hình | Tải cơ sở | Tải tăng |
| --- | ---: | ---: |
| Bedrock theo token | 1,25 USD | 2,50 USD |
| Textract theo trang | 0,30 USD | 0,90 USD |
| Các dịch vụ còn lại trong dự toán | 5,55 USD | 8,57 USD |
| **Tổng mỗi tháng** | **7,10 USD** | **11,97 USD** |

Ở tải cơ sở, 1.000 lượt hỏi tương ứng với **8 triệu token đầu vào** và **0,9 triệu token đầu ra**, ước tính **1,25 USD** cho Bedrock. **200 trang OCR** tương ứng **0,30 USD** cho Textract. Phần còn lại gồm API, xử lý nền, hàng đợi, lưu trữ, CloudFront và giám sát. Khi vận hành, tôi sẽ theo dõi số trang OCR, token, log và các phiên bản tệp S3 để đối chiếu với dự toán. AWS Budgets dùng để gửi cảnh báo chi phí. [Bảng dự toán chi tiết]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}})

## 6. Rủi ro và cách xử lý

| Rủi ro | Cách xử lý |
| --- | --- |
| Dẫn đúng trang nhưng áp dụng sai điều khoản | Đối chiếu cả nội dung, ngoại lệ và phạm vi áp dụng. Thử ca đủ căn cứ, thiếu căn cứ và hai nguồn mâu thuẫn. |
| Truy cập PDF của tài khoản khác | Kiểm quyền ở API và dùng ca đối chứng giữa hai tài khoản trên cùng tài liệu. |
| Xử lý nhầm phiên bản hoặc tác vụ bị kẹt | Gắn phiên bản S3 với hồ sơ xử lý, theo dõi trạng thái và đối chiếu Recovery cùng DLQ trong môi trường thử. |
| Dùng chính sách mẫu cho khách thật | Chủ shop rà và duyệt điều khoản, ngày hiệu lực và nội dung chia sẻ trước khi mở quy trình cho khách. |
| Tăng chi phí khi dùng nhiều PDF scan | Theo dõi lượng OCR, lượt gọi mô hình và log, rồi cập nhật dự toán trước khi tăng tải. |

## 7. Tiêu chí và kết quả nghiệm thu

### 7.1. Dấu hiệu đạt theo từng luồng

| Luồng | Dấu hiệu cần quan sát khi nghiệm thu |
| --- | --- |
| Tải và xử lý PDF | Phiên bản tệp trong hồ sơ khớp với bản đã tải. Sau xử lý, người dùng mở được trang và văn bản của đúng tài liệu. |
| Hỏi đáp có dẫn nguồn | Câu trả lời khớp điều khoản và dẫn đúng tài liệu, trang và phiên bản. Tài khoản khác bị từ chối khi mở nguồn riêng. Câu hỏi thiếu căn cứ nhận phản hồi phù hợp. |
| Phản hồi câu trả lời | Phản hồi được lưu cho câu trả lời tương ứng và xuất hiện đúng trong kết quả tổng hợp. |
| Yêu cầu hỗ trợ | Yêu cầu chỉ được ghi sau bước khách đồng ý gửi. Nhân viên xem được nội dung thuộc phạm vi đã chia sẻ. |
| Công bố chính sách | Lưu bản nháp giữ nguyên kết quả tra cứu của khách. Sau khi công bố, chỉ nội dung áp dụng tại thời điểm hỏi được dùng làm nguồn. |

**Ví dụ từ lần nghiệm thu SS1.** Trong ca F1 gốc, mốc **30 ngày** là điều kiện về hóa đơn. Khi được hỏi về hạn nộp yêu cầu, ứng dụng báo thiếu căn cứ vì tài liệu không quy định hạn nộp. Ở ca đối chứng, một PDF khác ghi rõ hạn nộp là 30 ngày. Ứng dụng trả lời theo điều khoản đó và dẫn đúng đoạn trích ở trang 1.

[Xem đoạn đối chiếu F1, PDF mẫu và ca C1 trong video]({{< relref "/5-Workshop/5.8-Evidence#tu-kiem-dan-nguon" >}}).

### 7.2. Kết quả theo môi trường

| Môi trường | Kết quả ghi trong hồ sơ |
| --- | --- |
| **R7-RC2 công khai** | Hồ sơ bàn giao ghi **57 tuyến, 56 tuyến JWT** và **60/63** theo đối chiếu nghiêm ngặt với SS1. [Biên bản triển khai R7-RC2](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/DEPLOYMENT.md) |
| **Môi trường nghiệm thu SS1 riêng** | Hồ sơ ghi **63/63 yêu cầu đạt**, **56 tuyến**, **55 tuyến JWT** và 5 luồng nghiệp vụ. Kết quả gắn với commit nghiệm thu [8d52458](https://github.com/HuynhHao080/aws-policy-assistant/commit/8d52458ca378d666d7d89ccf3c9820a2082e19f8). [Ma trận nghiệm thu 63 yêu cầu](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv) |

**Phạm vi của bản công khai.** Các số dưới đây là số thứ tự yêu cầu trong [ma trận nghiệm thu SS1](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv).

- **Mục 09 · Tuyến API.** Bản công khai còn một đường dẫn API để tương thích với phiên bản trước, nên có 57 tuyến. SS1 quy định 56 tuyến.
- **Mục 10 · Câu trả lời và nguồn.** Hồ sơ bản công khai chưa đủ để xác nhận câu trả lời bám đúng điều khoản và dẫn đúng nguồn trong toàn bộ các ca yêu cầu.
- **Mục 31 · Hàng đợi lỗi.** Hồ sơ bản công khai chưa xác minh cơ chế SQS tự chuyển tác vụ xử lý tài liệu sang Document DLQ sau ba lượt nhận.

Hồ sơ R7-RC2 xác nhận trang khách và phản hồi /health. Các ca trình duyệt có đăng nhập và tải PDF thông thường được ghi nhận riêng trong nghiệm thu SS1. [Phạm vi kiểm thử theo từng bản](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TESTING.md).

**Bằng chứng của SS1.** Tôi ghi nhận OTP Cognito, điều hướng dẫn nguồn trong Chromium và thư cảnh báo nhận qua CloudWatch → SNS trên môi trường nghiệm thu. Kết quả hỏi đáp và OCR gắn với bộ tài liệu thử và tiêu chí đã ghi. Khi áp dụng cho shop thật, tôi sẽ đánh giá lại bằng chính sách đã được duyệt và tập tài liệu đại diện.

**Kiểm thử ngoại tuyến.** Sổ kết quả ghi riêng 139/139 ca giao diện và 86/86 ca từ lượt kiểm xung đột và OCR có tệp thử. Đây là hai lượt kiểm trên máy, với phạm vi khác ma trận nghiệm thu AWS. [Sổ kết quả kiểm thử](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/CONSOLIDATED-TEST-LEDGER.md).

[Xem các mốc nghiệm thu và commit trong Worklog]({{< relref "/1-Worklog/1.24-Week24" >}}).

## 8. Tài liệu bàn giao

- [Workshop PolicyOS AI]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) hướng dẫn chạy ca PDF và đối chiếu câu trả lời với nguồn.
- [Hồ sơ nộp và kịch bản trình bày]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) tập hợp tài liệu, cách trình diễn và các liên kết cần mở.
- [Thiết kế chi tiết tháng 11]({{< relref "/2-Proposal/CurrentSolution" >}}) và [lịch sử đề xuất]({{< relref "/2-Proposal/History" >}}) lưu các quyết định và kết quả theo từng mốc.

<details>
<summary>Hồ sơ phát hành</summary>

<!-- policy-assistant-managed:begin -->
[Hồ sơ từng bản phát hành]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}})
<!-- policy-assistant-managed:end -->

</details>
