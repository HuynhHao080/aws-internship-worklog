---
title: "Nhật ký Tuần 5"
menuTitle: "Nhật ký Tuần 5"
date: 2026-08-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu Tuần 5:

- Hiểu cách S3 tổ chức bucket, object và object key.
- Tìm hiểu cách bảo vệ dữ liệu và quản lý các phiên bản object.
- Đọc cách cấu hình AWS CLI và thực hiện các thao tác S3 cơ bản.

### Công việc triển khai trong tuần:

| Thứ | Nội dung công việc | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Khái niệm Amazon S3** <br> - Phân biệt bucket là nơi chứa dữ liệu với object là tệp được lưu trong bucket. Đọc ví dụ `images/logo.png` để nhận diện object key và tiền tố `images/`. <br> - Xem cách đặt tên bucket và chọn AWS Region khi tạo bucket trong Console. | 27/07/2026 | 27/07/2026 | [Giới thiệu Amazon S3](https://000057.awsfcaj.com/vi/1-introduce/) <br> [Tạo S3 bucket](https://000057.awsfcaj.com/vi/2-prerequiste/2.1-creates3bucket/) |
| 3 | **Kiểm soát truy cập và mã hóa** <br> - Đọc ví dụ bucket policy yêu cầu bên tải lên chỉ định SSE-S3. So sánh kết quả của hai yêu cầu có và thiếu chỉ định mã hóa trong bài lab. <br> - Tìm hiểu cách S3 Block Public Access chặn yêu cầu đặt ACL công khai cho object. | 28/07/2026 | 28/07/2026 | [Yêu cầu mã hóa SSE-S3](https://000069.awsfcaj.com/vi/4-requiresse/) <br> [S3 Block Public Access](https://000069.awsfcaj.com/vi/6-s3pba/) |
| 4 | **Versioning và vòng đời dữ liệu** <br> - Theo dõi ví dụ tải lại `index.html` với cùng key và dùng **Show versions** để xem hai phiên bản. Tìm hiểu vai trò của delete marker khi xóa object. <br> - Đọc cách dùng lifecycle rule để chuyển lớp lưu trữ hoặc dọn phiên bản cũ. Xem khi nào có thể cân nhắc S3 Intelligent-Tiering. | 29/07/2026 | 29/07/2026 | [Bucket Versioning](https://000057.awsfcaj.com/vi/8-versioning/) <br> [Lớp lưu trữ và quản lý phiên bản](https://000057.awsfcaj.com/vi/12-notes/) |
| 5 | **Cài đặt và cấu hình AWS CLI** <br> - Xem hướng dẫn cài AWS CLI v2 trên Windows và Ubuntu, rồi dùng `aws --version` để kiểm tra bản cài đặt. <br> - Đọc cách thiết lập profile mặc định và profile đặt tên riêng. Xác định nơi khai báo thông tin xác thực, Region và định dạng đầu ra JSON. <br> - Ôn cách dùng `aws configure list` và `aws configure get region --profile devops` để đối chiếu cấu hình đang dùng. | 30/07/2026 | 30/07/2026 | [Cài đặt và cấu hình AWS CLI](https://000011.awsfcaj.com/vi/3-installcli/) |
| 6 | **Thao tác S3 qua AWS CLI** <br> - Đọc ví dụ dùng `aws s3 ls --profile devops` để liệt kê bucket với profile đã chọn. <br> - Theo dõi bài lab dùng `aws s3 cp` để tải một tệp mẫu lên bucket, sau đó dùng `aws s3 ls s3://bucket-name` để kiểm tra object. | 31/07/2026 | 31/07/2026 | [Kiểm tra tài nguyên theo profile](https://000011.awsfcaj.com/vi/4-infras/) <br> [AWS CLI với Amazon S3](https://000011.awsfcaj.com/vi/5-s3/) |

### Kết quả Tuần 5:

#### Thứ Hai (27/07/2026)

- Đọc cấu trúc bucket, object và key qua ví dụ lưu tệp theo tiền tố.
- Nhận biết tiền tố giúp tổ chức và lọc object, còn Region được chọn khi tạo bucket.

#### Thứ Ba (28/07/2026)

- Đối chiếu vai trò của mã hóa dữ liệu lưu trữ với thiết lập chặn truy cập công khai.
- Đọc ví dụ bucket policy để thấy cách yêu cầu tải lên được đánh giá theo điều kiện mã hóa.

#### Thứ Tư (29/07/2026)

- Xem cách cùng một key có thể giữ nhiều phiên bản và cách delete marker ảnh hưởng đến kết quả truy cập mặc định.
- Nêu trường hợp dùng lifecycle rule để chuyển lớp lưu trữ hoặc quản lý phiên bản cũ.

#### Thứ Năm (30/07/2026)

- Đọc cách xác nhận phiên bản CLI và cách tra cấu hình của từng profile.
- Kiểm tra Region, profile và nguồn cấu hình trước khi thao tác với bucket.

#### Thứ Sáu (31/07/2026)

- Theo dõi ví dụ dùng CLI để liệt kê bucket, tải một tệp mẫu và xác nhận object xuất hiện.
- Đối chiếu bucket đích và key trong kết quả kiểm tra để tránh nhầm nơi lưu.
