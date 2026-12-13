---
title: "Tải PDF và đọc văn bản"
weight: 1
chapter: false
pre: " <b> 5.5.1. </b> "
---

## Thao tác

1. Đăng nhập bằng tài khoản thử đã cấp. Mở **Tài liệu của tôi**.
2. Chọn [`policyos-warranty-sample.pdf`](/aws-internship-worklog/workshop/policyos-warranty-sample.pdf) và bấm **Tải lên và xử lý**. Nếu tài liệu hiện **Chờ gửi xử lý**, dùng nút **Gửi xử lý** trên dòng của tài liệu.
3. Khi trạng thái chuyển **Sẵn sàng**, mở **Xem văn bản**. Đọc trang 1 và tìm câu “Warranty returns are accepted within 30 days.”

**Kết quả cần ghi** gồm tên PDF, trạng thái, số trang và câu đã đọc trong giao diện. Nếu tệp nằm lâu ở trạng thái xử lý, xem [bảng tìm nguyên nhân]({{< relref "/5-Workshop/5.6-Operations" >}}) trước khi tải lại.

## Nếu tài liệu chưa sẵn sàng

| Trạng thái trên màn hình | Bước kiểm tiếp theo |
| --- | --- |
| **Chờ gửi xử lý** | Kiểm đúng hàng của PDF vừa tải. Nếu đã tải thành công và nút **Gửi xử lý** còn hiển thị, dùng nút đó trên chính hàng này. |
| **Đang chờ** hoặc **Đang đọc PDF** | Dùng **Làm mới** để đọc lại trạng thái của cùng hàng. Giữ nguyên tài liệu đang xử lý. Nếu chờ lâu, ghi thời điểm để tra mục 5.6. |
| **Đang nhận dạng chữ (OCR)** | Ghi đúng trạng thái. Với bài chính, kiểm lại tên và lớp văn bản của PDF tải lên. Với một ca scan được duyệt, dùng [điểm kiểm OCR theo trang]({{< relref "/5-Workshop/5.5-Exercises/Validation#ocr" >}}). |
| **Không xử lý được** | Ghi thông báo, giờ và tên PDF. Kiểm định dạng đầu vào ở mục 5.2 và tra [xử lý sự cố]({{< relref "/5-Workshop/5.6-Operations" >}}) trước khi thực hiện lần tải khác. |

## Tự kiểm trước khi sang bài 2

| Điểm kiểm | Cần thấy trên giao diện |
| --- | --- |
| Thư viện | Có đúng tên PDF mẫu và trạng thái **Sẵn sàng**. |
| Cửa sổ văn bản | Có **trang 1/1** và dòng “Warranty returns are accepted within 30 days.” |
| Khi tiến độ chờ lâu | Ghi trạng thái đang thấy và giờ quan sát. Tra [mục xử lý sự cố]({{< relref "/5-Workshop/5.6-Operations" >}}) để biết cần kiểm bước xác nhận nộp hay luồng xử lý nền trước. |

[![PDF bảo hành mẫu sẵn sàng và mở được văn bản trang 1](/aws-internship-worklog/images/policy-assistant/workshop-local/01-sample-pdf-ready.png)](/aws-internship-worklog/images/policy-assistant/workshop-local/01-sample-pdf-ready.png)

*Giao diện chạy local với đăng nhập và dịch vụ xử lý mô phỏng. Trang 1/1 của đúng PDF mẫu hiển thị điều khoản 30 ngày.*

[Xem ảnh nghiệm thu SS1 với PDF thử khác](/aws-internship-worklog/images/policy-assistant/ss1-browser/extracted-document.png).

[Tiếp theo · Hỏi và mở trang dẫn nguồn]({{< relref "/5-Workshop/5.5-Exercises/Citations" >}})
