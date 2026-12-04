---
title: "Nhật ký Tuần 9"
menuTitle: "Nhật ký Tuần 9"
date: 2026-08-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu Tuần 9:

- Phân biệt giám sát hệ thống bằng CloudWatch với kiểm toán hoạt động bằng CloudTrail.
- Tìm hiểu cách xem chỉ số, đặt cảnh báo và theo dõi chi phí AWS.

### Công việc triển khai trong tuần:

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Các dữ liệu dùng để giám sát và kiểm toán** <br> - Đọc bố cục bài CloudWatch và ghép từng nội dung với câu hỏi vận hành: metric cho biết mức độ thay đổi, log cho biết chi tiết đã xảy ra, event ghi nhận một hoạt động hoặc thay đổi trạng thái. <br> - Xem cách dashboard gom biểu đồ và alarm vào cùng một trang để theo dõi tình trạng hệ thống. <br> - Lấy ví dụ CPU tăng cao để phân biệt việc giám sát hiệu năng với việc truy vết ai đã thay đổi cấu hình EC2. | 24/08/2026 | 24/08/2026 | [Bài thực hành CloudWatch](https://000008.awsfcaj.com/vi/) |
| 3 | **Đọc và so sánh chỉ số EC2** <br> - Trong **CloudWatch → Metrics → Classic metrics**, chọn **EC2 → Per-Instance Metrics** và khung thời gian một giờ. Xác định namespace và dimension dùng để chọn đúng instance. <br> - Chọn `CPUUtilization` của Instance A và B để so sánh tải. Xem thêm `EBSWriteBytes` của Instance A và đặt chỉ số ghi đĩa lên trục phụ vì đơn vị đo khác CPU. <br> - Đọc ví dụ dashboard thêm biểu đồ bộ nhớ `mem_used_percent` bên cạnh widget cảnh báo. | 25/08/2026 | 25/08/2026 | [Xem chỉ số EC2](https://000008.awsfcaj.com/vi/3-cloud-watch-metric/3.1-view-metrics/) <br> [Tạo dashboard CloudWatch](https://000008.awsfcaj.com/vi/6-cloud-watch-dashboard/) |
| 4 | **Xem log và cấu hình cảnh báo qua email** <br> - Trong **CloudWatch → Logs**, tìm log group của bài lab, mở log stream theo instance ID và xem cách lọc bản ghi bằng từ khóa `ssm`. Đọc bước đặt thời hạn lưu log bảy ngày. <br> - Đối chiếu cấu hình alarm `PythonAppErrorCount`: thống kê **Sum**, chu kỳ một phút và điều kiện lớn hơn năm lỗi. <br> - Xem quy trình xác nhận đăng ký email qua SNS và cách bài lab kiểm tra chuyển trạng thái từ OK sang ALARM khi mô phỏng nhiều dòng lỗi. | 26/08/2026 | 26/08/2026 | [Log group và log stream](https://000008.awsfcaj.com/vi/4-cloud-watch-logs/4.1-logs/) <br> [CloudWatch Alarms và SNS](https://000008.awsfcaj.com/vi/5-cloud-watch-alarm/) |
| 5 | **Tra cứu thao tác quản lý trong CloudTrail** <br> - Mở **Event History** và tìm theo tên sự kiện hoặc tên tài nguyên để khoanh vùng thao tác cần kiểm tra. <br> - Đọc tên API, thời gian và danh tính thực hiện trong bản ghi để xác định ai đã gọi thao tác quản lý. <br> - Đối chiếu ví dụ thao tác tạo hoặc sửa tài nguyên với log ứng dụng đã xem ở CloudWatch. | 27/08/2026 | 27/08/2026 | |
| 6 | **Đặt ngân sách và rà chi phí theo dịch vụ** <br> - Theo dõi luồng **Billing and Cost Management → Budgets → Create budget**. Xem cách chọn **Cost budget**, chu kỳ tháng và ngưỡng gửi thông báo. <br> - Xem cách nhóm chi phí theo **Service** trong Cost Explorer để xác định dịch vụ phát sinh khoản chi cần kiểm tra. <br> - Đọc ví dụ lọc EC2 theo tag để tìm tài nguyên thuộc một dự án hoặc môi trường trước khi rà soát tài nguyên còn dùng. | 28/08/2026 | 28/08/2026 | [Tạo Cost Budget](https://000007.awsfcaj.com/vi/2-cost-budgets/) <br> [Lọc tài nguyên theo tag](https://000027.awsfcaj.com/vi/2-using-tags/2.1-using-tags-console/2.1.3-filter-res-by-tag/) |

### Kết quả Tuần 9:

#### Thứ Hai (24/08/2026)

- Phân biệt metric cho xu hướng, log cho chi tiết và event cho một hoạt động đã xảy ra.
- Dùng câu hỏi về tải CPU để minh họa sự khác nhau giữa giám sát và truy vết thao tác thay đổi.

#### Thứ Ba (25/08/2026)

- Ghép namespace và dimension với đúng EC2 instance khi chọn metric.
- Đọc hai chuỗi CPUUtilization cạnh nhau và kiểm tra đơn vị trước khi đặt chỉ số ghi đĩa lên cùng biểu đồ.

#### Thứ Tư (26/08/2026)

- Xác định log stream phù hợp theo instance và xem thời hạn lưu log.
- Giải thích cách ngưỡng alarm chuyển trạng thái và cách đăng ký SNS nhận thông báo email.

#### Thứ Năm (27/08/2026)

- Dùng Event History để tìm tên sự kiện, thời gian và danh tính đã gọi thao tác.
- Đối chiếu bản ghi CloudTrail với log ứng dụng khi cần biết cấu hình thay đổi từ đâu.

#### Thứ Sáu (28/08/2026)

- Đọc cách đặt ngưỡng AWS Budgets và phân tích chi phí theo dịch vụ trong Cost Explorer.
- Dùng tag làm đầu mối để khoanh tài nguyên cần rà soát theo môi trường hoặc dự án.
