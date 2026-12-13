---
title: "Nhật ký Tuần 21"
menuTitle: "Nhật ký Tuần 21"
date: 2026-11-22
weight: 21
chapter: false
pre: " <b> 1.21. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-21}

- Rà cách khách tra cứu chính sách đã công bố và cách quản trị viên xem trước thay đổi.

## Công việc trong tuần {#công-việc-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Tra cứu và đối chiếu chính sách** <br> - Rà luồng khách mở chính sách đã công bố. <br> - Đối chiếu bản đang công bố với bản trước và xem cảnh báo khi các điều khoản về thời hạn có thể mâu thuẫn. | [16/11/2026](#thứ-hai-16112026) | 16/11/2026 | [Hồ sơ phát hành]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) |
| 3 | **Kiểm tra bản chuẩn bị staging** <br> - Ghi nhận 487 kiểm thử Python và 112 kiểm thử giao diện đạt trên máy. <br> - Rà quyền triển khai và tài nguyên thuộc phạm vi staging trước khi thực hiện thay đổi trên AWS. | [17/11/2026](#thứ-ba-17112026) | 17/11/2026 | [Báo cáo chuẩn bị pilot và kết quả kiểm thử trên máy](https://github.com/HuynhHao080/aws-policy-assistant/blob/2403a6ed2054627f680e997bd5449f2b2b8f1d09/docs/aws/pilot-readiness.md#local-verification-record) |
| 6 | **Chuẩn bị hồ sơ môi trường staging** <br> - Đối chiếu công cụ, Region dự kiến và điều kiện cần xác minh trước khi tạo tài nguyên. | [20/11/2026](#thứ-sáu-20112026) | 20/11/2026 | [Chuẩn bị môi trường AWS]({{< relref "/5-Workshop/5.7-PolicyAssistant/AWSReadiness" >}}) |

## Kết quả trong tuần {#kết-quả-tuần-21}

- So điều kiện đi kèm hai điều khoản trước khi kết luận chúng thật sự mâu thuẫn.
- Hồ sơ chuẩn bị staging ghi 487 ca Python và 112 ca giao diện đạt trên máy. Bước chuẩn bị ngày 20/11 ghi các điều kiện về danh tính, quyền và tài nguyên cần kiểm tiếp.

### Ghi chép theo ngày

#### Thứ Hai (16/11/2026)

Tôi xem khách mở chính sách công bố ra sao và phần quản trị hiển thị bản hiện hành cạnh bản trước như thế nào. Tình huống dùng để rà có hai điều khoản ghi thời hạn khác nhau.

Tôi ghi kèm điều khoản, tài liệu và mốc hiệu lực nếu có. Khi nghe một cảnh báo mâu thuẫn, phần tôi muốn người dùng xem được là chỗ khác nhau trong nguồn để tự kiểm tiếp.

#### Thứ Ba (17/11/2026)

Hồ sơ chuẩn bị staging ghi 487 ca Python và 112 ca giao diện đạt trên máy. Tôi xem lại quyền được cấp và tài nguyên dự định áp dụng thay đổi trước khi làm bước triển khai.

Trong ghi chú, tôi để phần đã kiểm trên máy ở một dòng và phần cần đối chiếu AWS ở dòng khác. Khi đọc lại tuần này, người đọc sẽ thấy kết quả của đợt chuẩn bị thay vì hiểu đó là một lần nghiệm thu staging đầy đủ.

#### Thứ Sáu (20/11/2026)

**Chuẩn bị hồ sơ môi trường staging.** Tôi rà biên bản chuẩn bị môi trường staging ngày 20/11. Ở bước đầu, hồ sơ mới ghi công cụ trên máy, Region dự kiến và các thông tin cần kiểm về danh tính, quyền và nơi lưu gói triển khai. Tôi tách rõ bước chuẩn bị này với lúc thật sự có phép tạo tài nguyên. Nhìn lại tôi thấy phần biết mình đang dùng tài khoản nào quan trọng ngang với phần chuẩn bị lệnh triển khai.

[Chuẩn bị môi trường AWS]({{< relref "/5-Workshop/5.7-PolicyAssistant/AWSReadiness" >}})

### Ghi chú thực hành

#### Đối chiếu hai nguồn khi điều khoản khác nhau {#em-kiểm-mâu-thuẫn-bằng-cách-quay-lại-hai-nguồn}

Ví dụ giả định có hai điều khoản nói về cùng một việc nhưng đưa hai mốc thời gian. Tôi ghi riêng nguồn A, nguồn B, nội dung khác nhau và bối cảnh áp dụng. Có mốc hiệu lực thì tôi xem thêm từng bản có đang áp dụng ở thời điểm hỏi không. Nếu còn thiếu bối cảnh, phần đó sẽ nằm trong nội dung cần làm rõ khi trình bày hai nguồn.

Khi chuẩn bị staging, tôi dùng ca này để tập viết kết quả mong đợi cho việc hiển thị mâu thuẫn. Hồ sơ kiểm thử trên máy giúp tôi biết ca nào có thể rà trước, còn quyền và phạm vi tài nguyên thuộc bước chuẩn bị để triển khai trên AWS.

#### Phân biệt mâu thuẫn với khác phạm vi áp dụng {#em-tách-khác-điều-khoản-với-khác-phạm-vi-áp-dụng}

Hai câu có thể ghi hai mốc khác nhau vì chúng áp dụng cho hai trường hợp. Lúc chuẩn bị ca mâu thuẫn, tôi muốn chép cạnh mỗi nguồn điều kiện đi kèm, thí dụ loại hàng hay thời điểm đang có hiệu lực. Nếu nguồn chưa đủ để chọn thì tôi để hai điều khoản hiện riêng để người đọc xem lại, thay vì tự lấy một mốc đưa vào câu trả lời.

{{< worklog-navigation >}}
