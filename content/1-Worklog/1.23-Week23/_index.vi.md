---
title: "Nhật ký Tuần 23"
menuTitle: "Nhật ký Tuần 23"
date: 2026-11-29
weight: 23
chapter: false
pre: " <b> 1.23. </b> "
---

### Mục tiêu Tuần 23:

- Rà luồng hỏi đáp và chuẩn bị giải thích các giả định chi phí của PolicyOS AI.

### Lịch chốt hồ sơ:

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| CN | **Đối chiếu hồ sơ kiểm thử** <br> - Rà ca đăng nhập, tải PDF và mở nguồn. Ghi môi trường, kết quả đã có và các mục cần xác minh. <br><br> **Đối chiếu điều khoản và trang nguồn** <br> - Dùng PDF mẫu ở chế độ trích nguồn để so sánh điều khoản, số trang và câu được đánh dấu. <br> - Thêm câu hỏi nằm ngoài phạm vi tài liệu để kiểm tra cách báo thiếu căn cứ. <br><br> **Rà tình huống lỗi và phân quyền** <br> - Đối chiếu cách xử lý khi PDF chờ xử lý quá lâu, phiên đăng nhập hết hạn hoặc tài khoản thiếu quyền. <br> - Ghi trạng thái người dùng nhìn thấy và bước xử lý tương ứng. <br><br> **Kiểm tra đầu vào dự toán** <br> - Đối chiếu kịch bản tải, số trang cần OCR và lượng token đầu vào, đầu ra. <br> - Ghi rõ giả định cần nêu khi trình bày và cách theo dõi chi phí theo mức sử dụng. <br><br> **Tổng hợp ghi chú bàn giao** <br> - Liên kết ca đã có kết quả với hồ sơ tương ứng. Ghi các ca còn mở cùng điều kiện để chạy và kết quả cần quan sát. | 29/11/2026 |  | [Workshop cuối kỳ]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) <br> [Dự toán chi phí]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}}) <br> [Hồ sơ nộp]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) |

### Ghi chú triển khai Tuần 23:

#### Chủ nhật (29/11/2026)

- Rà ca đăng nhập, tải PDF và mở nguồn. Ghi rõ kết quả có bằng chứng và hạng mục cần xác minh thêm.
- Đối chiếu ca trích nguồn bằng PDF mẫu, cùng các tình huống hết phiên, thiếu quyền và tệp chờ xử lý lâu.
- Rà lại giả định về tải, trang OCR và lượng token, rồi liên kết các bằng chứng vào ghi chú bàn giao.
