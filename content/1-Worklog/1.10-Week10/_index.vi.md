---
title: "Nhật ký Tuần 10"
menuTitle: "Nhật ký Tuần 10"
date: 2026-09-06
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu Tuần 10:

- Phân biệt giao tiếp đồng bộ với luồng xử lý bất đồng bộ qua hàng đợi.
- Tìm hiểu cách dùng SNS và SQS để phân phối sự kiện và xử lý thông điệp độc lập.

### Công việc triển khai trong tuần:

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Theo dõi luồng đặt hàng bất đồng bộ** <br> - Đọc sơ đồ The Cozy Brew và lần theo đường đi từ trình duyệt đến hàm `order-publisher`, rồi đến SNS topic `CoffeeOrders`. <br> - Xác định phần nhận yêu cầu đặt món và phần xử lý phía sau hàng đợi. Đối chiếu thời điểm ứng dụng trả kết quả gửi đơn với thời điểm bên nhận hoàn thành tác vụ. <br> - Xem vì sao luồng đặt món có thể tiếp tục khi nhóm pha chế vẫn còn đơn đang chờ. | 31/08/2026 | 31/08/2026 | [Kiến trúc và luồng sự kiện](https://000077.awsfcaj.com/vi/1-introduce/1.1-architecture/) |
| 3 | **Vòng đời thông điệp trong SQS** <br> - Theo dõi thông điệp từ lúc được gửi vào hàng đợi đến khi consumer nhận và xóa sau khi xử lý thành công. <br> - Diễn giải tình huống consumer nhận đơn nhưng chưa xóa: thông điệp tạm ẩn trong **visibility timeout** rồi có thể hiện lại. So sánh với **retention period**, thời gian tối đa hàng đợi giữ thông điệp. <br> - Đọc cấu hình chuyển thông điệp lỗi từ `BaristaQueue` sang `BaristaDLQ` khi vượt số lần nhận cho phép. | 01/09/2026 | 01/09/2026 | [Amazon SQS và dead-letter queue](https://000077.awsfcaj.com/vi/1-introduce/1.3-sqs/) |
| 4 | **Chọn hàng đợi Standard hoặc FIFO** <br> - Đọc bảng so sánh về thứ tự giao và khả năng xuất hiện thông điệp trùng ở Standard và FIFO. <br> - Xem vai trò của `MessageGroupId` trong việc giữ thứ tự trong từng nhóm và của mã deduplication khi gửi lại cùng một thông điệp. <br> - Giải thích vì sao The Cozy Brew dùng Standard cho nhiều nhân viên pha chế song song. Đối chiếu với trường hợp đặt chỗ cần giữ thứ tự trong cùng nhóm. | 02/09/2026 | 02/09/2026 | [Phân loại hàng đợi SQS](https://000077.awsfcaj.com/vi/1-introduce/1.3-sqs/) |
| 5 | **Theo dõi fan-out và bộ lọc của SNS** <br> - Đọc ca kiểm thử đơn một món để xác định các đích nhận sự kiện: email xác nhận và `BaristaQueue`. <br> - Mở cấu hình subscription `VIPExpressQueue` trong bài lab, xem bộ lọc kiểm tra thuộc tính `quantity` và ngưỡng từ năm món trở lên. <br> - So sánh các đích nhận của đơn thường với đơn VIP để xác định subscription nào nhận thêm thông điệp khi điều kiện lọc được đáp ứng. | 03/09/2026 | 03/09/2026 | [Phân phối sự kiện theo fan-out](https://000077.awsfcaj.com/vi/3-simplesubpub/3.2-order-fanout/) <br> [Lọc thông điệp SNS](https://000077.awsfcaj.com/vi/4-messagefiltering/4.1-filter-policy/) |
| 6 | **Kiểm tra thông điệp từ SNS đến SQS** <br> - Theo dõi mã đơn từ màn hình xác nhận đến email và nhánh SQS trong bài fan-out. <br> - Xem thao tác **Send and receive messages → Poll for messages** trên `BaristaQueue`. Đối chiếu nội dung đơn trong **Body** với các thuộc tính `drink`, `size`, `quantity` và `is_vip`. <br> - Kiểm tra kết quả mong đợi sau đơn thường: `BaristaQueue` có thông điệp, còn `VIPExpressQueue` vẫn trống. | 04/09/2026 | 04/09/2026 | [Gửi đơn hàng và xác minh fan-out](https://000077.awsfcaj.com/vi/3-simplesubpub/3.2-order-fanout/) <br> [Kiểm tra thông điệp trong SQS](https://000077.awsfcaj.com/vi/3-simplesubpub/3.3-sqs-verify/) |
| 7 | **CloudThinker × FCAJ Prove It, Day 01: GOVERN · Observe Before You Act** <br> - Tham gia cùng nhóm HCM15 (Tyrex) và tìm hiểu ranh giới bảo mật khi AI Agent được cấp quyền truy cập môi trường cloud. <br> - Xác định danh tính, quyền tối thiểu và giới hạn thao tác trước khi cấp quyền cho agent. Dùng agent chỉ có quyền đọc để rà soát tài khoản AWS demo và ghi nhận kết quả dựa trên bằng chứng. <br> - Hoàn thành bài Agentic Cloud Review của nhóm và thực hành vai trò Agent Supervisor. | 05/09/2026 | 05/09/2026 | [Bài thu hoạch sự kiện]({{< relref "/4-EventParticipated/4.1-Event1#day-01--govern--observe-before-you-act" >}}) <br> [Trang sự kiện trên Luma](https://luma.com/jdp0atfd) |

### Kết quả Tuần 10:

#### Thứ Hai (31/08/2026)

- Lần theo yêu cầu đặt món từ ứng dụng đến Lambda và SNS.
- Phân biệt lúc ứng dụng xác nhận nhận đơn với lúc phía xử lý nền hoàn tất công việc.

#### Thứ Ba (01/09/2026)

- Theo dõi thông điệp từ lúc vào SQS đến khi consumer nhận và xóa sau xử lý.
- Phân biệt thời gian tạm ẩn, thời hạn lưu và điều kiện chuyển thông điệp sang dead-letter queue.

#### Thứ Tư (02/09/2026)

- So sánh Standard và FIFO theo thứ tự, khả năng giao trùng và nhu cầu xử lý song song.
- Giải thích vai trò của nhóm thông điệp và mã chống trùng trong một hàng đợi FIFO.

#### Thứ Năm (03/09/2026)

- Đối chiếu nơi nhận đơn thường với nơi nhận đơn VIP trong mô hình fan-out.
- Dùng thuộc tính số lượng để giải thích vì sao một subscription nhận thêm bản sao khi thỏa bộ lọc.

#### Thứ Sáu (04/09/2026)

- Đối chiếu mã đơn trên giao diện và nội dung thông điệp trong SQS.
- Phân biệt phần nội dung đơn hàng với metadata dùng để kiểm tra hoặc định tuyến thông điệp.

#### Thứ Bảy (05/09/2026)

- Cùng HCM15 dùng quyền chỉ đọc để rà soát tài khoản AWS demo và đối chiếu quan sát với nguồn.
- Hoàn thành Agentic Cloud Review với trọng tâm là quyền tối thiểu và giới hạn thao tác của agent.
