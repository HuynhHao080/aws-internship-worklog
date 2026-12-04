---
title: "Nhật ký Tuần 22"
menuTitle: "Nhật ký Tuần 22"
date: 2026-11-29
weight: 22
chapter: false
pre: " <b> 1.22. </b> "
---

### Mục tiêu Tuần 22:

- Kiểm tra trạng thái staging R3 và đối chiếu khả năng mở đúng trang PDF từ câu trả lời trên bản công khai.

### Công việc trong tuần:

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 4 | **Kiểm tra staging R3** <br> - Đối chiếu trạng thái CloudFormation `UPDATE_COMPLETE` trong hồ sơ R3. <br> - Ghi nhận `/health` trả `200` và `/me` trả `401` khi chưa đăng nhập. | 25/11/2026 | 25/11/2026 |  |
| 6 | **Kiểm tra câu trả lời có dẫn nguồn PDF** <br> - Đối chiếu câu trả lời trên bản công khai với PDF chính sách 11 trang đã được phép dùng. <br> - Xác nhận dẫn nguồn chỉ đúng trang 2 của tài liệu. | 27/11/2026 | 27/11/2026 | [Workshop cuối kỳ]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 7–CN | **Kiểm tra lại dẫn nguồn và hoàn thiện workshop** <br> - Ngày 28/11, mở lại câu trả lời đã lưu, đối chiếu câu được đánh dấu và mở toàn bộ văn bản trang nguồn. <br> - Trong đợt 28–29/11, hồ sơ ghi 490 kiểm thử Python và 123 kiểm thử giao diện đạt trên máy. SAM build thành công sáu hàm. <br> - Tổng hợp các bước thực hành và bằng chứng vào workshop Việt–Anh. | 28/11/2026 | 29/11/2026 | [Workshop cuối kỳ]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) <br> [Bằng chứng dẫn nguồn PDF](/aws-internship-worklog/evidence/fcaj-final-citation.json) |

### Kết quả Tuần 22:

#### Thứ Tư (25/11/2026)

- Đối chiếu trạng thái UPDATE_COMPLETE của staging R3 trong hồ sơ CloudFormation.
- Ghi riêng kết quả kiểm tra kết nối API và yêu cầu thông tin tài khoản không có phiên đăng nhập.

#### Thứ Sáu (27/11/2026)

- Theo dõi câu trả lời trên bản công khai cho một PDF chính sách 11 trang đã được phép dùng.
- Đối chiếu dẫn nguồn với trang 2 để kiểm tra đúng tài liệu và đúng trang.

#### Thứ Bảy–Chủ nhật (28/11/2026–29/11/2026)

- Ngày 28/11, mở lại câu trả lời đã lưu, xem câu được đánh dấu và đọc toàn bộ trang để đối chiếu ngữ cảnh.
- Hồ sơ đợt 28–29/11 ghi 490 kiểm thử Python đạt, 123 kiểm thử giao diện đạt và SAM build sáu hàm. Workshop Việt–Anh tập hợp các bước cùng bằng chứng.
