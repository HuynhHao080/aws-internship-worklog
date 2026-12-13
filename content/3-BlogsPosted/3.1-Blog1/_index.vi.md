---
title: "Lambda chạy được 30 phút rồi, có nên bỏ SQS khi xử lý PDF?"
lastmod: 2026-12-13
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

Đăng ngày 13/12/2026 · [Xem bài viết trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2369825047115787)

Một người dùng vừa tải PDF lên và muốn biết khi nào có thể đặt câu hỏi. Nếu bước đọc tài liệu mất vài phút, ứng dụng nên trả kết quả ngay hay để người dùng theo dõi trạng thái? Bài công bố của AWS về giới hạn 30 phút cho Lambda Event Functions khiến tôi nhìn lại câu hỏi này.

## Giới hạn mới thay đổi điều gì?

AWS tăng thời gian chạy tối đa cho các lượt gọi Lambda Event Functions theo nhu cầu từ 15 lên 30 phút trong các trường hợp được hỗ trợ. Một tác vụ xử lý tài liệu dài có thêm thời gian để hoàn thành. Nếu tác vụ đến từ SQS, tăng timeout của hàm cũng đòi hỏi rà lại *visibility timeout*, tức khoảng thời gian một tin nhắn được tạm ẩn sau khi worker nhận nó. [Bài công bố của AWS](https://aws.amazon.com/blogs/compute/announcing-30-minute-timeout-for-on-demand-aws-lambda-event-functions/)

## Hàm nào có giới hạn 30 phút?

Giới hạn trong tiêu đề áp dụng cho **Lambda Event Functions chạy theo nhu cầu**. Bài AWS phân biệt chúng với Web Functions và MicroVMs. Với Lambda Managed Instances, giới hạn cho gọi đồng bộ là 30 phút, còn các lượt gọi bất đồng bộ và một số ánh xạ nguồn sự kiện có thể lên đến 90 phút. Nếu dùng durable functions, cần theo dõi hai mốc riêng là timeout của mỗi lần gọi và thời hạn của cả quy trình có checkpoint.

![Ba dạng chạy Lambda gồm Event Functions, Web Functions và MicroVMs](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2026/11/19/ComputeBlog-2833-1.png)

*Hình 1 của AWS Compute Blog. Mỗi dạng chạy giải quyết một kiểu công việc và có giới hạn thời gian riêng.*

## Cấu hình timeout và kiểm tra các giới hạn xung quanh

Có thể đổi timeout trong **General configuration** của Lambda, qua AWS CLI hoặc thuộc tính `Timeout` của AWS SAM. Ví dụ dưới đây dùng 1.800 giây để minh họa cách đọc cấu hình. Tôi sẽ chọn thời hạn thực tế dựa trên số liệu xử lý PDF.

```yaml
Properties:
  Timeout: 1800
```

![Màn hình cấu hình Lambda với timeout 30 phút](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2026/11/19/ComputeBlog-2833-2.png)

*Hình 2 của AWS Compute Blog. Timeout được đặt ở cấu hình của hàm.*

| Cách gọi | Điều tôi sẽ kiểm tra khi tăng timeout |
| --- | --- |
| Đồng bộ | Thời gian chờ của trình duyệt, API và các dịch vụ trung gian. |
| Bất đồng bộ qua Lambda | Chính sách retry, thời hạn sự kiện và nơi nhận lỗi cuối cùng. |
| SQS kích hoạt Lambda | Visibility timeout, xử lý lặp, báo lỗi theo từng bản ghi và dead-letter queue. |

Với SQS, AWS khuyến nghị visibility timeout ít nhất gấp sáu lần timeout của hàm và cộng thêm thời gian chờ gom lô nếu có. Với hàm 30 phút và cửa sổ gom lô bằng 0, phép tính cho ra tối thiểu 3 giờ. Giá trị càng dài thì một tác vụ lỗi có thể càng mất thời gian để xuất hiện lại, nên tôi sẽ thử ca lỗi bên cạnh ca chạy thành công. [Cấu hình SQS làm nguồn sự kiện cho Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)

## Ca kiểm thử tôi sẽ bổ sung

Tôi sẽ dùng các PDF mẫu cùng loại nhưng khác số trang để ghi thời gian xử lý và tỷ lệ lỗi, rồi theo dõi tuổi của tin nhắn cũ nhất trong hàng đợi và số tác vụ đi vào hàng đợi lỗi. Một ca riêng sẽ cho worker nhận lại cùng tác vụ để kiểm tra bản ghi trạng thái và kết quả trích xuất. Khi thời gian xử lý trung bình tăng gấp đôi ở cùng lưu lượng, số lượt thực thi đồng thời trung bình cũng tăng gần gấp đôi theo mô hình ước tính của bài AWS. [Luồng PDF và kiểm tra vận hành trong workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

## SQS giúp gì trong PolicyOS AI?

Trong dự án, tác vụ xử lý đi qua SQS sau khi ứng dụng đã ghi nhận tài liệu. Worker xử lý ở phía sau, còn trình duyệt theo dõi trạng thái để biết lúc nào có thể đặt câu hỏi. Khi có lỗi, đội vận hành có thể xem log của worker và hàng đợi lỗi để biết nên kiểm tra ở đâu. [Workshop PolicyOS AI]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

Với luồng này, tôi sẽ giữ SQS. Nếu có PDF xử lý sát giới hạn, tôi sẽ đo thời gian xử lý và kiểm tra các lượt retry trước khi quyết định tăng timeout.

## Khi Lambda hết giờ giữa một lần xử lý PDF

Hãy lấy một ví dụ giả định. Worker đã trích được văn bản từ 20 trang và vừa ghi kết quả xuống S3. Trước khi cập nhật trạng thái tài liệu sang **Sẵn sàng**, hàm hết thời gian chạy. Lúc này người dùng vẫn thấy **Đang xử lý**, dù đã có một phần kết quả. Khi thông điệp xuất hiện lại trong hàng đợi, lần chạy sau phải phân biệt được tài liệu đã hoàn tất, tài liệu còn dang dở và tài liệu đã bị thay thế bằng bản mới.

Trong thiết kế tôi đề xuất, khóa của mỗi công việc gồm **mã tài liệu và phiên bản đầu vào**. Worker dùng khóa đó khi ghi kết quả, rồi chỉ chuyển trạng thái của đúng phiên bản đang xử lý. Một lượt đến muộn của bản cũ vì vậy không thể đánh dấu bản mới là đã xong. Nếu người dùng bấm tải lại cùng một tệp, hệ thống cũng cần quyết định đó là yêu cầu xử lý lại bản cũ hay tạo phiên bản mới. Hai lựa chọn có ý nghĩa khác nhau với lịch sử tài liệu.

| Sự cố giả định | Điều cần quan sát trong lần chạy tiếp theo |
| --- | --- |
| Worker bị dừng trước khi xuất bất kỳ nội dung nào | Tác vụ có thể chạy lại và cuối cùng tạo được kết quả cho đúng phiên bản. |
| S3 đã có kết quả nhưng trạng thái chưa cập nhật | Lượt chạy sau khôi phục hoặc ghi lại kết quả một cách an toàn, rồi cập nhật trạng thái. |
| Một thông điệp được giao hai lần | Người dùng chỉ thấy một kết quả nhất quán cho cùng phiên bản. |
| Tệp lỗi liên tục qua nhiều lượt | Tác vụ được đưa vào hàng đợi lỗi theo cấu hình và có dấu vết để điều tra. |

## Chọn timeout từ số liệu thay vì lấy giá trị tối đa

Tôi sẽ đo riêng thời gian chờ trước khi worker bắt đầu, thời gian trích xuất và thời gian từ khi có kết quả đến lúc giao diện hiển thị **Sẵn sàng**. Ba khoảng thời gian trả lời ba câu hỏi vận hành khác nhau. Hàng đợi già đi dù từng PDF chạy nhanh có thể cho thấy lượng việc đến vượt khả năng xử lý. Nếu thời gian trích xuất tăng chủ yếu ở PDF scan, tôi sẽ phân loại theo loại tài liệu trước khi đổi cấu hình cho toàn bộ worker.

Ví dụ giả định với nhóm tài liệu thông thường chạy dưới một phút và một nhóm nhỏ mất tám phút, tôi sẽ đo lại nhóm chậm trước. Sau đó tôi mới so sánh tăng timeout cho worker hiện tại với tách riêng nhóm tài liệu chậm. Thử nghiệm cần theo dõi tỷ lệ hoàn tất, thời gian người dùng chờ và số lượt phải làm lại. Với PolicyOS AI, đây là cách kiểm chứng quyết định giữ SQS và chọn timeout phù hợp với dữ liệu thực tế.

## Bài thử tải đột biến với hai nhóm tài liệu

Tôi sẽ chia bộ PDF mẫu thành nhóm có lớp chữ và nhóm scan. Mỗi nhóm cần có vài tệp ngắn, vài tệp dài và ít nhất một đầu vào không xử lý được. Đầu tiên, tôi gửi từng tệp một để có mốc so sánh. Sau đó, tôi gửi nhiều tệp trong một khoảng thời gian ngắn để xem nhóm xử lý chậm ảnh hưởng thế nào đến những tài liệu đến sau. Mỗi lượt ghi thời điểm nhận tệp, lúc worker bắt đầu, lúc lưu kết quả và lúc trạng thái đổi trên giao diện. Tôi sẽ giữ nguyên bộ tệp và cách gửi khi so sánh hai cấu hình để thay đổi về tải không lẫn vào kết quả.

Điều tôi quan tâm là tài liệu bị chậm ở đâu. Ví dụ, nếu lần gửi dồn làm thời gian chờ đầu hàng tăng nhưng thời gian trích xuất của từng tệp vẫn tương đương lượt gửi lẻ, kéo dài timeout sẽ không giải quyết nút thắt chính. Nếu chỉ vài tệp bị dừng sát giới hạn, tôi sẽ mở log theo mã công việc và xác định chúng đang đọc ảnh scan, chờ dịch vụ bên ngoài hay chuẩn bị ghi kết quả. Cùng một trạng thái **Đang xử lý** có thể che các nguyên nhân khác nhau.

| Mẫu quan sát trong bài thử | Quyết định cần cân nhắc |
| --- | --- |
| Thời gian chờ tăng cho cả nhóm nhanh và chậm | Rà tốc độ nhận việc, khả năng xử lý đồng thời và giới hạn của dịch vụ phía sau. |
| Chỉ nhóm scan chạy sát timeout | Cân nhắc cấu hình hoặc luồng riêng cho nhóm scan rồi chạy lại bộ thử. |
| Tệp hỏng liên tục quay lại hàng đợi | Phân biệt lỗi có thể thử lại với lỗi do đầu vào và kiểm tra đường đi đến hàng đợi lỗi. |
| Worker cùng xử lý nhiều lần cho một phiên bản | Rà khóa công việc, cách ghi kết quả và điều kiện cập nhật trạng thái. |

## Đọc kết quả bằng nhật ký của một tài liệu

Trong báo cáo thử nghiệm, tôi sẽ lấy một tài liệu bị chậm và ghi lại trình tự từ khi tải lên đến lúc người dùng thấy kết quả. Mỗi dòng chỉ cần mã công việc, phiên bản, thời điểm và trạng thái. Nếu phải xử lý lại, ghi thêm số lần nhận và nguyên nhân mà worker nhìn thấy. Một ví dụ có trình tự đầy đủ sẽ giúp kiểm tra bảng tổng hợp. Chẳng hạn, cùng một tệp xuất hiện ở hai lượt xử lý có thể bị đếm thành hai tệp hoàn thành nếu số liệu được nhóm theo lần chạy thay vì theo phiên bản tài liệu.

Tôi sẽ chọn cấu hình sau khi so cả nhóm chạy nhanh lẫn nhóm chạy chậm. Nếu người dùng thấy tài liệu sẵn sàng sớm hơn nhưng số tác vụ xử lý lặp hoặc lỗi xuất hiện nhiều hơn, tôi sẽ xem đó là dấu hiệu cần điều tra tiếp. Độ trễ, tỷ lệ hoàn tất và khả năng giải thích một lỗi đều là kết quả của bài thử.

## Bài học cho PolicyOS AI

Tôi giữ SQS để tách lúc người dùng gửi PDF khỏi lúc Worker xử lý và để lần theo các lượt nhận khi có lỗi. Trong môi trường nghiệm thu SS1, ca Worker hết thời gian chạy ghi nhận ba lần timeout và thông điệp tương ứng trong Document DLQ. Ca đó xác minh đường đi khi hết lượt xử lý theo cấu hình nghiệm thu. Mốc 30 phút trong bài là giới hạn được AWS công bố. [Ma trận SS1, mục 31](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv).

## Nguồn tham khảo

- Tarun Rai Madan, Dan Slusariuc, Snehil Ameta (19/11/2026). [30-minute timeout for on-demand Lambda Event Functions](https://aws.amazon.com/blogs/compute/announcing-30-minute-timeout-for-on-demand-aws-lambda-event-functions/).
