<p align="center">
  <img src="docs/readme/policyos-ai-hero.png" width="100%" alt="PolicyOS AI · First Cloud AI Journey · Huỳnh Nhựt Hào. Tra cứu chính sách và mở nguồn để kiểm chứng.">
</p>

<p align="center">
  <a href="https://huynhhao080.github.io/aws-internship-worklog/vi/"><strong>Tiếng Việt</strong></a>
  ·
  <a href="https://huynhhao080.github.io/aws-internship-worklog/"><strong>English</strong></a>
</p>

<p align="center">
  <a href="https://huynhhao080.github.io/aws-internship-worklog/vi/5-workshop/"><img src="docs/readme/workshop.png" width="390" alt="Workshop · Thực hành với PDF mẫu"></a>
  <a href="https://huynhhao080.github.io/aws-internship-worklog/vi/1-worklog/"><img src="docs/readme/worklog.png" width="390" alt="Worklog · Nhật ký 24 tuần"></a>
</p>

<p align="center">
  <a href="https://huynhhao080.github.io/aws-internship-worklog/vi/5-workshop/5.8-evidence/#ss1-live-recording"><img src="docs/readme/demo.png" width="390" alt="Xem demo · Bản ghi nghiệm thu AWS 30 giây"></a>
  <a href="https://huynhhao080.github.io/aws-internship-worklog/vi/5-workshop/5.3-architecture/"><img src="docs/readme/architecture.png" width="390" alt="Kiến trúc AWS · Sơ đồ và ảnh Console"></a>
</p>

## Từ PDF đến điều khoản · From PDF to a cited answer

PolicyOS AI là dự án cá nhân giúp người dùng tra cứu chính sách đổi trả và bảo hành trong PDF. Khi có câu trả lời, người dùng có thể mở đúng trang và đọc lại điều khoản trước khi quyết định. Worklog ghi lại 24 tuần học AWS, phát triển sản phẩm và đối chiếu kết quả.

PolicyOS AI is a solo internship project for looking up returns and warranty policies in PDFs. Answers link to the relevant page so users can check the original clause before acting. The report covers 24 weeks of AWS labs, implementation and verification.

[![Ảnh nghiệm thu PolicyOS AI mở dẫn nguồn 30 ngày ở trang 1 · PolicyOS AI opens the cited 30-day clause on page 1](static/images/policy-assistant/ss1-browser/citation-preview.png)](https://huynhhao080.github.io/aws-internship-worklog/vi/5-workshop/5.8-evidence/#ss1-live-recording)

*Ảnh từ đợt nghiệm thu SS1 với tài liệu thử · SS1 acceptance capture using a test PDF.*

## Tài liệu Việt–Anh · Bilingual resources

| Nội dung / Resource | Tiếng Việt | English |
| --- | --- | --- |
| Nhật ký 24 tuần / 24-week worklog | [Mục lục](https://huynhhao080.github.io/aws-internship-worklog/vi/1-worklog/) | [Week index](https://huynhhao080.github.io/aws-internship-worklog/1-worklog/) |
| Đề xuất dự án / Project proposal | [Đọc đề xuất](https://huynhhao080.github.io/aws-internship-worklog/vi/2-proposal/) | [Read the proposal](https://huynhhao080.github.io/aws-internship-worklog/2-proposal/) |
| Bài thực hành / Hands-on Workshop | [Bắt đầu Workshop](https://huynhhao080.github.io/aws-internship-worklog/vi/5-workshop/) | [Start the Workshop](https://huynhhao080.github.io/aws-internship-worklog/5-workshop/) |
| Sơ đồ và ảnh AWS Console / Architecture and Console captures | [Xem kiến trúc](https://huynhhao080.github.io/aws-internship-worklog/vi/5-workshop/5.3-architecture/) | [View architecture](https://huynhhao080.github.io/aws-internship-worklog/5-workshop/5.3-architecture/) |
| Video và kết quả / Demo and verification | [Xem minh chứng](https://huynhhao080.github.io/aws-internship-worklog/vi/5-workshop/5.8-evidence/) | [View the evidence](https://huynhhao080.github.io/aws-internship-worklog/5-workshop/5.8-evidence/) |
| Dự toán AWS / AWS cost estimate | [Đọc dự toán](https://huynhhao080.github.io/aws-internship-worklog/vi/5-workshop/5.7-policyassistant/cost/) | [Read the estimate](https://huynhhao080.github.io/aws-internship-worklog/5-workshop/5.7-policyassistant/cost/) |

## Bài thử và kết quả · Lab and verification

Bài thực hành chính mất khoảng **20 phút**. Dùng [PDF bảo hành mẫu](https://huynhhao080.github.io/aws-internship-worklog/workshop/policyos-warranty-sample.pdf) và tài khoản thử được cấp quyền. Kết quả cần đối chiếu là **30 ngày ở trang 1**. Nếu chỉ xem báo cáo, có thể mở [clip nghiệm thu AWS 30 giây](https://huynhhao080.github.io/aws-internship-worklog/workshop/policyos-ss1-demo.webm) ngay trên trình duyệt.

The core lab takes about **20 minutes** with the sample PDF and an authorized test account. Check the **30-day clause on page 1**. The evidence page also includes a **6:33 walkthrough** of two simulated policy scenarios.

| Phạm vi / Scope | Kết quả / Result |
| --- | --- |
| Môi trường nghiệm thu riêng SS1 / Separate SS1 acceptance environment | **63/63 yêu cầu đạt / requirements passed** at application commit [`8d52458`](https://github.com/HuynhHao080/aws-policy-assistant/commit/8d52458ca378d666d7d89ccf3c9820a2082e19f8) |
| Bản công khai R7-RC2 / Public R7-RC2 release | **60/63** theo đối chiếu riêng với SS1 / in its separate strict SS1 comparison |

[Ma trận nghiệm thu / Acceptance matrix](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv) · [Mã nguồn ứng dụng / Application source](https://github.com/HuynhHao080/aws-policy-assistant)

## Xem trên máy · Local preview

Dùng Hugo **0.167.0**. Chạy từ thư mục gốc của repo này. / Use Hugo **0.167.0** and run from this repository’s root.

~~~powershell
hugo server --baseURL http://localhost:1313/aws-internship-worklog/
~~~

Mở [tiếng Việt](http://localhost:1313/aws-internship-worklog/vi/) hoặc [English](http://localhost:1313/aws-internship-worklog/). Bản xem trước dựng tài liệu trên máy. / The local preview serves the documentation site.
