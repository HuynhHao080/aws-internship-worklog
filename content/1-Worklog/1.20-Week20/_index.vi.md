---
title: "Nhật ký Tuần 20"
menuTitle: "Nhật ký Tuần 20"
date: 2026-11-15
weight: 20
chapter: false
pre: " <b> 1.20. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-20}

- Rà các thao tác khôi phục chính sách, xử lý yêu cầu hỗ trợ và hỏi tiếp từ lịch sử trước khi bàn giao.
- Ghi lại kết quả kiểm thử trên máy và các hạng mục cần xác nhận trên AWS.

## Công việc trong tuần {#công-việc-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 4 | **Rà điều hướng và lịch sử hỏi đáp** <br> - Đối chiếu thay đổi bố cục, tìm lại cuộc trò chuyện và mở nguồn. | [11/11/2026](#thứ-tư-11112026) | 11/11/2026 | [Xem commit liên quan](https://github.com/HuynhHao080/aws-policy-assistant/commit/e079857294ebc079fc1b6a024be230bed915cad0) |
| 5 | **Khôi phục chính sách để rà soát** <br> - Mở mục Bản công bố trước trong trình quản trị và khôi phục nội dung đó thành bản nháp. <br> - Bản đang công bố tiếp tục phục vụ khách cho đến khi quản trị viên công bố bản thay thế. <br><br> **Rà luồng hỗ trợ và lịch sử hỏi đáp** <br> - Kiểm tra bộ lọc yêu cầu theo trạng thái mở hoặc đã có phản hồi. Nhân viên có thể ưu tiên yêu cầu chờ lâu trong các trang đã tải. <br> - Rà thao tác hỏi tiếp từ lịch sử, đối chiếu đoạn trích, tải câu trả lời dạng TXT và xem lại bản nháp yêu cầu hỗ trợ trước khi gửi. <br><br> **Kiểm thử và ghi chú bàn giao** <br> - Ghi nhận 341 kiểm thử Python và 86 kiểm thử giao diện đạt trên máy. Có 11 ca kiểm thử trực tiếp được bỏ qua trong lượt này. <br> - Ghi riêng các mục cần xác nhận trên AWS gồm phản hồi từ mô hình thật, email khôi phục và cảnh báo vận hành. | [12/11/2026](#thứ-năm-12112026) | 12/11/2026 | [Hồ sơ phát hành và bàn giao]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) |

## Kết quả trong tuần {#kết-quả-tuần-20}

- Đối chiếu cách đưa một bản chính sách cũ về bản nháp và mở lại dẫn nguồn từ lịch sử hỏi đáp.
- Hồ sơ tuần ghi 341 ca Python và 86 ca giao diện đạt trên máy. Các bước liên quan đến mô hình, email khôi phục và cảnh báo cần bằng chứng AWS riêng.

[Hồ sơ khôi phục và hỗ trợ]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}})

### Ghi chép theo ngày

#### Thứ Tư (11/11/2026)

**Rà điều hướng và lịch sử hỏi đáp.** Hồ sơ mã nguồn ngày 11/11 ghi phần điều hướng được chỉnh lại cho màn hình nhỏ và lịch sử có thể tìm kiếm để dùng tiếp. Tôi gom các điểm cần xem thành một đường đi: mở lịch sử, tìm đúng cuộc trò chuyện rồi mở lại nguồn đã dẫn. Cách ghi này giúp tôi bắt lỗi liên kết hoặc trạng thái giao diện ngay cả khi câu trả lời đã lưu từ một lượt trước.

[Xem commit liên quan](https://github.com/HuynhHao080/aws-policy-assistant/commit/e079857294ebc079fc1b6a024be230bed915cad0)

#### Thứ Năm (12/11/2026)

Tôi mở lại luồng khôi phục từ bản công bố trước rồi xem bản đó được đưa vào bản nháp như thế nào. Khách vẫn đọc bản hiện hành cho đến khi người quản trị rà xong và công bố nội dung thay thế.

Ở phần hỗ trợ và lịch sử, tôi rà lọc yêu cầu, hỏi tiếp, mở đoạn trích và tải TXT. Hồ sơ tuần này ghi 341 ca Python và 86 ca giao diện đạt trên máy. Mô hình, email khôi phục và cảnh báo còn thuộc nhóm việc phải có bằng chứng AWS nếu muốn kết luận.

### Ghi chú thực hành

#### Ví dụ khôi phục phiên bản chính sách {#ví-dụ-em-dùng-để-rà-việc-khôi-phục-chính-sách}

Tôi giả sử bản hiện hành vẫn đang phục vụ khách, còn quản trị viên muốn lấy nội dung bản trước về để sửa thêm. Bước đầu tôi chọn khôi phục thành bản nháp và xem ở phía quản trị nội dung có đúng bản đã chọn không. Tiếp đó tôi xem khách đang thấy bản nào trước khi có hành động công bố mới.

Ở phần hỗ trợ, tôi cũng dùng câu hỏi theo từng vai: khách cần tìm việc của mình, còn nhân viên cần biết việc nào đang chờ lâu trong những trang đã tải. Khi đọc kết quả, tôi ghi đúng phạm vi của mỗi lượt, như lọc yêu cầu, mở đoạn trích hay tải TXT. Với dịch vụ ngoài ứng dụng như email và cảnh báo, tôi giữ chỗ để đối chiếu bằng chứng riêng nếu có.

#### Kiểm tra nguồn từ lịch sử hỏi đáp {#em-nối-lịch-sử-hỏi-đáp-với-trang-nguồn}

Khi mở lại một câu trả lời cũ, tôi muốn còn biết nó đã dựa vào tài liệu nào. Tôi sẽ kiểm bằng cách vào lịch sử, mở câu trả lời, bấm nguồn và xem tên tệp, số trang. Nếu tài liệu không còn được phép truy cập thì giao diện cần báo rõ, để người dùng hiểu vì sao không mở được và cũng không thấy nội dung ngoài quyền.

{{< worklog-navigation >}}
