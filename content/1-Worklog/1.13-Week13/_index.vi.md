---
title: "Nhật ký Tuần 13"
menuTitle: "Nhật ký Tuần 13"
date: 2026-09-27
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-13}

- Tìm hiểu cách mô tả hạ tầng bằng template CloudFormation có thể tái sử dụng.
- Lập kế hoạch ôn vòng đời của stack và phác thảo một kiến trúc AWS cơ bản.

## Công việc trong tuần {#kế-hoạch-học-tập-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **So sánh IaC với cấu hình thủ công** <br> - Đọc ví dụ cấp phát EC2 từ một template YAML và liệt kê các cấu hình được mô tả trong tệp. <br> - So sánh việc đổi tham số để tạo môi trường mới với việc nhập lại cấu hình thủ công trên AWS Console. <br> - Ghi lại cách lưu phiên bản template giúp xem lại thay đổi và lặp lại cấu hình đã thống nhất. | [21/09/2026](#thứ-hai-21092026) | 21/09/2026 | [Giới thiệu CloudFormation](https://000037.awsfcaj.com/vi/1-introduce/) <br> [Tạo template CloudFormation](https://000037.awsfcaj.com/vi/3-cloudformationbasic/3.2-createcloudformationtemplate/) |
| 4 | **Đọc cấu trúc template CloudFormation** <br> - Đánh dấu `Parameters`, `Resources` và `Outputs` trong ví dụ EC2. Xác định giá trị nhập lúc tạo stack, tài nguyên được khai báo và dữ liệu đầu ra. <br> - Đọc phần `Mappings` để xem cách tra giá trị theo khu vực, rồi theo dõi một tham chiếu trong template để hiểu cách các cấu hình liên kết với nhau. <br> - Phân biệt template là bản mô tả, stack là tập tài nguyên được quản lý và change set là bản xem trước thay đổi. | [23/09/2026](#thứ-tư-23092026) | 23/09/2026 | [Cấu trúc template mẫu](https://000037.awsfcaj.com/vi/3-cloudformationbasic/3.2-createcloudformationtemplate/) <br> [Ánh xạ theo khu vực](https://000037.awsfcaj.com/vi/4-cloudformationadvance/4.2-stackset/) |
| 5 | **Lập quy trình tạo, cập nhật và xóa stack** <br> - Lập thứ tự kiểm tra template, chọn tham số, tạo stack và dùng tab **Events** để theo dõi trạng thái. <br> - Mô tả cách đọc change set để nhận biết tài nguyên có thể bị thay thế. Nếu cập nhật lỗi, dùng Events để tìm tài nguyên báo lỗi và theo dõi rollback. <br> - Đọc phần dọn dẹp và xác định trạng thái `DELETE_COMPLETE` để kiểm tra việc xóa stack. | [24/09/2026](#thứ-năm-24092026) | 24/09/2026 | [CloudFormation cơ bản](https://000037.awsfcaj.com/vi/3-cloudformationbasic/) <br> [Dọn dẹp stack](https://000037.awsfcaj.com/vi/5-cleanup/) |
| 6 | **Phác thảo kiến trúc ôn tập** <br> - Vẽ một phương án ứng dụng web chạy trên EC2 trong VPC, lưu dữ liệu quan hệ ở RDS trong private subnet và lưu tệp trong S3. <br> - Đánh dấu đường kết nối ứng dụng đến cơ sở dữ liệu, quyền IAM cho EC2 truy cập S3 và vị trí thu thập chỉ số hoặc log bằng CloudWatch. <br> - Ghi thêm nơi có thể dùng Lambda cho tác vụ theo sự kiện và liệt kê thành phần phù hợp để đưa vào template. | [25/09/2026](#thứ-sáu-25092026) | 25/09/2026 | [Thiết lập RDS và subnet group](https://000015.awsfcaj.com/vi/4-configure-rds/) <br> [Thực hành CloudWatch](https://000008.awsfcaj.com/vi/) |

## Kết quả trong tuần {#ghi-chú-triển-khai-tuần-13}

- Phân loại đầu vào, tài nguyên và giá trị đầu ra trong CloudFormation template mẫu.
- Phác thảo cách dùng change set để xem trước thay đổi và tab Events để tìm tài nguyên báo lỗi.

### Ghi chép theo ngày

#### Thứ Hai (21/09/2026)

Tôi đọc template YAML để xem cấu hình EC2 được ghi ở mục nào. Nếu cần môi trường khác, tôi tìm tham số có thể đổi và đối chiếu với cách nhập từng thiết lập trên Console.

Cấu hình mẫu EC2 nằm trong YAML nên có thể đọc lại cạnh lần sửa. Khi nghĩ tới một môi trường khác, tôi tìm tham số có thể thay đổi trước khi xem phần tài nguyên mô tả chung.

#### Thứ Tư (23/09/2026)

Tôi đánh dấu Parameters, Resources và Outputs cho dễ đọc. Tôi lần thêm một Mapping theo khu vực, rồi ghi change set là chỗ xem trước những tài nguyên chịu tác động.

Tôi đặt ba câu hỏi khi đọc template. Người chạy đưa gì vào, stack tạo những gì và đầu ra nào sẽ dùng tiếp. Ví dụ Mapping giúp tôi lần thêm giá trị theo Region.

#### Thứ Năm (24/09/2026)

Tôi ghi trình tự đọc template, tạo stack và xem Events. Trong kịch bản cập nhật lỗi, tôi tìm tài nguyên báo lỗi, đọc lý do rồi xem rollback tới đâu trước khi tính bước kế tiếp.

Nếu change set báo một tài nguyên sắp bị thay thế, đó là chỗ tôi sẽ đọc trước lúc cập nhật. Trong phần dọn stack, tôi dùng mốc DELETE_COMPLETE để hiểu lần xóa đã đi tới bước nào.

#### Thứ Sáu (25/09/2026)

Tôi phác thảo web chạy trên EC2, RDS trong private subnet và S3 lưu tệp. Tôi đánh dấu đường tới cơ sở dữ liệu, chỗ cần IAM, chỗ xem log CloudWatch và tác vụ có thể đưa qua Lambda.

Ở bản phác thảo, đường EC2 tới RDS cần phần mạng, còn đoạn đọc tệp S3 có thêm phần IAM. Tôi để CloudWatch cạnh nơi ghi log để khi nhìn sơ đồ có thể lần tới nguồn giám sát.

### Ghi chú thực hành

#### Các điểm kiểm trước và sau khi cập nhật stack {#trước-và-sau-khi-cập-nhật-stack}

Đây là thứ tự tôi ghi lại từ bài CloudFormation. Tôi xem phạm vi trong change set, rồi qua Events theo dõi từng tài nguyên lúc cập nhật.

{{< mermaid >}}
graph TD
  A["Đọc template và tham số"] --> B["Xem change set"]
  B --> C["Xem tài nguyên có thể bị thay thế"]
  C --> D["Theo dõi cập nhật trong Events"]
  D --> E{"Có tài nguyên báo lỗi?"}
  E -->|Có| F["Đọc lý do và xem trạng thái rollback"]
  E -->|Không| G["Đối chiếu trạng thái và đầu ra"]
{{< /mermaid >}}

Sơ đồ EC2, RDS và S3 trong tuần là bài ôn đọc kiến trúc. Sang [Tuần 14]({{< relref "/1-Worklog/1.14-Week14" >}}), tôi bắt đầu từ bài toán người dùng và phạm vi tài liệu của PolicyOS AI.

#### Ví dụ đọc change set trước khi cập nhật {#ví-dụ-ôn-tập--đọc-một-change-set-trước-khi-quyết-định-cập-nhật}

Giả sử tôi sửa một tham số trong mẫu EC2 của bài. Khi xem change set, tôi ghi tài nguyên dự kiến thay đổi và mục nào báo sẽ thay thế. Nếu phạm vi lớn hơn điều tôi định sửa, tôi quay lại template và tham số để tìm chỗ tạo ra thay đổi trước. [Tài liệu CloudFormation về change set](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)

Khi theo dõi lần cập nhật trong bài, tôi xem Events ở cấp tài nguyên. Nếu có lỗi, tôi ghi tên tài nguyên, lý do và trạng thái rollback. Với lượt cập nhật thành công, tôi xem lại đầu ra và tài nguyên liên quan. Nhìn hai mốc trước và sau cập nhật làm tôi dễ giải thích điều gì được dự kiến và điều gì đã được ghi nhận.

{{< worklog-navigation >}}
