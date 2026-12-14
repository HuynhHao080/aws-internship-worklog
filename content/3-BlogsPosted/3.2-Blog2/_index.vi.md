---
title: "Một web server Node.js chạy thẳng trên Lambda thì khác gì?"
lastmod: 2026-12-14
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

Đăng ngày 14/12/2026 · [Xem bài viết trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2370421620389463)

Tại FCAJ Community Day, tôi nghe phiên chia sẻ về **AWS Lambda Web Functions**. Tôi đã quen với Lambda nhận một sự kiện rồi gọi handler. Bài AWS Compute Blog giúp tôi hình dung cách một web server Node.js chạy theo mô hình khác trên Lambda. [Nhật ký FCAJ Community Day]({{< relref "/4-EventParticipated/4.5-Event5" >}})

## Từ event handler đến HTTP server

Với Lambda Web Functions, ứng dụng Node.js có thể lắng nghe HTTP trên một cổng. Ví dụ của AWS là một dashboard dùng **Server-Sent Events (SSE)**. Trình duyệt mở một kết nối, rồi server gửi số liệu định kỳ qua kết nối đó. Cách này minh họa vì sao một server HTTP có ích khi giao diện cần nhận cập nhật liên tục. [Ví dụ của AWS](https://aws.amazon.com/blogs/compute/exploring-aws-lambda-web-functions-for-building-web-applications/)

## Hình dung luồng của dashboard SSE

Trình duyệt gửi yêu cầu mở kết nối theo dõi. Server Node.js gửi nhiều sự kiện qua cùng một phản hồi HTTP. Nếu đường truyền rớt, giao diện cần kết nối lại và lấy trạng thái gần nhất. Trong ví dụ AWS, server dùng địa chỉ ở biến môi trường `AWS_LAMBDA_HTTP_ENDPOINT`. Bài gốc liên kết mã mẫu để chạy dashboard trên máy trước khi thử trên AWS.

![Dashboard SSE hiển thị tuổi tiến trình và số kết nối](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2026/09/30/ComputeBlog-2664-2.png)

*Hình 2 của AWS Compute Blog. Dashboard giúp quan sát các kết nối SSE đang mở.*

## Chi phí của một kết nối đang chờ

Trong biểu đồ, thao tác tạo tải làm CPU tăng trong thời gian ngắn rồi giảm. AWS giải thích mô hình tính phí có ba thành phần gồm request, bộ nhớ và CPU hoạt động. Khi so sánh polling với SSE cho một trang theo dõi PDF, tôi sẽ đếm số lượt hỏi trạng thái, thời lượng các kết nối mở và lưu lượng khi người dùng kết nối lại. Một biểu đồ CPU riêng lẻ chưa đủ để ước lượng tổng chi phí.

![Đồ thị CPU tăng ngắn khi dashboard tạo tải](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2026/09/30/ComputeBlog-2664-3.png)

*Hình 3 của AWS Compute Blog. Biểu đồ minh họa CPU hoạt động trong một đoạn của phiên kết nối.*

## Đồng thời, nhiều vùng và xác thực

Một môi trường Web Functions có thể phục vụ nhiều yêu cầu. Khi tải tăng, Lambda bổ sung môi trường trong các giới hạn đã cấu hình. Trong bài gốc, các tác giả thử nhiều kết nối SSE và dùng CloudWatch để đọc số kết nối, số môi trường và thời gian CPU. Khi chạm giới hạn endpoint, ứng dụng cần xử lý HTTP 429 và tránh cho tất cả client kết nối lại cùng lúc.

![Nhiều kết nối SSE trong một môi trường Lambda](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2026/09/30/ComputeBlog-2664-4.png)

*Hình 4 của AWS Compute Blog. Đây là kết quả của bài mẫu AWS.*

Endpoint đa vùng trong bài dùng định tuyến theo độ trễ. Hình dưới ghi nhận một lần truy cập trong môi trường của tác giả, nên tôi sẽ đo lại từ vị trí người dùng dự kiến nếu dùng mô hình này. Bài mẫu có endpoint công khai. Với tài liệu riêng tư, bài toán thiết kế còn gồm xác thực phiên và quyền đọc của từng kết nối theo dõi.

![Dashboard trả kết quả từ vùng gần người dùng](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2026/09/30/ComputeBlog-2664-6.png)

*Hình 6 của AWS Compute Blog. Ảnh minh họa định tuyến đa vùng của bài mẫu.*

## Liên hệ với PolicyOS AI

PolicyOS AI cho phép giao diện kiểm tra trạng thái tài liệu trong lúc worker xử lý PDF. Nếu thử một phiên bản gửi cập nhật trực tiếp qua SSE, tôi sẽ so sánh thời gian giao diện nhận trạng thái mới, cách khôi phục khi mất kết nối và cách kiểm tra quyền đọc tài liệu. Dashboard trong bài AWS là ví dụ tham khảo cho phép so sánh đó.

Tôi sẽ cân nhắc SSE khi cần cập nhật liên tục. Với vài trạng thái rời rạc như đang xử lý, sẵn sàng và thất bại, cách kiểm tra theo định kỳ vẫn dễ giải thích và vận hành.

## Một thử nghiệm SSE cho trang trạng thái PDF

Trong một bản thử nghiệm, tôi sẽ giới hạn SSE vào màn hình theo dõi một tài liệu. Sau khi tải tệp, trình duyệt lấy trạng thái hiện tại qua API. Nếu tác vụ còn đang chạy, giao diện mở luồng cập nhật chỉ cho tài liệu đó. Khi nhận trạng thái **Sẵn sàng** hoặc **Thất bại**, trình duyệt đóng kết nối. Trang hỏi đáp vẫn dùng luồng HTTP hiện tại.

Một chi tiết dễ bỏ sót là khoảng thời gian giữa lần đọc trạng thái đầu tiên và lúc luồng bắt đầu. Worker có thể hoàn tất đúng lúc đó. Để tránh giao diện chờ mãi, server có thể gửi trạng thái hiện tại ngay khi thiết lập kết nối, rồi gửi các thay đổi sau đó. Nếu trình duyệt quay lại sau khi ngủ hoặc đổi mạng, nó sẽ đọc lại trạng thái trước khi mở luồng mới. Mỗi kết nối cũng cần kiểm tra quyền trên tài liệu theo phiên hiện tại.

| Tình huống thử nghiệm | Hành vi mong đợi |
| --- | --- |
| PDF xong trước khi mở luồng | Giao diện nhận trạng thái cuối ngay. |
| Mạng ngắt trong lúc worker hoàn tất | Sau khi kết nối lại, giao diện lấy được trạng thái mới nhất. |
| Mở nhiều tab cùng một tài liệu | Các tab hiển thị cùng một kết quả và đóng luồng khi hoàn tất. |
| Phiên đăng nhập hết hạn khi kết nối lại | Giao diện yêu cầu đăng nhập lại trước khi hiển thị trạng thái. |

## So sánh SSE và polling với cùng một tác vụ

Ví dụ minh họa, nếu một trang hỏi trạng thái mỗi 5 giây trong một phút, nó gửi khoảng 12 lượt hỏi trong khoảng đó. Với SSE, một kết nối khỏe có thể nhận nhiều thay đổi, nhưng vẫn chiếm tài nguyên trong thời gian chờ. Chi phí thực tế còn phụ thuộc vào số tab đang mở, việc người dùng rời trang và số lần kết nối lại. Phép tính 12 lượt chỉ minh họa cách ước lượng tải.

Tôi sẽ cho hai giao diện chạy với cùng bộ dữ liệu và cùng thời điểm cập nhật trạng thái phía server. Các chỉ số cần ghi là độ trễ từ khi trạng thái đổi tới lúc người dùng thấy, số request, số kết nối đồng thời và tỷ lệ phục hồi sau mất mạng. Nếu người dùng chủ yếu cần biết một lần khi tài liệu sẵn sàng, polling có thể đủ. Nếu giao diện cần báo nhiều bước xử lý và cập nhật nhanh, SSE có một lý do cụ thể để cân nhắc.

## Từ trạng thái của worker đến thông báo trên trình duyệt

Tôi sẽ thiết kế dữ liệu gửi qua SSE chỉ gồm mã tài liệu, trạng thái, số phiên bản trạng thái và thời điểm cập nhật. API lấy các trường này từ bản ghi mà người dùng đã được phép đọc. Khi worker ghi trạng thái mới, luồng gửi bản cập nhật tương ứng. Giao diện chỉ áp dụng dữ liệu cho tài liệu đang mở và có thể bỏ qua thông báo trùng hoặc đến muộn theo số phiên bản. Nội dung PDF và đoạn trích vẫn được lấy qua luồng truy cập tài liệu trong workshop.

Ba sự kiện giả định sau cho thấy lợi ích của số phiên bản. Trình duyệt mở luồng và nhận **Đang xử lý**, phiên bản 4. Mạng ngắt ngay khi worker hoàn thành. Khi mở lại luồng, server gửi **Sẵn sàng**, phiên bản 5. Nếu một phản hồi đọc trạng thái cũ đến muộn, giao diện có thể bỏ qua phiên bản 4. Với trang chỉ cần trạng thái cuối cùng, đọc bản ghi mới nhất sau khi kết nối lại là một phương án dễ thử. Nếu người dùng cần xem lịch sử của từng bước, việc lưu và phát lại các sự kiện sẽ là một yêu cầu riêng.

## Đo từ phía người dùng

Tôi sẽ dựng một bộ thử phát cùng chuỗi trạng thái cho cả hai phiên bản giao diện. Bộ thử chạy một lượt với mạng ổn định, một lượt có ngắt mạng rồi nối lại và một lượt khi nhiều tab theo dõi cùng một tệp. Tôi cũng sẽ đo riêng thời gian người dùng thực sự để trang mở. Một phiên kéo dài năm phút nhưng người dùng rời trang sau vài giây có ảnh hưởng khác hẳn năm phút giữ kết nối thật.

| Câu hỏi cần trả lời | Cách kiểm tra trong bài thử |
| --- | --- |
| Người dùng thấy trạng thái mới sớm hơn bao nhiêu? | Đo chênh lệch từ lúc bản ghi thay đổi đến lúc giao diện hiển thị. |
| Đóng tab có kết thúc việc theo dõi không? | Kiểm tra số luồng hoặc request còn hoạt động sau khi đóng tab. |
| Giao diện có phục hồi ổn định khi đổi mạng không? | Kiểm tra trạng thái cuối, số lần kết nối lại và số lần giao diện nhảy lùi trạng thái. |
| Người dùng có nhìn thấy tiến độ của đúng tài liệu không? | Dùng hai tài khoản và tài liệu mẫu thuộc mỗi tài khoản, rồi kiểm tra cả API đọc trạng thái và luồng SSE. |

Sau phép thử, tôi sẽ quyết định dựa trên chênh lệch mà người dùng cảm nhận được và công sức vận hành. Nếu thay polling bằng SSE chỉ bớt được một lần chờ ngắn, lợi ích có thể nhỏ so với việc duy trì kết nối và xử lý nối lại. Nếu người dùng thường chờ trước màn hình và cần nhìn thấy nhiều bước, dữ liệu đo có thể ủng hộ việc chuyển riêng màn hình đó.

## Bài học cho PolicyOS AI

Màn hình tài liệu hiện theo dõi tiến độ bằng cách gọi API định kỳ. SSE trong bài là phương án để thử. Tôi sẽ so hai cách trên cùng một tác vụ PDF và đo độ trễ từ lúc Worker cập nhật đến lúc trình duyệt hiển thị. Hai ca cần giữ trong bài thử là mất kết nối giữa chừng và tài khoản khác yêu cầu theo dõi tài liệu riêng.

## Nguồn tham khảo

- Julian Wood, Kim Wendt, Samrat Karak (13/10/2026). [Exploring AWS Lambda Web Functions for building web applications](https://aws.amazon.com/blogs/compute/exploring-aws-lambda-web-functions-for-building-web-applications/).
