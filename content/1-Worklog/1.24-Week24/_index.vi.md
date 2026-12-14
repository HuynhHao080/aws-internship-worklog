---
title: "Nhật ký Tuần 24"
menuTitle: "Nhật ký Tuần 24"
date: 2026-12-07
weight: 24
chapter: false
pre: " <b> 1.24. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-24}

- Hoàn thiện tài liệu Việt–Anh và chuẩn bị trình bày luồng PolicyOS AI từ PDF đến dẫn nguồn.

## Công việc trong tuần {#công-việc-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 3 | **Chốt biên bản bản R7-RC2 công khai** <br> - Đối chiếu bản giao diện, kiểm tra khách và kết quả `/health` đã lưu. | [08/12/2026](#thứ-ba-08122026) | 08/12/2026 | [Workshop cuối kỳ]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 5 | **Hoàn thiện kịch bản kiểm độ bền cho SS1** <br> - Rà Worker hết thời gian, kết quả ghi S3 chưa rõ và cách lần dấu qua các dịch vụ. | [10/12/2026](#thứ-năm-10122026) | 10/12/2026 | [Xem commit liên quan](https://github.com/HuynhHao080/aws-policy-assistant/commit/19d15c0bcffc71fe2803de2928889b0e641c264e) |
| 6 | **Ghi kết quả nghiệm thu riêng của SS1** <br> - Đối chiếu kết quả ứng dụng, cấu hình API và xác nhận thư cảnh báo. | [11/12/2026](#thứ-sáu-11122026) | 11/12/2026 | [Xem commit liên quan](https://github.com/HuynhHao080/aws-policy-assistant/commit/8d52458ca378d666d7d89ccf3c9820a2082e19f8) |
| 7 | **Sắp minh chứng AWS Console để trình bày** <br> - Chọn tám ảnh theo nhóm tài nguyên và liên hệ với các bước trong sơ đồ. | [12/12/2026](#thứ-bảy-12122026) | 12/12/2026 | [Hồ sơ nộp]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) |
| CN | **Rà lại Worklog Việt–Anh** <br> - Bổ sung các mốc có nguồn, kiểm lại cách ghi 30/11 và hạn nộp cuối kỳ. | [13/12/2026](#chủ-nhật-13122026) | 13/12/2026 | [Mục lục Worklog](../) |

## Kết quả trong tuần {#kết-quả-tuần-24}

- Rà Worklog, Workshop Việt–Anh, minh chứng và phần trình bày để chuẩn bị cho hạn nộp cuối kỳ **15/12/2026**.
- Ghi riêng hai môi trường. Stack nghiệm thu SS1 đạt **63/63** theo hồ sơ nghiệm thu, còn R7-RC2 công khai có phạm vi kiểm riêng và điểm đối chiếu nghiêm ngặt **60/63**.

[Hồ sơ bàn giao]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}})

### Ghi chép theo ngày

#### Thứ Ba (08/12/2026)

**Chốt biên bản bản R7-RC2 công khai.** Tôi lấy biên bản R7-RC2 ngày 08/12 để ghi rõ bản công khai đã được kiểm những gì. Màn hình khách và phản hồi `/health` thuộc phần kiểm nhanh sau khi phát hành. Khi hướng dẫn làm thử trong Workshop, tôi để minh chứng mở nguồn và độ chính xác câu trả lời ở từng ca riêng, vì một lượt kiểm nhanh trang khách không cho thấy một số bước đó.

[Workshop cuối kỳ]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

#### Thứ Năm (10/12/2026)

**Hoàn thiện kịch bản kiểm độ bền cho SS1.** Tôi rà kịch bản Worker hết thời gian xử lý và ca ứng dụng chưa biết kết quả ghi lên S3. Tôi ghi trước bằng chứng nào cần nối với cùng một tài liệu, từ lúc nhận việc cho tới khi kiểm lại trạng thái. Nhờ vậy lúc trình bày, tôi có thể giải thích hệ thống xử lý lần chạy gián đoạn dựa vào những gì đã lưu.

