---
title: "Nhật ký Tuần 18"
menuTitle: "Nhật ký Tuần 18"
date: 2026-11-01
weight: 18
chapter: false
pre: " <b> 1.18. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-18}

- Hoàn thiện luồng quản trị từ lưu bản nháp, công bố đến ngừng công bố chính sách.
- Kiểm tra quyền truy cập của tài khoản khách và cách xử lý khi hai lượt chỉnh sửa xung đột.

## Công việc trong tuần {#công-việc-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 6 | **Danh mục quản trị và trình chỉnh sửa** <br> - Bổ sung danh mục có tìm kiếm theo mã, tiêu đề và danh mục chính sách, kèm phân trang. <br> - Mở một chính sách trong trình chỉnh sửa, lưu thay đổi vào bản nháp và đối chiếu với bản đang công bố. Khách vẫn xem nội dung đã công bố trong lúc quản trị viên chỉnh sửa. <br><br> **Công bố và ngừng công bố chính sách** <br> - Kiểm tra các thao tác công bố, ngừng công bố, công bố lại và hủy bản nháp. <br> - Xác nhận thao tác lưu nháp giữ nguồn ở chế độ quản trị. Sau khi công bố, chính sách có thể xuất hiện trong tra cứu. Sau khi ngừng công bố, chính sách được loại khỏi nguồn trả lời. <br><br> **Kiểm tra quyền và xung đột khi lưu** <br> - Đối chiếu ca truy cập bằng tài khoản khách để xác nhận bản nháp không xuất hiện trong danh sách, trang chi tiết hoặc kết quả tra cứu. <br> - Kiểm thử tình huống hai lượt chỉnh sửa cùng một chính sách. Hệ thống từ chối lượt lưu dùng phiên bản cũ để giữ thay đổi đã lưu. <br> - Ghi nhận 16 ca HTTP đạt trên AWS. Luồng chỉnh sửa, xem trước và công bố trên trình duyệt được kiểm tra riêng trên máy với dữ liệu thử. | [30/10/2026](#thứ-sáu-30102026) | 30/10/2026 | [Báo cáo kiểm tra luồng quản trị](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/admin-verification.md) |
| 7 | **FCAJ Community Day** <br> - Tham dự trực tiếp tại Bitexco Financial Tower và theo dõi các phiên AWS Lambda Web Functions, Amazon SQS và chia sẻ kinh nghiệm thực tập. <br> - Liên hệ vai trò của Lambda trong xử lý yêu cầu web với cách SQS đưa công việc sang xử lý nền. | [31/10/2026](#thứ-bảy-31102026) | 31/10/2026 | [Bài thu hoạch và ảnh sự kiện]({{< relref "/4-EventParticipated/4.5-Event5" >}}) |

## Kết quả trong tuần {#kết-quả-tuần-18}

- Theo dõi bản nháp, bản công bố, thao tác ngừng công bố và công bố lại từ phía khách lẫn phía quản trị.
- Hồ sơ AWS ghi 16 ca HTTP đạt, gồm chặn khách đọc nháp và chặn ghi đè bằng bản chỉnh sửa cũ. Giao diện được kiểm với dữ liệu thử trên máy.

[Bằng chứng về hiệu lực và nguồn chính sách]({{< relref "/5-Workshop/5.7-PolicyAssistant/PolicyValidity" >}})

### Ghi chép theo ngày

#### Thứ Sáu (30/10/2026)

Tôi xem việc lưu bản nháp và việc thay nội dung khách tra được thành hai mốc. Khi quản trị viên lưu bản nháp, tôi vẫn đối chiếu kết quả khách thấy với bản đang công bố. Tôi rà thêm các bước ngừng công bố, công bố lại và hủy bản nháp.

Hồ sơ ghi 16 ca HTTP đạt trên AWS, trong đó có ca khách bị chặn đọc bản nháp và ca lưu cũ bị chặn ghi đè. Phần giao diện dùng dữ liệu thử trên máy. Tôi giữ hai phạm vi này riêng để người đọc biết mỗi đợt kiểm được phần nào.

#### Thứ Bảy (31/10/2026)

Tôi dự FCAJ Community Day tại Bitexco và theo dõi các phiên Lambda Web Functions, SQS cùng phần chia sẻ kinh nghiệm thực tập.

Điểm tôi dùng để liên hệ với dự án là phần nhận yêu cầu web có thể trả trạng thái sớm, còn việc cần nhiều thời gian có thể nằm trong hàng đợi. Nhờ vậy tôi có cách giải thích vì sao trang PDF theo dõi trạng thái xử lý nền.

### Ghi chú thực hành

#### Nội dung khách thấy trong lúc quản trị viên soạn nháp {#khách-thấy-bản-nào-khi-quản-trị-viên-đang-soạn}

Ví dụ tôi đặt một chính sách đã công bố cạnh một bản nháp mới. Sơ đồ này chỉ luồng biên tập và nguồn mà khách thấy qua từng bước.

{{< mermaid >}}
graph TD
  A["Khách đọc bản đã công bố"] --> B["Quản trị viên lưu bản nháp"]
  B --> C["Khách vẫn đọc bản hiện hành"]
  C --> D["Quản trị viên công bố bản mới"]
  D --> E["Khách tra cứu bản mới"]
  E --> F["Quản trị viên ngừng công bố"]
  F --> G["Nguồn rời khỏi phạm vi tra cứu của khách"]
{{< /mermaid >}}

Tôi xem hai lượt tra cứu quanh thời điểm công bố để biết khách thấy nội dung nào. Nếu ca thử đang kiểm lưu bản nháp, điều cần xác nhận ở phía khách là nội dung công bố vẫn như trước. Với ca chỉnh sửa đồng thời, tôi đưa cả lượt lưu cũ vào phạm vi kiểm để xem backend xử lý việc ghi đè ra sao.

#### Đối chiếu màn hình quản trị và màn hình khách {#em-coi-cả-phía-quản-trị-lẫn-phía-khách}

Trong luồng chỉnh chính sách, tôi chia phần kiểm thành hai vai. Quản trị viên cần thấy bản nháp mình vừa lưu. Khách cần thấy điều khoản đang công bố tại thời điểm tra. Nếu quản trị viên ngừng công bố, tôi kiểm thêm việc nguồn đó rời khỏi phạm vi hỏi đáp. Chiều ngược lại, lúc công bố lại thì tôi xem nội dung nào đã trở về. Tôi ghi một số bước này thành bài kiểm để nhìn được tác động ở cả hai màn hình.

{{< worklog-navigation >}}
