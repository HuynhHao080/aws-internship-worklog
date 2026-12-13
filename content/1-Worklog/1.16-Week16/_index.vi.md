---
title: "Nhật ký Tuần 16"
menuTitle: "Nhật ký Tuần 16"
date: 2026-10-18
weight: 16
chapter: false
pre: " <b> 1.16. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-16}

- Mô tả đường đi của PDF từ trình duyệt đến kho tài liệu riêng.
- Xác định cách theo dõi xử lý nền và mở đúng trang nguồn khi tra cứu.

## Công việc trong tuần {#công-việc-trong-tuần}

Các ngày trong bảng dùng để sắp xếp nội dung thiết kế.

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Phiên tải PDF có chữ ký** <br> - Vẽ luồng trình duyệt yêu cầu phiên tải từ API, nhận biểu mẫu có chữ ký và gửi PDF trực tiếp vào bucket S3 riêng. <br> - Xác định thông tin để liên kết phiên tải với tài liệu và tài khoản sở hữu. | [12/10/2026](#thứ-hai-12102026) |  | [Workshop luồng PDF]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 3 | **Xác nhận tệp và ghi trạng thái** <br> - Tách bước tải tệp vào S3 khỏi bước gửi xử lý qua API. <br> - Ghi các trường metadata cần theo dõi trong DynamoDB, gồm mã tài liệu, chủ sở hữu, phiên bản S3 và trạng thái xử lý. | [13/10/2026](#thứ-ba-13102026) |  | [Workshop luồng PDF]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 4 | **Xử lý nền qua SQS** <br> - Vẽ luồng chuyển việc từ metadata vào SQS và từ hàng đợi đến worker. <br> - Xác định trạng thái cần hiển thị khi tài liệu đang xử lý, sẵn sàng hoặc gặp lỗi. Ghi chú cách lưu thông điệp lỗi để kiểm tra lại. | [14/10/2026](#thứ-tư-14102026) |  | [Workshop luồng PDF]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 5 | **Gắn đoạn trích với trang PDF** <br> - Xác định dữ liệu cần có cho mỗi dẫn nguồn: mã tài liệu, số trang và đoạn văn dùng để đối chiếu. <br> - Phác thảo thao tác mở nguồn từ câu trả lời và kiểm tra quyền của tài khoản trước khi hiển thị trang. | [15/10/2026](#thứ-năm-15102026) |  | [Workshop luồng PDF]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 6 | **Tiêu chí kiểm tra luồng PDF** <br> - Soạn ca kiểm tra cho một PDF có điều khoản rõ ràng, từ lúc tải lên đến khi mở đúng trang được dẫn. <br> - Thêm ca câu hỏi ngoài nội dung PDF để kiểm tra cách báo thiếu căn cứ. | [16/10/2026](#thứ-sáu-16102026) |  | [Workshop luồng PDF]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |

## Kết quả trong tuần {#ghi-chú-triển-khai-tuần-16}

- Vẽ luồng phân biệt thời điểm PDF tới S3 với thời điểm API gửi tài liệu đi xử lý nền.
- Ghi trong bản thiết kế các thông tin cần theo dõi gồm phiên bản tệp, trạng thái Worker và số trang cần mở khi bấm dẫn nguồn.

### Ghi chép theo ngày

#### Thứ Hai (12/10/2026)

Tôi phác thảo việc API cấp phiên tải có chữ ký để trình duyệt gửi tệp trực tiếp vào S3 riêng. Khi vẽ, tôi ghi phiên đó thuộc tài liệu nào và tài khoản nào.

Ở bước tải tệp, biểu mẫu có chữ ký giúp trình duyệt thực hiện việc đã được cấp trong phiên đó. Mốc tôi muốn theo dõi là tệp đã tới kho lưu trữ và phiên tải tương ứng là phiên nào.

#### Thứ Ba (13/10/2026)

Tôi tách lúc S3 nhận tệp khỏi lúc ứng dụng chấp nhận gửi xử lý. Trong bản thiết kế, DynamoDB ghi mã tài liệu, chủ sở hữu, phiên bản S3 và trạng thái.

Nếu sau này cùng key có lượt tải khác, thông tin phiên bản giúp tôi nói rõ lượt tệp nào liên quan tới tài liệu đã gửi xử lý. Đây là chi tiết tôi lấy từ bài versioning ở Tuần 5.

#### Thứ Tư (14/10/2026)

Tôi đặt SQS giữa bước ghi công việc và worker xử lý nền. Khi người dùng mở lại trang, tôi muốn họ xem được tài liệu đang chờ, đang xử lý, đã sẵn sàng hay gặp lỗi.

Ở phần thiết kế cho ca lỗi, tôi ghi cần xem danh tính công việc và lý do trước khi tính chuyện chạy lại. Hàng đợi cho tôi một vị trí để lần từ trạng thái trên giao diện về bước xử lý phía sau.

#### Thứ Năm (15/10/2026)

Tôi ghi cấu trúc dẫn nguồn gồm mã tài liệu, số trang và đoạn chữ liên quan. Từ câu trả lời, người dùng cần có cách mở đúng trang sau khi ứng dụng kiểm quyền.

Tôi dùng trường hợp hai tệp cùng tên để kiểm cách mình mô tả nguồn. Tên tệp tiện đọc cho người dùng. Khi đối chiếu chính xác, tôi còn cần mã tài liệu và phiên bản đã dùng.

#### Thứ Sáu (16/10/2026)

Tôi chuẩn bị ca PDF mẫu có điều khoản rõ để theo từ lúc tải lên tới lúc mở đúng trang dẫn. Ca thứ hai dùng câu hỏi mà tệp không có đủ thông tin, để tôi biết ứng dụng xử lý phần thiếu căn cứ ra sao.

Trong hai ca, tôi ghi trước kết quả cần thấy ở trạng thái, câu trả lời và phần dẫn nguồn. Ở tuần này, ngày trong bảng là lịch sắp xếp thiết kế, nên phần tôi ghi là kế hoạch kiểm chứ chưa phải số ca đã chạy.

### Ghi chú thực hành

#### Các mốc từ tải PDF đến mở trang nguồn {#em-lần-một-tệp-pdf-qua-từng-mốc}

Đây là sơ đồ thiết kế tôi dùng để nhớ chỗ nào cấp phiên, chỗ nào gửi việc và chỗ nào trả tài liệu về giao diện.

{{< mermaid >}}
graph TD
  A["Trình duyệt xin phiên tải"] --> B["API cấp biểu mẫu có chữ ký"]
  B --> C["Trình duyệt gửi PDF vào S3 riêng"]
  C --> D["Trình duyệt gửi yêu cầu xử lý"]
  D --> E["Ghi phiên bản tệp và trạng thái"]
  E --> F["Hàng đợi SQS"]
  F --> G["Worker xử lý"]
  G --> H["Giao diện xem trạng thái và mở trang nguồn"]
{{< /mermaid >}}

Ví dụ nếu tệp đã lên S3 mà chưa được xác nhận gửi xử lý, tôi sẽ xem lại phiên tải và yêu cầu gửi xử lý trước. Nếu đã có công việc mà trang còn hiện đang chờ, tôi xem trạng thái và bước xử lý nền tương ứng. Khi có câu trả lời, tôi nối đoạn trích về đúng tài liệu và trang cần mở. Các mốc đó giúp tôi đọc lỗi theo từng bước. [Thực hành luồng PDF]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

#### Cách kiểm khi tài liệu vẫn chờ xử lý {#em-sẽ-coi-gì-nếu-tài-liệu-cứ-hiện-đang-chờ}

Tôi ghi một số mốc cần đối chiếu theo thứ tự: tệp đã tới S3 chưa, ứng dụng đã nhận yêu cầu xử lý chưa, và Worker đã cập nhật trạng thái lần nào. Với mỗi mốc, tôi muốn giữ mã tài liệu và phiên bản tệp để nối được các kết quả với nhau. Đây là cách tôi dự kiến khoanh vùng lỗi khi thử luồng, nhất là lúc trình duyệt đã báo tải xong mà trang xem tài liệu còn chờ.

{{< worklog-navigation >}}
