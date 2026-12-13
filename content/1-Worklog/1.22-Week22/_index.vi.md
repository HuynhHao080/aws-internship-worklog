---
title: "Nhật ký Tuần 22"
menuTitle: "Nhật ký Tuần 22"
date: 2026-11-29
weight: 22
chapter: false
pre: " <b> 1.22. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-22}

- Kiểm tra trạng thái staging R3 và đối chiếu khả năng mở đúng trang PDF từ câu trả lời trên bản công khai.

## Công việc trong tuần {#công-việc-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 4 | **Kiểm tra staging R3** <br> - Đối chiếu trạng thái CloudFormation `UPDATE_COMPLETE` trong hồ sơ R3. <br> - Ghi nhận `/health` trả `200` và `/me` trả `401` khi chưa đăng nhập. | [25/11/2026](#thứ-tư-25112026) | 25/11/2026 | [Ghi chép trong tuần về staging R3](#thứ-tư-25112026) |
| 6 | **Kiểm tra câu trả lời có dẫn nguồn PDF** <br> - Đối chiếu câu trả lời trên bản công khai với PDF chính sách 11 trang đã được phép dùng. <br> - Xác nhận dẫn nguồn chỉ đúng trang 2 của tài liệu. | [27/11/2026](#thứ-sáu-27112026) | 27/11/2026 | [Workshop cuối kỳ]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| 7 | **Kiểm tra lại dẫn nguồn PDF** <br> - Mở lại câu trả lời đã lưu, đối chiếu câu được đánh dấu và đọc toàn văn trang nguồn. | [28/11/2026](#thứ-bảy-28112026) | 28/11/2026 | [Bằng chứng dẫn nguồn PDF](/aws-internship-worklog/evidence/fcaj-final-citation.json) |
| CN | **Tổng hợp kiểm thử, Workshop và dự toán** <br> - Rà hồ sơ ngày 28–29/11, ghi nhận 490 ca Python và 123 ca giao diện đạt trên máy. SAM build thành công sáu hàm. <br> - Đối chiếu các ca đăng nhập, tải PDF, dẫn nguồn, hết phiên, thiếu quyền và chờ xử lý lâu để ghi rõ phần đã kiểm và phần còn mở. <br> - Đưa các bước thực hành và bằng chứng vào Workshop Việt–Anh, rà giả định về lượt gọi, trang OCR và token. | [29/11/2026](#chủ-nhật-29112026) | 29/11/2026 | [Workshop cuối kỳ]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) <br> [Dự toán chi phí]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}}) <br> [Hồ sơ nộp]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) |

## Kết quả trong tuần {#kết-quả-tuần-22}

- Trên bản công khai, mở trang 2 của PDF 11 trang và đối chiếu câu trả lời với đoạn được đánh dấu cùng phần xung quanh.
- Tách kết quả staging R3 và hồ sơ SAM build, kiểm thử trên máy thành các mốc riêng khi đưa minh chứng vào Workshop.

[Workshop cuối kỳ và minh chứng]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

### Ghi chép theo ngày

#### Thứ Tư (25/11/2026)

Tôi đối chiếu trạng thái UPDATE_COMPLETE của staging R3. Hồ sơ có /health trả 200 và /me trả 401 ở lượt chưa đăng nhập.

Tôi ghi hai kết quả kèm môi trường R3 vì chúng cho biết các điểm khác nhau. Một yêu cầu đi tới dịch vụ được, còn yêu cầu xem tài khoản thiếu phiên bị từ chối. Ca câu trả lời có dẫn nguồn thuộc bản công khai ở ngày sau.

#### Thứ Sáu (27/11/2026)

Trên bản công khai, tôi dùng một PDF chính sách 11 trang đã được phép dùng và mở trang 2 từ câu trả lời. Đây là mốc tôi cần để đối chiếu phần ứng dụng chỉ nguồn với tài liệu thật của ca thử.

Tôi ghi tên tài liệu, số trang và đoạn liên quan vào phần xem kết quả. Nếu chỉ nhớ nội dung câu trả lời mà quên trang nguồn, sau này khó xác định mình đã kiểm đúng điều gì.

#### Thứ Bảy (28/11/2026)

Ngày 28/11, tôi mở lại câu trả lời đã lưu, xem câu được đánh dấu rồi đọc toàn bộ văn bản trang 2 để hiểu ngữ cảnh. Hai lượt xem giúp tôi phân biệt đúng trang và đúng điều khoản.

#### Chủ nhật (29/11/2026)

Khi rà hồ sơ 28–29/11, tôi ghi lại 490 ca Python, 123 ca giao diện đạt và SAM build sáu hàm trên máy. Tôi giữ số liệu ở phần kiểm thử của đợt này, rồi đưa các bước thực hành và bằng chứng sang Workshop Việt–Anh.

Tôi gom các ca đăng nhập, tải PDF, mở nguồn, phiên hết hạn, tài khoản thiếu quyền và tệp chờ xử lý lâu. Tôi ghi từng kết quả theo môi trường, cùng phần ở tuần trước đã có ảnh hoặc biên nhận để xem lại.

Ở phần dự toán, tôi so giả định về số lượt gọi, trang OCR và token. Khi một giả định đổi, tôi ghi phần nào trong ước tính sẽ thay đổi. Cách ghi đó giúp tôi trình bày được con số này dựa trên nhu cầu sử dụng nào.

### Ghi chú thực hành

#### Kiểm dẫn nguồn từ câu trả lời về trang PDF {#cách-em-theo-câu-trả-lời-trở-lại-trang-pdf}

Tôi nhìn câu trả lời trước để biết hệ thống đang dựa vào điều khoản nào. Sau đó tôi bấm mở nguồn, đối chiếu đúng tệp và đúng trang, rồi đọc câu tô sáng cùng phần xung quanh. Với ca đã ghi, trang nguồn là **trang 2 của PDF 11 trang**. Đọc thêm ngữ cảnh giúp tôi giải thích phần trả lời liên quan tới đoạn nào.

Trong Workshop, tôi giữ thứ tự đó để anh/chị có thể thử theo trên PDF mẫu. Hồ sơ staging về yêu cầu đã tới API và ca công khai mở dẫn nguồn nằm ở hai mốc khác nhau. Tôi sẽ nói rõ đang trình bày mốc nào khi đưa ảnh hoặc kết quả ca thử. [Workshop và bằng chứng dẫn nguồn]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

#### Ca đối chứng để phát hiện mở nhầm tài liệu {#em-chuẩn-bị-một-ca-đối-chứng-khi-mở-dẫn-nguồn}

Ngoài việc bấm đúng trang, tôi ghi thêm cách phân biệt cùng số trang ở hai tệp khác nhau. Nếu giao diện mở được trang 2 nhưng tên tài liệu sai, ca thử vẫn chưa đạt. Với bản trình bày, tôi chọn cho người xem thấy tên tệp, trang và đoạn trích cùng lúc để họ đối chiếu ngay với câu trả lời.

{{< worklog-navigation >}}
