---
title: "Nhật ký Tuần 11"
menuTitle: "Nhật ký Tuần 11"
date: 2026-09-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu Tuần 11:

- Đọc yêu cầu HTTP và lần theo cách API Gateway chuyển yêu cầu tới Lambda.
- Tìm hiểu cách cấu hình truy cập API và định tuyến sự kiện với EventBridge.

### Công việc triển khai trong tuần:

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Đọc yêu cầu và phản hồi HTTP** <br> - Mở ví dụ Postman của Book Store và xác định phương thức, đường dẫn `/books` và phần stage trong URL. <br> - So sánh `GET /books`, `POST /books` có nội dung JSON và `DELETE /books/{id}` truyền mã sách trên URL. <br> - Khi đọc phản hồi, phân biệt mã trạng thái HTTP, header và dữ liệu trả về. | 07/09/2026 | 07/09/2026 | [Kiểm tra API với Postman](https://000079.awsfcaj.com/vi/5-test-api-by-postman/) |
| 3 | **Cấu hình API Gateway và tích hợp Lambda** <br> - Theo dõi cách bài lab thêm `GET` và `POST` vào resource `/books`, rồi tạo resource con `/{id}` cho `DELETE`. <br> - Đối chiếu từng method với hàm Lambda đọc, ghi hoặc xoá dữ liệu. Phân biệt resource và method của REST API với khái niệm route trong HTTP API. <br> - Xem cách **Deploy API** vào stage `staging` và lấy **Invoke URL** tương ứng để kiểm thử. | 08/09/2026 | 08/09/2026 | [Tạo các method](https://000079.awsfcaj.com/vi/4-config-api-gw/4-1-create-methods/) <br> [CORS và triển khai stage](https://000079.awsfcaj.com/vi/4-config-api-gw/4-2-setting-and-cors/) |
| 5 | **Kiểm soát truy cập, CORS và lỗi API** <br> - Đọc bước **Enable CORS** trên `/books` và `/{id}`. Kiểm tra origin, phương thức và header mà trình duyệt được phép dùng. <br> - Phân biệt IAM authorization với API key dùng để nhận diện mức sử dụng và throttling dùng để giới hạn tốc độ gọi. <br> - Xác định chỗ cần kiểm tra dữ liệu đầu vào và cách dùng log CloudWatch để lần theo yêu cầu lỗi. | 10/09/2026 | 10/09/2026 | [Cấu hình CORS](https://000079.awsfcaj.com/vi/4-config-api-gw/4-2-setting-and-cors/) |
| 6 | **Định tuyến sự kiện với EventBridge** <br> - Vẽ luồng event bus nhận sự kiện, rule đối chiếu mẫu và target xử lý sự kiện khớp điều kiện. <br> - Đối chiếu với bài EC2: EventBridge Scheduler đặt giờ và gọi hàm Lambda dừng instance. <br> - So sánh định tuyến theo điều kiện với SNS phân phối đến các subscription và SQS giữ thông điệp để consumer xử lý. | 11/09/2026 | 11/09/2026 | [Lịch EventBridge gọi Lambda](https://000022.awsfcaj.com/vi/5-createlambdafunction/5.1-createlambdafunction-stop/) |
| 7 | **CloudThinker × FCAJ Prove It, Day 02: INVESTIGATE · From Signal to Root Cause** <br> - Tham gia sự kiện cùng Team **HCM15 (Tyrex)** <br> - Điều tra cloud environment được cố ý cấu hình sai và challenge câu trả lời đầu tiên của Agent <br> - Xây dựng competing hypotheses, kiểm chứng claim bằng evidence và truy ngược kết luận về source <br> - Xây dựng Evidence Table và Causal Graph, sau đó tổng hợp kết quả thành **Incident Report** <br> - Thực hành kỹ năng **Agentic Incident Investigator**. Bài nộp của nhóm đạt **93,6/100 điểm** | 12/09/2026 | 12/09/2026 | [Bài thu hoạch sự kiện]({{< relref "/4-EventParticipated/4.1-Event1#day-02--investigate--from-signal-to-root-cause" >}}) <br> [Trang sự kiện trên Luma](https://luma.com/fu5qdqnc) |

### Kết quả Tuần 11:

#### Thứ Hai (07/09/2026)

- Đọc đường dẫn, phương thức và nội dung JSON trong ví dụ Book Store.
- Đối chiếu status code, header và body để biết API nhận yêu cầu và trả kết quả như thế nào.

#### Thứ Ba (08/09/2026)

- Ghép từng HTTP method với chức năng đọc, ghi hoặc xóa của Lambda.
- Xác định stage và Invoke URL để truy đúng bản API dùng cho kiểm thử.

#### Thứ Năm (10/09/2026)

- Phân biệt CORS quy định truy cập từ trình duyệt với cơ chế kiểm tra danh tính và quyền.
- Xác định vị trí kiểm tra dữ liệu đầu vào và theo dõi log khi yêu cầu API gặp lỗi.

#### Thứ Sáu (11/09/2026)

- Theo dõi một sự kiện qua event bus, rule và target trong EventBridge.
- So sánh đường đi này với SNS phân phối bản sao và SQS lưu việc chờ xử lý.

#### Thứ Bảy (12/09/2026)

- Đối chiếu các giả thuyết của nhóm với Evidence Table và Causal Graph trước khi chốt nguyên nhân.
- Nhóm HCM15 hoàn thành Incident Report và đạt 93,6/100 điểm cho buổi INVESTIGATE.
