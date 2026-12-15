---
title: "Hồ sơ nộp PolicyOS AI"
weight: 5
menuTitle: "Hồ sơ nộp"
pre: " <b> 5.1.5. </b> "
disableToc: true
---

{{< project-navigation >}}

## Tài liệu cuối kỳ

- [Đề xuất PolicyOS AI]({{< relref "/2-Proposal" >}}) và [Workshop Việt–Anh]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}).
- [Sơ đồ SS1](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png) và [ma trận nghiệm thu 63 yêu cầu](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv).
- [Mã ứng dụng được nghiệm thu trên SS1](https://github.com/HuynhHao080/aws-policy-assistant/commit/8d52458ca378d666d7d89ccf3c9820a2082e19f8) và [biên bản triển khai theo môi trường](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/DEPLOYMENT.md).
- [PDF mẫu](/aws-internship-worklog/workshop/policyos-warranty-sample.pdf) và [kịch bản demo bằng minh chứng đã lưu]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}}).

Hạn nộp **cuối kỳ là 15/12/2026**. Báo cáo cá nhân và link Workshop nộp trên FCAJ Portal. Dùng đường dẫn GitHub Pages đã xuất bản cho từng mục.

- [Báo cáo cá nhân · Việt](https://huynhhao080.github.io/aws-internship-worklog/vi/) · [English](https://huynhhao080.github.io/aws-internship-worklog/)
- [Workshop · Việt](https://huynhhao080.github.io/aws-internship-worklog/vi/5-workshop/) · [English](https://huynhhao080.github.io/aws-internship-worklog/5-workshop/) · [Hướng dẫn nộp Workshop](https://hcm-rules.awsfcaj.com/instructions/workshop)

Biên nhận nhóm ghi hai tệp Markdown và XML đã nộp ngày **30/11/2026** qua hệ thống FCAJ Submission. [Hướng dẫn nộp hồ sơ nhóm](https://hcm-rules.awsfcaj.com/instructions/fcaj-submission)

Trong [FCAJ Portal → Nộp Workshop](https://hcm-portal.awsfcaj.com/self-service/workshop-submission), đối chiếu lịch sử sau khi gửi. Mục **Pending review** cho biết bài đã vào hàng chờ chấm.

## Mở khi trình bày

1. Bắt đầu ở [trang Workshop]({{< relref "/5-Workshop" >}}) và đi vào bài PDF mẫu ở mục 5.5. Mở sẵn hai bản Việt–Anh để kiểm đường dẫn trước khi gửi.
2. Dùng [sơ đồ và ảnh Console]({{< relref "/5-Workshop/5.3-Architecture" >}}) để giải thích đường đi của PDF qua S3, hàng đợi và Worker tới trang nguồn.
3. Mở [video Workshop 6 phút 33 giây]({{< relref "/5-Workshop/5.8-Evidence#video-demo-ss1" >}}) để minh họa cách đọc điều khoản trong bài thực hành mô phỏng. Dùng bảng minh chứng ở cùng trang để đối chiếu bản công khai R7-RC2 với môi trường nghiệm thu riêng SS1.

<details>
<summary>Tài liệu lịch sử</summary>

Giữ lại các ghi chép và liên kết của những bản trước để đối chiếu theo ngày.

**Model của bản chính:** Global Claude Haiku 5.5. Ứng dụng xếp hạng từ khóa trên văn bản PDF và chính sách. Các báo cáo kiểm thử có ngày bên dưới ghi lại từng bản đã nghiệm thu. [Bằng chứng chuyển model](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/haiku55-migration.md).
## Bốn đường dẫn cần mở khi trình bày

1. [Ứng dụng chạy trên AWS](https://djreo5eptvwk5.cloudfront.net/) dùng bộ chính sách DEMO cho shop phụ kiện.
2. [Proposal Việt/Anh]({{< relref "/2-Proposal/CurrentSolution" >}}) mô tả bài toán, phạm vi, kiến trúc, rủi ro và đầu vào dự toán.
3. [Mã nguồn và README](https://github.com/HuynhHao080/aws-policy-assistant) có template AWS SAM, kiểm thử và hướng dẫn vận hành.
4. [Báo cáo nghiệm thu triển khai](https://github.com/HuynhHao080/aws-policy-assistant/blob/6225d5c66ed5f114be1e3cf004df937ab0e58f67/docs/HUONG-DAN-PHOI-HOP-HO-TRO.md) hướng dẫn thao tác. [Bằng chứng API và artifact]({{< relref "/5-Workshop/5.7-PolicyAssistant/SupportTeam" >}}).

## Bản mã nguồn và bằng chứng dùng khi nộp

- Hồ sơ dùng commit ứng dụng **c25e278**. CloudFormation báo `UPDATE_COMPLETE`, cấu hình model `global.anthropic.claude-haiku-5-5`. Bản giao diện cùng commit đã phát hành qua CloudFront. [Mã nguồn tại commit](https://github.com/HuynhHao080/aws-policy-assistant/tree/c25e27829b15251206b54982bfcd7b7274a1a88e).
- Bản này đạt **93 kiểm thử giao diện**, gồm quay lại đúng mục và phục hồi khi phiên đăng nhập hết hạn. Ba trang Cognito đăng nhập, đăng ký và quên mật khẩu đã tải nhận diện mới. Kiểm tra HTTP chỉ xác nhận hiển thị form. Giữ riêng kết quả mô phỏng, API live đã ghi ngày và demo do sinh viên thực hiện. [CI ứng dụng](https://github.com/HuynhHao080/aws-policy-assistant/actions/runs/43180702320) · [Bản bàn giao]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}).

## Bài thực hành trên máy cá nhân

Clone repo ứng dụng, cài Python 3.12 và Node.js 22. Mở PowerShell tại thư mục repo mới.

```powershell
git switch --detach c25e27829b15251206b54982bfcd7b7274a1a88e
py -3.12 -m venv .venv
& ./.venv/Scripts/python.exe -m pip install -r policy_assistant/requirements.txt -r tests/requirements.txt
Remove-Item Env:AWS_SAM_STACK_NAME, Env:POLICY_ASSISTANT_ID_TOKEN -ErrorAction SilentlyContinue
& ./.venv/Scripts/python.exe -m pytest tests -q
npm ci --prefix frontend --ignore-scripts
npm run build --prefix frontend
npm test --prefix frontend
```

Kiểm mã thoát sau mỗi lệnh. Các bài Python dùng dịch vụ giả lập và bài frontend dùng DOM giả lập. Có thể mở bản giao diện dựng cục bộ để xem bố cục. Cấu hình mẫu để trống kết nối Cognito. [Hướng dẫn tái lập](https://github.com/HuynhHao080/aws-policy-assistant/tree/main/docs/reproducibility).

## Kịch bản demo khoảng 4 phút

| Thời gian | Thao tác và điểm cần giải thích |
|---|---|
| 0:00–0:40 | Mở app, nêu bài toán và phạm vi shop DEMO. Giải thích sơ đồ tự vẽ từ trình duyệt qua CloudFront, Cognito và API. |
| 0:40–1:40 | Mở chính sách bảo hành và chọn **Hỏi từ chính sách này**. Hỏi thời hạn bảo hành củ sạc và ai chịu phí gửi. Đối chiếu từng ý với đoạn trích và ghi lại cách agent xử lý dữ kiện còn thiếu. |
| 1:40–2:50 | Gửi yêu cầu hỗ trợ với dữ liệu giả. Quản trị nhận việc và thêm ghi chú. Quay về tài khoản khách để đối chiếu phần hội thoại thấy được. |
| 2:50–4:00 | Nêu cách kiểm quyền sở hữu PDF, revision khi hai người xử lý, hàng đợi và dọn dữ liệu. Mở báo cáo, chỉ rõ số liệu nào do bạn chạy. |

Khi quay, che token, URL tải lên có chữ ký và thông tin tài khoản. Nếu không chạy được một bước, ghi nguyên nhân và trình bày bằng chứng đã có với đúng ngày và phạm vi. Sau demo, dọn dữ liệu thử qua giao diện tài khoản hoặc chức năng xóa tương ứng.

## Những mục cần chốt trước khi nộp

Ưu tiên sơ đồ kiến trúc tự vẽ và phần trình bày workshop. Theo barem, cả hai là điều kiện để được tính điểm workshop. Dùng biểu tượng AWS chính thức và tập giải thích ranh giới quyền, luồng dữ liệu và lý do chọn dịch vụ. [Tiêu chí chấm FCAJ](https://hcm-rules.awsfcaj.com/5-scoring/).

| Mục | Việc của người nộp |
|---|---|
| Kiến trúc | Tự vẽ luồng trên sơ đồ AWS và tập giải thích ranh giới quyền, Singapore và định tuyến Global, lỗi và retry. [Phiếu rà soát](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/fcaj/ARCHITECTURE-REVIEW-WORKSHEET.md). |
| COST | Nhập giả định của Proposal vào Calculator, lưu tổng tiền, ngày lập và link hoặc bản export. Ngân sách mục tiêu 30–50 USD/tháng. [Đầu vào dự toán]({{< relref "/2-Proposal/CurrentSolution" >}}). |
| Demo | Tự thực hiện, lưu video hoặc ảnh minh chứng và thời điểm kiểm tra. |
| Worklog và minh chứng | Kiểm lại nhật ký, các bài blog đã đăng và minh chứng sự kiện, điền link thực tế. [Trang rà soát]({{< relref "/0-Audit/student-evidence" >}}). |

Tài liệu kỹ thuật này có AI hỗ trợ. Khi nộp, rà soát nội dung, ghi rõ phần bạn thực hiện và dùng [quy định workshop FCAJ](https://hcm-rules.awsfcaj.com/3-project/) làm tài liệu đối chiếu.

</details>
