---
title: "Nhật ký Tuần 17"
menuTitle: "Nhật ký Tuần 17"
date: 2026-10-25
weight: 17
chapter: false
pre: " <b> 1.17. </b> "
---

### Mục tiêu Tuần 17:

- Đối chiếu kết quả phân quyền PDF, API và kiểm thử trình duyệt trên các môi trường tương ứng.
- Ghi nhận nội dung và phạm vi nghiệm thu câu hỏi AI có dẫn nguồn trên AWS TEST.

### Công việc trong tuần:

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 4 | **Kiểm tra quyền sở hữu và phiên bản PDF trên máy** <br> - Đối chiếu quyền truy cập theo tài khoản sở hữu PDF. <br> - Kiểm thử tải xuống để xác nhận ứng dụng trả đúng phiên bản tệp S3 đã lưu cho tài liệu. | 21/10/2026 | 21/10/2026 | [Hồ sơ kiểm thử]({{< relref "/8-PolicyAssistant" >}}) |
| 6 | **Kiểm thử API/SDK và giao diện** <br> - Ghi nhận 19 ca đạt trong đợt B4 API/SDK. <br> - Đối chiếu riêng kết quả trình duyệt: B5 ban đầu thất bại. Đợt kiểm tra lại B5-R7 ghi nhận 10 ca đạt. | 23/10/2026 | 23/10/2026 | [Hồ sơ kiểm thử]({{< relref "/8-PolicyAssistant" >}}) |
| 7 | **Chuẩn bị hạ tầng AI Pilot** <br> - Triển khai hạ tầng AI Pilot trên AWS TEST trong khi chức năng AI vẫn tắt. <br> - Kiểm tra trạng thái triển khai để làm cơ sở cho bước nghiệm thu riêng ngày 25/10. | 24/10/2026 | 24/10/2026 | [Biên bản AI Pilot]({{< relref "/1-Worklog/1.26-PolicyAssistantPilot" >}}) |
| CN | **Nghiệm thu câu hỏi AI có dẫn nguồn** <br> - Đối chiếu câu trả lời của câu hỏi mẫu về hoàn tiền với chính sách POL-001. Câu trả lời nêu đúng thời hạn 30 ngày và dẫn về chính sách tương ứng. <br> - Kết quả áp dụng cho tài khoản kiểm thử được cấp quyền và câu hỏi mẫu đã ghi trong biên bản. | 25/10/2026 | 25/10/2026 | [Biên bản AI Pilot]({{< relref "/1-Worklog/1.26-PolicyAssistantPilot" >}}) |

### Kết quả Tuần 17:

#### Thứ Tư (21/10/2026)

- Đối chiếu quyền PDF theo tài khoản chủ sở hữu trong các ca chạy trên máy.
- Kiểm tra kết quả tải xuống để xác nhận đó là đúng phiên bản S3 đã lưu cho tài liệu.

#### Thứ Sáu (23/10/2026)

- Ghi nhận 19 ca API/SDK đạt trong đợt B4.
- Giữ kết quả B5 ban đầu thất bại và 10 ca đạt của đợt B5-R7 để người đọc theo dõi đúng từng đợt.

#### Thứ Bảy (24/10/2026)

- Đối chiếu việc tạo hạ tầng AI Pilot trên AWS TEST với trạng thái tính năng trong hồ sơ triển khai.
- Xác định ngày 24/10 là mốc chuẩn bị hạ tầng với AI tắt trước bước nghiệm thu câu hỏi mẫu.

#### Chủ nhật (25/10/2026)

- Đối chiếu câu trả lời mẫu về hoàn tiền với điều khoản 30 ngày và nguồn POL-001.
- Ghi phạm vi nghiệm thu theo tài khoản kiểm thử được cấp quyền và câu hỏi đã lưu trong biên bản.
