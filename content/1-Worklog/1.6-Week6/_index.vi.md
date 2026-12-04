---
title: "Nhật ký Tuần 6"
menuTitle: "Nhật ký Tuần 6"
date: 2026-08-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu Tuần 6:

- Hiểu cách chia dải địa chỉ IPv4 trong VPC và đọc bảng định tuyến.
- Phân biệt public subnet, private subnet và cách mỗi loại kết nối ra Internet.
- So sánh Security Group với Network ACL và phác thảo sơ đồ VPC cơ bản.

### Công việc triển khai trong tuần:

| Thứ | Nội dung công việc | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Địa chỉ IPv4 và CIDR** <br> - Đọc ví dụ `10.0.1.0/24` để nhận diện dải địa chỉ của subnet và kiểm tra xem dải đó có nằm trong CIDR của VPC hay không. <br> - Xem ví dụ subnet `/28` để tính số địa chỉ IPv4 có thể dùng sau khi AWS dành riêng năm địa chỉ. | 03/08/2026 | 03/08/2026 | [Subnet và CIDR](https://000003.awsfcaj.com/vi/1-introduce/1.1-subnets/) |
| 4 | **Subnet và bảng định tuyến** <br> - Phân biệt public subnet có tuyến trực tiếp đến Internet Gateway với private subnet. Xác định Availability Zone của từng subnet khi đọc sơ đồ VPC. <br> - Đọc hai trường **Destination** và **Target** trong route table. Phân biệt tuyến nội bộ `local` với tuyến đi ra ngoài VPC. | 05/08/2026 | 05/08/2026 | [Các loại subnet](https://000003.awsfcaj.com/vi/1-introduce/1.1-subnets/) <br> [Bảng định tuyến](https://000003.awsfcaj.com/vi/1-introduce/1.2-routetable/) |
| 5 | **Internet Gateway và NAT Gateway** <br> - Theo dõi đường đi IPv4 từ tài nguyên có IP công khai trong public subnet qua Internet Gateway. <br> - Đọc ví dụ public NAT Gateway đặt trong public subnet và dùng Elastic IP. Xác định cách tài nguyên trong private subnet khởi tạo kết nối ra Internet qua NAT Gateway. | 06/08/2026 | 06/08/2026 | [Internet Gateway](https://000003.awsfcaj.com/vi/1-introduce/1.3-internetgateway/) <br> [NAT Gateway](https://000003.awsfcaj.com/vi/1-introduce/1.4-natgateway/) |
| 6 | **Lọc lưu lượng và sơ đồ VPC** <br> - So sánh Security Group ở cấp tài nguyên với Network ACL ở cấp subnet. Đối chiếu cách Security Group tự cho phép lưu lượng phản hồi và cách Network ACL kiểm tra riêng chiều vào và chiều ra. <br> - Dùng VPC Resource Map làm mẫu để phác thảo public subnet, private subnet và các bảng định tuyến liên kết. | 07/08/2026 | 07/08/2026 | [Security Group](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.1-securitygroup/) <br> [Network ACL](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.2-networkacls/) <br> [VPC Resource Map](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.3-vpc-resource-map/) |

### Kết quả Tuần 6:

#### Thứ Hai (03/08/2026)

- Đọc ký hiệu CIDR để xác định phạm vi địa chỉ của subnet trong VPC.
- Khi tính dung lượng subnet, tính cả các địa chỉ IPv4 AWS giữ lại.

#### Thứ Tư (05/08/2026)

- Dựa vào route table để phân biệt public subnet có tuyến đến Internet Gateway với private subnet.
- Đọc cặp đích và đích chuyển tiếp để xác định lưu lượng đi nội bộ hay ra ngoài VPC.

#### Thứ Năm (06/08/2026)

- Theo dõi đường đi của lưu lượng IPv4 từ public subnet qua Internet Gateway.
- Giải thích cách private subnet khởi tạo kết nối ra ngoài qua NAT Gateway trong public subnet.

#### Thứ Sáu (07/08/2026)

- Phân biệt Security Group có theo dõi trạng thái kết nối với Network ACL kiểm tra riêng chiều vào và ra.
- Dùng sơ đồ VPC để xác định subnet, route table và nơi cần xem khi phân tích đường đi của gói tin.
