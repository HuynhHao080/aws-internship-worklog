---
title: "Nhật ký Tuần 23"
menuTitle: "Nhật ký Tuần 23"
date: 2026-11-30
weight: 23
chapter: false
pre: " <b> 1.23. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-23}

- Rà luồng hỏi đáp và chuẩn bị giải thích các giả định chi phí của PolicyOS AI.

## Công việc trong tuần {#công-việc-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Nộp sơ đồ kiến trúc và rà hồ sơ** <br> - Nộp sơ đồ dạng XML. Rà liên kết Worklog, Workshop Việt–Anh, dự toán và chuẩn bị trình bày ca mở dẫn nguồn. | [30/11/2026](#thứ-hai-30112026) | 30/11/2026 | [Workshop cuối kỳ]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) <br> [Hồ sơ nộp]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) |
| 4 | **Chốt mốc bản ứng viên phát hành** <br> - Đối chiếu commit ứng viên với các ca đăng nhập và mở nguồn cần giữ khi bàn giao. | [02/12/2026](#thứ-tư-02122026) | 02/12/2026 | [Xem commit liên quan](https://github.com/HuynhHao080/aws-policy-assistant/commit/2403a6ed2054627f680e997bd5449f2b2b8f1d09) |
| 6 | **Bổ sung bằng chứng ràng buộc đúng phiên bản PDF** <br> - Ghi cách ứng dụng giữ mã phiên bản S3 và SHA-256 sau khi xác nhận tải. | [04/12/2026](#thứ-sáu-04122026) | 04/12/2026 | [Xem commit liên quan](https://github.com/HuynhHao080/aws-policy-assistant/commit/62ec56a5fc52014fbfb6a92b288366ca25b960e8) |
| 7 | **Tham dự AWS re:Invent 2026 Watch & Build Party** <br> - Theo dõi phần chia sẻ về Kiro và phần thử thách xây dựng ứng dụng full-stack trong 90 phút tại văn phòng AWS TP.HCM. | [05/12/2026](#thứ-bảy-05122026) | 05/12/2026 | [Bài thu hoạch và ảnh sự kiện]({{< relref "/4-EventParticipated/4.6-Event6" >}}) |

## Kết quả trong tuần {#kết-quả-tuần-23}

- Nộp sơ đồ kiến trúc dạng XML ngày **30/11/2026** và rà hồ sơ chuẩn bị bàn giao.
- Nối các mốc phát hành đầu tháng 12 với hồ sơ kiểm thử, gồm phần R6 xác nhận đúng VersionId và SHA-256 trước khi gửi PDF đi xử lý.
- Tham dự AWS re:Invent 2026 Watch & Build Party ngày **05/12/2026**.

[Dự toán và giả định chi phí]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}})

### Ghi chép theo ngày

#### Thứ Hai (30/11/2026)

Ngày 30/11 tôi rà mục lục 24 tuần, hai bản Workshop, sơ đồ, dự toán và các tệp sẽ dùng trong hồ sơ. Khi chuẩn bị phần trình bày, tôi tập đi từ câu trả lời tới trang nguồn và đoạn chữ được đánh dấu.

Phần tôi nộp hôm đó là sơ đồ kiến trúc dưới dạng XML. Tôi tiếp tục rà Worklog và Workshop cho hạn nộp cuối kỳ 15/12/2026.

#### Thứ Tư (02/12/2026)

**Chốt mốc bản ứng viên phát hành.** Tôi ghi mốc bản ứng viên 02/12 vào [hồ sơ đã rà cuối Tuần 22]({{< relref "/1-Worklog/1.22-Week22#chủ-nhật-29112026" >}}). Khi đọc biên bản kiểm, tôi ghi kèm bản ứng dụng và phạm vi của từng ca. Ví dụ kết quả mở nguồn có từ bản cũ thì tôi giữ đúng mốc của nó, để người đọc biết khi nào cần kiểm lại thay vì đem nguyên kết quả đó sang bản mới.

[Xem commit liên quan](https://github.com/HuynhHao080/aws-policy-assistant/commit/2403a6ed2054627f680e997bd5449f2b2b8f1d09)

#### Thứ Sáu (04/12/2026)

**Bổ sung bằng chứng ràng buộc đúng phiên bản PDF.** Tôi đọc thay đổi R6 về gửi xử lý PDF theo đúng phiên bản đã tải. Máy chủ đối chiếu phiên bản cùng mã SHA-256 rồi lưu chúng để gửi tệp phù hợp cho bước xử lý. Tôi ghi ví dụ nếu cùng một tên tệp có hai lần tải thì phải xác định đúng phiên bản, vì chỉ nhìn tên tệp không cho biết đoạn chữ được lấy từ lần tải nào.

[Xem commit liên quan](https://github.com/HuynhHao080/aws-policy-assistant/commit/62ec56a5fc52014fbfb6a92b288366ca25b960e8)

#### Thứ Bảy (05/12/2026)

Tôi dự **AWS re:Invent 2026 Watch & Build Party** tại văn phòng AWS, tầng 26 Bitexco. Sau phần xem lại nội dung về Kiro, chương trình chuyển sang Build Time với đề bài làm một ứng dụng full-stack trong 90 phút. Điều tôi ghi lại là nên chọn một luồng chính trước và chừa thời gian chạy thử từ đầu đến cuối.

[Bài thu hoạch và ảnh sự kiện]({{< relref "/4-EventParticipated/4.6-Event6" >}})

### Ghi chú thực hành

#### Đọc hồ sơ kiểm thử cùng phần dự toán {#em-ghi-kết-quả-thử-cạnh-phần-dự-toán-ra-sao}

Tôi chia một dòng ghi kết quả thành ca thử, môi trường, điều thấy được và nguồn để mở lại. Ví dụ với phiên đã hết hạn, tôi muốn biết thao tác nào bị chặn và giao diện báo gì. Với PDF đang chờ xử lý, tôi xem trạng thái hiện tại và chỗ cần kiểm bước sau. Một dòng có đủ thông tin giúp tôi trả lời câu hỏi buổi bảo vệ dễ hơn.

Ở bảng dự toán, tôi đọc số lượt dùng, lượng trang OCR và token theo cùng kịch bản. Nếu số trang tăng, tôi quay lại dòng giả định OCR để giải thích phần dự toán có thể thay đổi. Tôi sẽ trình bày đây là chi phí ước tính theo giả định của Workshop. [Dự toán chi phí]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}})

#### Ghi điều kiện kiểm thử cạnh kết quả {#em-ghi-điều-kiện-của-ca-thử-ngay-bên-cạnh-kết-quả}

Tôi bổ sung ba chi tiết vào mỗi ca cần dùng lúc bàn giao: bản ứng dụng, tài liệu hoặc tài khoản thử, và điều kiện đạt. Chẳng hạn với câu hỏi ngoài phạm vi, tôi muốn giữ điều khoản thực sự có trong nguồn cùng phản hồi đã lưu. Với dự toán chi phí, tôi cũng ghi số lượt sử dụng và số trang đang giả định để anh/chị xem lại được cách tôi tính.

{{< worklog-navigation >}}
