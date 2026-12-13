---
title: "Nhật ký Tuần 5"
menuTitle: "Nhật ký Tuần 5"
date: 2026-08-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-5}

- Hiểu cách S3 tổ chức bucket, object và object key.
- Tìm hiểu cách bảo vệ dữ liệu và quản lý các phiên bản object.
- Đọc cách cấu hình AWS CLI và thực hiện các thao tác S3 cơ bản.

## Công việc trong tuần {#công-việc-triển-khai-trong-tuần}

| Thứ | Nội dung công việc | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Khái niệm Amazon S3** <br> - Phân biệt bucket là nơi chứa dữ liệu với object là tệp được lưu trong bucket. Đọc ví dụ `images/logo.png` để nhận diện object key và tiền tố `images/`. <br> - Xem cách đặt tên bucket và chọn AWS Region khi tạo bucket trong Console. | [27/07/2026](#thứ-hai-27072026) | 27/07/2026 | [Giới thiệu Amazon S3](https://000057.awsfcaj.com/vi/1-introduce/) <br> [Tạo S3 bucket](https://000057.awsfcaj.com/vi/2-prerequiste/2.1-creates3bucket/) |
| 3 | **Kiểm soát truy cập và mã hóa** <br> - Đọc ví dụ bucket policy yêu cầu bên tải lên chỉ định SSE-S3. So sánh kết quả của hai yêu cầu có và thiếu chỉ định mã hóa trong bài lab. <br> - Tìm hiểu cách S3 Block Public Access chặn yêu cầu đặt ACL công khai cho object. | [28/07/2026](#thứ-ba-28072026) | 28/07/2026 | [Yêu cầu mã hóa SSE-S3](https://000069.awsfcaj.com/vi/4-requiresse/) <br> [S3 Block Public Access](https://000069.awsfcaj.com/vi/6-s3pba/) |
| 4 | **Versioning và vòng đời dữ liệu** <br> - Theo dõi ví dụ tải lại `index.html` với cùng key và dùng **Show versions** để xem hai phiên bản. Tìm hiểu vai trò của delete marker khi xóa object. <br> - Đọc cách dùng lifecycle rule để chuyển lớp lưu trữ hoặc dọn phiên bản cũ. Xem khi nào có thể cân nhắc S3 Intelligent-Tiering. | [29/07/2026](#thứ-tư-29072026) | 29/07/2026 | [Bucket Versioning](https://000057.awsfcaj.com/vi/8-versioning/) <br> [Lớp lưu trữ và quản lý phiên bản](https://000057.awsfcaj.com/vi/12-notes/) |
| 5 | **Cài đặt và cấu hình AWS CLI** <br> - Xem hướng dẫn cài AWS CLI v2 trên Windows và Ubuntu, rồi dùng `aws --version` để kiểm tra bản cài đặt. <br> - Đọc cách thiết lập profile mặc định và profile đặt tên riêng. Xác định nơi khai báo thông tin xác thực, Region và định dạng đầu ra JSON. <br> - Ôn cách dùng `aws configure list` và `aws configure get region --profile devops` để đối chiếu cấu hình đang dùng. | [30/07/2026](#thứ-năm-30072026) | 30/07/2026 | [Cài đặt và cấu hình AWS CLI](https://000011.awsfcaj.com/vi/3-installcli/) |
| 6 | **Thao tác S3 qua AWS CLI** <br> - Đọc ví dụ dùng `aws s3 ls --profile devops` để liệt kê bucket với profile đã chọn. <br> - Theo dõi bài lab dùng `aws s3 cp` để tải một tệp mẫu lên bucket, sau đó dùng `aws s3 ls s3://bucket-name` để kiểm tra object. | [31/07/2026](#thứ-sáu-31072026) | 31/07/2026 | [Kiểm tra tài nguyên theo profile](https://000011.awsfcaj.com/vi/4-infras/) <br> [AWS CLI với Amazon S3](https://000011.awsfcaj.com/vi/5-s3/) |

## Kết quả trong tuần {#kết-quả-tuần-5}

- Dùng bucket, key và VersionId để mô tả chính xác đối tượng S3 cần kiểm tra.
- Ghi cách đối chiếu profile, Region và bucket trước khi đọc kết quả AWS CLI.

[Thiết kế tải và xác minh phiên bản PDF ở tuần 16]({{< relref "/1-Worklog/1.16-Week16" >}})

### Ghi chép theo ngày

#### Thứ Hai (27/07/2026)

Tôi dùng ví dụ tệp trong S3 để đọc bucket, key và tiền tố. Tiền tố giúp tôi lọc object theo nhóm, còn Region là thông tin tôi xem khi đọc cấu hình bucket.

Trong key images/logo.png, images/ là tiền tố, còn cả chuỗi dùng để tìm đúng object trong bucket. Khi lọc bằng tiền tố, tôi vẫn xem tên đầy đủ của tệp ở kết quả.

#### Thứ Ba (28/07/2026)

Tôi để phần quyền truy cập công khai và phần mã hóa dữ liệu thành hai mục. Trong ví dụ bucket policy, tôi xem điều kiện mã hóa được kiểm tra ở bước tải tệp nào.

Ví dụ có hai lượt tải, một có chỉ định kiểu mã hóa và một thiếu chỉ định. Tôi dùng cặp đó để hiểu điều kiện bucket policy, rồi xem Block Public Access ở phần truy cập công khai.

#### Thứ Tư (29/07/2026)

Tôi đọc trường hợp cùng một key giữ nhiều phiên bản. Delete marker giải thích vì sao phiên bản cũ vẫn còn dù cách xem mặc định không hiện object. Lifecycle là chỗ bài quản lý chúng theo thời gian.

Trong ví dụ index.html, tôi dùng phần Show versions để nhìn hai lượt tải. Nếu có delete marker, tôi xem lại phiên bản nào đang được tham chiếu trước khi giải thích vì sao file không hiện trong danh sách mặc định.

#### Thứ Năm (30/07/2026)

Trước khi đọc kết quả AWS CLI, tôi xem phiên bản công cụ, profile, Region và nguồn cấu hình. Nhờ vậy tôi biết lệnh trong bài đang nhắm tới môi trường nào.

Nếu Console có thông tin mà lệnh CLI trả ra kết quả khác, tôi xem profile và Region trước. Ví dụ trong bài có profile devops, nên tôi đọc cấu hình trên đúng profile đó.

#### Thứ Sáu (31/07/2026)

Tôi theo dõi ví dụ dùng CLI để liệt kê bucket, tải một tệp mẫu rồi kiểm tra kết quả theo cả bucket đích lẫn key.

Bài có một lệnh tải tệp và một lệnh liệt kê kết quả. Lượt liệt kê giúp tôi đối chiếu object đã xuất hiện ở bucket và key nào.

### Ghi chú thực hành

#### Cách xác định đúng đối tượng S3 {#em-xác-định-đúng-tệp-s3-bằng-cách-nào}

Tôi ghi **bucket, key và phiên bản** cạnh nhau. Nếu hai lượt tải trùng key, tôi xem phiên bản mới biết đúng lượt cần mở. Ý này quay lại lúc tôi thiết kế [luồng tải và xử lý PDF]({{< relref "/1-Worklog/1.16-Week16" >}}) và cần ghi phiên bản của tệp vừa tải lên.

#### Ví dụ đối chiếu hai phiên bản cùng một key {#ví-dụ-ôn-tập--phân-biệt-hai-lượt-tải-có-cùng-tên-trong-s3}

Giả sử tôi tải index.html hai lần với cùng key trong bucket có versioning. Tôi mở phần phiên bản để xem hai lượt. Nếu bài yêu cầu kiểm nội dung từ lượt đầu, tôi ghi đủ bucket, key và phiên bản cần đọc. Về sau nếu có lượt tải mới, ba thông tin đó vẫn cho tôi biết đang nói đến bản nào.

Khi đọc quy định truy cập, tôi hỏi ai được đọc tệp. Khi xem mã hóa, tôi tìm cách tệp được lưu. Còn nếu cần xử lý các phiên bản cũ lâu ngày, tôi xem lifecycle. Ví dụ này giúp tôi đặt đúng câu hỏi khi rà một luồng dùng S3.

{{< worklog-navigation >}}
