---
title: "Nhật ký Tuần 4"
menuTitle: "Nhật ký Tuần 4"
date: 2026-07-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-4}

- Hiểu cách chọn loại máy chủ EC2 dựa trên vCPU, bộ nhớ và nhu cầu của ứng dụng.
- Tìm hiểu vai trò của AMI, user data, địa chỉ IP và các thiết lập bảo mật khi khởi chạy EC2.
- Phân biệt EBS volume với snapshot và hiểu cách chúng liên quan đến EC2.

## Công việc trong tuần {#công-việc-triển-khai-trong-tuần}

| Thứ | Nội dung công việc | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Giới thiệu Amazon EC2** <br> - Tìm hiểu vai trò của EC2 như dịch vụ máy chủ ảo và các loại ứng dụng có thể chạy trên instance. <br> - Đối chiếu các tiêu chí CPU, bộ nhớ, mạng và lưu trữ khi chọn instance type. Xem ví dụ dòng T cho tải nhẹ, M cho tải cân bằng và R khi cần nhiều bộ nhớ. | [20/07/2026](#thứ-hai-20072026) | 20/07/2026 | [Giới thiệu EC2 và các loại instance](https://000004.awsfcaj.com/vi/1-introduce/) |
| 3 | **AMI và khởi chạy EC2** <br> - Tìm hiểu thành phần của AMI, gồm ảnh ổ đĩa gốc, quyền khởi chạy và cấu hình các volume được gắn khi tạo instance. <br> - Đọc quy trình khởi chạy Amazon Linux 2023. Nhận diện các bước chọn AMI, loại instance, cặp khóa, VPC, subnet và Security Group. <br> - Xem cách kiểm tra trạng thái `Running` và kết quả status check sau khi khởi chạy. | [21/07/2026](#thứ-ba-21072026) | 21/07/2026 | [Tổng quan EC2 và AMI](https://000004.awsfcaj.com/vi/1-introduce/) <br> [Khởi chạy Amazon Linux trên EC2](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.1-createlinuxinstance/) |
| 5 | **Bảo mật và kết nối EC2** <br> - Đọc cách Security Group kiểm soát lưu lượng vào và ra. Đối chiếu quy tắc SSH với các trường giao thức, cổng và nguồn được phép truy cập. <br> - Xem hai cách kết nối Amazon Linux trong bài lab. MobaXterm dùng địa chỉ IPv4 công khai, tên `ec2-user` và khóa `.pem`. Bài PuTTY hướng dẫn đổi khóa sang `.ppk` bằng PuTTYgen. | [23/07/2026](#thứ-năm-23072026) | 23/07/2026 | [Tạo Security Group cho Linux](https://000004.awsfcaj.com/vi/2-prerequiste/2.3-createsecuritygrouplinux/) <br> [Kết nối tới Linux instance](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.2-connectlinuxinstance/) |
| 6 | **Lưu trữ với Amazon EBS** <br> - Phân biệt EBS volume gắn vào EC2 với snapshot ghi lại dữ liệu tại thời điểm sao lưu. Tìm hiểu cách EBS lưu các thay đổi theo từng lần chụp. <br> - Đối chiếu hai lựa chọn khi tạo snapshot. Chọn volume để sao lưu một ổ hoặc chọn instance để sao lưu các EBS volume đang gắn. <br> - Đọc cách theo dõi tiến độ và kiểm tra trạng thái hoàn tất trong danh sách snapshot. | [24/07/2026](#thứ-sáu-24072026) | 24/07/2026 | [Tùy chọn lưu trữ trên EC2](https://000004.awsfcaj.com/vi/1-introduce/) <br> [Tạo và quản lý EBS snapshot](https://000004.awsfcaj.com/vi/5-amazonec2basic/5.2-createec2snapshot/) |

## Kết quả trong tuần {#kết-quả-tuần-4}

- Ghi thứ tự cần kiểm khi khởi chạy EC2, từ AMI và loại máy đến subnet và Security Group.
- Phân biệt EBS volume đang được instance sử dụng với snapshot làm mốc khôi phục dữ liệu.

### Ghi chép theo ngày

#### Thứ Hai (20/07/2026)

Tôi chọn loại máy theo nhu cầu CPU, bộ nhớ, mạng và lưu trữ của ứng dụng. Ví dụ dòng T, M và R giúp tôi nhớ ba trường hợp tải nhẹ, tải cân bằng và tải cần nhiều bộ nhớ.

Nếu bài chỉ cần tải nhẹ, tôi xem nhóm T trong ví dụ trước. Nếu bị giới hạn bộ nhớ, tôi xem lại yêu cầu thay vì chọn máy chỉ vì quen tên dòng.

#### Thứ Ba (21/07/2026)

Tôi phân biệt AMI là nền để khởi chạy, còn instance type quyết định tài nguyên tính toán. Khi theo bài, tôi xem thêm key pair, subnet, Security Group, status checks và phần user data lúc khởi tạo.

Ở ví dụ Amazon Linux 2023, tôi thấy AMI, cặp khóa và subnet xuất hiện ở những bước khác nhau trước khi chạy. Sau khi tạo máy, trạng thái và status checks là hai chỗ tôi có thể xem lại.

#### Thứ Năm (23/07/2026)

Với SSH, tôi xem nguồn nào được vào, qua cổng và giao thức nào. Tôi ghi riêng địa chỉ máy, tên người dùng Linux và định dạng khóa để biết chỗ đối chiếu khi kết nối lỗi.

Bài dùng ec2-user cùng khóa .pem với MobaXterm và hướng dẫn đổi qua .ppk cho PuTTY. Khi đọc phần lỗi kết nối, tôi xem lại ba mục là địa chỉ máy, tên đăng nhập và khóa đang dùng.

#### Thứ Sáu (24/07/2026)

Tôi theo dõi EBS volume ở chỗ giữ dữ liệu cho instance. Snapshot là mốc dùng khi khôi phục. Trong ví dụ, tôi xem phạm vi dữ liệu đã sao lưu và trạng thái hoàn tất của snapshot.

Nếu máy có nhiều ổ, tôi ghi tên volume và mốc snapshot để khỏi lẫn bản sao lưu. Khi bài nói sao lưu theo instance, tôi xem thêm những volume nào thực sự nằm trong phạm vi.

### Ghi chú thực hành

#### Các bước kiểm tra khi SSH thất bại {#chỗ-em-coi-lại-nếu-ssh-chưa-vào-được}

Tôi bắt đầu với địa chỉ máy, tên người dùng và khóa đã chọn. Tiếp đó tôi xem trạng thái instance và quy tắc Security Group dành cho SSH. Nếu việc cần làm là khôi phục dữ liệu, tôi qua phần volume và snapshot để xác định mốc sao lưu nào sẽ dùng.

#### Ví dụ chẩn đoán lỗi SSH khi EC2 đang chạy {#ví-dụ-ôn-tập--tìm-chỗ-vướng-khi-máy-đang-chạy-mà-ssh-chưa-vào-được}

Tôi giả định instance trong bài đã hiện Running nhưng công cụ SSH chưa vào được. Trước tiên tôi đối chiếu địa chỉ đích, tên ec2-user trong ví dụ Amazon Linux và định dạng khóa công cụ cần. Nếu đúng, tôi xem thêm status checks, đường mạng và quy tắc Security Group của kết nối SSH.

Khi ghi lại, tôi để kết quả theo từng chỗ đã xem. Running là thông tin về trạng thái instance. Đường mạng và rule cho tôi dữ liệu về kết nối. Nếu vấn đề nằm ở dữ liệu cần lấy lại, tôi chuyển qua thông tin volume và mốc snapshot. Nhờ vậy tôi có thể trình bày đúng phần đang vướng khi hỏi hỗ trợ.

{{< worklog-navigation >}}