[Xem commit liên quan](https://github.com/HuynhHao080/aws-policy-assistant/commit/19d15c0bcffc71fe2803de2928889b0e641c264e)

#### Thứ Sáu (11/12/2026)

**Ghi kết quả nghiệm thu riêng của SS1.** Hồ sơ của stack nghiệm thu riêng ghi **63/63 PASS** sau khi đối chiếu thư cảnh báo SNS đến hộp thư với lần chuyển trạng thái CloudWatch. Tôi ghi kèm commit ứng dụng và cấu hình **56 tuyến, 55 tuyến dùng JWT**. Kết quả này thuộc môi trường SS1 riêng. Bản R7-RC2 công khai vẫn có ma trận và phạm vi kiểm khác.

[Xem commit liên quan](https://github.com/HuynhHao080/aws-policy-assistant/commit/8d52458ca378d666d7d89ccf3c9820a2082e19f8)

#### Thứ Bảy (12/12/2026)

**Sắp minh chứng AWS Console để trình bày.** Tôi đối chiếu bộ ảnh Console đã lưu của stack SS1. Hồ sơ ghi đủ tám ảnh chính. Khi chuẩn bị mở ảnh, tôi chọn ảnh theo câu hỏi mình muốn giải thích: tài nguyên nằm ở đâu, API bảo vệ tuyến nào, hay hàng đợi xử lý thế nào. Với hành vi như nhận được email cảnh báo, tôi dẫn sang biên bản nghiệm thu vì ảnh cấu hình chỉ cho thấy phần thiết lập.

[Hồ sơ nộp]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}})

#### Chủ nhật (13/12/2026)

**Rà lại Worklog Việt–Anh.** Tôi đối chiếu hai bản Worklog với hồ sơ phát hành, kiểm thử và nghiệm thu. Tôi ghi ngày nộp sơ đồ XML **30/11/2026** và hạn cuối **15/12/2026** ở hai mốc riêng.

[Mục lục Worklog](../)

### Ghi chú thực hành

#### Đối chiếu hồ sơ trước hạn nộp 15/12 {#em-chốt-hồ-sơ-trước-ngày-nộp-1512}

Tôi chia phần rà cuối theo đúng thứ tự khi mở hồ sơ. Tôi xem **Worklog Việt–Anh** để chọn mốc kỹ thuật cần kể, mở **Workshop** để kiểm trình tự làm thử, rồi đối chiếu **sơ đồ và dự toán** với phạm vi tôi định trình bày. Hạn nộp cuối kỳ là **15/12/2026**.

Khi giới thiệu kết quả, tôi sẽ nói rõ môi trường đang nói tới. Hồ sơ nghiệm thu lịch sử của stack **SS1** ghi **63/63 PASS**. Bản **R7-RC2** công khai có phạm vi kiểm khác và hồ sơ đối chiếu nghiêm ngặt ghi **60/63**. Tôi dùng một ca PDF đã kiểm để chỉ cách mở đúng trang và đọc điều khoản, rồi mở hồ sơ tương ứng nếu anh/chị muốn xem chi tiết. [Workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) · [Hồ sơ bàn giao]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}})

#### Các bước trình bày ca hỏi đáp có dẫn nguồn {#em-chọn-đường-đi-ngắn-cho-buổi-trình-bày}

Tôi sẽ mở Workshop trước, giới thiệu tài liệu mẫu rồi đi qua một ca có dẫn nguồn. Tới lúc mở trang PDF, tôi dừng lại ở điều khoản để người xem tự đọc được con số và đơn vị. Nếu chuyển sang kết quả SS1, tôi mở biên bản riêng để giải thích môi trường nghiệm thu và bản ứng dụng đi cùng kết quả đó. Tôi dùng các mốc này cho phần chuẩn bị trước hạn nộp.

[Mở video và bài tự kiểm dẫn nguồn]({{< relref "/5-Workshop/5.8-Evidence#tu-kiem-dan-nguon" >}}). Khi thử trình bày, đọc cả điều kiện và đơn vị trên PDF trước khi chuyển sang màn hình giải thích kiến trúc.

{{< worklog-navigation >}}
