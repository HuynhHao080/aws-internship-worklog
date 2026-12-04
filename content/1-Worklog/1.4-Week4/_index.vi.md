---
title: "Nhật ký Tuần 4"
menuTitle: "Nhật ký Tuần 4"
date: 2026-07-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu Tuần 4:

- Hiểu cách chọn loại máy chủ EC2 dựa trên vCPU, bộ nhớ và nhu cầu của ứng dụng.
- Tìm hiểu vai trò của AMI, user data, địa chỉ IP và các thiết lập bảo mật khi khởi chạy EC2.
- Phân biệt EBS volume với snapshot và hiểu cách chúng liên quan đến EC2.

### Công việc triển khai trong tuần:

| Thứ | Nội dung công việc | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Giới thiệu Amazon EC2** <br> - Tìm hiểu vai trò của EC2 như dịch vụ máy chủ ảo và các loại ứng dụng có thể chạy trên instance. <br> - Đối chiếu các tiêu chí CPU, bộ nhớ, mạng và lưu trữ khi chọn instance type. Xem ví dụ dòng T cho tải nhẹ, M cho tải cân bằng và R khi cần nhiều bộ nhớ. | 20/07/2026 | 20/07/2026 | [Giới thiệu EC2 và các loại instance](https://000004.awsfcaj.com/vi/1-introduce/) |
| 3 | **AMI và khởi chạy EC2** <br> - Tìm hiểu thành phần của AMI, gồm ảnh ổ đĩa gốc, quyền khởi chạy và cấu hình các volume được gắn khi tạo instance. <br> - Đọc quy trình khởi chạy Amazon Linux 2023. Nhận diện các bước chọn AMI, loại instance, cặp khóa, VPC, subnet và Security Group. <br> - Xem cách kiểm tra trạng thái `Running` và kết quả status check sau khi khởi chạy. | 21/07/2026 | 21/07/2026 | [Tổng quan EC2 và AMI](https://000004.awsfcaj.com/vi/1-introduce/) <br> [Khởi chạy Amazon Linux trên EC2](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.1-createlinuxinstance/) |
| 5 | **Bảo mật và kết nối EC2** <br> - Đọc cách Security Group kiểm soát lưu lượng vào và ra. Đối chiếu quy tắc SSH với các trường giao thức, cổng và nguồn được phép truy cập. <br> - Xem hai cách kết nối Amazon Linux trong bài lab. MobaXterm dùng địa chỉ IPv4 công khai, tên `ec2-user` và khóa `.pem`. Bài PuTTY hướng dẫn đổi khóa sang `.ppk` bằng PuTTYgen. | 23/07/2026 | 23/07/2026 | [Tạo Security Group cho Linux](https://000004.awsfcaj.com/vi/2-prerequiste/2.3-createsecuritygrouplinux/) <br> [Kết nối tới Linux instance](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.2-connectlinuxinstance/) |
| 6 | **Lưu trữ với Amazon EBS** <br> - Phân biệt EBS volume gắn vào EC2 với snapshot ghi lại dữ liệu tại thời điểm sao lưu. Tìm hiểu cách EBS lưu các thay đổi theo từng lần chụp. <br> - Đối chiếu hai lựa chọn khi tạo snapshot. Chọn volume để sao lưu một ổ hoặc chọn instance để sao lưu các EBS volume đang gắn. <br> - Đọc cách theo dõi tiến độ và kiểm tra trạng thái hoàn tất trong danh sách snapshot. | 24/07/2026 | 24/07/2026 | [Tùy chọn lưu trữ trên EC2](https://000004.awsfcaj.com/vi/1-introduce/) <br> [Tạo và quản lý EBS snapshot](https://000004.awsfcaj.com/vi/5-amazonec2basic/5.2-createec2snapshot/) |

### Kết quả Tuần 4:

#### Thứ Hai (20/07/2026)

- So sánh dòng T cho tải nhẹ, dòng M cho tải cân bằng và dòng R cho ứng dụng cần nhiều bộ nhớ.
- Đọc lựa chọn instance theo nhu cầu CPU, bộ nhớ, mạng và lưu trữ của ứng dụng.

#### Thứ Ba (21/07/2026)

- Phân biệt AMI chứa nền hệ điều hành với instance type quyết định tài nguyên tính toán.
- Khi đọc quy trình khởi chạy, kiểm tra cặp khóa, subnet và Security Group, sau đó đối chiếu trạng thái cùng status checks.
- Ghi vai trò của user data trong việc thiết lập ban đầu khi instance khởi chạy.

#### Thứ Năm (23/07/2026)

- Đọc một quy tắc SSH theo nguồn được phép, cổng và giao thức.
- Xác định dữ liệu cần chuẩn bị để kết nối Linux, gồm địa chỉ, tên người dùng và định dạng khóa phù hợp với công cụ.

#### Thứ Sáu (24/07/2026)

- Phân biệt volume lưu dữ liệu cho instance với snapshot dùng để giữ trạng thái dữ liệu tại một thời điểm.
- Đọc cách chọn phạm vi sao lưu và kiểm tra trạng thái hoàn tất trước khi dùng snapshot cho bước khôi phục.
