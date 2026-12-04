---
title: "Nhật ký Tuần 13"
menuTitle: "Nhật ký Tuần 13"
date: 2026-09-27
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

### Mục tiêu Tuần 13:

- Tìm hiểu cách mô tả hạ tầng bằng template CloudFormation có thể tái sử dụng.
- Lập kế hoạch ôn vòng đời của stack và phác thảo một kiến trúc AWS cơ bản.

### Kế hoạch học tập trong tuần:

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **So sánh IaC với cấu hình thủ công** <br> - Đọc ví dụ cấp phát EC2 từ một template YAML và liệt kê các cấu hình được mô tả trong tệp. <br> - So sánh việc đổi tham số để tạo môi trường mới với việc nhập lại cấu hình thủ công trên AWS Console. <br> - Ghi lại cách lưu phiên bản template giúp xem lại thay đổi và lặp lại cấu hình đã thống nhất. | 21/09/2026 | 21/09/2026 | [Giới thiệu CloudFormation](https://000037.awsfcaj.com/vi/1-introduce/) <br> [Tạo template CloudFormation](https://000037.awsfcaj.com/vi/3-cloudformationbasic/3.2-createcloudformationtemplate/) |
| 4 | **Đọc cấu trúc template CloudFormation** <br> - Đánh dấu `Parameters`, `Resources` và `Outputs` trong ví dụ EC2. Xác định giá trị nhập lúc tạo stack, tài nguyên được khai báo và dữ liệu đầu ra. <br> - Đọc phần `Mappings` để xem cách tra giá trị theo khu vực, rồi theo dõi một tham chiếu trong template để hiểu cách các cấu hình liên kết với nhau. <br> - Phân biệt template là bản mô tả, stack là tập tài nguyên được quản lý và change set là bản xem trước thay đổi. | 23/09/2026 | 23/09/2026 | [Cấu trúc template mẫu](https://000037.awsfcaj.com/vi/3-cloudformationbasic/3.2-createcloudformationtemplate/) <br> [Ánh xạ theo khu vực](https://000037.awsfcaj.com/vi/4-cloudformationadvance/4.2-stackset/) |
| 5 | **Lập quy trình tạo, cập nhật và xóa stack** <br> - Lập thứ tự kiểm tra template, chọn tham số, tạo stack và dùng tab **Events** để theo dõi trạng thái. <br> - Mô tả cách đọc change set để nhận biết tài nguyên có thể bị thay thế. Nếu cập nhật lỗi, dùng Events để tìm tài nguyên báo lỗi và theo dõi rollback. <br> - Đọc phần dọn dẹp và xác định trạng thái `DELETE_COMPLETE` để kiểm tra việc xóa stack. | 24/09/2026 | 24/09/2026 | [CloudFormation cơ bản](https://000037.awsfcaj.com/vi/3-cloudformationbasic/) <br> [Dọn dẹp stack](https://000037.awsfcaj.com/vi/5-cleanup/) |
| 6 | **Phác thảo kiến trúc ôn tập** <br> - Vẽ một phương án ứng dụng web chạy trên EC2 trong VPC, lưu dữ liệu quan hệ ở RDS trong private subnet và lưu tệp trong S3. <br> - Đánh dấu đường kết nối ứng dụng đến cơ sở dữ liệu, quyền IAM cho EC2 truy cập S3 và vị trí thu thập chỉ số hoặc log bằng CloudWatch. <br> - Ghi thêm nơi có thể dùng Lambda cho tác vụ theo sự kiện và liệt kê thành phần phù hợp để đưa vào template. | 25/09/2026 | 25/09/2026 | [Thiết lập RDS và subnet group](https://000015.awsfcaj.com/vi/4-configure-rds/) <br> [Thực hành CloudWatch](https://000008.awsfcaj.com/vi/) |

### Ghi chú triển khai Tuần 13:

#### Thứ Hai (21/09/2026)

- Đọc một template YAML để nhận diện cấu hình được lưu cùng mã nguồn.
- So sánh cách dùng lại template cho môi trường khác với việc nhập lại từng thiết lập trên Console.

#### Thứ Tư (23/09/2026)

- Nhận biết Parameters nhận đầu vào, Resources mô tả tài nguyên và Outputs trả giá trị cho người dùng hoặc stack khác.
- Giải thích khi nào Mappings hữu ích và dùng change set để xem trước thay đổi.

#### Thứ Năm (24/09/2026)

- Lập trình tự kiểm tra template, tạo stack, cập nhật và theo dõi Events.
- Khi có lỗi, xác định tài nguyên báo lỗi, đọc lý do và kiểm tra kết quả rollback trước khi xử lý tiếp.

#### Thứ Sáu (25/09/2026)

- Phác thảo ứng dụng web, cơ sở dữ liệu trong private subnet và kho tệp S3.
- Chỉ ra vị trí phân quyền IAM, log CloudWatch và tác vụ có thể tách sang Lambda.
