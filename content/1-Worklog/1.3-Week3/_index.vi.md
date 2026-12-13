---
title: "Nhật ký Tuần 3"
menuTitle: "Nhật ký Tuần 3"
date: 2026-07-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-3}

- Phân biệt xác thực với phân quyền và nắm vai trò của IAM user, group, policy và role.
- Đọc cấu trúc cơ bản của IAM policy và hiểu cách IAM role cấp thông tin xác thực tạm thời.
- Tìm hiểu cách áp dụng quyền tối thiểu và bảo vệ tài khoản bằng MFA.

## Công việc trong tuần {#công-việc-triển-khai-trong-tuần}

| Thứ | Nội dung công việc | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 3 | **Xác thực và phân quyền** <br> - Tìm hiểu cách IAM quản lý danh tính, cơ chế xác thực và quyền truy cập đến tài nguyên AWS. <br> - Phân biệt IAM user là danh tính riêng với IAM group là nhóm nhận quyền chung qua policy được gắn vào nhóm. | [14/07/2026](#thứ-ba-14072026) | 14/07/2026 | [Giới thiệu IAM](https://000002.awsfcaj.com/vi/1-introduction/) <br> [IAM Group và IAM User](https://000002.awsfcaj.com/vi/1-introduction/1.1-group-user/) |
| 4 | **Đọc IAM policy** <br> - Đọc cấu trúc policy JSON. Xác định `Effect` cho phép hay từ chối, `Action` là thao tác, `Resource` là tài nguyên và `Condition` là điều kiện bổ sung. <br> - Tìm hiểu những đối tượng có thể gắn policy, gồm user, group và role. Rà phạm vi quyền theo nguyên tắc chỉ cấp những gì công việc cần. | [15/07/2026](#thứ-tư-15072026) | 15/07/2026 | [IAM Policy](https://000002.awsfcaj.com/vi/1-introduction/1.2-iam-policy/) |
| 5 | **IAM role và thông tin xác thực tạm thời** <br> - Tìm hiểu các trường hợp dùng IAM role, gồm cấp quyền tạm thời cho người dùng, dịch vụ AWS hoặc người dùng từ tài khoản khác. <br> - Đọc phần thông tin xác thực có thời hạn và trust policy để hiểu ai được phép đảm nhận role. | [16/07/2026](#thứ-năm-16072026) | 16/07/2026 | [IAM Role](https://000002.awsfcaj.com/vi/1-introduction/1.3-iam-role/) |
| 6 | **Bảo mật tài khoản AWS** <br> - Xem các khuyến nghị bảo vệ tài khoản gốc bằng mật khẩu mạnh và MFA. Tìm hiểu vì sao tài khoản gốc chỉ nên dùng cho các tác vụ cần thiết. <br> - Ôn cách IAM cấp quyền chi tiết theo người dùng hoặc tài nguyên để áp dụng nguyên tắc quyền tối thiểu. | [17/07/2026](#thứ-sáu-17072026) | 17/07/2026 | [Tính năng IAM](https://000002.awsfcaj.com/vi/1-introduction/#c%C3%A1c-t%C3%ADnh-n%C4%83ng-c%E1%BB%91t-l%C3%B5i-c%E1%BB%A7a-iam) <br> [Quản lý tài khoản gốc](https://000002.awsfcaj.com/vi/1-introduction/#qu%E1%BA%A3n-l%C3%BD-root-user) |

## Kết quả trong tuần {#kết-quả-tuần-3}

- Đọc IAM policy theo thao tác, tài nguyên và điều kiện rồi đối chiếu với nhu cầu truy cập.
- Phân biệt chính sách tin cậy của role với các quyền role có sau khi được cấp phiên. Đây là cơ sở cho ca kiểm quyền PDF ở Tuần 15.

[Thiết kế phân quyền PolicyOS AI ở tuần 15]({{< relref "/1-Worklog/1.15-Week15" >}})

### Ghi chép theo ngày

#### Thứ Ba (14/07/2026)

Tôi tách hai câu hỏi để dễ hiểu. Xác thực cho biết ai gửi yêu cầu, còn phân quyền cho biết người đó được làm gì. IAM group là cách bài cấp cùng một bộ quyền cho nhiều người dùng.

Hai người có thể đều đăng nhập được nhưng chỉ một người có quyền chỉnh nội dung. Tôi dùng ví dụ này để nhớ vì sao phải xem riêng phần danh tính và quyền.

#### Thứ Tư (15/07/2026)

Khi xem policy, tôi tìm thao tác, tài nguyên và điều kiện cùng hiệu lực cho phép hay từ chối. Tôi đối chiếu các mục đó với công việc đang cần làm để biết quyền có vừa đủ hay chưa.

Tôi đọc cặp Action và Resource cùng nhau. Một trường cho biết làm gì, trường kia chỉ ra làm ở đâu. Sau đó tôi xem Condition để hiểu lúc nào quyền đó mới áp dụng.

#### Thứ Năm (16/07/2026)

Tôi đọc trust policy để biết ai được đảm nhận role, rồi qua permissions policy xem role được làm gì. Phần thông tin xác thực nhận khi dùng role có thời hạn.

Tôi hình dung dịch vụ xin dùng role trong lúc chạy tác vụ. Bước đầu tôi xem trust policy. Khi dịch vụ đã nhận role, tôi xem permissions policy để biết nó được gọi thao tác nào.

#### Thứ Sáu (17/07/2026)

Tôi liên hệ MFA với việc bảo vệ tài khoản gốc. Với công việc hằng ngày, tôi xem danh tính nào phù hợp và chỉ ra những quyền cần cho việc đó.

Khi làm bài thấy thiếu quyền, tôi sẽ ghi thao tác cụ thể bị chặn và tài nguyên mà thao tác nhắm tới. Như vậy tôi có câu hỏi rõ hơn để trao đổi về quyền cần cấp.

### Ghi chú thực hành

#### Cách đọc quyền IAM {#cách-em-đọc-một-quyền-iam}

Tôi lần từ **thao tác** tới **tài nguyên**, rồi xem **điều kiện**. Nếu một việc chỉ cần đọc một tệp S3, tôi sẽ tìm quyền đọc và đường dẫn tệp đó trong policy trước. Còn khi đọc role, tôi thêm câu hỏi ai được dùng role. Tôi dùng lại cách nghĩ về danh tính và tài nguyên khi [thiết kế quyền xem PDF]({{< relref "/1-Worklog/1.15-Week15" >}}).

#### Ví dụ đọc quyền S3 của một IAM role {#ví-dụ-ôn-tập--đọc-quyền-của-một-role-dùng-để-lấy-tệp}

Tôi giả sử một dịch vụ chỉ cần đọc một tệp mẫu trong S3. Trong permissions policy, tôi tìm quyền đọc và đường dẫn của đúng tệp đó. Tôi xem thêm điều kiện của quyền. Khi phạm vi tài nguyên lớn hơn phần việc dịch vụ cần làm, đó là chỗ tôi sẽ hỏi lại.

Sau đó tôi qua trust policy để xem dịch vụ nào được đảm nhận role. Khi kiểm thiết kế, tôi sẽ đặt một ca dùng đúng role để đọc tệp và một ca yêu cầu tệp nằm ngoài phạm vi để so kết quả mong đợi. Đây là một ví dụ để tập đọc policy. [Cách IAM đánh giá policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

{{< worklog-navigation >}}
