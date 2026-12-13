---
title: "Nhật ký Tuần 9"
menuTitle: "Nhật ký Tuần 9"
date: 2026-08-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-9}

- Phân biệt giám sát hệ thống bằng CloudWatch với kiểm toán hoạt động bằng CloudTrail.
- Tìm hiểu cách xem chỉ số, đặt cảnh báo và theo dõi chi phí AWS.

## Công việc trong tuần {#công-việc-triển-khai-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Các dữ liệu dùng để giám sát và kiểm toán** <br> - Đọc bố cục bài CloudWatch và ghép từng nội dung với câu hỏi vận hành: metric cho biết mức độ thay đổi, log cho biết chi tiết đã xảy ra, event ghi nhận một hoạt động hoặc thay đổi trạng thái. <br> - Xem cách dashboard gom biểu đồ và alarm vào cùng một trang để theo dõi tình trạng hệ thống. <br> - Lấy ví dụ CPU tăng cao để phân biệt việc giám sát hiệu năng với việc truy vết ai đã thay đổi cấu hình EC2. | [24/08/2026](#thứ-hai-24082026) | 24/08/2026 | [Bài thực hành CloudWatch](https://000008.awsfcaj.com/vi/) |
| 3 | **Đọc và so sánh chỉ số EC2** <br> - Trong **CloudWatch → Metrics → Classic metrics**, chọn **EC2 → Per-Instance Metrics** và khung thời gian một giờ. Xác định namespace và dimension dùng để chọn đúng instance. <br> - Chọn `CPUUtilization` của Instance A và B để so sánh tải. Xem thêm `EBSWriteBytes` của Instance A và đặt chỉ số ghi đĩa lên trục phụ vì đơn vị đo khác CPU. <br> - Đọc ví dụ dashboard thêm biểu đồ bộ nhớ `mem_used_percent` bên cạnh widget cảnh báo. | [25/08/2026](#thứ-ba-25082026) | 25/08/2026 | [Xem chỉ số EC2](https://000008.awsfcaj.com/vi/3-cloud-watch-metric/3.1-view-metrics/) <br> [Tạo dashboard CloudWatch](https://000008.awsfcaj.com/vi/6-cloud-watch-dashboard/) |
| 4 | **Xem log và cấu hình cảnh báo qua email** <br> - Trong **CloudWatch → Logs**, tìm log group của bài lab, mở log stream theo instance ID và xem cách lọc bản ghi bằng từ khóa `ssm`. Đọc bước đặt thời hạn lưu log bảy ngày. <br> - Đối chiếu cấu hình alarm `PythonAppErrorCount`: thống kê **Sum**, chu kỳ một phút và điều kiện lớn hơn năm lỗi. <br> - Xem quy trình xác nhận đăng ký email qua SNS và cách bài lab kiểm tra chuyển trạng thái từ OK sang ALARM khi mô phỏng nhiều dòng lỗi. | [26/08/2026](#thứ-tư-26082026) | 26/08/2026 | [Log group và log stream](https://000008.awsfcaj.com/vi/4-cloud-watch-logs/4.1-logs/) <br> [CloudWatch Alarms và SNS](https://000008.awsfcaj.com/vi/5-cloud-watch-alarm/) |
| 5 | **Tra cứu thao tác quản lý trong CloudTrail** <br> - Mở **Event History** và tìm theo tên sự kiện hoặc tên tài nguyên để khoanh vùng thao tác cần kiểm tra. <br> - Đọc tên API, thời gian và danh tính thực hiện trong bản ghi để xác định ai đã gọi thao tác quản lý. <br> - Đối chiếu ví dụ thao tác tạo hoặc sửa tài nguyên với log ứng dụng đã xem ở CloudWatch. | [27/08/2026](#thứ-năm-27082026) | 27/08/2026 | [Hướng dẫn tra CloudTrail Event History](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| 6 | **Đặt ngân sách và rà chi phí theo dịch vụ** <br> - Theo dõi luồng **Billing and Cost Management → Budgets → Create budget**. Xem cách chọn **Cost budget**, chu kỳ tháng và ngưỡng gửi thông báo. <br> - Xem cách nhóm chi phí theo **Service** trong Cost Explorer để xác định dịch vụ phát sinh khoản chi cần kiểm tra. <br> - Đọc ví dụ lọc EC2 theo tag để tìm tài nguyên thuộc một dự án hoặc môi trường trước khi rà soát tài nguyên còn dùng. | [28/08/2026](#thứ-sáu-28082026) | 28/08/2026 | [Tạo Cost Budget](https://000007.awsfcaj.com/vi/2-cost-budgets/) <br> [Lọc tài nguyên theo tag](https://000027.awsfcaj.com/vi/2-using-tags/2.1-using-tags-console/2.1.3-filter-res-by-tag/) |

## Kết quả trong tuần {#kết-quả-tuần-9}

- Phân biệt lúc cần dùng metric hoặc log CloudWatch và lúc cần tra thao tác quản lý trong CloudTrail Event History.
- Ghi riêng cảnh báo chi phí để đọc đúng loại thông tin khi rà vận hành.

**Đọc thêm** · [CloudTrail Event History](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)

### Ghi chép theo ngày

#### Thứ Hai (24/08/2026)

Tôi dùng ví dụ CPU tăng để tách phần theo dõi tải khỏi việc truy vết cấu hình. Metric cho tôi thấy xu hướng, log cho chi tiết, còn sự kiện cho biết một thao tác đã xảy ra.

Biểu đồ CPU giúp tôi khoanh khoảng giờ cần xem kỹ. Nếu muốn biết có thao tác quản lý EC2 gần lúc đó, tôi mở Event History và đối chiếu đúng instance trước khi nhận xét.

#### Thứ Ba (25/08/2026)

Tôi chọn namespace và dimension theo đúng instance rồi mới đọc hai chuỗi CPU. Tôi xem lại đơn vị trước khi đặt chỉ số ghi đĩa cạnh biểu đồ CPU.

CPU và lượng dữ liệu ghi đĩa dùng đơn vị khác nhau. Tôi xem trục của từng đường trên biểu đồ rồi mới nhận xét chúng tăng vào lúc nào.

#### Thứ Tư (26/08/2026)

Tôi lần từ log group tới stream của instance và xem thời hạn lưu log. Ở phần cảnh báo, tôi đọc ngưỡng alarm cùng bước xác nhận đăng ký email qua SNS.

Ví dụ PythonAppErrorCount dùng Sum, chu kỳ một phút và điều kiện lớn hơn năm lỗi. Tôi ghi phần cấu hình alarm riêng với bước xác nhận email nhận thông báo qua SNS.

#### Thứ Năm (27/08/2026)

Tôi xem Event History theo tên thao tác, thời điểm và danh tính thực hiện. Khi cần biết cấu hình đã đổi từ đâu, tôi đặt bản ghi đó cạnh log ứng dụng để so mốc.

Nếu giờ CloudTrail và giờ log gần nhau, tôi có thêm chỗ để rà. Tôi còn đối chiếu tên thao tác và tài nguyên để xem chúng có nói tới cùng một thay đổi không.

#### Thứ Sáu (28/08/2026)

Tôi xem cách đặt ngưỡng AWS Budgets và nhóm chi phí theo dịch vụ trong Cost Explorer. Tag giúp tôi khoanh tài nguyên thuộc phần mình cần rà.

Tôi dùng chi phí theo dịch vụ để khoanh phần cần kiểm, rồi qua tag để tìm nhóm tài nguyên. Cấu hình AWS Budgets cho tôi biết ngưỡng nào sẽ gửi thông báo.

### Ghi chú thực hành

#### Chọn nguồn quan sát khi xảy ra sự cố {#khi-có-vấn-đề-em-mở-chỗ-nào-trước}

- **Muốn biết tải đổi lúc nào.** Tôi xem metric đúng tài nguyên và khung giờ.
- **Muốn biết ứng dụng báo gì.** Tôi mở log stream tương ứng, rồi tìm các dòng gần thời điểm lỗi.
- **Muốn biết ai đã đổi cấu hình.** Tôi dùng CloudTrail Event History để tìm thao tác quản lý.
- **Muốn biết khoản chi đến từ đâu.** Tôi xem chi phí theo dịch vụ rồi dùng tag để khoanh tài nguyên liên quan.

#### Ví dụ tra thay đổi gần thời điểm CPU tăng {#ví-dụ-ôn-tập--rà-một-thay-đổi-xảy-ra-gần-lúc-cpu-tăng}

Tôi lấy tình huống giả định CPU tăng trên một instance. Trước tiên tôi chọn đúng instance và khoanh khung giờ trên metric. Tôi mở log ứng dụng ở mốc đó để xem ứng dụng có báo gì. Nếu muốn biết có ai vừa đổi cấu hình, tôi sẽ xem tên thao tác và tài nguyên trong CloudTrail Event History.

Tôi ghi dữ kiện từ ba nơi thành ba dòng. Nếu thời gian gần nhau, tôi có thêm đầu mối để kiểm tra sự liên quan. Khi xem đường cảnh báo email trong bài, tôi xem ngưỡng alarm và hành động SNS, rồi đối chiếu phần đăng ký. Mỗi nơi trả lời một câu hỏi riêng nên tôi ghi cả nguồn cạnh quan sát.

{{< worklog-navigation >}}
