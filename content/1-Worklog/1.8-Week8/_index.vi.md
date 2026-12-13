---
title: "Nhật ký Tuần 8"
menuTitle: "Nhật ký Tuần 8"
date: 2026-08-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-8}

- So sánh cách chạy tác vụ theo sự kiện bằng Lambda với cách chạy ứng dụng trên EC2.
- Tìm hiểu cấu hình hàm Lambda, các nguồn sự kiện và cách đọc kết quả kiểm thử.

## Công việc trong tuần {#công-việc-triển-khai-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Serverless và EC2** <br> - Đọc sơ đồ bài tối ưu EC2 để xác định vai trò của lịch chạy, Lambda và EC2 trong luồng tự động bật hoặc tắt máy chủ. <br> - Chia ví dụ thành hai trường hợp: máy chủ chỉ dùng trong khung giờ nhất định và máy chủ phải phục vụ 24/7. <br> - Đối chiếu vòng đời của EC2 với lần thực thi Lambda: EC2 giữ trạng thái chạy hoặc dừng, còn hàm thực thi tác vụ khi được gọi. | [17/08/2026](#thứ-hai-17082026) | 17/08/2026 | [Tối ưu chi phí EC2 với Lambda](https://000022.awsfcaj.com/vi/) |
| 4 | **Cấu hình hàm AWS Lambda** <br> - Theo dõi bước tạo hàm dừng EC2 trong Lambda Console: chọn **Author from scratch**, runtime Python và execution role có sẵn. <br> - Đọc `lambda_handler(event, context)` để xác định nơi hàm nhận sự kiện. Xem execution role cấp quyền thao tác với EC2 ở đâu. <br> - Trong ví dụ xử lý ảnh, mở **Configuration → Environment variables** để xác định `WIDTH`, `HEIGHT` và `DES_BUCKET` điều khiển đầu ra thế nào. <br> - Rà các thiết lập bộ nhớ và timeout để biết giới hạn tài nguyên và thời gian thực thi của hàm. | [19/08/2026](#thứ-tư-19082026) | 19/08/2026 | [Hàm Lambda dừng EC2](https://000022.awsfcaj.com/vi/5-createlambdafunction/5.1-createlambdafunction-stop/) <br> [Cấu hình hàm xử lý ảnh](https://000078.awsfcaj.com/vi/2-resize-image-function/2-1-create-lambda-function/) |
| 5 | **Nguồn sự kiện của Lambda** <br> - Đọc cấu hình EventBridge Scheduler để xác định lịch chạy và hàm Lambda được chọn làm **Target**. <br> - Theo dõi bài xử lý ảnh từ lúc ảnh được tải vào S3 bucket nguồn đến lúc Lambda lưu ảnh đã đổi kích thước vào bucket đích. <br> - So sánh hai luồng trên với API Gateway: yêu cầu HTTP gọi hàm và nhận phản hồi xử lý. | [20/08/2026](#thứ-năm-20082026) | 20/08/2026 | [Lịch EventBridge gọi Lambda](https://000022.awsfcaj.com/vi/5-createlambdafunction/5.1-createlambdafunction-stop/) <br> [Xử lý ảnh từ S3](https://000078.awsfcaj.com/vi/2-resize-image-function/) |
| 6 | **Kiểm thử hàm và đọc nhật ký** <br> - Tạo sự kiện mẫu trong tab **Test** của Lambda, lưu sự kiện rồi chạy thử để kiểm tra phản hồi của handler. <br> - Đối chiếu cách bài lab xác minh hai lần chạy `instance-start` và `instance-stop` bằng trạng thái EC2 sau mỗi lần gọi. <br> - Mở CloudWatch Logs để tìm bản ghi của lần gọi và xem thời gian thực thi. Xác định số lần gọi và thời gian chạy là hai yếu tố cần theo dõi khi ước tính chi phí. | [21/08/2026](#thứ-sáu-21082026) | 21/08/2026 | [Kiểm tra kết quả chạy Lambda](https://000022.awsfcaj.com/vi/6-testingresults/) |

## Kết quả trong tuần {#kết-quả-tuần-8}

- Đọc dữ liệu sự kiện, handler và kết quả trả về theo thứ tự của một lần gọi Lambda.
- Trong ví dụ bật tắt EC2, dùng log CloudWatch cùng trạng thái instance để xác định bước nào đã chạy.

### Ghi chép theo ngày

#### Thứ Hai (17/08/2026)

Tôi dùng ví dụ bật tắt EC2 theo lịch để hiểu tác vụ chạy khi có sự kiện. Với một ứng dụng cần máy chạy liên tục, tôi xem EC2 theo nhu cầu đó.

Trong ví dụ bật tắt EC2, tôi lần từ lịch tới hàm rồi tới trạng thái máy. Ba chỗ đó cho tôi biết đoạn nào tạo yêu cầu, đoạn nào xử lý và đoạn nào cần đối chiếu kết quả.

#### Thứ Tư (19/08/2026)

Tôi xem runtime và handler để biết hàm chạy bằng gì và nhận sự kiện ở đâu. Execution role, biến môi trường, bộ nhớ và timeout giúp tôi đọc quyền và giới hạn của hàm.

Bài xử lý ảnh có các biến WIDTH, HEIGHT và DES_BUCKET. Tôi đọc chúng để biết kích thước và nơi lưu kết quả đặt ở đâu, rồi xem execution role cho phép hàm làm những gì.

#### Thứ Năm (20/08/2026)

Tôi lần theo đầu vào của ví dụ xử lý ảnh, rồi đối chiếu ba cách hàm được gọi trong bài qua S3, lịch EventBridge và HTTP từ API Gateway.

Với S3, tôi lần từ bucket nguồn qua hàm tới bucket đích. Với HTTP, tôi xem yêu cầu nào vào hàm và phản hồi quay về chỗ nào để hiểu khác nhau ở đầu vào.

#### Thứ Sáu (21/08/2026)

Trong bài bật tắt EC2, tôi đối chiếu phản hồi hàm với trạng thái instance. Tôi xem log CloudWatch để tìm lần gọi, thời gian chạy và chỗ xem thêm khi hàm báo lỗi.

Lúc đối chiếu kết quả, tôi tìm lượt chạy tương ứng trong log. Thời gian thực thi là chi tiết có thể ghi chung với phản hồi và trạng thái EC2 ở ví dụ.

### Ghi chú thực hành

#### Ba bước theo dõi một lượt chạy Lambda {#em-lần-một-lượt-chạy-lambda-theo-ba-bước}

1. **Đầu vào.** Tôi xem hàm được gọi từ lịch, S3 hay HTTP, rồi xem dữ liệu nguồn gửi vào.
2. **Hàm xử lý.** Tôi đọc handler, execution role và timeout để hiểu hàm làm việc ở đâu và trong giới hạn nào.
3. **Kết quả.** Tôi so phản hồi với log của cùng lần gọi. Với ví dụ bật tắt EC2, tôi xem thêm trạng thái máy.

#### Ví dụ đối chiếu kết quả của một lượt gọi Lambda {#ví-dụ-ôn-tập--đối-chiếu-kết-quả-của-một-lượt-gọi-lambda}

Với ví dụ bật tắt EC2, tôi chia lượt chạy thành lịch gọi hàm, đầu vào của handler và bước xác minh trạng thái. Nếu sự kiện mẫu là instance-stop, tôi sẽ tìm instance nào được nhắm tới rồi xem trạng thái máy trong bài sau lượt gọi.

Phản hồi cho tôi biết handler trả gì. Log cho tôi mốc để tìm dòng xử lý tương ứng. Trạng thái EC2 là chỗ đối chiếu kết quả của tác vụ. Nếu bài gặp lỗi, tôi ghi lỗi ở khâu nhận sự kiện, trong lúc xử lý hay lúc đọc lại trạng thái. Cách ghi đó cho tôi nhiều thông tin hơn một dòng kết luận chung về lần chạy.

{{< worklog-navigation >}}
