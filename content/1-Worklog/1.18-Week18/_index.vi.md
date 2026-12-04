---
title: "Nhật ký Tuần 18"
menuTitle: "Nhật ký Tuần 18"
date: 2026-11-01
weight: 18
chapter: false
pre: " <b> 1.18. </b> "
---

### Mục tiêu Tuần 18:

- Hoàn thiện luồng quản trị từ lưu bản nháp, công bố đến ngừng công bố chính sách.
- Kiểm tra quyền truy cập của tài khoản khách và cách xử lý khi hai lượt chỉnh sửa xung đột.

### Công việc trong tuần:

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 6 | **Danh mục quản trị và trình chỉnh sửa** <br> - Bổ sung danh mục có tìm kiếm theo mã, tiêu đề và danh mục chính sách, kèm phân trang. <br> - Mở một chính sách trong trình chỉnh sửa, lưu thay đổi vào bản nháp và đối chiếu với bản đang công bố. Khách vẫn xem nội dung đã công bố trong lúc quản trị viên chỉnh sửa. <br><br> **Công bố và ngừng công bố chính sách** <br> - Kiểm tra các thao tác công bố, ngừng công bố, công bố lại và hủy bản nháp. <br> - Xác nhận thao tác lưu nháp giữ nguồn ở chế độ quản trị. Sau khi công bố, chính sách có thể xuất hiện trong tra cứu. Sau khi ngừng công bố, chính sách được loại khỏi nguồn trả lời. <br><br> **Kiểm tra quyền và xung đột khi lưu** <br> - Đối chiếu ca truy cập bằng tài khoản khách để xác nhận bản nháp không xuất hiện trong danh sách, trang chi tiết hoặc kết quả tra cứu. <br> - Kiểm thử tình huống hai lượt chỉnh sửa cùng một chính sách. Hệ thống từ chối lượt lưu dùng phiên bản cũ để giữ thay đổi đã lưu. <br> - Ghi nhận 16 ca HTTP đạt trên AWS. Luồng chỉnh sửa, xem trước và công bố trên trình duyệt được kiểm tra riêng trên máy với dữ liệu thử. | 30/10/2026 | 30/10/2026 | [Báo cáo kiểm tra luồng quản trị](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/admin-verification.md) |
| 7 | **FCAJ Community Day** <br> - Tham dự trực tiếp tại Bitexco Financial Tower và theo dõi các phiên AWS Lambda Web Functions, Amazon SQS và chia sẻ kinh nghiệm thực tập. <br> - Liên hệ vai trò của Lambda trong xử lý yêu cầu web với cách SQS đưa công việc sang xử lý nền. | 31/10/2026 | 31/10/2026 | [Bài thu hoạch và ảnh sự kiện]({{< relref "/4-EventParticipated/4.5-Event5" >}}) |

### Kết quả Tuần 18:

#### Thứ Sáu (30/10/2026)

- Đối chiếu bản nháp với bản đang công bố qua trình chỉnh sửa. Khách tiếp tục xem bản công bố trong lúc quản trị viên chuẩn bị nội dung mới.
- Kiểm tra các chuyển đổi công bố, ngừng công bố và công bố lại, đồng thời xác nhận nguồn ngừng công bố bị loại khỏi tra cứu.
- Ghi nhận 16 ca HTTP đạt trên AWS, gồm ca chặn khách đọc bản nháp và ngăn bản chỉnh sửa cũ ghi đè. Kiểm tra giao diện dùng dữ liệu thử trên máy.

#### Thứ Bảy (31/10/2026)

- Tham dự FCAJ Community Day và theo dõi nội dung về Lambda Web Functions, SQS và kinh nghiệm làm dự án thực tập.
- Liên hệ Lambda xử lý yêu cầu web với hàng đợi giữ công việc để xử lý nền.
