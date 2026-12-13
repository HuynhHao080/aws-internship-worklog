---
title: "Nhật ký Tuần 15"
menuTitle: "Nhật ký Tuần 15"
date: 2026-10-11
weight: 15
chapter: false
pre: " <b> 1.15. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-15}

- Phác thảo luồng đăng nhập bằng Cognito và cách API xác thực yêu cầu.
- Phân định quyền người dùng, quản trị viên và chủ sở hữu PDF để lập ca kiểm thử.

## Công việc trong tuần {#công-việc-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Luồng đăng nhập bằng Cognito** <br> - Vẽ đường đi từ nút đăng nhập đến Cognito, rồi theo callback trở về ứng dụng. <br> - Đánh dấu nơi trình duyệt gửi JWT và nơi API Gateway kiểm tra token trước khi chuyển yêu cầu tới Lambda. | [05/10/2026](#thứ-hai-05102026) | 05/10/2026 | [Luồng đăng nhập và phân quyền]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 3 | **Quyền của khách và quản trị viên** <br> - Lập bảng quyền theo thao tác: khách tra cứu chính sách và thao tác trên PDF của mình, quản trị viên quản lý việc công bố chính sách. <br> - Xác định các thao tác cần kiểm tra vai trò ở backend ngay cả khi giao diện đã ẩn nút quản trị. | [06/10/2026](#thứ-ba-06102026) | 06/10/2026 | [Luồng đăng nhập và phân quyền]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 4 | **Kiểm tra quyền sở hữu PDF** <br> - Dùng hai tài khoản A và B để mô tả tình huống truy cập. A được phép mở tài liệu của mình, còn B bị từ chối khi yêu cầu cùng tài liệu. <br> - Xác định dữ liệu dùng để kiểm quyền: danh tính từ JWT và chủ sở hữu đã lưu của tài liệu. | [07/10/2026](#thứ-tư-07102026) | 07/10/2026 | [Luồng đăng nhập và phân quyền]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 5 | **AWS for Software & Financial Services Companies Day** <br> - Tham dự sự kiện tại Sheraton Saigon Grand Opera Hotel. Chương trình giới thiệu các ứng dụng AI trong phát triển phần mềm và workshop về Kiro, Amazon Bedrock AgentCore. | [08/10/2026](#thứ-năm-08102026) | 08/10/2026 | [Bài thu hoạch và ảnh sự kiện]({{< relref "/4-EventParticipated/4.4-Event4" >}}) |
| 6 | **Lập bảng ca kiểm thử phân quyền** <br> - Ghi kết quả mong đợi khi gọi API thiếu phiên đăng nhập, khi khách gọi chức năng quản trị và khi tài khoản yêu cầu PDF của người khác. <br> - Thêm ca đối chứng cho người dùng hợp lệ truy cập PDF của mình để kiểm tra cả luồng được phép. | [09/10/2026](#thứ-sáu-09102026) | 09/10/2026 | [Luồng đăng nhập và phân quyền]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |

## Kết quả trong tuần {#kết-quả-tuần-15}

- Lập ca đối chứng để chủ tài liệu mở đúng PDF và để một tài khoản khác yêu cầu cùng tài liệu.
- Bổ sung ca thiếu phiên và sai vai trò. Tiêu chí từ chối bao gồm việc nội dung riêng không xuất hiện trong phản hồi.

### Ghi chép theo ngày

#### Thứ Hai (05/10/2026)

Tôi vẽ từ nút đăng nhập qua Cognito rồi lần callback trở về ứng dụng. Trên hình, tôi đánh dấu lúc trình duyệt gửi JWT và bước API Gateway xác minh JWT trước khi chuyển yêu cầu tới Lambda.

Đi được tới giao diện là một mốc. Khi gọi API để xem PDF, tôi còn cần nhìn danh tính trong yêu cầu và tài liệu thuộc tài khoản nào. Tôi đưa hai bước đó vào các ca kiểm tra riêng.

#### Thứ Ba (06/10/2026)

Tôi ghi quyền theo việc được làm. Khách tra cứu và thao tác trên PDF của mình. Quản trị viên có các việc liên quan tới soạn và công bố chính sách.

Nút bị ẩn trên giao diện giúp khách bớt gặp thao tác không dành cho mình. Phần backend vẫn phải kiểm quyền ở chỗ nhận yêu cầu. Khi lập ca thử, tôi chú ý thử hành động thực tế ở API, bên cạnh việc xem giao diện hiển thị ra sao.

#### Thứ Tư (07/10/2026)

Tôi đặt hai tình huống dùng cùng một tài liệu. A là chủ sở hữu và được mở. B đã đăng nhập nhưng tài liệu đang thuộc về A nên tôi mong yêu cầu bị từ chối.

Giá trị tôi đem ra so là danh tính đã xác minh từ JWT với chủ sở hữu trong hồ sơ tài liệu. Giữ nguyên mã tệp trong hai ca giúp tôi nhìn rõ khác biệt do người gửi yêu cầu.

#### Thứ Năm (08/10/2026)

Tôi tham dự ngày hội AWS dành cho doanh nghiệp phần mềm và tài chính tại Sheraton Saigon. Trong các phần Kiro và Bedrock AgentCore, tôi ghi lại cách chia việc xây dựng và vận hành một ứng dụng AI thành những bước có thể theo dõi.

Về dự án, phần tôi liên hệ trong tuần là ghi rõ người nào được thực hiện hành động nào và kết quả gì cần quan sát khi làm thử.

#### Thứ Sáu (09/10/2026)

Tôi lập các ca thiếu phiên, sai vai trò, mở PDF của người khác và một ca chủ tài liệu truy cập được. Ca cuối cho tôi kết quả đối chứng khi đọc ba ca bị chặn.

Với mỗi ca tôi ghi tài khoản dùng để thử, hành động, tài liệu nếu có và kết quả mong đợi. Tuần này tôi đang soạn cách kiểm. Kết quả chạy thực tế được ghi theo ngày và môi trường ở các tuần sau.

### Ghi chú thực hành

#### Bốn tình huống kiểm quyền ở API {#bốn-ca-em-định-dùng-để-coi-quyền-ở-api}

Tôi giữ nguyên tài liệu ở hai ca A và B để thay đúng một yếu tố là tài khoản gửi yêu cầu. Bảng này ghi kết quả mong đợi lúc thiết kế.

| Ca thử | Kết quả tôi mong đợi |
|---|---|
| Chưa đăng nhập, mở một PDF riêng | API yêu cầu phiên hợp lệ |
| A đã đăng nhập, mở PDF của mình | API cho truy cập đúng tài liệu |
| B đã đăng nhập, yêu cầu cùng PDF của A | API chặn truy cập vào tệp của A |
| Khách thử thực hiện thao tác công bố chính sách | API chặn thao tác cần quyền quản trị |

Lúc xem kết quả, tôi lưu tình huống với tài khoản thử và tài liệu, rồi để ý lượt từ chối có trả nội dung tệp ra ngoài hay không. Tôi có cả ca được phép làm đối chứng để kiểm người dùng hợp lệ vẫn sử dụng được tính năng.

#### Kiểm tra cả mã trạng thái và nội dung phản hồi {#em-thêm-một-bước-đọc-kết-quả-phân-quyền}

Ở ca dùng tài khoản B mở tài liệu của A, tôi xem cả mã phản hồi lẫn nội dung trả về. Nếu API báo lỗi mà vẫn để lộ tên tệp hoặc một đoạn chữ thì tôi vẫn ghi là chưa đạt. Để biết mình đã chọn đúng tài liệu và tuyến, tôi dùng lượt mở thành công của A làm đối chứng. Tôi giữ đây là tiêu chí của ca thử để khi chạy còn biết cần lưu bằng chứng gì.

{{< worklog-navigation >}}
