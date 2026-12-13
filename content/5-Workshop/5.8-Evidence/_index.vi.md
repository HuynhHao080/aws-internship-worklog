---
title: "Kết quả và minh chứng"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## Đối chiếu đúng môi trường

| Hồ sơ | Điều được xác minh |
| --- | --- |
| Bài PDF mẫu của Workshop | Một trang có điều khoản **30 ngày**. Đây là giá trị kỳ vọng khi làm bài 5.5.2. |
| R7-RC2 công khai | Biên bản ghi kiểm nhanh trang khách và `/health`, cùng **60/63** khi đối chiếu nghiêm ngặt với SS1. |
| SS1 nghiệm thu riêng | **63/63 đạt** tại commit `8d52458`. Hồ sơ có thao tác trình duyệt đã đăng nhập, mở dẫn nguồn, OCR, DLQ, Recovery và nhận email SNS. |

Trong hồ sơ SS1, F1 gốc được từ chối đúng vì tài liệu không quy định hạn nộp. Ca đối chứng dùng điều khoản nêu rõ **30 ngày**. Một câu trả lời có số và trang chỉ đạt khi nội dung nguồn thực sự hỗ trợ câu trả lời.

[Biên bản triển khai](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/DEPLOYMENT.md) · [Ma trận SS1](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv) · [Bảng bằng chứng theo ngày]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#9-bằng-chứng-để-đối-chiếu" >}})

## Đối chiếu năm luồng nghiệp vụ

Hồ sơ nghiệm thu SS1 tại commit `8d52458` ghi đạt cả năm luồng dưới đây. Khi tự làm lại, ghi kết quả của buổi thử riêng theo tài khoản, môi trường và thời điểm.

| Luồng | Quan sát cần ghi khi thực hành |
| --- | --- |
| [Tải và xử lý PDF]({{< relref "/5-Workshop/5.5-Exercises/UploadPdf" >}}) | PDF đúng chủ sở hữu, hiện Sẵn sàng và mở được văn bản của đúng tệp. |
| [Hỏi đáp và dẫn nguồn]({{< relref "/5-Workshop/5.5-Exercises/Citations" >}}) | Câu trả lời khớp điều khoản và mở đúng tài liệu, trang. Câu ngoài phạm vi báo thiếu căn cứ. |
| [Phản hồi câu trả lời]({{< relref "/5-Workshop/5.5-Exercises/Feedback" >}}) | Đánh giá gắn với đúng cuộc hỏi đáp và còn hiển thị khi mở lại. |
| [Yêu cầu hỗ trợ]({{< relref "/5-Workshop/5.5-Exercises/Support" >}}) | Khách rà nội dung và đồng ý trước khi gửi. Nhân viên thấy phần đã chia sẻ. |
| [Công bố chính sách]({{< relref "/5-Workshop/5.5-Exercises/Publication" >}}) | Khách chưa thấy bản nháp. Khi công bố và đến hiệu lực, khách mở được đúng điều khoản đã duyệt. |

Khi ghi một kết quả, dùng **đạt**, **chưa đạt** hoặc **chưa chạy**. Kèm điều quan sát được và nguồn đối chiếu. Ảnh local minh họa các thao tác PDF, còn kết quả triển khai SS1 dựa trên hồ sơ nghiệm thu AWS.

## Tìm ảnh theo việc cần chứng minh

