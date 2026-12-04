---
title: "Nhật ký Tuần 7"
menuTitle: "Nhật ký Tuần 7"
date: 2026-08-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu Tuần 7:

- Ôn cấu trúc bảng quan hệ và cách đọc các câu SQL cơ bản.
- Tìm hiểu cách chọn cấu hình RDS, sao lưu dữ liệu và kết nối ứng dụng trong VPC.
- Phân biệt partition key với sort key trong DynamoDB.

### Công việc triển khai trong tuần:

| Thứ | Nội dung công việc | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 3 | **Bảng quan hệ và SQL** <br> - Đọc ví dụ `CREATE TABLE` trong bài MySQL để nhận diện các cột và khóa chính dùng để xác định mỗi hàng. <br> - Đối chiếu `INSERT INTO` để thêm dữ liệu với `SELECT` để đọc dữ liệu trong bảng. | 11/08/2026 | 11/08/2026 | [Ví dụ SQL trong bài RDS](https://000005.awsfcaj.com/vi/5-deploy-app/) |
| 4 | **DB instance, tính sẵn sàng và sao lưu** <br> - Xem các lựa chọn hệ quản trị, loại DB instance và dung lượng lưu trữ qua ví dụ tạo MySQL với ổ gp3. <br> - Phân biệt Multi-AZ dùng để duy trì tính sẵn sàng với Read Replica phục vụ tải đọc. <br> - Xem cách RDS sao lưu tự động, quản lý snapshot và khôi phục thành một DB instance có endpoint riêng. | 12/08/2026 | 12/08/2026 | [Giới thiệu Amazon RDS](https://000005.awsfcaj.com/vi/1-introduce/) <br> [Tạo RDS DB instance](https://000005.awsfcaj.com/vi/3-create-rds/) <br> [Sao lưu và phục hồi](https://000005.awsfcaj.com/vi/6-backup/) |
| 5 | **Kết nối ứng dụng với RDS trong VPC** <br> - Đọc cách chọn subnet ở hai Availability Zone cho DB subnet group và xem lý do chọn private subnet cho cơ sở dữ liệu. <br> - Đối chiếu Security Group được chọn trong cấu hình RDS với các thông tin ứng dụng cần khi kết nối, gồm endpoint, cổng MySQL `3306` và thông tin đăng nhập. | 13/08/2026 | 13/08/2026 | [Tạo DB subnet group](https://000005.awsfcaj.com/vi/2-prerequiste/2.3-create-rds-subnet-group/) <br> [Cấu hình mạng cho RDS](https://000005.awsfcaj.com/vi/3-create-rds/) <br> [Kết nối MySQL trong bài lab](https://000005.awsfcaj.com/vi/5-deploy-app/) |
| 6 | **Mô hình dữ liệu và khóa trong DynamoDB** <br> - Đọc cách DynamoDB tổ chức table, item và attribute. So sánh item với một hàng trong cơ sở dữ liệu quan hệ. <br> - Phân biệt khóa chỉ có partition key với khóa ghép gồm partition key và sort key. Đối chiếu điều kiện để nhiều item cùng partition key. | 14/08/2026 | 14/08/2026 | [Thành phần cốt lõi của DynamoDB](https://000060.awsfcaj.com/vi/1-introduce/1.1-corecomponentsofamazondynamodb/) <br> [Khóa chính trong DynamoDB](https://000060.awsfcaj.com/vi/1-introduce/1.2-primarykey/) |

### Kết quả Tuần 7:

#### Thứ Ba (11/08/2026)

- Đọc ví dụ SQL để phân biệt bảng, cột và bản ghi.
- So sánh lệnh dùng để tạo cấu trúc, thêm dữ liệu và truy vấn dữ liệu trong MySQL.

#### Thứ Tư (12/08/2026)

- Đối chiếu lựa chọn loại DB instance và dung lượng lưu trữ với yêu cầu ứng dụng.
- Phân biệt Multi-AZ phục vụ khả năng sẵn sàng, Read Replica hỗ trợ tải đọc, còn snapshot tạo điểm khôi phục.

#### Thứ Năm (13/08/2026)

- Xác định vai trò của DB subnet group và Security Group khi đặt RDS trong VPC.
- Lần theo kết nối ứng dụng đến endpoint và cổng MySQL, đồng thời kiểm tra nguồn lưu lượng được cho phép.

#### Thứ Sáu (14/08/2026)

- Phân biệt cách DynamoDB tổ chức item và thuộc tính với hàng và cột của bảng quan hệ.
- Giải thích khi nào nhiều item dùng chung partition key và cần sort key để phân biệt.
