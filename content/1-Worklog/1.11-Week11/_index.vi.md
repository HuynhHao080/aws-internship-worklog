---
title: "Nhật ký Tuần 11"
menuTitle: "Nhật ký Tuần 11"
date: 2026-09-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-11}

- Đọc yêu cầu HTTP và lần theo cách API Gateway chuyển yêu cầu tới Lambda.
- Tìm hiểu cách cấu hình truy cập API và định tuyến sự kiện với EventBridge.

## Công việc trong tuần {#công-việc-triển-khai-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Đọc yêu cầu và phản hồi HTTP** <br> - Mở ví dụ Postman của Book Store và xác định phương thức, đường dẫn `/books` và phần stage trong URL. <br> - So sánh `GET /books`, `POST /books` có nội dung JSON và `DELETE /books/{id}` truyền mã sách trên URL. <br> - Khi đọc phản hồi, phân biệt mã trạng thái HTTP, header và dữ liệu trả về. | [07/09/2026](#thứ-hai-07092026) | 07/09/2026 | [Kiểm tra API với Postman](https://000079.awsfcaj.com/vi/5-test-api-by-postman/) |
| 3 | **Cấu hình API Gateway và tích hợp Lambda** <br> - Theo dõi cách bài lab thêm `GET` và `POST` vào resource `/books`, rồi tạo resource con `/{id}` cho `DELETE`. <br> - Đối chiếu từng method với hàm Lambda đọc, ghi hoặc xoá dữ liệu. Phân biệt resource và method của REST API với khái niệm route trong HTTP API. <br> - Xem cách **Deploy API** vào stage `staging` và lấy **Invoke URL** tương ứng để kiểm thử. | [08/09/2026](#thứ-ba-08092026) | 08/09/2026 | [Tạo các method](https://000079.awsfcaj.com/vi/4-config-api-gw/4-1-create-methods/) <br> [CORS và triển khai stage](https://000079.awsfcaj.com/vi/4-config-api-gw/4-2-setting-and-cors/) |
| 5 | **Kiểm soát truy cập, CORS và lỗi API** <br> - Đọc bước **Enable CORS** trên `/books` và `/{id}`. Kiểm tra origin, phương thức và header mà trình duyệt được phép dùng. <br> - Phân biệt IAM authorization với API key dùng để nhận diện mức sử dụng và throttling dùng để giới hạn tốc độ gọi. <br> - Xác định chỗ cần kiểm tra dữ liệu đầu vào và cách dùng log CloudWatch để lần theo yêu cầu lỗi. | [10/09/2026](#thứ-năm-10092026) | 10/09/2026 | [Cấu hình CORS](https://000079.awsfcaj.com/vi/4-config-api-gw/4-2-setting-and-cors/) |
| 6 | **Định tuyến sự kiện với EventBridge** <br> - Vẽ luồng event bus nhận sự kiện, rule đối chiếu mẫu và target xử lý sự kiện khớp điều kiện. <br> - Đối chiếu với bài EC2: EventBridge Scheduler đặt giờ và gọi hàm Lambda dừng instance. <br> - So sánh định tuyến theo điều kiện với SNS phân phối đến các subscription và SQS giữ thông điệp để consumer xử lý. | [11/09/2026](#thứ-sáu-11092026) | 11/09/2026 | [Lịch EventBridge gọi Lambda](https://000022.awsfcaj.com/vi/5-createlambdafunction/5.1-createlambdafunction-stop/) |
| 7 | **CloudThinker × FCAJ Prove It, Day 02: INVESTIGATE · From Signal to Root Cause** <br> - Tham gia sự kiện cùng Team **HCM15 (Tyrex)** <br> - Điều tra cloud environment được cố ý cấu hình sai và challenge câu trả lời đầu tiên của Agent <br> - Xây dựng competing hypotheses, kiểm chứng claim bằng evidence và truy ngược kết luận về source <br> - Xây dựng Evidence Table và Causal Graph, sau đó tổng hợp kết quả thành **Incident Report** <br> - Thực hành kỹ năng **Agentic Incident Investigator**. Bài nộp của nhóm đạt **93,6/100 điểm** | [12/09/2026](#thứ-bảy-12092026) | 12/09/2026 | [Bài thu hoạch sự kiện]({{< relref "/4-EventParticipated/4.1-Event1#day-02--investigate--from-signal-to-root-cause" >}}) <br> [Trang sự kiện trên Luma](https://luma.com/fu5qdqnc) |

## Kết quả trong tuần {#kết-quả-tuần-11}

- Lần yêu cầu từ HTTP method và stage của API Gateway tới Lambda, rồi ghi chỗ kiểm khi vướng CORS hoặc quyền truy cập.
- Ở buổi Investigate, nhóm đặt giả thuyết cạnh bằng chứng và sơ đồ nguyên nhân để đi tới nhận xét trong báo cáo.

### Ghi chép theo ngày

#### Thứ Hai (07/09/2026)

Với ví dụ Book Store, tôi xem đường dẫn, HTTP method và JSON trước. Tới phản hồi, tôi đọc status code, header và body để hiểu API trả kết quả gì.

Tôi đặt ba dòng GET /books, POST /books và DELETE /books/{id} cạnh nhau. Đọc vậy giúp tôi biết dữ liệu đi trong JSON hay đi theo tham số trên URL.

#### Thứ Ba (08/09/2026)

Tôi ghép từng method với việc đọc, ghi hoặc xóa trong Lambda. Stage và Invoke URL là hai chỗ tôi kiểm để biết yêu cầu tới đúng bản API.

Bài REST API có resource /books, resource con /{id} và các method tương ứng. Sau khi ghép đúng hàm, tôi xem stage staging để lấy đúng Invoke URL của ví dụ.

#### Thứ Năm (10/09/2026)

Tôi ghi lại phạm vi truy cập từ trình duyệt do CORS quyết định, rồi xem riêng bước xác minh danh tính và quyền. Khi yêu cầu có lỗi, tôi tìm chỗ kiểm đầu vào và log.

Nếu lỗi chỉ có khi gọi từ trình duyệt, tôi xem origin, method và header ở phần CORS. Nếu yêu cầu thiếu quyền, tôi xem bước xác minh danh tính và log của lượt gọi. API key và throttling tôi ghi ở phần theo dõi mức dùng.

#### Thứ Sáu (11/09/2026)

Tôi lần một sự kiện qua event bus, rule rồi tới target. Tôi so luồng đó với SNS chuyển bản sao và SQS giữ việc chờ xử lý để biết cần theo dõi khâu nào.

Trong bài EventBridge, rule là chỗ chọn sự kiện khớp điều kiện. Target là nơi sẽ nhận sự kiện. Trường hợp gọi hàm theo giờ tôi xem thêm dưới ví dụ Scheduler của bài EC2.

#### Thứ Bảy (12/09/2026)

Buổi INVESTIGATE, nhóm dùng Evidence Table và Causal Graph để xem giả thuyết nào khớp dữ kiện. HCM15 hoàn thành Incident Report, hồ sơ buổi này ghi **93,6/100 điểm**.

Nhóm giữ vài giả thuyết để đối chiếu với từng quan sát. Evidence Table giữ dữ kiện theo từng dòng, còn Causal Graph giúp nhìn mối liên hệ trước khi nhóm viết Incident Report.

### Ghi chú thực hành

#### Nối dấu hiệu quan sát với giả thuyết sự cố {#em-nối-một-dấu-hiệu-với-nguyên-nhân-ra-sao}

Nếu API báo lỗi, tôi xem đường dẫn, phương thức, stage và mã phản hồi trước. Sau đó tôi tới log của bước tương ứng. Nếu nghi sự kiện tới sai nơi, tôi xem rule và target.

Qua Prove It, tôi học cách ghi dữ kiện bên cạnh từng giả thuyết. Khi chưa nối được một quan sát với giả thuyết, nhóm còn một việc cụ thể để kiểm tra. [Hồ sơ Prove It]({{< relref "/4-EventParticipated/4.1-Event1" >}})

#### Ví dụ lần một yêu cầu từ trình duyệt đến API {#ví-dụ-ôn-tập--lần-một-yêu-cầu-từ-trình-duyệt-tới-api}

Tôi lấy GET /books làm ví dụ. Trước hết tôi kiểm method, đường dẫn và stage so với URL của bài. Khi có phản hồi, tôi xem status code và body. Nếu route đúng mà vẫn báo lỗi, tôi kiểm hàm được gắn sau route và log của lượt đó. Nếu chỉ trình duyệt gặp lỗi, tôi xem thêm cấu hình CORS theo origin.

Cách làm trong Prove It cho tôi một thói quen để áp dụng ở đây. Nghi sai stage thì tôi ghi URL cần kiểm. Nghi hàm tích hợp có lỗi thì tôi ghi log và phản hồi cần xem. Khi có dữ kiện mới, tôi biết giả thuyết nào còn hợp lý và chỗ nào cần kiểm thêm.

{{< worklog-navigation >}}
