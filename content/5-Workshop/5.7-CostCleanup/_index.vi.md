---
title: "Chi phí và dọn dẹp"
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

## Ước tính trước khi thử

Bài chính dùng PDF có lớp chữ và trích nguồn không gọi mô hình. S3, xử lý nền và logs vẫn có mức sử dụng. Ca OCR và AI chỉ nên chạy trong phạm vi đã duyệt vì số trang và token ảnh hưởng tới chi phí. Calculator của bài trình bày ước tính **4,40 USD/tháng** theo kịch bản riêng. [Đọc giả định và so với dự toán Proposal]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}})

Khi làm bài chính, ghi **một PDF một trang** và **hai câu hỏi ở chế độ trích nguồn**. Nếu mở rộng, theo dõi riêng phần nào đã thực sự sử dụng.

| Hạng mục | Ghi trong buổi thử |
| --- | --- |
| Tải và xử lý PDF | Số tệp đã tải, số trang, trạng thái xử lý cuối. |
| OCR | Số trang của ca scan và bằng chứng Textract, nếu có. Ghi **chưa xác minh** khi thiếu dấu vết cần thiết. |
| Hỏi qua AI | Số câu gửi ở chế độ AI. Khi đo chi phí, lấy token từ nhật ký hoặc báo cáo đã được cấp quyền xem. |
| Duy trì môi trường thử | Ghi thời gian chạy và tài nguyên còn lưu sau bài. Đối chiếu phần dự toán theo tháng ở trang chi phí riêng. |

## Dọn dữ liệu của bài

1. Lưu minh chứng khi còn mở được đúng câu trả lời và trang nguồn. Nếu đã đánh giá câu trả lời thử, dùng **Rút đánh giá** trước khi xóa cuộc hỏi đáp. Với bản ghi AI đã lưu, dùng **Xóa cuộc hỏi đáp** khi được phép. Câu trích nguồn của bài chính lưu trong phiên.
2. Trong **Tài liệu của tôi**, kiểm tên PDF và tài khoản sở hữu rồi xóa **tệp mẫu**. Kiểm thư viện đã hết mục tương ứng.
3. Nếu đã gửi yêu cầu hỗ trợ hoặc công bố chính sách thử, xác định đúng dữ liệu theo mã yêu cầu và mã `LAB`. Xử lý theo quyền đã cấp và kiểm lại từ phiên khách trước khi đăng xuất. Bản nháp hỗ trợ chưa gửi có thể bỏ qua.
4. Nếu bài dùng một stack thử riêng, người vận hành lập danh sách tài nguyên thuộc stack trước khi xin duyệt dọn. Đối chiếu các tài nguyên có thể còn lại như phiên bản S3, bảng lưu giữ, log và cảnh báo. Dấu hiệu tệp biến mất trong giao diện là một bước kiểm. Việc xóa phiên bản S3, tài khoản thử và tài nguyên AWS cần xác minh riêng.

## Đối chiếu sau khi dọn

- **Ở giao diện:** tài liệu thử đã biến mất khỏi thư viện của đúng tài khoản; cuộc hỏi thử được xóa nếu đã tạo và được phép; phiên đã đăng xuất.
- **Ở tầng vận hành:** người có quyền đối chiếu trạng thái tác vụ xóa, phiên bản và delete marker S3 trong phạm vi có chủ sở hữu đã xác minh. Chỉ ghi hoàn tất khi các điều kiện đó có bằng chứng.
- **Ở phần chi phí:** ghi phần đã dùng trong buổi thử và phần chỉ là dự toán. Khi cần quy đổi chi phí, ghi rõ số trang OCR, số lượt hỏi và giả định token. [Xem bảng định mức]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}})

[Tiếp theo · Kết quả và minh chứng]({{< relref "/5-Workshop/5.8-Evidence" >}})
