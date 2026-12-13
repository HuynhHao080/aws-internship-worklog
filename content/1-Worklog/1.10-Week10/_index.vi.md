---
title: "Nhật ký Tuần 10"
menuTitle: "Nhật ký Tuần 10"
date: 2026-09-06
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-10}

- Phân biệt giao tiếp đồng bộ với luồng xử lý bất đồng bộ qua hàng đợi.
- Tìm hiểu cách dùng SNS và SQS để phân phối sự kiện và xử lý thông điệp độc lập.

## Công việc trong tuần {#công-việc-triển-khai-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Theo dõi luồng đặt hàng bất đồng bộ** <br> - Đọc sơ đồ The Cozy Brew và lần theo đường đi từ trình duyệt đến hàm `order-publisher`, rồi đến SNS topic `CoffeeOrders`. <br> - Xác định phần nhận yêu cầu đặt món và phần xử lý phía sau hàng đợi. Đối chiếu thời điểm ứng dụng trả kết quả gửi đơn với thời điểm bên nhận hoàn thành tác vụ. <br> - Xem vì sao luồng đặt món có thể tiếp tục khi nhóm pha chế vẫn còn đơn đang chờ. | [31/08/2026](#thứ-hai-31082026) | 31/08/2026 | [Kiến trúc và luồng sự kiện](https://000077.awsfcaj.com/vi/1-introduce/1.1-architecture/) |
| 3 | **Vòng đời thông điệp trong SQS** <br> - Theo dõi thông điệp từ lúc được gửi vào hàng đợi đến khi consumer nhận và xóa sau khi xử lý thành công. <br> - Diễn giải tình huống consumer nhận đơn nhưng chưa xóa: thông điệp tạm ẩn trong **visibility timeout** rồi có thể hiện lại. So sánh với **retention period**, thời gian tối đa hàng đợi giữ thông điệp. <br> - Đọc cấu hình chuyển thông điệp lỗi từ `BaristaQueue` sang `BaristaDLQ` khi vượt số lần nhận cho phép. | [01/09/2026](#thứ-ba-01092026) | 01/09/2026 | [Amazon SQS và dead-letter queue](https://000077.awsfcaj.com/vi/1-introduce/1.3-sqs/) |
| 4 | **Chọn hàng đợi Standard hoặc FIFO** <br> - Đọc bảng so sánh về thứ tự giao và khả năng xuất hiện thông điệp trùng ở Standard và FIFO. <br> - Xem vai trò của `MessageGroupId` trong việc giữ thứ tự trong từng nhóm và của mã deduplication khi gửi lại cùng một thông điệp. <br> - Giải thích vì sao The Cozy Brew dùng Standard cho nhiều nhân viên pha chế song song. Đối chiếu với trường hợp đặt chỗ cần giữ thứ tự trong cùng nhóm. | [02/09/2026](#thứ-tư-02092026) | 02/09/2026 | [Phân loại hàng đợi SQS](https://000077.awsfcaj.com/vi/1-introduce/1.3-sqs/) |
| 5 | **Theo dõi fan-out và bộ lọc của SNS** <br> - Đọc ca kiểm thử đơn một món để xác định các đích nhận sự kiện: email xác nhận và `BaristaQueue`. <br> - Mở cấu hình subscription `VIPExpressQueue` trong bài lab, xem bộ lọc kiểm tra thuộc tính `quantity` và ngưỡng từ năm món trở lên. <br> - So sánh các đích nhận của đơn thường với đơn VIP để xác định subscription nào nhận thêm thông điệp khi điều kiện lọc được đáp ứng. | [03/09/2026](#thứ-năm-03092026) | 03/09/2026 | [Phân phối sự kiện theo fan-out](https://000077.awsfcaj.com/vi/3-simplesubpub/3.2-order-fanout/) <br> [Lọc thông điệp SNS](https://000077.awsfcaj.com/vi/4-messagefiltering/4.1-filter-policy/) |
| 6 | **Kiểm tra thông điệp từ SNS đến SQS** <br> - Theo dõi mã đơn từ màn hình xác nhận đến email và nhánh SQS trong bài fan-out. <br> - Xem thao tác **Send and receive messages → Poll for messages** trên `BaristaQueue`. Đối chiếu nội dung đơn trong **Body** với các thuộc tính `drink`, `size`, `quantity` và `is_vip`. <br> - Kiểm tra kết quả mong đợi sau đơn thường: `BaristaQueue` có thông điệp, còn `VIPExpressQueue` vẫn trống. | [04/09/2026](#thứ-sáu-04092026) | 04/09/2026 | [Gửi đơn hàng và xác minh fan-out](https://000077.awsfcaj.com/vi/3-simplesubpub/3.2-order-fanout/) <br> [Kiểm tra thông điệp trong SQS](https://000077.awsfcaj.com/vi/3-simplesubpub/3.3-sqs-verify/) |
| 7 | **CloudThinker × FCAJ Prove It, Day 01: GOVERN · Observe Before You Act** <br> - Tham gia cùng nhóm HCM15 (Tyrex) và tìm hiểu ranh giới bảo mật khi AI Agent được cấp quyền truy cập môi trường cloud. <br> - Xác định danh tính, quyền tối thiểu và giới hạn thao tác trước khi cấp quyền cho agent. Dùng agent chỉ có quyền đọc để rà soát tài khoản AWS demo và ghi nhận kết quả dựa trên bằng chứng. <br> - Hoàn thành bài Agentic Cloud Review của nhóm và thực hành vai trò Agent Supervisor. | [05/09/2026](#thứ-bảy-05092026) | 05/09/2026 | [Bài thu hoạch sự kiện]({{< relref "/4-EventParticipated/4.1-Event1#day-01--govern--observe-before-you-act" >}}) <br> [Trang sự kiện trên Luma](https://luma.com/jdp0atfd) |

## Kết quả trong tuần {#kết-quả-tuần-10}

- Lần ví dụ đơn hàng từ lúc được tiếp nhận đến lúc consumer xử lý, kể cả nhánh thông điệp bị chuyển sang DLQ.
- Trong buổi Prove It đầu tiên, nhóm HCM15 dùng quyền chỉ đọc trên tài khoản demo để đối chiếu nhận xét với bằng chứng.

[Luồng xử lý PDF nền ở tuần 16]({{< relref "/1-Worklog/1.16-Week16" >}})

### Ghi chép theo ngày

#### Thứ Hai (31/08/2026)

Tôi lần từ yêu cầu đặt món qua Lambda tới SNS. Trong ví dụ, lúc ứng dụng báo đã nhận đơn và lúc phần xử lý nền xong việc là hai mốc riêng.

Tôi theo dõi mã đơn ở chỗ ứng dụng báo đã nhận, rồi xem message phía sau. Đến lần bên pha chế xử lý xong, tôi mới có mốc hoàn thành thứ hai.

#### Thứ Ba (01/09/2026)

Tôi theo dõi một message từ lúc vào SQS tới khi consumer nhận và xóa. Tôi ghi riêng thời gian tạm ẩn, thời hạn lưu và điều kiện chuyển sang DLQ.

Visibility timeout là khoảng message tạm ẩn sau khi nhận. Retention là thời hạn nó được giữ trong queue. Tôi đặt hai mốc cạnh nhau để dễ đọc một ca nhận lại message.

#### Thứ Tư (02/09/2026)

Tôi so Standard và FIFO theo thứ tự, khả năng giao trùng và cách xử lý song song. Với FIFO, tôi xem thêm nhóm thông điệp và mã chống trùng trong ví dụ.

Bài dùng Standard cho nhiều người xử lý đơn song song. Trong ví dụ cần thứ tự, tôi xem thứ tự trong cùng MessageGroupId và phần deduplication của lượt gửi lại.

#### Thứ Năm (03/09/2026)

Tôi xem một đơn thường và đơn VIP sẽ tới subscription nào. Từ thuộc tính số lượng, tôi lần được vì sao một bản sao tới thêm nơi nhận.

Đơn một món đi qua các đích thông thường trong bài. Khi ví dụ có quantity từ năm món, tôi xem bộ lọc nào giúp nhánh VIP nhận thêm bản sao.

#### Thứ Sáu (04/09/2026)

Tôi đối chiếu mã đơn trong bài với nội dung message ở SQS. Phần metadata cho tôi thêm thông tin để kiểm tra hoặc định tuyến bên cạnh dữ liệu đơn.

Mã đơn là dấu hiệu tôi dùng để đối chiếu giữa màn hình, email và SQS. Tới message Body, tôi xem thêm drink, size, quantity và is_vip để nhận ra đúng lượt.

#### Thứ Bảy (05/09/2026)

Trong buổi GOVERN, HCM15 dùng quyền chỉ đọc để rà tài khoản demo. Nhóm đối chiếu quan sát với nguồn và hoàn thành Agentic Cloud Review, có ghi giới hạn quyền và thao tác của agent.

Trong bài nhóm, tôi ghi quyền đọc vào phần phạm vi trước khi ghi quan sát. Nhờ vậy hồ sơ thể hiện nhóm dựa vào dữ kiện nào trong tài khoản demo và việc gì ở ngoài phạm vi.

### Ghi chú thực hành

#### Theo dõi thông điệp từ hàng đợi đến DLQ {#em-lần-một-message-từ-hàng-đợi-tới-dlq}

Tôi tóm lại đường đi khi consumer nhận việc và lúc message được xóa sau khi xử lý. Sơ đồ giả định hàng đợi nguồn đã cấu hình DLQ.

{{< mermaid >}}
graph TD
  A["Message vào SQS"] --> B["Consumer nhận message"]
  B --> C{"Đã xử lý xong?"}
  C -->|Có| D["Xóa message"]
  C -->|Lỗi| E{"Đến ngưỡng redrive?"}
  E -->|Chưa| F["Có thể nhận lại sau thời gian tạm ẩn"]
  F --> B
  E -->|Rồi| G["Chuyển sang DLQ"]
{{< /mermaid >}}

Khi đọc [thiết kế xử lý PDF chạy nền]({{< relref "/1-Worklog/1.16-Week16" >}}), tôi dùng lại cách lần hàng đợi để theo dõi tài liệu đang chờ worker hay cần kiểm tra lỗi xử lý.

#### Ví dụ xử lý đơn hàng bị lỗi sau khi tiếp nhận {#ví-dụ-ôn-tập--một-đơn-hàng-gặp-lỗi-sau-khi-được-nhận}

Giả sử queue có visibility timeout 30 giây. Consumer nhận đơn lúc giây 0, gặp lỗi lúc giây 8 và chưa xóa message. Sau khi hết thời gian tạm ẩn, message có thể được nhận lại. Nếu lỗi cứ lặp lại, tôi mở redrive policy để xem lúc nào nó chuyển qua DLQ. [Tài liệu AWS về visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)

Tôi dùng mã đơn để tìm cùng một việc ở màn hình, message và mỗi lượt nhận. Với luồng PDF, câu hỏi gần giống là tài liệu nào còn chờ, tài liệu nào worker đã nhận và mình sẽ dùng giá trị nào để nhận ra hai lượt đều nói tới cùng một tài liệu. Ví dụ này là cách tôi nối phần hàng đợi với dự án.

{{< worklog-navigation >}}
