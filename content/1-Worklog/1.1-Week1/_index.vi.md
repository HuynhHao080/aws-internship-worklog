---
title: "Nhật ký Tuần 1"
menuTitle: "Nhật ký Tuần 1"
date: 2026-07-05
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-1}

- Làm quen với môi trường thực tập và chuẩn bị công cụ làm việc.
- Trao đổi với mentor về kế hoạch học tập và cách truy cập AWS.
- Tìm hiểu giao diện AWS Management Console, Free Tier và xác thực đa yếu tố (MFA).

## Công việc trong tuần {#công-việc-triển-khai-trong-tuần}

| Thứ | Nội dung công việc | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 4 | **Định hướng thực tập** <br> - Làm quen với quy trình tiếp nhận của chương trình và chuẩn bị không gian làm việc. | [01/07/2026](#thứ-tư-01072026) | 01/07/2026 | [Ghi chép buổi định hướng](#thứ-tư-01072026) |
| 5 | **Kế hoạch học tập và quyền truy cập AWS** <br> - Trao đổi với mentor về mục tiêu học tập và chuẩn bị quyền truy cập tài khoản AWS. | [02/07/2026](#thứ-năm-02072026) | 02/07/2026 | [Ghi chép buổi trao đổi với mentor](#thứ-năm-02072026) |
| 6 | **Làm quen với tài khoản AWS** <br> - Tìm hiểu AWS Management Console là giao diện web để quản lý dịch vụ và chỉnh sửa policy. So sánh với cách dùng AWS CLI. <br> - Đọc phần Free Tier dựa trên credit để phân biệt Free plan và Paid plan, đồng thời xem điều kiện hết hạn của Free plan. <br> - Tìm hiểu vì sao cần bảo vệ tài khoản gốc bằng mật khẩu mạnh và MFA, cũng như khi nào nên dùng tài khoản này. | [03/07/2026](#thứ-sáu-03072026) | 03/07/2026 | [AWS Management Console](https://000002.awsfcaj.com/vi/1-introduction/#c%C3%A1c-ph%C6%B0%C6%A1ng-th%E1%BB%A9c-truy-c%E1%BA%ADp) <br> [AWS Free Tier](https://000001.awsfcaj.com/vi/1-aws-free-tier-2025-revolution/) <br> [MFA cho tài khoản gốc](https://000002.awsfcaj.com/vi/1-introduction/#qu%E1%BA%A3n-l%C3%BD-root-user) |

## Kết quả trong tuần {#kết-quả-tuần-1}

- Ghi lại cách dùng AWS Console và AWS CLI cho các thao tác khác nhau, cùng những điểm cần xem về Free Tier và MFA trước khi làm lab.
- Chuẩn bị danh sách công cụ và nội dung cần hỏi mentor trong tuần đầu.

### Ghi chép theo ngày

#### Thứ Tư (01/07/2026)

Tôi ghi lại những bước cần chuẩn bị lúc mới vào chương trình, từ chỗ làm việc tới cách theo dõi những gì mình đã học.

Tôi để riêng những chỗ đã được hướng dẫn và những việc còn phải hỏi. Khi xem lại, tôi biết mục nào cần chuẩn bị trước khi mở bài lab đầu tiên.

#### Thứ Năm (02/07/2026)

Qua buổi trao đổi với mentor, tôi làm rõ mục tiêu học và quyền truy cập cần chuẩn bị. Tôi tách phần thiết lập tài khoản khỏi công việc của từng bài lab để tiện xem lại.

Một điều tôi muốn hỏi rõ là bài sắp tới dùng tài khoản hay vai trò nào. Có được câu trả lời đó thì tôi mới biết nên mở môi trường nào để học theo.

#### Thứ Sáu (03/07/2026)

Tôi dùng ví dụ đã đọc để phân biệt Console dùng khi xem và thao tác qua giao diện, còn CLI tiện khi cần lặp lại bằng lệnh. Tôi cũng ghi điều kiện hết hạn Free Tier và vai trò của MFA với tài khoản gốc.

Trong hướng dẫn, Console tiện để xem một cấu hình trực tiếp. Nếu cần đối chiếu lại giống lần trước, tôi sẽ ghi thêm lệnh CLI, Region và profile của ví dụ.

### Ghi chú thực hành

#### Ba việc cần kiểm trước khi làm lab {#ba-việc-em-tự-kiểm-trước-khi-vào-lab}

- **Tài khoản.** Tôi xem quyền nào đã chuẩn bị cho bài và cách bảo vệ tài khoản gốc.
- **Công cụ.** Tôi mở Console để xem nhanh. Nếu cần lặp lại một bước, tôi ghi chỗ có thể dùng CLI.
- **Chỗ còn vướng.** Tôi giữ câu hỏi cụ thể để trao đổi với mentor trước lúc vào thực hành.

#### Chuẩn bị cho buổi thực hành đầu tiên {#ví-dụ-ôn-tập--chuẩn-bị-cho-buổi-thực-hành-đầu}

Tôi lấy một tình huống để tự ôn. Trước buổi lab, nếu được giao mở một dịch vụ và xem cấu hình mẫu, tôi sẽ ghi lại bài cần dùng tài khoản hoặc vai trò nào, mở ở Region nào và bắt đầu từ đâu trong Console. Nếu tài liệu có câu lệnh CLI, tôi xem nó đang dùng profile nào trước khi đọc kết quả.

Sau phần chuẩn bị, tôi muốn ghi lại việc mình đã xem được, chỗ nào còn thiếu quyền và câu nào cần hỏi mentor. Với Free Tier, tôi để riêng điều kiện áp dụng theo tài khoản để tiện kiểm lại khi đọc tới phần chi phí. Nhờ có danh sách này, lúc mở lại bài tôi biết nên bắt đầu từ đâu.

{{< worklog-navigation >}}
