---
title: "Nhật ký Tuần 7"
menuTitle: "Nhật ký Tuần 7"
date: 2026-08-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-7}

- Ôn cấu trúc bảng quan hệ và cách đọc các câu SQL cơ bản.
- Tìm hiểu cách chọn cấu hình RDS, sao lưu dữ liệu và kết nối ứng dụng trong VPC.
- Phân biệt partition key với sort key trong DynamoDB.

## Công việc trong tuần {#công-việc-triển-khai-trong-tuần}

| Thứ | Nội dung công việc | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 3 | **Bảng quan hệ và SQL** <br> - Đọc ví dụ `CREATE TABLE` trong bài MySQL để nhận diện các cột và khóa chính dùng để xác định mỗi hàng. <br> - Đối chiếu `INSERT INTO` để thêm dữ liệu với `SELECT` để đọc dữ liệu trong bảng. | [11/08/2026](#thứ-ba-11082026) | 11/08/2026 | [Ví dụ SQL trong bài RDS](https://000005.awsfcaj.com/vi/5-deploy-app/) |
| 4 | **DB instance, tính sẵn sàng và sao lưu** <br> - Xem các lựa chọn hệ quản trị, loại DB instance và dung lượng lưu trữ qua ví dụ tạo MySQL với ổ gp3. <br> - Phân biệt Multi-AZ dùng để duy trì tính sẵn sàng với Read Replica phục vụ tải đọc. <br> - Xem cách RDS sao lưu tự động, quản lý snapshot và khôi phục thành một DB instance có endpoint riêng. | [12/08/2026](#thứ-tư-12082026) | 12/08/2026 | [Giới thiệu Amazon RDS](https://000005.awsfcaj.com/vi/1-introduce/) <br> [Tạo RDS DB instance](https://000005.awsfcaj.com/vi/3-create-rds/) <br> [Sao lưu và phục hồi](https://000005.awsfcaj.com/vi/6-backup/) |
| 5 | **Kết nối ứng dụng với RDS trong VPC** <br> - Đọc cách chọn subnet ở hai Availability Zone cho DB subnet group và xem lý do chọn private subnet cho cơ sở dữ liệu. <br> - Đối chiếu Security Group được chọn trong cấu hình RDS với các thông tin ứng dụng cần khi kết nối, gồm endpoint, cổng MySQL `3306` và thông tin đăng nhập. | [13/08/2026](#thứ-năm-13082026) | 13/08/2026 | [Tạo DB subnet group](https://000005.awsfcaj.com/vi/2-prerequiste/2.3-create-rds-subnet-group/) <br> [Cấu hình mạng cho RDS](https://000005.awsfcaj.com/vi/3-create-rds/) <br> [Kết nối MySQL trong bài lab](https://000005.awsfcaj.com/vi/5-deploy-app/) |
| 6 | **Mô hình dữ liệu và khóa trong DynamoDB** <br> - Đọc cách DynamoDB tổ chức table, item và attribute. So sánh item với một hàng trong cơ sở dữ liệu quan hệ. <br> - Phân biệt khóa chỉ có partition key với khóa ghép gồm partition key và sort key. Đối chiếu điều kiện để nhiều item cùng partition key. | [14/08/2026](#thứ-sáu-14082026) | 14/08/2026 | [Thành phần cốt lõi của DynamoDB](https://000060.awsfcaj.com/vi/1-introduce/1.1-corecomponentsofamazondynamodb/) <br> [Khóa chính trong DynamoDB](https://000060.awsfcaj.com/vi/1-introduce/1.2-primarykey/) |

## Kết quả trong tuần {#kết-quả-tuần-7}

- Đối chiếu từng tính năng RDS với nhu cầu sử dụng. Multi-AZ phục vụ tính sẵn sàng, read replica tăng khả năng phục vụ truy vấn đọc, còn snapshot dùng để khôi phục.
- Dùng ví dụ các mục chung partition key để xác định khi nào cần thêm sort key trong DynamoDB.

### Ghi chép theo ngày

#### Thứ Ba (11/08/2026)

Tôi dùng ví dụ MySQL để đọc bảng theo cột và bản ghi. Tôi phân biệt lệnh tạo cấu trúc, lệnh thêm dữ liệu và lệnh tìm dữ liệu đã có.

Trong ví dụ CREATE TABLE, tôi đọc khóa chính để biết mỗi hàng được nhận diện bằng gì. Qua SELECT, tôi xem điều kiện nào quyết định những hàng xuất hiện trong kết quả.

#### Thứ Tư (12/08/2026)

Trong cấu hình RDS, tôi đối chiếu loại máy và dung lượng với yêu cầu ứng dụng. Tôi ghi Multi-AZ cho tính sẵn sàng, read replica cho tải đọc và snapshot cho việc khôi phục.

Tôi dùng nhu cầu để tìm mục cần đọc. Multi-AZ liên quan tới khả năng sẵn sàng, read replica tới tải đọc và snapshot tới một mốc khôi phục.

#### Thứ Năm (13/08/2026)

Tôi lần kết nối ứng dụng tới endpoint và cổng MySQL. Tôi xem thêm DB subnet group để biết vị trí đặt máy và Security Group để biết nguồn kết nối nào được phép.

Bài MySQL dùng cổng 3306. Tôi đối chiếu endpoint và cổng với đích trước, rồi xem nguồn được Security Group cho phép và thông tin đăng nhập.

#### Thứ Sáu (14/08/2026)

Qua ví dụ DynamoDB, tôi đọc item theo khóa và thuộc tính. Nếu nhiều item chung partition key, tôi xem sort key để biết chúng được phân biệt ra sao.

Khi muốn lấy nhiều item của cùng một nhóm, tôi xem chúng có chung partition key không. Sau đó tôi xem sort key để biết ứng dụng phân biệt từng item ra sao.

### Ghi chú thực hành

#### Chọn dữ liệu dựa trên nhu cầu truy vấn {#em-bắt-đầu-từ-cách-ứng-dụng-đọc-dữ-liệu}

Với RDS, tôi hỏi bảng nào có thông tin cần tìm và ứng dụng kết nối tới đâu. Với DynamoDB, tôi hỏi mình muốn lấy một item hay một nhóm item rồi xem partition key và sort key. Khi qua phần [metadata PDF]({{< relref "/1-Worklog/1.16-Week16" >}}), tôi dùng lại cách hỏi đó để nghĩ xem cần đọc thông tin gì theo từng tài liệu.

#### Ví dụ thiết kế dữ liệu cho một màn hình {#ví-dụ-ôn-tập--tập-đọc-nhu-cầu-dữ-liệu-của-một-màn-hình}

Tôi hình dung một màn hình cần tìm một mục theo mã và hiện thêm danh sách cùng nhóm. Nếu tập đọc theo RDS, tôi xác định bảng, khóa và điều kiện dùng để lấy dữ liệu. Khi ứng dụng kết nối tới cơ sở dữ liệu, tôi còn cần đối chiếu endpoint, cổng và nguồn được phép.

Nếu đọc theo DynamoDB, trước hết tôi hỏi các mục trong danh sách có chung partition key được không. Sau đó tôi bàn tới sort key để phân biệt từng mục. Qua ví dụ này tôi để ý hơn tới cách ứng dụng cần đọc dữ liệu. Khi qua dự án PDF, tôi cũng bắt đầu bằng câu hỏi cần lấy thông tin gì theo từng tài liệu.

{{< worklog-navigation >}}
