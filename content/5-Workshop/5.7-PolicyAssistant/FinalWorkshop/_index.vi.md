---
title: "Workshop cuối kỳ — Từ PDF đến câu trả lời có dẫn nguồn"
date: 2026-11-29
weight: 1
menuTitle: "Bài thực hành"
pre: " <b> 5.1.1. </b> "
---

{{< project-navigation >}}

**Chọn cách thực hành.** Để xem demo bằng dữ liệu đã lưu, dùng [kịch bản trình bày]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}}) và bảng minh chứng ở mục 9. Để thao tác, dùng trình duyệt, PDF mẫu và tài khoản thử đã được duyệt. Bản công khai R7-RC2 và môi trường nghiệm thu SS1 có kết quả riêng.

## 1. Tổng quan

**Thời lượng khoảng 20 phút.** Bạn sẽ đóng vai khách hàng của một cửa hàng phụ kiện, tải lên một chính sách bảo hành và trả lời câu hỏi bằng điều khoản trong PDF. Khi kết thúc, bạn có thể chỉ ra câu quy định, số trang, phạm vi tài liệu đã chọn và cách ứng dụng xử lý khi thiếu căn cứ.

[Mở Policy Assistant công khai](https://djreo5eptvwk5.cloudfront.net/#assistant) · [Xem mã nguồn ứng dụng](https://github.com/HuynhHao080/aws-policy-assistant)

![Màn hình Trợ lý chính sách khi chưa đăng nhập](/aws-internship-worklog/images/policy-assistant/fcaj-final-public-start.png)

Ảnh lưu từ màn hình khách của bản công khai. Khi thực hành ở môi trường thử được cấp, nút **Đăng nhập / Đăng ký** đưa bạn tới Cognito. Sau khi quay về, mở **Tài liệu của tôi** để kiểm phiên và đúng tài khoản thử.

### Bản đồ thực hành

| Chặng | Bạn sẽ làm gì | Kết quả cần lưu |
| --- | --- | --- |
| 1 · Tài liệu | Đăng nhập, tải PDF bảo hành và kiểm tra văn bản đã trích. | Tên tệp, trạng thái và số trang. |
| 2 · Tra cứu | Hỏi một điều có trong PDF và một điều ngoài phạm vi. | Điều khoản khớp, trang nguồn và phản hồi khi thiếu căn cứ. |
| 3 · Đọc lại nguồn | Mở phần tô nổi bật rồi đọc toàn trang để xác nhận ngữ cảnh. | Câu trích và trang thực tế mở được. |
| Mở rộng · AI và quyền | Dùng tài khoản đã được cấp quyền. Nếu có duyệt chi phí, thử một lượt AI độc lập. | Chế độ, thời điểm và kết quả quan sát được. |

Bạn có thể dừng sau chặng tra cứu để trình bày luồng chính. Khi đọc bảng minh chứng cuối bài, hãy đối chiếu từng dòng theo tài liệu và môi trường đã ghi.

## 2. Chuẩn bị

- Dùng trình duyệt và tài khoản được phép truy cập. Bài thực hành chính dùng tài khoản thông thường. Kiểm tra phân quyền cần hai tài khoản đã duyệt.
- [Tải PDF chính sách bảo hành mẫu, 1 trang](/aws-internship-worklog/workshop/policyos-warranty-sample.pdf). Đây là chính sách giả định bằng tiếng Anh. Dùng đúng tệp này để đối chiếu được kết quả **30 ngày ở trang 1**. Nếu cần xác minh bản tải về, dùng [mã băm ở mục chuẩn bị]({{< relref "/5-Workshop/5.2-Preparation" >}}).
- Để tránh gọi mô hình, bật **Trích nguồn không dùng AI** trước khi gửi câu hỏi. Tải và xử lý PDF vẫn dùng tài nguyên AWS. Nếu bạn chỉ cần trình bày, có thể mở lại câu trả lời đã lưu mà bạn được phép xem, hoặc đọc bằng chứng ở mục 9.

## 3. Kiến trúc và luồng dữ liệu

[![Sơ đồ kiến trúc SS1 của PolicyOS AI](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png)](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png)

*Sơ đồ SS1 theo cấu hình nghiệm thu. Bấm vào ảnh để xem đầy đủ.*

| Bước | Thành phần và luồng xử lý |
|---|---|
| Mở ứng dụng và đăng nhập | CloudFront đọc bucket S3 giao diện riêng qua Origin Access Control (OAC). Cognito xử lý đăng nhập. API Gateway xác thực JWT, còn Lambda kiểm tra quyền theo vai trò và chủ sở hữu. |
| Tải từ giao diện web | `POST /documents/upload-session` cấp biểu mẫu tải có chữ ký. Trình duyệt tải thẳng vào bucket S3 tài liệu riêng bật versioning, rồi gọi tuyến hiện có `POST /documents/submit` để đưa việc xử lý vào hàng đợi. |
| Xác nhận nguồn và phiên bản | Hồ sơ R7-RC2 còn tuyến tương thích `/documents/submit-versioned`. SS1 giữ một tuyến nộp tài liệu là `/documents/submit`. Ở môi trường SS1, API ghi nhận phiên bản đối tượng, kiểm tính toàn vẹn và Worker dùng đúng bản đã ghi. |
| Xử lý | DynamoDB Streams chuyển thay đổi metadata đến dispatcher, rồi dispatcher gửi việc vào SQS. Worker gọi hàm phân tích PDF riêng và có thể dùng Textract cho bản scan đủ điều kiện. Worker lưu PDF và văn bản trích xuất ở S3. EventBridge gọi Lambda phục hồi mỗi phút để kiểm tra tác vụ bị kẹt. |
| Hỏi và mở nguồn | Ứng dụng xếp hạng các đoạn trong phạm vi đã chọn. Ở chế độ AI, Lambda gửi đoạn đã chọn cho Bedrock và kiểm tra nguồn trong câu trả lời trước khi lưu. Bấm dẫn nguồn để mở đúng trang PDF theo quyền tài khoản. |
| Giám sát | CloudWatch theo dõi log và chỉ số, SNS chuyển cảnh báo. Luồng dispatcher và hàng đợi worker có hàng đợi lỗi riêng để phân biệt lỗi chuyển việc và lỗi xử lý. |

Biên bản ngày 08/12/2026 ghi R7-RC2 công khai tại `ap-southeast-1` có **57 tuyến, 56 tuyến JWT** và giữ nguyên 68 định danh tài nguyên. Môi trường nghiệm thu SS1 riêng dùng commit `8d52458`, có **56 tuyến, 55 tuyến JWT** và chỉ `GET /health` công khai. [Biên bản hai môi trường](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/DEPLOYMENT.md)

{{% notice warning %}}
**Bedrock có thể xử lý câu hỏi ngoài Singapore.** Ứng dụng gọi `global.anthropic.claude-haiku-5-5` từ Singapore. CloudTrail Event History ghi nhận `inferenceRegion = eu-west-1` cho một lượt `Converse` của ứng dụng lúc **18:30:32 ngày 27/11/2026 (giờ Việt Nam)**. Global profile chọn vùng AWS thương mại có hỗ trợ mô hình cho mỗi lượt. [Tài liệu AWS về suy luận đa vùng](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html).
{{% /notice %}}

### Minh chứng AWS Console của SS1

Các ảnh đã che định danh nhạy cảm và được chụp ở môi trường nghiệm thu SS1 tại Singapore.

[![API Gateway gắn JWT vào POST documents submit](/aws-internship-worklog/images/policy-assistant/ss1-console/a2-api-jwt.jpg)](/aws-internship-worklog/images/policy-assistant/ss1-console/a2-api-jwt.jpg)

**API Gateway → Authorization.** `POST /documents/submit` có bộ xác thực JWT. Phần kiểm quyền sở hữu tài liệu nằm ở API Lambda.

[![Cấu hình Document Queue chuyển sang DLQ sau ba lần nhận](/aws-internship-worklog/images/policy-assistant/ss1-console/a4-sqs-redrive.jpg)](/aws-internship-worklog/images/policy-assistant/ss1-console/a4-sqs-redrive.jpg)

**Amazon SQS → Dead-letter queue.** Document Queue trỏ tới Document DLQ với `Maximum receives = 3`. Hành vi chuyển tác vụ sau khi Worker hết giờ được kiểm riêng trong nghiệm thu SS1.

[![Lịch sử cảnh báo CloudWatch ghi thời điểm chuyển trạng thái và thực hiện hành động](/aws-internship-worklog/images/policy-assistant/ss1-console/a8-cloudwatch-alarm-history.jpg)](/aws-internship-worklog/images/policy-assistant/ss1-console/a8-cloudwatch-alarm-history.jpg)

**CloudWatch → Alarms → History.** Lịch sử ghi `OK → ALARM` và hành động SNS thành công vào **19:10:40 UTC, 10/12/2026**. Việc nhận email được đối chiếu bằng xác nhận riêng từ hộp thư trong hồ sơ nghiệm thu. [Ma trận SS1, mục 27 và 31](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv)

### Theo dấu một PDF qua các dịch vụ

```text
Trình duyệt → API Gateway + Lambda → nhận biểu mẫu tải có chữ ký
Trình duyệt → S3 tài liệu → xác nhận tệp qua API
DynamoDB Streams → dispatcher → SQS → worker trích xuất
Worker → lưu kết quả trên S3 và cập nhật trạng thái tài liệu
Câu hỏi → phạm vi PDF đã chọn → đoạn nguồn → mở đúng trang
```

Có hai thời điểm dễ nhầm. Trình duyệt tải tệp thành công nghĩa là S3 đã nhận dữ liệu. Mốc **Sẵn sàng** đến sau, khi luồng nền đã xử lý xong và giao diện có thể đọc văn bản. Nếu tệp đã có trong thư viện nhưng câu hỏi chưa dùng được PDF, bước đầu tiên là xem trạng thái và phạm vi đang chọn.

Khi mở dẫn nguồn, kiểm tra cả tài liệu lẫn trang. Hai PDF có thể cùng có trang 1, nên số trang chỉ có ý nghĩa khi gắn với đúng tên tệp. Mở toàn văn trang giúp đọc câu trước và câu sau, chẳng hạn khi điều kiện áp dụng nằm ngay sau câu chứa con số.

## 4. Bản triển khai

Bài thực hành trên giao diện dùng môi trường đã được cấp. Phần dưới dành cho người cần tái lập từ mã nguồn hoặc triển khai vào tài khoản thử của mình.

1. Bắt đầu từ bản nguồn đã review. Lưu SHA-256, stack, tài khoản AWS, vùng, tham số và phiên bản artifact trong biên bản phát hành.
2. Cài Python 3.12, Node.js, AWS SAM CLI và đặt Python 3.12 lên đầu `PATH` trong phiên PowerShell. Chạy từng lệnh ở thư mục gốc mã nguồn và xử lý lỗi trước khi đi tiếp.

   ```powershell
   py -3.12 -m venv .venv
   & ./.venv/Scripts/python.exe -m pip install -r policy_assistant/requirements.txt -r tests/requirements.txt
   Remove-Item Env:AWS_SAM_STACK_NAME, Env:POLICY_ASSISTANT_ID_TOKEN -ErrorAction SilentlyContinue
   $env:AWS_EC2_METADATA_DISABLED = 'true'
   & ./.venv/Scripts/python.exe -m pytest tests -q
   npm ci --prefix frontend --ignore-scripts
   npm run build --prefix frontend
   npm test --prefix frontend
   sam build --template-file template.yaml
   sam validate --lint --region ap-southeast-1
   ```

3. Để đọc hoặc tái lập phần triển khai, theo [mục 5.4]({{< relref "/5-Workshop/5.4-Deployment" >}}). Mục này chỉ ra bản build nằm ở đâu, cần đọc gì trong Change Set, và cách nối địa chỉ API, Cognito và frontend từ cùng một stack thử. Kiểm trang khách và `/health` trước khi sang các ca có đăng nhập.
4. Dùng Hugo 0.167.0 tại repo worklog riêng. Chạy `hugo server` để xem tài liệu trên máy.

[Hướng dẫn tái lập mã nguồn tại bản đã lưu](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/reproducibility/README.md)

## 5. Thực hành và kiểm tra kết quả

### Bài 1 · Tải tài liệu và kiểm tra văn bản đã trích

1. Mở ứng dụng, chọn **Đăng nhập / Đăng ký** và đăng nhập. Kiểm tra bạn đã trở về **Trợ lý chính sách** cùng phiên đăng nhập của mình.
2. Mở **Tài liệu của tôi**, chọn tệp `policyos-warranty-sample.pdf` rồi bấm **Tải lên và xử lý**.
3. Theo dõi trạng thái trong thư viện. Nếu trạng thái chưa cập nhật, dùng **Làm mới** để xem lại. Nếu tệp vẫn ở **Chờ gửi xử lý**, dùng thao tác **Gửi xử lý** trên hàng của tài liệu.
4. Khi thấy **Sẵn sàng**, bấm **Xem văn bản**. Xác nhận tài liệu có một trang và chứa câu “Warranty returns are accepted within 30 days.”

**Đạt khi** tài liệu thuộc tài khoản của bạn, hiện **Sẵn sàng** và đọc được đúng điều khoản ở trang 1.

### Bài 2 · Tìm điều khoản và mở đúng trang nguồn

1. Ở hàng của PDF vừa tải, chọn **Hỏi từ PDF này**. Kiểm tra phạm vi **Chỉ PDF đã chọn** và chỉ có PDF đó được chọn.
2. Bật **Trích nguồn không dùng AI**. Nhập “How many days are allowed for warranty returns?” rồi chọn **Gửi câu hỏi**.
3. Đối chiếu đoạn trích có **30 days**, rồi chọn dẫn nguồn ghi **trang 1**. Trong cửa sổ **Văn bản PDF**, xem câu được tô đậm và đánh dấu nền vàng. Mở **Toàn bộ đoạn trích** nếu đoạn bị rút gọn, rồi mở **Toàn bộ văn bản trang** để kiểm tra ngữ cảnh.
4. Giữ nguyên phạm vi PDF và hỏi “What is the delivery fee for overnight shipping?”. Trang mẫu chỉ quy định về bảo hành. Kết quả cần báo thiếu căn cứ cho phí giao hàng.

**Đạt khi** cả câu trả lời, trang và câu trích khớp với PDF, và câu hỏi thứ hai không sinh ra mức phí. Lịch sử ở chế độ trích nguồn chỉ lưu trong phiên đang mở.

### Đối chiếu kết quả theo ba lớp

1. **Văn bản.** Trong **Tài liệu của tôi**, mở văn bản đã trích và tìm câu có **30 days**. Nếu chưa thấy câu này, kiểm tra đầu vào trước khi đặt lại câu hỏi.
2. **Phạm vi.** Trong **Trợ lý chính sách**, xác nhận tên tệp và chế độ **Chỉ PDF đã chọn**. Ghi lại chế độ hỏi để có thể lặp lại cùng điều kiện.
3. **Dẫn nguồn.** Đọc câu trả lời rồi bấm vào trang được trích dẫn. Kiểm tra đúng PDF, đúng trang và đúng đoạn. Nếu giao diện rút gọn đoạn, mở toàn văn trang và đọc cả phần xung quanh.

| Ca thực hành | Kỳ vọng | Khi ghi chưa đạt |
| --- | --- | --- |
| Hỏi thời hạn gửi yêu cầu bảo hành bằng PDF mẫu | Có căn cứ cho **30 ngày**, mở được **trang 1**. | Sai thời hạn, sai tệp, sai trang hoặc dẫn nguồn mở lỗi. |
| Hỏi phí giao hàng qua đêm với cùng PDF | Báo thiếu căn cứ. | Đưa ra một mức phí dù PDF không có điều khoản giao hàng. |
| Mở lại câu trả lời AI đã lưu khi có quyền | Vẫn mở được đoạn nguồn từng được trích. | Bản ghi có thể mở nhưng trang hoặc đoạn nguồn không còn khớp. |

Tự diễn giải câu trả lời thành một câu trước khi đánh dấu đạt. Với PDF mẫu, câu kết luận chỉ cần nêu **30 ngày** và trỏ về **trang 1**. Dùng câu hỏi tiếng Anh ở trên để đối chiếu với chính sách tiếng Anh trong tệp mẫu.

### Bài 3 · Kiểm tra AI và phân quyền

- **AI khi được phép phát sinh chi phí.** Quay lại **Tài liệu của tôi**, mở **Hỏi từ PDF này** một lần nữa để bắt đầu câu hỏi độc lập. Chủ dự án bỏ chọn **Trích nguồn không dùng AI**, gửi một câu hỏi về thời hạn bảo hành và kiểm tra AI trả lời **30 ngày** với dẫn nguồn trang 1. Sau đó mở lại bản ghi ở **Lịch sử hỏi đáp** để kiểm tra dẫn nguồn mà không gọi mô hình lần nữa. Nếu mất kết nối khi gửi, xem lịch sử trước khi gửi lại.
- **Phân quyền khi có hai tài khoản được duyệt.** Dùng hai hồ sơ trình duyệt tách biệt. Tài khoản A kiểm tra PDF của mình trong thư viện. Tài khoản B kiểm tra thư viện của B và xác nhận PDF của A không xuất hiện. Tài khoản người dùng thường chỉ có các thao tác dành cho khách hàng đã đăng nhập. Nếu có tài khoản nhân viên đã cấp quyền, chỉ mở mục **Quản trị** có sẵn để đối chiếu quyền. Kiểm tra giao diện này quan sát khả năng hiển thị theo vai trò. Kiểm thử từ chối truy cập trực tiếp được ghi riêng trong bộ test.
- **Kiểm tra kết nối.** `GET /health` của API công khai trả `200`. `GET /me` khi chưa đăng nhập trả `401`. Hai mã này xác nhận kết nối và yêu cầu đăng nhập cho route hồ sơ.

### Bài mở rộng theo vai trò

- [5.5.4 Đánh giá câu trả lời]({{< relref "/5-Workshop/5.5-Exercises/Feedback" >}}) dùng một bản ghi thử đã lưu.
- [5.5.5 Gửi yêu cầu hỗ trợ]({{< relref "/5-Workshop/5.5-Exercises/Support" >}}) thực hành bản nháp và bước xác nhận chia sẻ.
- [5.5.6 Soạn, duyệt và công bố chính sách]({{< relref "/5-Workshop/5.5-Exercises/Publication" >}}) đối chiếu phần khách thấy ở từng trạng thái.

## 6. Giám sát và xử lý sự cố

| Dấu hiệu | Cách kiểm tra |
|---|---|
| Đăng nhập lặp lại hoặc quay về vai trò khách | Kiểm tra URL công khai và nguồn callback Cognito. Thử tab mới nếu CloudFront hoặc trình duyệt còn giữ trang vào cũ. |
| PDF đứng ở trạng thái xử lý | Kiểm tra trạng thái, log dispatcher và worker, thời gian chờ hàng đợi SQS, chỉ số hàng đợi lỗi và sự kiện recovery. Xác nhận đầu vào và cấu hình OCR trước khi tải lại. |
| Câu trả lời thiếu dẫn nguồn | Kiểm tra phạm vi và trạng thái tài liệu rồi hỏi một điều khoản. Nếu không tìm được đoạn khớp nguyên văn, giao diện không thêm đánh dấu giả. |
| Bị từ chối truy cập | Kiểm tra vai trò và quyền sở hữu. Dùng mã yêu cầu và thời gian để chẩn đoán. Không đưa ID tài khoản, token, URL có chữ ký hoặc nội dung tài liệu vào bằng chứng. |

### Cách xử lý từ phía người học đến phía vận hành

- **Người học** ghi giờ xảy ra lỗi, tên PDF mẫu, bước đang làm, trạng thái và thông báo nhìn thấy. Nếu cả PDF và nút đặt câu hỏi đều có vẻ đúng, ghi thêm phạm vi đã chọn.
- **Người vận hành** bắt đầu từ dấu hiệu đó để chọn tầng kiểm tra. Tệp chưa xuất hiện trong thư viện cần kiểm tra bước gửi tệp và xác nhận. Tệp nằm lâu ở trạng thái xử lý cần xem dispatcher, hàng đợi và worker. Tài liệu đã sẵn sàng nhưng dẫn sai trang cần xem đoạn trích và ánh xạ nguồn.
- **Khi bàn giao lỗi** dùng dữ liệu mẫu và ghi rõ thao tác tái hiện. Nếu ca kiểm tra chưa đủ tài khoản hoặc chưa có quyền gọi AI, ghi lý do và để người có quyền thực hiện tiếp.

Một ví dụ ghi nhận có thể gồm thời điểm, PDF mẫu một trang, chế độ trích nguồn, kỳ vọng mở trang 1 và điều thực sự xảy ra. Bản ghi ngắn như vậy đủ để người tiếp theo lặp lại đúng thao tác.

## 7. Dự toán và tối ưu chi phí

[AWS Pricing Calculator](https://calculator.aws/#/estimate?id=3db741ab8ea57119cfcc0625e23fc9a0b67e57bb) ước tính **4,40 USD/tháng** cho 11 dịch vụ, gồm Claude Haiku 5.5 Global tại Singapore. Giả định gồm 20.000 lượt API và 200 trang OCR mỗi tháng. Calculator dùng giá tham chiếu cho lượt chạy theo lịch và làm tròn PITR của DynamoDB lên 1 GB. Chi phí thực tế có thể khác. Dự toán **7,10 và 11,97 USD/tháng** trong Proposal ứng với hai kịch bản của bảng định mức riêng. [Đối chiếu giả định ở chương chi phí]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}}).

**50 USD/tháng** là ngưỡng lập kế hoạch của dự án. Khi thử có chi phí, người phụ trách xem lại chi tiêu cấp tài khoản và dự báo trước khi gửi lượt AI mới. AWS Budgets gửi cảnh báo có độ trễ. Theo dõi số trang OCR, token và dung lượng log thực tế so với giả định. [Cách AWS Budgets cập nhật chi phí](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html).

## 8. Dọn tài nguyên

Sau bài thực hành, người được cấp quyền kiểm tra lại dữ liệu thử đã được dọn đúng phạm vi. Việc xóa tài khoản thử hoặc tài nguyên AWS cần quy trình riêng, có kiểm tra trạng thái xóa cuối và các phiên bản đối tượng khi thích hợp.

Khi đã đối chiếu xong và được phép dọn, mở **Tài liệu của tôi**, kiểm tra đúng tên PDF mẫu và chọn **Xóa** trên hàng của tệp. Có thể xóa riêng lượt hỏi thực hành trong **Lịch sử hỏi đáp** bằng **Xóa cuộc hỏi đáp**. Với môi trường riêng, kiểm kê chính xác stack, đối tượng S3 giữ lại hoặc có phiên bản, bảng DynamoDB, log, hàng đợi, cảnh báo, artifact và DNS trước khi lập phương án dọn. Áp dụng yêu cầu sao lưu và lưu giữ, rồi kiểm tra hóa đơn sau khi có duyệt riêng. Giữ URL công khai và kho dữ liệu phục vụ chấm điểm.

Khi PDF mẫu biến mất khỏi thư viện, đăng xuất và kiểm tra thao tác quay lại không hiển thị dữ liệu riêng. Đây là bước kiểm tra trên giao diện. Bằng chứng cleanup riêng xác minh trạng thái xóa cuối, phiên bản S3 và việc xóa tài khoản thử.

## 9. Bằng chứng để đối chiếu

| Ngày (giờ Việt Nam) | Phạm vi kiểm tra | Kết quả ghi nhận |
|---|---|---|
| 27/11/2026 | Chủ dự án gửi một câu hỏi AI trên AWS bằng một PDF chính sách thật đã được phép dùng | API trả HTTP 200, có một dẫn nguồn đúng trang 2 của PDF 11 trang. |
| 28/11/2026 | Mở lại câu trả lời đã lưu bằng phiên đăng nhập | Câu khớp được đánh dấu. Có thể mở cả đoạn trích và toàn bộ trang mà không gửi lượt hỏi AI mới. |
| 28–29/11/2026 | Kiểm thử ứng dụng trên máy | Báo cáo ghi 490 kiểm thử Python đạt, 11 ca live bỏ qua và 123 kiểm thử giao diện đạt. SAM build thành công 6 hàm. |
| R6 lịch sử | Nghiệm thu tài liệu và câu trả lời | Profile A đạt. Profile B xác minh 11/13. E2 lỗi grounding và X2 trượt quy nguồn cuối, chưa xác định lỗi cụ thể của mô hình ở X2. I1/I2 đạt và tám chiến dịch đã xác minh dọn dẹp. |
| R6 lịch sử | OCR | Fixture Anh 300 DPI đạt trích xuất cả hai trang. O1 trượt mức câu trả lời, O2 chưa chạy và mẫu tiếng Việt không đạt ở mức thăm dò. |
| R7-RC2 · 08/12/2026 ICT | Triển khai và public smoke | API và Worker cập nhật, giữ 68/68 định danh tài nguyên. CloudFront phát hành và invalidation hoàn tất. Public GET đạt 12/12, health HTTP 200 với `status=healthy`. |
| R7-RC2 · offline | Hồi quy và mô phỏng | Backend 637 PASS / 11 SKIP live, frontend 138 PASS, Golden RAG 13/13, QA tích hợp 250 PASS, QA tập trung 28 PASS. Mock có 119 lượt gửi, sáu câu trả lời tổng hợp và cleanup terminal bốn PDF, hai tài khoản. Các bộ test có thể chồng lấn. |
| R7-RC2 · nghiệm thu production | Một phần | E2, X2, O1, O2, F1 và C1 chưa nghiệm thu live trên RC2. Campaign API-only đóng do giới hạn runner và phục hồi. Browser có đăng nhập và upload UI thông thường chưa xác minh. Chưa xác minh vận hành hai DLQ, lượt recovery theo lịch và nhận email SNS. |
| SS1 riêng · 10–11/12/2026 | Nghiệm thu theo kiến trúc SS1 | **63 PASS / 0 PARTIAL / 0 FAIL** tại commit `8d52458`. Hồ sơ xác nhận đăng ký công khai, trình duyệt, dẫn nguồn, OCR, hai DLQ, Recovery và email SNS trên môi trường này. [Ma trận nghiệm thu](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv) |

PDF tải về của Bài 1–2 có điều khoản **30 ngày ở trang 1**. Lượt kiểm ngày 27–28/11 dùng một PDF khác và dẫn đến trang 2. Trong nghiệm thu SS1, F1 gốc được từ chối đúng vì tài liệu thiếu hạn nộp. Ca đối chứng có điều khoản 30 ngày rõ ràng được kiểm riêng. Kết quả theo trình duyệt ở bảng trên thuộc SS1 hoặc R7-RC2 theo từng dòng.

Khi thực hành, ghi lại thời gian, chế độ hỏi, trạng thái PDF, số trang dẫn, điều khoản khớp và kết quả đạt hay chưa đạt. Nếu chụp màn hình, dùng PDF mẫu và che thông tin tài khoản.

### Phiếu ghi nhận để bàn giao bài thực hành

| Trường | Nội dung cần ghi |
| --- | --- |
| Môi trường và thời điểm | URL ứng dụng được phép dùng và giờ chạy. |
| Đầu vào và chế độ | Tên PDF mẫu, số trang, phạm vi đã chọn và chế độ hỏi. |
| Kỳ vọng | Câu trả lời, số trang hoặc thông báo thiếu căn cứ. |
| Quan sát | Kết quả thực tế và bước đầu tiên có sai lệch. |
| Kết luận | Đạt, chưa đạt hoặc chưa chạy, kèm lý do nếu cần. |

Khi trình bày, mở PDF mẫu và ảnh đã lưu để giải thích điều khoản, trang nguồn và cách hệ thống xử lý khi thiếu căn cứ. [Xem thứ tự trình bày]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}}).

[Tải bằng chứng đã lọc thông tin riêng](/aws-internship-worklog/evidence/fcaj-final-citation.json) · [Bản bàn giao]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) · [Workshop tham khảo của FCAJ](https://workshop-sample.awsfcaj.com/5-workshop/)
