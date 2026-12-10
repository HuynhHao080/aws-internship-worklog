---
title: "Workshop cuối kỳ — Từ PDF đến câu trả lời có dẫn nguồn"
date: 2026-11-29
weight: 1
menuTitle: "Bài thực hành"
pre: " <b> 5.1.1. </b> "
---

{{< project-navigation >}}

## Bộ nộp cuối FCAJ / DNTU · tháng 12/2026

R7-RC2 đã triển khai, đạt **60/63** theo đối chiếu strict SS1 với **57 tuyến, 56 JWT**. Ứng viên đóng băng **63/63 ngoại tuyến** có **56 tuyến, 55 JWT**. Mỗi bản có một tuyến health công khai. Nghiệm thu runtime một phần: 26 đã xác minh theo phạm vi ghi nhận, 24 một phần, 13 chưa xác minh. Migration chờ bằng chứng về các lượt ghi legacy bị ảnh hưởng.

Demo dùng bằng chứng R6 tổng hợp: F1 = 30 ngày (trang 1), C1 = 7 ngày làm việc (trang 2). PDF mẫu là tài liệu thực hành riêng.


**Bàn giao cuối · 08/12/2026 ICT.** R7-RC2 đã triển khai và nghiệm thu production một phần. Để trình bày mà không phát sinh lượt gọi cloud, dùng bằng chứng public smoke của màn hình khách và trình chiếu ca tổng hợp R6 F1 (30 ngày, trang 1), C1 (7 ngày làm việc, trang 2). Chỉ thực hành các bước tương tác trong môi trường được duyệt riêng và dùng tài liệu tổng hợp. Bản tải một trang dưới đây là tài liệu thực hành, khác với fixture nghiệm thu ba trang.

## 1. Tổng quan

**Thời lượng khoảng 20 phút.** Bạn sẽ đóng vai khách hàng của một cửa hàng phụ kiện, tải lên một chính sách bảo hành và trả lời câu hỏi bằng điều khoản trong PDF. Khi kết thúc, bạn có thể chỉ ra câu quy định, số trang, phạm vi tài liệu đã chọn và cách ứng dụng xử lý khi thiếu căn cứ.

