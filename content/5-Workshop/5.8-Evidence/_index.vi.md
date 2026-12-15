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

## Kiểm tra lại trên môi trường nghiệm thu ngày 15/12/2026 {#grounding-followup}

- **Samsung, còn hạn nhưng bị rơi.** Ứng dụng giải thích rằng mốc **14 ngày từ lần khởi động hợp lệ đầu tiên** chỉ áp dụng cho hư hỏng thuộc phạm vi bảo hành. Tôi đã mở **trang 3** để kiểm điều kiện thời hạn và **trang 2** để kiểm điều khoản loại trừ hư hỏng do rơi, va đập hoặc áp lực. [Ảnh câu trả lời và hai dẫn nguồn](/aws-internship-worklog/images/policy-assistant/grounding-followup/samsung-result.jpg).
- **AppleCare+, ngày thay pin cố định.** Lượt đầu trả HTTP 502. Lượt kiểm tra lại báo thiếu căn cứ và không đưa số ngày cố định. [Ảnh phản hồi kiểm tra lại](/aws-internship-worklog/images/policy-assistant/grounding-followup/applecare-insufficient-evidence.jpg).

Đây là hai tình huống kiểm tra trên môi trường SS1 sau khi cập nhật Lambda API. Kết quả **63/63** ở trên vẫn thuộc hồ sơ nghiệm thu của commit `8d52458`, còn bản công khai R7-RC2 giữ nguyên phạm vi đã ghi. [Mã sửa và kết quả kiểm tra](https://github.com/HuynhHao080/aws-policy-assistant/blob/748b9dbb50fd327d015b5afbc3755f2cb0d47e22/docs/fcaj/final-submission/GROUNDING-FOLLOWUP.md).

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

## Video demo Workshop {#video-demo-ss1}

Video **6:33** trình bày cách PolicyOS AI dẫn người dùng về điều khoản gốc để kiểm chứng kết quả. Bài thực hành Samsung và AppleCare+ dùng API mô phỏng trên máy và chế độ trích nguồn. Bài thực hành không gọi Amazon Bedrock. Phần cuối đối chiếu hồ sơ nghiệm thu và giải thích luồng xử lý AWS trên [sơ đồ SS1 gốc]({{< relref "/5-Workshop/5.3-Architecture" >}}). Video có giọng nam tiếng Việt và phụ đề Việt–Anh.

<video controls playsinline preload="metadata" poster="/aws-internship-worklog/workshop/policyos-workshop-defense-demo-cover.jpg" aria-label="Demo PolicyOS AI · Chính sách đổi trả và bảo hành" width="960" style="max-width: 100%; height: auto;">
  <source src="/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4" type="video/mp4">
  <track kind="captions" src="/aws-internship-worklog/workshop/policyos-workshop-defense-demo.vi.vtt" srclang="vi" label="Tiếng Việt" default>
  <track kind="subtitles" src="/aws-internship-worklog/workshop/policyos-workshop-defense-demo.en.vtt" srclang="en" label="English">
</video>

| Mốc | Nội dung |
| --- | --- |
| [0:00](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=0.000) | Lời chào và giới thiệu |
| [0:20](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=20.208) | Bắt đầu với Samsung |
| [0:48](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=48.875) | Hỏi và kiểm trang 3 |
| [1:31](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=91.500) | AppleCare+: đọc đúng ngưỡng pin |
| [2:27](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=147.708) | AppleCare+: đối chiếu bảng phí |
| [3:02](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=182.417) | Samsung: kiểm ngoại lệ |
| [3:54](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=234.083) | Khi nguồn thiếu thông tin |
| [4:12](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=252.333) | Lịch sử và dọn dữ liệu thực hành |
| [4:39](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=279.875) | Đọc bằng chứng nghiệm thu |
| [5:38](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=338.458) | Kiến trúc AWS và tổng kết |
| [6:20](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=380.917) | Lời cảm ơn và tài liệu thực hành |

Bài thực hành dùng hai tệp PDF nguyên bản từ website chính thức, giữ đủ 22 trang. Mở đúng phiên bản và trang PDF trước khi áp dụng điều khoản. Video quay giao diện trên máy với dịch vụ mô phỏng và dùng chế độ đọc nguồn. Bản ghi nghiệm thu AWS nằm riêng ở cuối mục.

- **Samsung Việt Nam · 10 trang** · [Tải PDF gốc](https://images.samsung.com/is/content/samsung/assets/vn/support/Warranty_policy_before_Nov20.2026.pdf) · Bản lưu ghi hiệu lực 01/03/2025. Ca thực hành mở **trang 3**, mục 2(ii)(a). [Trang chọn chính sách Samsung](https://www.samsung.com/vn/support/warranty/)
- **AppleCare+ Việt Nam · 12 trang** · [Tải PDF gốc](https://www.apple.com/legal/sales-support/applecare/applecareplus/2610/261028_applecareplus_vn.pdf) · Dành cho gói mua từ 28/10/2026. Ca thực hành mở **trang 2**, mục 2.1. [Danh sách phiên bản AppleCare+](https://www.apple.com/legal/sales-support/applecare/applecareplus/vn/)

[Tải video MP4](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4).

Giọng đọc tổng hợp **Thái Sơn** bằng [VieNeu-TTS v3 Turbo](https://huggingface.co/pnnbao-ump/VieNeu-TTS-v3-Turbo).

### Mở clip của môi trường nghiệm thu AWS {#ss1-live-recording}

Đoạn ghi **30 giây, không có lời đọc** cho thấy dẫn nguồn mở đúng trang 1 của PDF thử `filing-window-clarified`. Điều khoản trong PDF ghi hạn gửi yêu cầu hoàn tiền là **30 ngày**. Đây là ca đối chứng có ghi rõ hạn nộp. Ma trận bên trên ghi kết quả của đợt nghiệm thu riêng.

<video controls playsinline preload="metadata" width="960" style="max-width: 100%; height: auto;" aria-label="Bản ghi AWS, mở dẫn nguồn tới trang một">
  <source src="/aws-internship-worklog/workshop/policyos-ss1-demo.webm" type="video/webm">
</video>

[Mở clip trực tiếp](/aws-internship-worklog/workshop/policyos-ss1-demo.webm).


## Bài thực hành với hai PDF gốc {#thu-voi-pdf-goc}

Tải hai PDF ở trên. Trong **Tài liệu của tôi**, tải từng file, đợi **Sẵn sàng**, rồi chọn **Hỏi từ PDF này** ở đúng dòng.

1. **Samsung · Thời hạn.** Hỏi thiết bị di động hư hỏng trong điều kiện bảo hành được đổi mới trong bao nhiêu ngày và tính từ mốc nào.
2. **Samsung · Ngoại lệ.** Giả sử điện thoại bị rơi và nứt màn hình trong 14 ngày đầu. Tìm điều khoản dành cho hư hỏng do tác động ngoại lực.
3. **AppleCare+ · Ngưỡng pin.** Hỏi điều kiện về dung lượng pin sạc tích hợp. Thử tự xét **79%** và **80%** trong cùng tình huống còn hiệu lực gói.
4. **AppleCare+ · Bảng phí.** Mở PDF trang 4, nhìn theo từng hàng và đối chiếu hai trường hợp iPhone chỉ hư mặt trước và hư hỏng bất ngờ khác.
5. **Câu thiếu nguồn.** Chọn file Apple và hỏi mật khẩu Wi-Fi của phòng thực hành. Kiểm tra trạng thái trả về và có dẫn nguồn hay không.

<details>
<summary>Đối chiếu sau khi tự làm</summary>

- **Samsung, trang 3/10 · mục 2(ii)(a).** Trường hợp đủ điều kiện có mốc 14 ngày kể từ lần khởi động hợp lệ đầu tiên.
- **Samsung, trang 2/10 · mục 1.2(ii)(b).** Tác động ngoại lực như rơi và làm nứt màn hình thuộc phần loại trừ của bản chính sách này. Còn trong 14 ngày vẫn phải kiểm ngoại lệ.
- **AppleCare+, trang 2/12 · mục 2.1.** 79% thỏa điều kiện về ngưỡng pin, 80% thì chưa. Yêu cầu còn phải hợp lệ và nằm trong thời hạn gói.
- **AppleCare+, trang 4/12 · mục 2.4.** Chỉ hư mặt trước là **799.000 đồng**, hư hỏng bất ngờ khác là **2.649.000 đồng** trong biểu phí của phiên bản này. Trong đoạn demo, dẫn nguồn mở được đúng trang và mức phí được đối chiếu trên bảng PDF gốc.
- **Câu ngoài phạm vi.** Giao diện hiện **Chưa đủ thông tin** và không có thẻ dẫn nguồn.

</details>

Khi ghi kết quả, lưu **tên file, trang và điều khoản**. Nếu hai đoạn đề cập hai tình huống khác nhau, đọc điều kiện của từng đoạn trước khi kết luận.

## Tự kiểm dẫn nguồn {#tu-kiem-dan-nguon}

Dừng ở chương **Đọc bằng chứng nghiệm thu** trong video. Câu hỏi là khách được nộp yêu cầu trong bao lâu. Tài liệu chỉ có mốc 30 ngày trong điều kiện về hóa đơn. Bạn thử kết luận trước rồi mở phần đối chiếu bên dưới.

<details>
<summary>Đối chiếu ba ca đã ghi nhận</summary>

| Ca | Kết luận từ nguồn |
| --- | --- |
| F1 gốc · hồ sơ nghiệm thu SS1 | Mốc 30 ngày áp dụng cho điều kiện hóa đơn. Tài liệu thiếu hạn nộp yêu cầu nên phản hồi thiếu căn cứ là phù hợp. |
| PDF mẫu · bài thực hành trên máy | Trang 1 có điều khoản ghi rõ mốc 30 ngày. Bấm dẫn nguồn và đọc cả câu. |
| C1 · hồ sơ nghiệm thu SS1 | Điều khoản ở trang 2 ghi **7 ngày làm việc**. Giữ nguyên đơn vị trong câu trả lời. |

</details>

[Xem đối chiếu nghiệm thu trong phần đề xuất]({{< relref "/2-Proposal" >}}).

## Dùng khi trình bày

Mở [kịch bản demo 5–7 phút]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}}), PDF mẫu, sơ đồ và ảnh Console ở mục 5.3 và 5.6. Khi lưu một ca mới, ghi môi trường, tên tệp, chế độ hỏi, trang nguồn, điều khoản và kết quả thực tế.

[Hồ sơ nộp cuối kỳ]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}})
