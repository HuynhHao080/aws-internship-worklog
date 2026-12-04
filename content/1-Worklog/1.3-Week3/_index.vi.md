---
title: "Nhật ký Tuần 3"
menuTitle: "Nhật ký Tuần 3"
date: 2026-07-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu Tuần 3:

- Phân biệt xác thực với phân quyền và nắm vai trò của IAM user, group, policy và role.
- Đọc cấu trúc cơ bản của IAM policy và hiểu cách IAM role cấp thông tin xác thực tạm thời.
- Tìm hiểu cách áp dụng quyền tối thiểu và bảo vệ tài khoản bằng MFA.

### Công việc triển khai trong tuần:

| Thứ | Nội dung công việc | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 3 | **Xác thực và phân quyền** <br> - Tìm hiểu cách IAM quản lý danh tính, cơ chế xác thực và quyền truy cập đến tài nguyên AWS. <br> - Phân biệt IAM user là danh tính riêng với IAM group là nhóm nhận quyền chung qua policy được gắn vào nhóm. | 14/07/2026 | 14/07/2026 | [Giới thiệu IAM](https://000002.awsfcaj.com/vi/1-introduction/) <br> [IAM Group và IAM User](https://000002.awsfcaj.com/vi/1-introduction/1.1-group-user/) |
| 4 | **Đọc IAM policy** <br> - Đọc cấu trúc policy JSON. Xác định `Effect` cho phép hay từ chối, `Action` là thao tác, `Resource` là tài nguyên và `Condition` là điều kiện bổ sung. <br> - Tìm hiểu những đối tượng có thể gắn policy, gồm user, group và role. Rà phạm vi quyền theo nguyên tắc chỉ cấp những gì công việc cần. | 15/07/2026 | 15/07/2026 | [IAM Policy](https://000002.awsfcaj.com/vi/1-introduction/1.2-iam-policy/) |
| 5 | **IAM role và thông tin xác thực tạm thời** <br> - Tìm hiểu các trường hợp dùng IAM role, gồm cấp quyền tạm thời cho người dùng, dịch vụ AWS hoặc người dùng từ tài khoản khác. <br> - Đọc phần thông tin xác thực có thời hạn và trust policy để hiểu ai được phép đảm nhận role. | 16/07/2026 | 16/07/2026 | [IAM Role](https://000002.awsfcaj.com/vi/1-introduction/1.3-iam-role/) |
| 6 | **Bảo mật tài khoản AWS** <br> - Xem các khuyến nghị bảo vệ tài khoản gốc bằng mật khẩu mạnh và MFA. Tìm hiểu vì sao tài khoản gốc chỉ nên dùng cho các tác vụ cần thiết. <br> - Ôn cách IAM cấp quyền chi tiết theo người dùng hoặc tài nguyên để áp dụng nguyên tắc quyền tối thiểu. | 17/07/2026 | 17/07/2026 | [Tính năng IAM](https://000002.awsfcaj.com/vi/1-introduction/#c%C3%A1c-t%C3%ADnh-n%C4%83ng-c%E1%BB%91t-l%C3%B5i-c%E1%BB%A7a-iam) <br> [Quản lý tài khoản gốc](https://000002.awsfcaj.com/vi/1-introduction/#qu%E1%BA%A3n-l%C3%BD-root-user) |

### Kết quả Tuần 3:

#### Thứ Ba (14/07/2026)

- Phân biệt xác thực để biết ai gửi yêu cầu và phân quyền để quyết định họ có thể làm gì.
- Giải thích cách dùng IAM group để cấp cùng bộ quyền cho nhiều IAM user.

#### Thứ Tư (15/07/2026)

- Đọc một policy theo thứ tự hiệu lực, thao tác, tài nguyên và điều kiện áp dụng.
- Khi rà quyền tối thiểu, đối chiếu thao tác cần dùng với tài nguyên cụ thể được phép truy cập.

#### Thứ Năm (16/07/2026)

- Phân biệt trust policy quy định ai được đảm nhận role với permissions policy quy định role được làm gì.
- Nhận biết thông tin xác thực tạm thời có thời hạn và phù hợp với dịch vụ cần truy cập AWS theo vai trò.

#### Thứ Sáu (17/07/2026)

- Liên hệ MFA với việc bảo vệ tài khoản gốc và nguyên tắc cấp quyền tối thiểu với việc hạn chế thao tác hằng ngày.
- Xác định các việc thông thường có thể thực hiện bằng danh tính được cấp quyền phù hợp.