[Mở Policy Assistant công khai](https://djreo5eptvwk5.cloudfront.net/#assistant) · [Xem mã nguồn ứng dụng](https://github.com/HuynhHao080/aws-policy-assistant)

![Màn hình Trợ lý chính sách khi chưa đăng nhập](/aws-internship-worklog/images/policy-assistant/fcaj-final-public-start.png)

Màn hình bắt đầu của bản đang chạy trên CloudFront. Nút **Đăng nhập / Đăng ký** mở trang xác thực Cognito. Bạn sẽ quay về ứng dụng sau khi xác thực.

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
- [Tải PDF chính sách bảo hành mẫu, 1 trang](/aws-internship-worklog/workshop/policyos-warranty-sample.pdf). Đây là chính sách giả định, viết bằng tiếng Anh. Bạn cũng có thể dùng PDF văn bản mà mình được phép chia sẻ. Giới hạn hiển thị của ứng dụng là 10 MiB, tối đa 100 trang văn bản hoặc 10 trang scan.
- Để tránh gọi mô hình, bật **Trích nguồn không dùng AI** trước khi gửi câu hỏi. Tải và xử lý PDF vẫn dùng tài nguyên AWS. Nếu bạn chỉ cần trình bày, có thể mở lại câu trả lời đã lưu mà bạn được phép xem, hoặc đọc bằng chứng ở mục 9.

## 3. Kiến trúc và luồng dữ liệu

| Bước | Thành phần và luồng xử lý |
|---|---|
| Mở ứng dụng và đăng nhập | CloudFront đọc bucket S3 giao diện riêng qua Origin Access Control (OAC). Cognito xử lý đăng nhập. API Gateway xác thực JWT, còn Lambda kiểm tra quyền theo vai trò và chủ sở hữu. |
| Tải từ giao diện web | `POST /documents/upload-session` cấp biểu mẫu tải có chữ ký. Trình duyệt tải thẳng vào bucket S3 tài liệu riêng bật versioning, rồi gọi tuyến hiện có `POST /documents/submit` để đưa việc xử lý vào hàng đợi. |
| Tải qua API strict tùy chọn | Client gửi `require_version=true`, đọc `VersionId` của đối tượng S3 vừa tải lên rồi gọi `POST /documents/submit-versioned` với phiên bản và SHA-256 kỳ vọng. API kiểm tra đúng đối tượng trước khi ghi metadata để xử lý. Giao diện web hiện dùng tuyến ở dòng trên. |
| Xử lý | DynamoDB Streams chuyển thay đổi metadata đến dispatcher, rồi dispatcher gửi việc vào SQS. Worker gọi hàm phân tích PDF riêng và có thể dùng Textract cho bản scan đủ điều kiện. Worker lưu PDF và văn bản trích xuất ở S3. EventBridge gọi Lambda phục hồi mỗi phút để kiểm tra tác vụ bị kẹt. |
| Hỏi và mở nguồn | Ứng dụng xếp hạng các đoạn trong phạm vi đã chọn. Ở chế độ AI, Lambda gửi đoạn đã chọn cho Bedrock và kiểm tra nguồn trong câu trả lời trước khi lưu. Bấm dẫn nguồn để mở đúng trang PDF theo quyền tài khoản. |
| Giám sát | CloudWatch theo dõi log và chỉ số, SNS chuyển cảnh báo. Luồng dispatcher và hàng đợi worker có hàng đợi lỗi riêng để phân biệt lỗi chuyển việc và lỗi xử lý. |

Biên bản ngày 08/12/2026 ICT ghi stack `policy-assistant` tại `ap-southeast-1` có API và Worker RC2, bốn hàm QUEST 15, 68 định danh tài nguyên giữ nguyên, 57 route và 57 integration. Cognito JWT bảo vệ 56 route, gồm strict submit. `GET /health` công khai. Rule recovery được cấu hình mỗi phút. R3 staging dùng stack riêng.

{{% notice warning %}}
**Bedrock có thể xử lý câu hỏi ngoài Singapore.** Ứng dụng gọi `global.anthropic.claude-haiku-5-5` từ Singapore. CloudTrail Event History ghi nhận `inferenceRegion = eu-west-1` cho một lượt `Converse` của ứng dụng lúc **18:30:32 ngày 27/11/2026 (giờ Việt Nam)**. Global profile chọn vùng AWS thương mại có hỗ trợ mô hình cho mỗi lượt. [Tài liệu AWS về suy luận đa vùng](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html).
{{% /notice %}}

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

3. Với bản phát hành đã được phép, đối chiếu mẫu hạ tầng ghim phiên bản và Change Set với stack đang chạy. Giữ user pool, các kho dữ liệu và bản phân phối công khai. Bản công khai đã kiểm tra dùng một quyền gọi Lambda chính với phạm vi giới hạn cho API Gateway. Không chạy lại phục hồi staging hoặc triển khai mẫu cũ đè lên hai stack.
4. Sau khi có duyệt và xác minh backend, đẩy tài nguyên đã build tới nguồn frontend hiện có. Kiểm tra mã nhận dạng tệp và cấu hình runtime công khai trước khi cập nhật trang vào và làm mới bộ nhớ đệm CloudFront. Giữ các tài nguyên cũ có mã nhận dạng để khôi phục.
5. Dùng Hugo 0.167.0 tại repo worklog riêng. Chạy `hugo server` để xem tài liệu trên máy.

Xem [hướng dẫn tái lập mã nguồn](https://github.com/HuynhHao080/aws-policy-assistant/tree/main/docs/reproducibility) cùng hướng dẫn triển khai đã review trong bộ hồ sơ local.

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

[AWS Pricing Calculator](https://calculator.aws/#/estimate?id=3db741ab8ea57119cfcc0625e23fc9a0b67e57bb) ước tính **4,40 USD/tháng** cho 11 dịch vụ, gồm Claude Haiku 5.5 Global tại Singapore. Giả định gồm 20.000 lượt API và 200 trang OCR mỗi tháng. Calculator dùng giá tham chiếu cho lượt chạy theo lịch và làm tròn PITR của DynamoDB lên 1 GB. Chi phí thực tế có thể khác. [Chương chi phí trước đó]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}}) lưu lại bản đối chiếu cũ.

**50 USD/tháng** là ngưỡng lập kế hoạch của dự án. Khi thử có chi phí, người phụ trách xem lại chi tiêu cấp tài khoản và dự báo trước khi gửi lượt AI mới. AWS Budgets gửi cảnh báo có độ trễ. Theo dõi số trang OCR, token và dung lượng log thực tế so với giả định. [Cách AWS Budgets cập nhật chi phí](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html).

## 8. Dọn tài nguyên

Chiến dịch API chưa chạy có dự trù USD 2, không phát sinh chi phí từ chiến dịch đó. Tách mọi lượt OCR, inference và xóa tài nguyên AWS khỏi phần trình bày. Khi có bài thực hành được duyệt sau này, xác minh document và account đã xóa ở trạng thái cuối, cùng version hoặc delete marker đã hết ở các prefix được thử. Đối chiếu hóa đơn thực tế riêng.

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

**Sẵn sàng bàn giao. Nghiệm thu production đạt một phần.** Các lượt chạy live đã xác minh tích hợp xử lý tài liệu trên AWS, cách ly quyền truy cập và trích xuất OCR theo trang trong phạm vi đã thử. Độ chính xác câu trả lời và điều khoản hỗ trợ có tiêu chí nghiệm thu riêng. Bằng chứng trình duyệt trước đó xác minh việc mở dẫn nguồn của một câu trả lời đã lưu.

Khi thực hành, ghi lại thời gian, chế độ hỏi, trạng thái PDF, số trang dẫn, điều khoản khớp và kết quả đạt hay chưa đạt. Nếu chụp màn hình, dùng PDF mẫu và che thông tin tài khoản.

### Phiếu ghi nhận để bàn giao bài thực hành

| Trường | Nội dung cần ghi |
| --- | --- |
| Môi trường và thời điểm | URL ứng dụng được phép dùng và giờ chạy. |
| Đầu vào và chế độ | Tên PDF mẫu, số trang, phạm vi đã chọn và chế độ hỏi. |
| Kỳ vọng | Câu trả lời, số trang hoặc thông báo thiếu căn cứ. |
| Quan sát | Kết quả thực tế và bước đầu tiên có sai lệch. |
| Kết luận | Đạt, chưa đạt hoặc chưa chạy, kèm lý do nếu cần. |

Khi bàn giao, dùng hai ca text-PDF đã ghi nhận trên `policy-standard.pdf`. **F1** cho thấy thời hạn yêu cầu hoàn tiền **30 ngày ở trang 1**. **C1** cho thấy điều khoản xử lý trong **7 ngày làm việc ở trang 2**. Mở hoặc trình chiếu từng điều khoản làm căn cứ. Trình bày minh chứng mở dẫn nguồn đã lưu như một lượt riêng. PDF tiếng Anh một trang trong Bài 1 và 2 là tài liệu thực hành.

[Tải bằng chứng đã lọc thông tin riêng](/aws-internship-worklog/evidence/fcaj-final-citation.json) · [Bản bàn giao]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) · [Workshop tham khảo của FCAJ](https://workshop-sample.awsfcaj.com/5-workshop/)

### Chuẩn bị nghiệm thu trước hạn QUEST 26

Ứng viên đóng băng 19d15c0 đã được triển khai trên stack nghiệm thu riêng. Sau bốn lần rollback, CloudFormation giữ tài nguyên đã tạo thành công và khôi phục tại chỗ stage API. Đã xác minh 56 tuyến, 55 JWT, sáu Lambda, bảy bảng, hai DLQ và chín alarm. Frontend công khai, health, cách ly tenant và hai trang OCR tiếng Anh đạt. E1 và E2 từ chối đúng. F1, C1, O1 và O2 vẫn trả lời từ chối trong lượt kiểm thử ứng viên, nên nghiệm thu AI đầu cuối còn một phần. R7-RC2 giữ mức strict 60/63. Demo dùng bằng chứng F1 và C1 lịch sử của R6.

Chromium xác minh riêng PKCE S256, tải PDF qua giao diện, đăng xuất và bố cục desktop/mobile. Đã quan sát luồng xử lý từ stream đến Worker, Parser và S3, khôi phục lease và đối soát PUT mất xác nhận. Native Dispatch DLQ đạt. Native Document DLQ đạt sau ba lần Worker timeout. Đã quan sát alarm gửi action tới SNS. Việc nhận email vẫn chưa xác minh.

### Kết quả runtime · 11/12/2026

Commit `3c4de49` chạy trên stack nghiệm thu riêng sau hai cập nhật chỉ đổi mã API Lambda. 68 ID tài nguyên giữ nguyên, với 56 tuyến và 55 JWT. Ứng dụng có xác thực xác nhận C1 trang 2 và O2 trang 1. E1/E2 từ chối đúng. F1 gốc nêu điều kiện hóa đơn. Một điều khoản tổng hợp ghi rõ hạn nộp đã cho câu trả lời 30 ngày, dẫn trang 1. O1 vẫn từ chối sau lần cập nhật OCR. Mở dẫn nguồn trong trình duyệt, OTP đăng ký và email SNS còn chờ xác minh. Đã chạy phản hồi, trả lời của nhân viên hỗ trợ và xuất bản chính sách với dữ liệu tổng hợp. R7-RC2 production giữ nguyên.

### Bằng chứng nghiệm thu cuối · 11/12/2026

Commit `8d52458` chạy trên stack nghiệm thu, giữ 68 ID tài nguyên, 56 tuyến và 55 JWT. Ma trận 63 dòng ghi 63 PASS, 0 PARTIAL, 0 FAIL. Đăng ký công khai, OTP qua email và bộ đếm Signup Guard đã xác minh. Trình duyệt mở đúng trang trích dẫn và khớp phiên bản, checksum cùng kiểm tra cách ly tenant. Fixture F1 gốc quy định điều kiện hóa đơn. Fixture riêng ghi rõ hạn nộp và xác nhận đáp án 30 ngày. O1 đạt sau xử lý phần trích dẫn lặp của mô hình. Người nhận đã xác nhận email SNS khớp mã của cảnh báo CloudWatch trên stack nghiệm thu. QUEST 26 hoàn tất 63/63. Stack production giữ nguyên.
