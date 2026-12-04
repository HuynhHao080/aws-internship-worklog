---
title: "Nhật ký Tuần 16"
menuTitle: "Nhật ký Tuần 16"
date: 2026-10-18
weight: 16
chapter: false
pre: " <b> 1.16. </b> "
---

### Mục tiêu Tuần 16:

- Mô tả đường đi của PDF từ trình duyệt đến kho tài liệu riêng.
- Xác định cách theo dõi xử lý nền và mở đúng trang nguồn khi tra cứu.

### Công việc trong tuần:

Các ngày trong bảng dùng để sắp xếp nội dung thiết kế.

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Phiên tải PDF có chữ ký** <br> - Vẽ luồng trình duyệt yêu cầu phiên tải từ API, nhận biểu mẫu có chữ ký và gửi PDF trực tiếp vào bucket S3 riêng. <br> - Xác định thông tin để liên kết phiên tải với tài liệu và tài khoản sở hữu. | 12/10/2026 |  | [Workshop luồng PDF]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 3 | **Xác nhận tệp và ghi trạng thái** <br> - Tách bước tải tệp vào S3 khỏi bước gửi xử lý qua API. <br> - Ghi các trường metadata cần theo dõi trong DynamoDB, gồm mã tài liệu, chủ sở hữu, phiên bản S3 và trạng thái xử lý. | 13/10/2026 |  | [Workshop luồng PDF]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 4 | **Xử lý nền qua SQS** <br> - Vẽ luồng chuyển việc từ metadata vào SQS và từ hàng đợi đến worker. <br> - Xác định trạng thái cần hiển thị khi tài liệu đang xử lý, sẵn sàng hoặc gặp lỗi. Ghi chú cách lưu thông điệp lỗi để kiểm tra lại. | 14/10/2026 |  | [Workshop luồng PDF]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 5 | **Gắn đoạn trích với trang PDF** <br> - Xác định dữ liệu cần có cho mỗi dẫn nguồn: mã tài liệu, số trang và đoạn văn dùng để đối chiếu. <br> - Phác thảo thao tác mở nguồn từ câu trả lời và kiểm tra quyền của tài khoản trước khi hiển thị trang. | 15/10/2026 |  | [Workshop luồng PDF]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 6 | **Tiêu chí kiểm tra luồng PDF** <br> - Soạn ca kiểm tra cho một PDF có điều khoản rõ ràng, từ lúc tải lên đến khi mở đúng trang được dẫn. <br> - Thêm ca câu hỏi ngoài nội dung PDF để kiểm tra cách báo thiếu căn cứ. | 16/10/2026 |  | [Workshop luồng PDF]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |

### Ghi chú triển khai Tuần 16:

#### Thứ Hai (12/10/2026)

- Phác thảo cách API tạo phiên tải có chữ ký để trình duyệt gửi PDF trực tiếp vào S3 riêng.
- Xác định thông tin liên kết phiên tải, mã tài liệu và tài khoản sở hữu.

#### Thứ Ba (13/10/2026)

- Phân biệt tệp đã có trên S3 với tài liệu đã được gửi vào luồng xử lý.
- Xác định mã phiên bản và trạng thái trong DynamoDB để theo dõi đúng tệp.

#### Thứ Tư (14/10/2026)

- Phác thảo cách SQS chuyển tác vụ tới worker để phần xử lý chạy nền.
- Mô tả các trạng thái người dùng cần thấy, từ đang xử lý đến sẵn sàng hoặc gặp lỗi.

#### Thứ Năm (15/10/2026)

- Xác định mã tài liệu, số trang và đoạn trích cần đi cùng nguồn tham chiếu.
- Mô tả cách mở đúng trang từ câu trả lời và kiểm tra quyền trước khi hiển thị tài liệu.

#### Thứ Sáu (16/10/2026)

- Soạn ca dùng PDF mẫu có điều khoản rõ ràng để xác định tiêu chí đoạn trích và số trang phải khớp.
- Thêm tình huống thiếu căn cứ để kiểm tra cách trợ lý phản hồi khi nguồn không chứa thông tin cần hỏi.
