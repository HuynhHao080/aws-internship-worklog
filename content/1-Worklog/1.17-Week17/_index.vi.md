---
title: "Nhật ký Tuần 17"
menuTitle: "Nhật ký Tuần 17"
date: 2026-10-25
weight: 17
chapter: false
pre: " <b> 1.17. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-17}

- Đối chiếu kết quả phân quyền PDF, API và kiểm thử trình duyệt trên các môi trường tương ứng.
- Ghi nhận nội dung và phạm vi nghiệm thu câu hỏi AI có dẫn nguồn trên AWS TEST.

## Công việc trong tuần {#công-việc-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 4 | **Kiểm tra quyền sở hữu và phiên bản PDF trên máy** <br> - Đối chiếu quyền truy cập theo tài khoản sở hữu PDF. <br> - Kiểm thử tải xuống để xác nhận ứng dụng trả đúng phiên bản tệp S3 đã lưu cho tài liệu. | [21/10/2026](#thứ-tư-21102026) | 21/10/2026 | [Hồ sơ kiểm thử]({{< relref "/8-PolicyAssistant" >}}) |
| 5 | **Gom hồ sơ bàn giao thử nghiệm** <br> - Đặt báo cáo API, lần kiểm trình duyệt bị lỗi và lần kiểm lại cạnh nhau. | [22/10/2026](#thứ-năm-22102026) | 22/10/2026 | [Hồ sơ bàn giao]({{< relref "/5-Workshop/5.7-PolicyAssistant" >}}) |
| 6 | **Kiểm thử API/SDK và giao diện** <br> - Ghi nhận 19 ca đạt trong đợt B4 API/SDK. <br> - Đối chiếu riêng kết quả trình duyệt: B5 ban đầu thất bại. Đợt kiểm tra lại B5-R7 ghi nhận 10 ca đạt. | [23/10/2026](#thứ-sáu-23102026) | 23/10/2026 | [Hồ sơ kiểm thử]({{< relref "/8-PolicyAssistant" >}}) |
| 7 | **Chuẩn bị hạ tầng AI Pilot** <br> - Triển khai hạ tầng AI Pilot trên AWS TEST trong khi chức năng AI vẫn tắt. <br> - Kiểm tra trạng thái triển khai để làm cơ sở cho bước nghiệm thu riêng ngày 25/10. | [24/10/2026](#thứ-bảy-24102026) | 24/10/2026 | [Biên bản AI Pilot]({{< relref "/1-Worklog/1.26-PolicyAssistantPilot" >}}) |
| CN | **Nghiệm thu câu hỏi AI có dẫn nguồn** <br> - Đối chiếu câu trả lời của câu hỏi mẫu về hoàn tiền với chính sách POL-001. Câu trả lời nêu đúng thời hạn 30 ngày và dẫn về chính sách tương ứng. <br> - Kết quả áp dụng cho tài khoản kiểm thử được cấp quyền và câu hỏi mẫu đã ghi trong biên bản. | [25/10/2026](#chủ-nhật-25102026) | 25/10/2026 | [Biên bản AI Pilot]({{< relref "/1-Worklog/1.26-PolicyAssistantPilot" >}}) |

## Kết quả trong tuần {#kết-quả-tuần-17}

- Tách kết quả API/SDK, lượt kiểm trình duyệt gặp lỗi tải tệp và lượt kiểm lại. Hồ sơ lượt kiểm lại ghi 10 ca đạt.
- Đối chiếu một câu hỏi mẫu có đáp án 30 ngày trong POL-001 trên AWS TEST. Kết quả gắn với đúng ca và nguồn đã thử.

[Biên bản AI Pilot]({{< relref "/1-Worklog/1.26-PolicyAssistantPilot" >}})

### Ghi chép theo ngày

#### Thứ Tư (21/10/2026)

Trong ca chạy trên máy, tôi đối chiếu quyền của tài khoản đang mở PDF với chủ sở hữu đã ghi. Phần tải xuống cho tôi thêm một chỗ để xem tệp trả về có đúng phiên bản S3 của tài liệu đó không.

Tôi ghi rõ phạm vi chạy trên máy để lúc xem lại có thể tách ca kiểm code và ca thực hiện trên AWS TEST.

#### Thứ Năm (22/10/2026)

**Gom hồ sơ bàn giao thử nghiệm.** Tôi rà hồ sơ bàn giao trên máy và xếp ba lượt kiểm theo thứ tự: API/SDK, trình duyệt lần đầu, rồi trình duyệt sau khi thử lại. Hồ sơ ghi lần đầu gặp lỗi ở bước tải tệp, còn lượt kiểm sau ghi 10 ca đạt. Tôi giữ kết quả của cả hai để lúc giải thích còn chỉ ra được bước nào từng bị vướng. Mốc này là tổng hợp bằng chứng đã lưu, chưa có lượt thử AWS mới.

[Hồ sơ bàn giao]({{< relref "/5-Workshop/5.7-PolicyAssistant" >}})

#### Thứ Sáu (23/10/2026)

Tôi ghi riêng 19 ca API/SDK đạt trong đợt B4, lần B5 trên trình duyệt bị lỗi và 10 ca đạt trong lượt kiểm lại B5-R7.

Khi tổng hợp, tôi giữ nguyên cả lần chưa đạt và lần kiểm lại. Hai dòng này giúp tôi theo được lúc nào API có kết quả, lúc nào giao diện mới có bằng chứng riêng.

#### Thứ Bảy (24/10/2026)

Ngày 24/10, hồ sơ ghi hạ tầng AI Pilot đã được chuẩn bị trên AWS TEST trong lúc tính năng AI còn tắt.

Tôi để mốc này ở phần triển khai hạ tầng. Ca đối chiếu câu trả lời cần tài khoản thử và câu hỏi đã chọn nên được ghi ở ngày kế tiếp.

#### Chủ nhật (25/10/2026)

Ngày 25/10, tôi đối chiếu câu trả lời mẫu về hoàn tiền với thời hạn 30 ngày và nguồn POL-001. Phạm vi là câu hỏi trong biên bản và tài khoản thử được cấp quyền.

Khi đọc lại, tôi nhìn cùng lúc ba phần gồm câu hỏi đã dùng, con số ứng dụng trả và chính sách được dẫn. Một lần khớp cả ba phần là bằng chứng rõ cho ca đó.

### Ghi chú thực hành

#### Đọc bằng chứng theo từng đợt kiểm thử {#đọc-bằng-chứng-theo-từng-đợt-kiểm-thử}

Tuần này tôi có nhiều mốc gần nhau nên tôi ghi lại để khỏi lấy kết quả của lượt sau thay cho lượt trước.

| Mốc | Điều hồ sơ ghi nhận |
|---|---|
| API/SDK B4 | 19 ca đạt |
| Trình duyệt B5 | Lượt đầu chưa đạt |
| Trình duyệt B5-R7 | 10 ca đạt trong lượt kiểm lại |
| AWS TEST 24/10 | Chuẩn bị hạ tầng AI Pilot, tính năng AI còn tắt |
| AWS TEST 25/10 | Câu hỏi mẫu khớp thời hạn 30 ngày với nguồn POL-001 |

Nếu cần kể lại ca AI Pilot, tôi đưa kèm đúng câu hỏi và tên nguồn. Một người đọc hồ sơ có thể kiểm mốc triển khai và mốc kiểm câu trả lời ở hai dòng riêng. [Biên bản AI Pilot]({{< relref "/1-Worklog/1.26-PolicyAssistantPilot" >}})

#### Bài học từ lượt kiểm trình duyệt bị dừng {#em-ghi-lại-bài-học-từ-lượt-trình-duyệt-bị-dừng}

Nếu lỗi xảy ra sau khi ứng dụng mở phiên tải mà trước khi S3 nhận tệp, tôi cần xem đúng bước chuyển đó. Đếm những ca API đã đạt giúp tôi biết phần nào còn hoạt động. Tôi vẫn giữ lượt lỗi trình duyệt làm căn cứ để đọc lại vì đó là đường đi thực tế của người dùng khi bấm tải.

{{< worklog-navigation >}}