| Cần trình bày | Minh chứng phù hợp |
| --- | --- |
| Stack đã triển khai | [Trạng thái CloudFormation](/aws-internship-worklog/images/policy-assistant/ss1-console/a1-stack-status.jpg) và biên bản triển khai để nêu môi trường, phiên bản. |
| Làm theo bài với đúng PDF mẫu | [PDF sẵn sàng và văn bản trang 1](/aws-internship-worklog/images/policy-assistant/workshop-local/01-sample-pdf-ready.png) · [Dẫn nguồn 30 ngày](/aws-internship-worklog/images/policy-assistant/workshop-local/02-sample-pdf-citation.png) · [Phản hồi thiếu căn cứ](/aws-internship-worklog/images/policy-assistant/workshop-local/03-sample-pdf-insufficient-evidence.png). Ba ảnh chụp local với đăng nhập và xử lý tài liệu mô phỏng. |
| Giao diện đọc PDF | [Cửa sổ văn bản](/aws-internship-worklog/images/policy-assistant/ss1-browser/extracted-document.png), ca `policy-standard` trên SS1. |
| Dẫn nguồn thật sự mở đúng đoạn | [Trang và đoạn được tô](/aws-internship-worklog/images/policy-assistant/ss1-browser/citation-preview.png), ca `filing-window-clarified` trên SS1. |
| Nhật ký hội thoại trên điện thoại | [Ảnh lịch sử hỏi đáp](/aws-internship-worklog/images/policy-assistant/ss1-browser/mobile-history.png), từ phiên nghiệm thu đã đăng nhập. |
| Hàng đợi lỗi và cảnh báo | [Cấu hình redrive](/aws-internship-worklog/images/policy-assistant/ss1-console/a4-sqs-redrive.jpg), [lịch sử CloudWatch](/aws-internship-worklog/images/policy-assistant/ss1-console/a8-cloudwatch-alarm-history.jpg) và biên nhận hành vi ở ma trận SS1. |

Khi chèn ảnh vào slide, ghi **môi trường, nội dung mà ảnh trực tiếp cho thấy, và ca kiểm liên quan**. Ví dụ, màn hình CloudWatch xác nhận alarm đã chuyển trạng thái và gọi SNS. Nhận thư được xác minh bằng biên nhận riêng.

### Bài mở rộng và OCR

- Xem [đánh giá đã lưu]({{< relref "/5-Workshop/5.5-Exercises/Feedback" >}}), [bản nháp hỗ trợ]({{< relref "/5-Workshop/5.5-Exercises/Support" >}}) và [hai trạng thái công bố]({{< relref "/5-Workshop/5.5-Exercises/Publication" >}}) qua ảnh chụp trên máy với dữ liệu mô phỏng.
- Khi trình bày OCR, mở [điểm kiểm theo trang]({{< relref "/5-Workshop/5.5-Exercises/Validation#ocr" >}}) và các mục 10, 19, 53 trong ma trận SS1. Dùng từng dòng để đối chiếu câu trả lời có căn cứ, lần chạy Textract và luồng OCR fallback.

## Đọc một kết quả mẫu từ đầu đến cuối

| Mốc trong bài 5.5.1–5.5.2 | Quan sát từ lần chạy trên máy |
| --- | --- |
| Mở văn bản | `policyos-warranty-sample.pdf` hiện **Sẵn sàng**, có **trang 1/1** và đọc được câu “Warranty returns are accepted within 30 days.” |
| Câu có căn cứ | Phạm vi **Chỉ PDF đã chọn**. Mở dẫn nguồn đúng tệp, trang 1 và điều khoản **30 ngày**. |
| Câu ngoài phạm vi | Giữ cùng PDF và chế độ trích nguồn. Câu hỏi phí giao hàng qua đêm hiện **Chưa đủ thông tin**. |

Ba quan sát này tương ứng với ba ảnh của PDF mẫu trong bảng trên. Kết quả của buổi học có thể ghi theo thứ tự **đầu vào → kết quả quan sát → minh chứng**. Nếu chỉ xem ảnh có sẵn, ghi rõ đang trình bày từ bản ghi.

## Video demo SS1 {#video-demo-ss1}

Bản ghi từ môi trường nghiệm thu SS1, lấy nguyên tệp từ [gói bàn giao đã công bố](https://github.com/HuynhHao080/aws-policy-assistant/releases/tag/fcaj-2026-handover). Có thể xem lại khi trình bày mà không cần đăng nhập hay gửi thêm câu hỏi.

<video controls playsinline preload="metadata" aria-label="Video demo nghiệm thu PolicyOS AI trên SS1" width="960" style="max-width: 100%; height: auto;">
  <source src="/aws-internship-worklog/workshop/policyos-ss1-demo.webm" type="video/webm">
</video>

[Mở hoặc tải video WebM](/aws-internship-worklog/workshop/policyos-ss1-demo.webm)

## Dùng khi trình bày

Mở [kịch bản demo 5–7 phút]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}}), PDF mẫu, sơ đồ và ảnh Console ở mục 5.3 và 5.6. Khi lưu một ca mới, ghi môi trường, tên tệp, chế độ hỏi, trang nguồn, điều khoản và kết quả thực tế.

[Hồ sơ nộp cuối kỳ]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}})
