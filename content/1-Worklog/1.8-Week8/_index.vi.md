---
title: "Nhật ký Tuần 8"
menuTitle: "Nhật ký Tuần 8"
date: 2026-08-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu Tuần 8:

- So sánh cách chạy tác vụ theo sự kiện bằng Lambda với cách chạy ứng dụng trên EC2.
- Tìm hiểu cấu hình hàm Lambda, các nguồn sự kiện và cách đọc kết quả kiểm thử.

### Công việc triển khai trong tuần:

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Serverless và EC2** <br> - Đọc sơ đồ bài tối ưu EC2 để xác định vai trò của lịch chạy, Lambda và EC2 trong luồng tự động bật hoặc tắt máy chủ. <br> - Chia ví dụ thành hai trường hợp: máy chủ chỉ dùng trong khung giờ nhất định và máy chủ phải phục vụ 24/7. <br> - Đối chiếu vòng đời của EC2 với lần thực thi Lambda: EC2 giữ trạng thái chạy hoặc dừng, còn hàm thực thi tác vụ khi được gọi. | 17/08/2026 | 17/08/2026 | [Tối ưu chi phí EC2 với Lambda](https://000022.awsfcaj.com/vi/) |
| 4 | **Cấu hình hàm AWS Lambda** <br> - Theo dõi bước tạo hàm dừng EC2 trong Lambda Console: chọn **Author from scratch**, runtime Python và execution role có sẵn. <br> - Đọc `lambda_handler(event, context)` để xác định nơi hàm nhận sự kiện. Xem execution role cấp quyền thao tác với EC2 ở đâu. <br> - Trong ví dụ xử lý ảnh, mở **Configuration → Environment variables** để xác định `WIDTH`, `HEIGHT` và `DES_BUCKET` điều khiển đầu ra thế nào. <br> - Rà các thiết lập bộ nhớ và timeout để biết giới hạn tài nguyên và thời gian thực thi của hàm. | 19/08/2026 | 19/08/2026 | [Hàm Lambda dừng EC2](https://000022.awsfcaj.com/vi/5-createlambdafunction/5.1-createlambdafunction-stop/) <br> [Cấu hình hàm xử lý ảnh](https://000078.awsfcaj.com/vi/2-resize-image-function/2-1-create-lambda-function/) |
| 5 | **Nguồn sự kiện của Lambda** <br> - Đọc cấu hình EventBridge Scheduler để xác định lịch chạy và hàm Lambda được chọn làm **Target**. <br> - Theo dõi bài xử lý ảnh từ lúc ảnh được tải vào S3 bucket nguồn đến lúc Lambda lưu ảnh đã đổi kích thước vào bucket đích. <br> - So sánh hai luồng trên với API Gateway: yêu cầu HTTP gọi hàm và nhận phản hồi xử lý. | 20/08/2026 | 20/08/2026 | [Lịch EventBridge gọi Lambda](https://000022.awsfcaj.com/vi/5-createlambdafunction/5.1-createlambdafunction-stop/) <br> [Xử lý ảnh từ S3](https://000078.awsfcaj.com/vi/2-resize-image-function/) |
| 6 | **Kiểm thử hàm và đọc nhật ký** <br> - Tạo sự kiện mẫu trong tab **Test** của Lambda, lưu sự kiện rồi chạy thử để kiểm tra phản hồi của handler. <br> - Đối chiếu cách bài lab xác minh hai lần chạy `instance-start` và `instance-stop` bằng trạng thái EC2 sau mỗi lần gọi. <br> - Mở CloudWatch Logs để tìm bản ghi của lần gọi và xem thời gian thực thi. Xác định số lần gọi và thời gian chạy là hai yếu tố cần theo dõi khi ước tính chi phí. | 21/08/2026 | 21/08/2026 | [Kiểm tra kết quả chạy Lambda](https://000022.awsfcaj.com/vi/6-testingresults/) |

### Kết quả Tuần 8:

#### Thứ Hai (17/08/2026)

- So sánh một tác vụ chạy theo lịch hoặc sự kiện với dịch vụ cần máy chủ EC2 hoạt động liên tục.
- Đọc ví dụ quản lý lịch bật tắt instance để thấy Lambda có thể chạy phần tự động hóa theo yêu cầu.

#### Thứ Tư (19/08/2026)

- Xác định runtime và handler là nơi mã tiếp nhận sự kiện, còn execution role xác định quyền AWS của hàm.
- Đối chiếu biến môi trường, bộ nhớ và timeout để hiểu cách cấu hình thay đổi hành vi khi chạy.

#### Thứ Năm (20/08/2026)

- Phân biệt thời điểm Lambda được gọi từ sự kiện S3, lịch EventBridge hoặc yêu cầu HTTP qua API Gateway.
- Lần theo ví dụ xử lý ảnh để nhận diện dữ liệu đầu vào và đầu ra của từng bước.

#### Thứ Sáu (21/08/2026)

- Đối chiếu phản hồi từ sự kiện mẫu với trạng thái EC2 trong ví dụ kiểm thử.
- Đọc bản ghi CloudWatch để nhận biết lần gọi, thời gian chạy và điểm cần xem khi hàm báo lỗi.
