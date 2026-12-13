---
title: "Giám sát và xử lý sự cố"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Bắt đầu từ dấu hiệu trên giao diện

| Dấu hiệu | Nơi kiểm tiếp |
| --- | --- |
| PDF chưa xuất hiện hoặc chờ gửi xử lý | Kiểm thao tác xác nhận nộp, tên PDF, trạng thái và thời điểm tải. |
| PDF chờ xử lý lâu | Đối chiếu log Dispatcher và Worker với độ tuổi thông điệp trong SQS. Kiểm Document DLQ và lịch EventBridge Recovery của môi trường thử. |
| Có câu trả lời nhưng mở sai nguồn | Ghi tên PDF, trang, đoạn trích và chế độ hỏi. Đối chiếu văn bản đã trích trước khi đổi phạm vi tra cứu. |
| Bản ghi không mở được với tài khoản khác | Kiểm tài khoản thử, quyền và mã yêu cầu. Che JWT, URL có chữ ký và thông tin riêng khi lưu bằng chứng. |

## Kiểm chỉ số theo từng câu hỏi

| Câu hỏi khi có lỗi | Dấu hiệu để đối chiếu |
| --- | --- |
| Hàng đợi đang tích việc hay một lần xử lý bị lỗi? | Xem `ApproximateAgeOfOldestMessage` của Document Queue cùng `Errors` và `Throttles` của Lambda. Template SS1 đặt ngưỡng cảnh báo tuổi hàng đợi lớn hơn 600 giây. |
| Thông điệp đã sang hàng đợi lỗi chưa? | Kiểm `ApproximateNumberOfMessagesVisible` trên đúng DLQ. SS1 có Document DLQ cho luồng xử lý và Dispatch DLQ cho lỗi chuyển tác vụ. |
| Worker đang nhận việc theo cấu hình nào? | Trong **Lambda → Configuration → Triggers**, đối chiếu tên hàng đợi, trạng thái, batch size và `Report batch item failures`. [Ảnh trigger Worker](/aws-internship-worklog/images/policy-assistant/ss1-console/a3-worker-trigger-details.jpg) |
| Có lịch phục hồi hay không? | Đối chiếu lịch EventBridge của Recovery và biên nhận lần chạy tương ứng. Template SS1 đặt lịch mỗi phút. Một ảnh hiển thị cấu hình lịch chỉ xác nhận cấu hình. |

Khi bàn giao một lỗi, ghi cùng khoảng thời gian, trạng thái PDF và dấu hiệu xuất hiện trong đúng tầng xử lý. Dữ liệu theo dõi của một lần chạy không thay thế kết quả kiểm tra khác môi trường. [AWS Lambda · Xử lý lỗi sự kiện SQS](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)

## Theo dấu một lần nộp PDF

1. Trên giao diện, kiểm PDF đã được **nộp để xử lý** và ghi trạng thái đang thấy. Nếu còn chờ nộp, quay lại bước xác nhận ở mục [Tải PDF]({{< relref "/5-Workshop/5.5-Exercises/UploadPdf" >}}).
2. Nếu đã nộp nhưng chưa sẵn sàng, lấy khung giờ của lần nộp làm mốc. Người có quyền vận hành đối chiếu trạng thái tài liệu trong DynamoDB, dấu vết Dispatcher đưa việc vào hàng đợi và lần Worker nhận tác vụ. Dùng mã tài liệu hoặc mã yêu cầu khi hồ sơ có ghi. Thay mã bằng bí danh nhất quán trong bản công khai.
3. Nếu có lỗi trước khi Worker nhận việc, kiểm tuyến DynamoDB Streams → Dispatcher và Dispatch DLQ. Nếu Worker đã nhận rồi lỗi hoặc hết thời gian, xem log Worker, lần nhận của thông điệp và Document DLQ. Chỉ số SQS là số gần đúng của cả hàng đợi. Ví dụ, `Visible = 0` nhưng `NotVisible > 0` cho thấy vẫn có thông điệp đang được xử lý hoặc còn trong thời gian ẩn sau khi nhận. Đối chiếu thêm trạng thái của đúng PDF trước khi kết luận. [Các chỉ số SQS trong CloudWatch](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
4. Nếu tác vụ bị kẹt và cần kiểm Recovery, đối chiếu cấu hình lịch EventBridge, lần Lambda Recovery thực sự chạy và trạng thái của đúng tác vụ sau lần chạy. Nếu chưa có đủ dấu vết, ghi rõ mốc còn thiếu trước khi quyết định xử lý lại. Giữ nguyên PDF mẫu và tránh bấm nộp thêm để thử lỗi.

## Tự kiểm bằng hồ sơ đã lưu

Dùng hai ảnh bên dưới và [ma trận SS1](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv) để trả lời ba câu. Có thể làm bài này trực tiếp trên Workshop.

1. **Worker lỗi thì kiểm hàng đợi nào?** Trong ảnh SQS, đọc hàng đợi nguồn, hàng đợi đích và ngưỡng nhận. Mở mục 31 trong ma trận để kiểm hành vi redrive thực tế sau Worker timeout.
2. **Cảnh báo đã làm gì?** Trong ảnh CloudWatch, tìm lần chuyển `OK → ALARM` và hành động SNS tương ứng. Dùng mục 27 để đối chiếu xác nhận thư đến hộp thư.
3. **Recovery đã xử lý đúng tác vụ chưa?** Đọc mục 45 để đối chiếu lượt chạy theo lịch, rồi đọc mục 32 để xem trạng thái của tác vụ đã phục hồi. Chỉ số tổng hoặc một ảnh cấu hình có thể giúp chọn nơi kiểm tiếp.

## Đọc hai minh chứng vận hành

![Cấu hình chuyển Document Queue sang DLQ](/aws-internship-worklog/images/policy-assistant/ss1-console/a4-sqs-redrive.jpg)

Ảnh SQS trên **SS1** cho thấy Document Queue chuyển về Document DLQ sau ngưỡng **3 lần nhận**. Hồ sơ chạy thực tế xác minh riêng hành vi này sau Worker timeout.

![Lịch sử cảnh báo CloudWatch trên SS1](/aws-internship-worklog/images/policy-assistant/ss1-console/a8-cloudwatch-alarm-history.jpg)

CloudWatch ghi chuyển `OK → ALARM` và chạy hành động SNS lúc **19:10:40 UTC, 10/12/2026**. Xác nhận nhận email của chủ hộp thư là bằng chứng bổ sung trong nghiệm thu. [Ma trận, mục 27 và 31](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv)

[Tiếp theo · Chi phí và dọn dẹp]({{< relref "/5-Workshop/5.7-CostCleanup" >}})
