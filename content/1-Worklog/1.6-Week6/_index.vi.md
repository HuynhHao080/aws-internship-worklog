---
title: "Nhật ký Tuần 6"
menuTitle: "Nhật ký Tuần 6"
date: 2026-08-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-6}

- Hiểu cách chia dải địa chỉ IPv4 trong VPC và đọc bảng định tuyến.
- Phân biệt public subnet, private subnet và cách mỗi loại kết nối ra Internet.
- So sánh Security Group với Network ACL và phác thảo sơ đồ VPC cơ bản.

## Công việc trong tuần {#công-việc-triển-khai-trong-tuần}

| Thứ | Nội dung công việc | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Địa chỉ IPv4 và CIDR** <br> - Đọc ví dụ `10.0.1.0/24` để nhận diện dải địa chỉ của subnet và kiểm tra xem dải đó có nằm trong CIDR của VPC hay không. <br> - Xem ví dụ subnet `/28` để tính số địa chỉ IPv4 có thể dùng sau khi AWS dành riêng năm địa chỉ. | [03/08/2026](#thứ-hai-03082026) | 03/08/2026 | [Subnet và CIDR](https://000003.awsfcaj.com/vi/1-introduce/1.1-subnets/) |
| 4 | **Subnet và bảng định tuyến** <br> - Phân biệt public subnet có tuyến trực tiếp đến Internet Gateway với private subnet. Xác định Availability Zone của từng subnet khi đọc sơ đồ VPC. <br> - Đọc hai trường **Destination** và **Target** trong route table. Phân biệt tuyến nội bộ `local` với tuyến đi ra ngoài VPC. | [05/08/2026](#thứ-tư-05082026) | 05/08/2026 | [Các loại subnet](https://000003.awsfcaj.com/vi/1-introduce/1.1-subnets/) <br> [Bảng định tuyến](https://000003.awsfcaj.com/vi/1-introduce/1.2-routetable/) |
| 5 | **Internet Gateway và NAT Gateway** <br> - Theo dõi đường đi IPv4 từ tài nguyên có IP công khai trong public subnet qua Internet Gateway. <br> - Đọc ví dụ public NAT Gateway đặt trong public subnet và dùng Elastic IP. Xác định cách tài nguyên trong private subnet khởi tạo kết nối ra Internet qua NAT Gateway. | [06/08/2026](#thứ-năm-06082026) | 06/08/2026 | [Internet Gateway](https://000003.awsfcaj.com/vi/1-introduce/1.3-internetgateway/) <br> [NAT Gateway](https://000003.awsfcaj.com/vi/1-introduce/1.4-natgateway/) |
| 6 | **Lọc lưu lượng và sơ đồ VPC** <br> - So sánh Security Group ở cấp tài nguyên với Network ACL ở cấp subnet. Đối chiếu cách Security Group tự cho phép lưu lượng phản hồi và cách Network ACL kiểm tra riêng chiều vào và chiều ra. <br> - Dùng VPC Resource Map làm mẫu để phác thảo public subnet, private subnet và các bảng định tuyến liên kết. | [07/08/2026](#thứ-sáu-07082026) | 07/08/2026 | [Security Group](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.1-securitygroup/) <br> [Network ACL](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.2-networkacls/) <br> [VPC Resource Map](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.3-vpc-resource-map/) |

## Kết quả trong tuần {#kết-quả-tuần-6}

- Lần đường đi của một gói tin từ subnet qua bảng định tuyến đến đích trong ví dụ VPC.
- Xác định Security Group ở tài nguyên và Network ACL ở subnet để chọn đúng chỗ kiểm khi kết nối bị chặn.

### Ghi chép theo ngày

#### Thứ Hai (03/08/2026)

Tôi đọc CIDR để tìm phạm vi địa chỉ của subnet. Khi tính số địa chỉ còn dùng được trong ví dụ, tôi để ý tới phần IPv4 AWS giữ lại.

Trong bài, subnet /28 có 16 địa chỉ IPv4. Theo quy tắc thông thường, AWS giữ lại 5 địa chỉ nên còn 11 địa chỉ có thể gán. Con số này giúp tôi nhớ phải chừa phần dành riêng khi tính chỗ đặt tài nguyên.

#### Thứ Tư (05/08/2026)

Tôi nhìn route table để biết subnet có đường qua Internet Gateway hay đi theo một tuyến khác. Tôi đọc từng dòng theo đích cần tới và nơi chuyển tiếp.

Tôi xem subnet đang gắn với bảng tuyến nào trước khi đọc Destination và Target. Tuyến local là dấu hiệu tôi dùng để biết lưu lượng vẫn đi trong VPC.

#### Thứ Năm (06/08/2026)

Tôi lần hai đường IPv4 trong sơ đồ. Public subnet có tuyến ra Internet Gateway. Private subnet trong ví dụ đi qua NAT Gateway đặt ở public subnet.

Đường đi trực tiếp trong ví dụ public subnet còn dùng địa chỉ công khai của tài nguyên. Với private subnet, tôi theo tuyến mặc định tới public NAT Gateway rồi xem tiếp đường ra Internet.

#### Thứ Sáu (07/08/2026)

Tôi xem Security Group ở tài nguyên và Network ACL ở lớp subnet. Khi lần đường đi của gói tin, tôi xác định cần xem luật nào cho chiều vào và chiều ra.

Lúc xem phản hồi, tôi để ý Security Group theo dõi trạng thái kết nối. Với Network ACL, tôi phải xem thêm luật cho chiều ra để đọc đủ ví dụ.

### Ghi chú thực hành

#### Sơ đồ đường đi của gói tin IPv4 {#sơ-đồ-em-dùng-để-lần-đường-ipv4}

Sơ đồ tóm tắt hai đường đi ra Internet trong bài. Tôi xác định subnet trước, xem route table rồi lần đến gateway.

{{< mermaid >}}
graph TD
  A["Tài nguyên ở public subnet"] --> B["Route table"]
  B --> C["Internet Gateway"]
  D["Tài nguyên ở private subnet"] --> E["Route table"]
  E --> F["NAT Gateway ở public subnet"]
  F --> C
  C --> G["Internet"]
{{< /mermaid >}}

Nếu tuyến đã đúng mà kết nối vẫn vướng, tôi xem tiếp Security Group của tài nguyên và Network ACL của subnet.

#### Ví dụ tính địa chỉ và kiểm tra đường ra Internet {#ví-dụ-ôn-tập--đếm-địa-chỉ-rồi-lần-đường-ra-internet}

Với subnet IPv4 /28 trong bài, tôi tính 2 mũ 4, tức 16 địa chỉ. Trừ 5 địa chỉ AWS giữ lại theo quy tắc subnet thông thường, kết quả còn 11 địa chỉ có thể gán. Tôi đưa bước này vô phần tính dung lượng trước khi đếm số tài nguyên cần đặt. [Tài liệu AWS về kích thước subnet](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)

Sau đó tôi lấy ví dụ tài nguyên trong private subnet cần khởi tạo kết nối ra ngoài. Tôi mở bảng tuyến của subnet, lần target tới public NAT Gateway rồi xem tiếp đường qua Internet Gateway. Khi tuyến đã đúng, tôi xem thêm luật ở tài nguyên và subnet để giải thích dòng lưu lượng đi về theo đường nào.

{{< worklog-navigation >}}
