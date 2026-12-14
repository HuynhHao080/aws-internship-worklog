---
title: "Tự đánh giá"
date: 2024-01-01
lastmod: 2026-12-13
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Tôi áp dụng những gì đã học trong kỳ thực tập **First Cloud AI Journey (FCAJ)** từ **01/07 đến 31/12/2026** vào **PolicyOS AI**, ứng dụng tra cứu chính sách cho shop phụ kiện. Đây là dự án cá nhân tôi thực hiện từ khâu đề xuất kiến trúc đến phát triển, kiểm thử và viết hướng dẫn thực hành Việt–Anh. [Đề xuất dự án]({{< relref "/2-Proposal" >}}) · [Workshop PolicyOS AI]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

Ở phần xử lý tài liệu, tôi dùng Cognito cho đăng nhập, S3 để lưu PDF và SQS để chuyển tác vụ cho Lambda xử lý nền. Khi kiểm một ca tải tệp, tôi xem lần lượt hệ thống đã nhận đúng phiên bản chưa, tài liệu đã sẵn sàng chưa và người dùng có quyền mở lại trang nguồn hay không. Qua đó, tôi hiểu một chức năng cần được kiểm ở cả giao diện lẫn các bước xử lý phía sau.

Bài học đáng nhớ nhất đến từ một câu hỏi về thời hạn. Tôi đọc lại PDF và thấy tài liệu không có điều khoản mà đáp án dự kiến đang giả định, nên ghi nhận phản hồi thiếu căn cứ là phù hợp. Sau đó, tôi dùng ca riêng có điều khoản **30 ngày ở trang 1** để kiểm kết quả và dẫn nguồn. Khi bàn giao, tôi ghi riêng **63/63 đạt ở môi trường nghiệm thu SS1** và **60/63 khi đối chiếu nghiêm ngặt bản công khai R7-RC2**. [Kết quả và minh chứng]({{< relref "/5-Workshop/5.8-Evidence" >}})

Tôi tự đánh giá theo 12 tiêu chí dưới đây. Hai mục tôi tự chấm **Khá** là ghi kết quả ngay sau khi thử và trình bày ngắn gọn. Trong [kịch bản demo]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}}), tôi chuẩn bị sẵn tài liệu và điểm cần dừng để người xem tự đọc điều khoản.

<div role="region" tabindex="0" aria-label="Bảng tự đánh giá, có thể cuộn ngang" style="overflow-x: auto;">
<div style="min-width: 36rem;">

| STT | Tiêu chí | Nhận xét | Tốt | Khá | Trung bình |
| --- | --- | --- | :---: | :---: | :---: |
| 1 | **Kiến thức chuyên môn** | Áp dụng Cognito, S3, SQS và Lambda vào luồng đăng nhập và xử lý PDF. Tôi còn cần luyện theo dõi hệ thống khi nhiều tài liệu vào hàng đợi cùng lúc. | ✅ | ☐ | ☐ |
| 2 | **Khả năng tự học và nghiên cứu** | Tìm hiểu khi nào PDF cần dùng Textract rồi đọc lại ảnh gốc từng trang để đối chiếu văn bản nhận dạng. | ✅ | ☐ | ☐ |
| 3 | **Tính chủ động trong công việc** | Tự thêm câu hỏi về phí giao hàng qua đêm để kiểm phản hồi của ứng dụng khi PDF bảo hành thiếu điều khoản liên quan. | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Theo dõi dự án đến khâu bàn giao và ghi rõ những gì đã xác minh, những gì còn giới hạn ở từng bản triển khai. | ✅ | ☐ | ☐ |
| 5 | **Kỷ luật và tuân thủ quy định** | Duy trì nhật ký tuần và ghi môi trường trong minh chứng. Tôi cần ghi thời điểm và kết quả ngay sau mỗi lượt thử. | ☐ | ✅ | ☐ |
| 6 | **Tinh thần cầu tiến** | Rà lại phần hướng dẫn và bổ sung ảnh ở những bước khó hình dung, như xác nhận chia sẻ nội dung hỗ trợ và xem chính sách sau khi công bố. | ✅ | ☐ | ☐ |
| 7 | **Kỹ năng giao tiếp** | Viết hướng dẫn để người đọc làm lại bài PDF được. Khi demo, tôi cần nói ngắn hơn và đưa người xem vào tình huống cụ thể sớm hơn. | ☐ | ✅ | ☐ |
| 8 | **Làm việc nhóm** | Cùng HCM15 Tyrex kiểm lại dữ kiện trong Prove It. Tôi rút kinh nghiệm nên chốt sớm ai phụ trách kiểm từng phần để còn thời gian rà kết luận. | ✅ | ☐ | ☐ |
| 9 | **Thái độ và tác phong** | Dùng dữ liệu mẫu khi thử, giới hạn quyền xem tài liệu và che thông tin nhạy cảm trên ảnh dùng trong báo cáo. | ✅ | ☐ | ☐ |
| 10 | **Năng lực giải quyết vấn đề** | Khi một ca không đạt, tôi đọc lại nguồn rồi kiểm từng bước từ văn bản trích xuất đến câu trả lời và trang dẫn. | ✅ | ☐ | ☐ |
| 11 | **Đóng góp cho Workshop** | Hoàn thiện PDF mẫu, câu hỏi, ảnh thao tác, video demo và phần dọn dữ liệu trong hai bản Việt–Anh. | ✅ | ☐ | ☐ |
| 12 | **Đánh giá chung** | Đã đưa kiến thức AWS vào một dự án cá nhân có thể thực hành lại. Tôi còn muốn làm tốt hơn phần theo dõi vận hành và trình bày kết quả. | ✅ | ☐ | ☐ |

</div>
</div>

## Điểm cần cải thiện

- **Ghi kết quả thử ngay.** Lưu tên tệp, phiên bản, thời điểm và kết quả trong cùng một mục nhật ký để dễ đối chiếu giữa các lần chạy.
- **Tìm nguyên nhân khi xử lý nền chậm.** Luyện đọc tuổi thông điệp trong SQS, số lỗi Lambda và log của cùng tác vụ để biết tài liệu đang chờ hay Worker gặp lỗi trong lúc xử lý.
- **Chuẩn bị đáp án kiểm thử từ nguồn.** Với mỗi câu hỏi, đánh dấu trước trang và điều khoản cần đối chiếu. Tập trung thêm vào các ca có từ phủ định, ngày làm việc hoặc hai chính sách quy định khác nhau.
- **Trình bày ngắn hơn.** Mở đầu bằng một thao tác của khách, chỉ kết quả quan sát được rồi giải thích đúng phần kiến trúc liên quan.

[Nhật ký công việc]({{< relref "/1-Worklog" >}}) · [Chia sẻ và góp ý]({{< relref "/7-Feedback" >}})
