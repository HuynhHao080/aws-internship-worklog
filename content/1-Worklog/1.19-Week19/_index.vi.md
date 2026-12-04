---
title: "Nhật ký Tuần 19"
menuTitle: "Nhật ký Tuần 19"
date: 2026-11-08
weight: 19
chapter: false
pre: " <b> 1.19. </b> "
---

### Mục tiêu Tuần 19:

- Đối chiếu bản phát hành PolicyOS AI với kết quả CI và các tệp đã kiểm tra trên AWS.
- Kiểm tra chính sách nào được dùng làm nguồn tra cứu theo ngày hiệu lực và trạng thái công bố.

### Công việc trong tuần:

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 5 | **Phát hành và đối chiếu bản triển khai** <br> - Kiểm tra kết quả CI và xác nhận CloudFront đã làm mới bộ nhớ đệm sau khi cập nhật giao diện. <br> - Đối chiếu dấu kiểm tra của các tệp frontend và gói Lambda với bản đã kiểm tra. Hồ sơ mở rộng ngày 05/11 ghi nhận 37 tệp frontend và 6 gói Lambda khớp. <br><br> **Kiểm tra hiệu lực và cách ly bản nháp** <br> - Đối chiếu ngày bắt đầu và kết thúc theo giờ Việt Nam (UTC+7). Nguồn chưa đến ngày áp dụng, đã hết hạn hoặc có ngày không hợp lệ bị loại khỏi tra cứu. <br> - Kiểm tra việc lưu bản nháp không đổi bản đã công bố. Trước khi lưu câu trả lời, hệ thống kiểm tra lại nguồn được dẫn để phát hiện thay đổi. | 05/11/2026 | 05/11/2026 | [Hồ sơ phát hành và bàn giao]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) <br> [Kiểm tra hiệu lực chính sách]({{< relref "/5-Workshop/5.7-PolicyAssistant/PolicyValidity" >}}) |

### Kết quả Tuần 19:

#### Thứ Năm (05/11/2026)

- Đối chiếu kết quả CI, trạng thái làm mới CloudFront và hồ sơ 37 tệp frontend cùng 6 gói Lambda của bản mở rộng.
- Kiểm tra ngày hiệu lực theo UTC+7 và xác nhận bản nháp riêng không đổi nguồn công bố mà khách đang tra cứu.
- Hồ sơ ghi 16 ca API trên AWS đạt, tập trung vào quyền, tra cứu và lưu bản nháp.
