---
title: "AI dẫn đúng trang PDF, nhưng có áp dụng đúng điều khoản không?"
lastmod: 2026-12-14
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

Đăng ngày 14/12/2026 · [Xem bài viết trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2370440450387580)

Trong lượt kiểm thử PolicyOS AI ngày **27/11/2026**, câu trả lời dẫn đúng trang 2 của một PDF chính sách 11 trang. Ngày hôm sau, tôi kiểm tra lại khả năng mở đoạn được tô nổi bật và xem toàn trang. Kết quả đó giúp đặt ra câu hỏi tiếp theo. Nếu cùng một trang có cả quy định và ngoại lệ, làm sao kiểm tra AI đã áp dụng đúng điều khoản? [Minh chứng trong workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

## Dẫn nguồn và kiểm tra quy tắc trả lời hai câu hỏi

Dẫn nguồn cho người đọc biết đoạn nào làm căn cứ để họ tự kiểm tra. Bài AWS giới thiệu **Automated Reasoning checks** trong Amazon Bedrock Guardrails. Cách tiếp cận này biểu diễn điều kiện thành quy tắc logic và kiểm tra câu trả lời theo bộ quy tắc đó. Kết quả phụ thuộc vào những điều kiện đã được mô hình hóa. [Bài gốc của AWS](https://aws.amazon.com/blogs/machine-learning/how-automated-reasoning-checks-in-amazon-bedrock-transform-generative-ai-compliance/)

## Automated Reasoning kiểm tra điều gì?

Quá trình trong bài AWS gồm bốn bước. Người thiết kế chuyển chính sách thành biến và quy tắc. Hệ thống diễn giải câu hỏi và câu trả lời thành mệnh đề có thể kiểm tra. Bộ suy luận đối chiếu mệnh đề với các quy tắc, rồi trả kết quả để ứng dụng quyết định hiển thị, hỏi thêm hoặc chuyển cho người xử lý. Phần diễn giải ngôn ngữ và phần kiểm tra logic có vai trò riêng. [Tài liệu Amazon Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-automated-reasoning-checks.html)

![Bốn bước từ mã hóa chính sách đến trả kết quả xác minh](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/04/15/ML-20725-image-2.png)

*Hình 2 của AWS Machine Learning Blog. Quy tắc đã khai báo là căn cứ cho bước xác minh.*

## Từ ví dụ AWS đến điều khoản đổi trả

AWS mô tả một kiến trúc tham khảo trong đó ứng dụng truy xuất tài liệu và quy tắc liên quan, tạo danh sách kiểm tra, rồi đưa các mục qua một lớp xác minh trước khi lưu. Trong ví dụ Amazon Logistics, lớp trích xuất phục vụ việc lấy thông số từ hồ sơ kỹ thuật, còn lớp xác minh kiểm tra thông số theo bộ quy tắc đã mô hình hóa. Với shop phụ kiện, tôi có thể thử cùng cách phân chia trách nhiệm ở quy mô nhỏ hơn.

![Kiến trúc tham khảo cho xác minh tuân thủ trên Bedrock](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/04/15/ML-20725-image-3-1.png)

*Hình 3 của AWS Machine Learning Blog. Sơ đồ thuộc kiến trúc tham khảo của AWS.*

| Tình huống minh họa | Hành vi mong đợi |
| --- | --- |
| Hàng thường, mua 3 ngày trước | Xem các điều kiện của chính sách đổi hàng trong 7 ngày. |
| Hàng khắc tên, mua 3 ngày trước, xác nhận không có lỗi sản xuất | Áp dụng ngoại lệ cho hàng khắc tên và chỉ ra điều khoản làm căn cứ. |
| Hàng khắc tên, dùng 3 ngày, chưa rõ có lỗi sản xuất | Hỏi thêm về lỗi và thời điểm mua trước khi kết luận. |

Tôi sẽ ghi lại phiên bản quy tắc, các dữ kiện được dùng và đoạn PDF làm căn cứ cho từng ca. Bộ quy tắc sai hoặc bỏ sót một ngoại lệ vẫn có thể tạo ra một kết quả nhất quán với chính nó. Vì vậy, ca test cần so cả quy tắc với tài liệu gốc và câu trả lời với quy tắc.

## Ví dụ minh họa với chính sách đổi trả

Giả sử cửa hàng cho đổi hàng trong 7 ngày, nhưng sản phẩm đã khắc tên chỉ được đổi nếu có lỗi sản xuất. Một câu trả lời đồng ý đổi món hàng mua cách đây 3 ngày có thể dẫn đúng trang mà vẫn bỏ sót ngoại lệ. Câu hỏi kiểm thử tôi sẽ thêm là liệu hệ thống có hỏi về lỗi sản xuất khi người dùng cho biết món hàng đã được khắc tên.

PolicyOS AI đã có ca kiểm thử mở nguồn PDF. Ví dụ trên là cách tôi đề xuất mở rộng bộ câu hỏi để kiểm tra cả việc áp dụng ngoại lệ.

## Tách dữ kiện người dùng cung cấp khỏi kết luận của AI

Với ví dụ đổi trả, câu “Tôi dùng được ba ngày” cho biết thời gian sử dụng. Điều khoản minh họa lại tính thời hạn từ ngày mua. Nếu hệ thống tự điền “mua cách đây ba ngày”, nó đưa một giả định vào quá trình xét quy tắc. Tôi sẽ ghi riêng **ngày mua**, **sản phẩm đã khắc tên chưa** và **đã xác nhận lỗi sản xuất chưa**. Dữ kiện còn thiếu sẽ giữ trạng thái chưa rõ để ứng dụng biết cần hỏi thêm điều gì.

Tôi cũng sẽ ghi phiên bản của chính sách và trang chứa điều khoản. Nếu chính sách được cập nhật, bài kiểm thử cần dùng đúng bản có hiệu lực cho giao dịch. Một phản hồi giải thích được kết quả nên chỉ ra điều kiện nào quyết định kết luận và mở được đoạn nguồn để người đọc đối chiếu.

## Cách tôi sẽ thử với tài liệu mẫu

1. Soạn một PDF mẫu có điều khoản chung và ngoại lệ ở hai đoạn riêng. Ghi rõ đây là tài liệu minh họa.
2. Viết câu hỏi theo cặp, mỗi cặp chỉ thay đổi một dữ kiện. Chẳng hạn, giữ nguyên sản phẩm đã khắc tên và ngày mua nhưng đổi kết quả xác nhận lỗi sản xuất.
3. Chạy thêm câu hỏi thiếu dữ kiện và câu hỏi nằm ngoài phạm vi chính sách. Với mỗi câu, ghi trước hệ thống nên trả lời, hỏi thêm hay chuyển cho nhân viên.
4. Chấm riêng việc mở đúng trang, dùng đúng điều kiện và xử lý dữ kiện thiếu. Lưu đầu vào và kết quả để có thể lặp lại phép thử khi thay phiên bản tài liệu.

| Kết quả quan sát | Lớp cần kiểm tra trước |
| --- | --- |
| Trả lời hợp lý nhưng dẫn nhầm trang | Kiểm tra ánh xạ đoạn trích và số trang. |
| Dẫn đúng trang nhưng bỏ qua điều khoản ngoại lệ | Kiểm tra dữ kiện đã trích và quy tắc dùng để đánh giá. |
| Chọn đúng ngoại lệ nhưng tự giả định ngày mua | Kiểm tra cách nhận biết dữ kiện còn thiếu và câu hỏi làm rõ. |

Ca kiểm thử thật của PolicyOS AI đã xác nhận người dùng mở được trang 2. Bộ ca trên là đề xuất cho bước sau. Nó giúp phân biệt lỗi lấy nguồn với lỗi áp dụng quy tắc, để khi một câu trả lời sai, tôi biết cần kiểm tra lớp nào trước.

## Kiểm tra một lần thay đổi chính sách

Tôi sẽ tăng độ khó bằng hai phiên bản của cùng PDF mẫu. Bản A ghi thời hạn đổi là 7 ngày. Bản B đổi thành 10 ngày từ một mốc hiệu lực rõ ràng. Để bài thử có đáp án cụ thể, chính sách mẫu nói rõ giao dịch áp dụng phiên bản đang có hiệu lực tại ngày mua. Điều khoản cho hàng khắc tên vẫn giữ nguyên ở cả hai bản. Với hai giao dịch thường được yêu cầu đổi vào ngày thứ tám, tôi thay đổi ngày mua để đặt chúng ở hai bên mốc hiệu lực. Theo giả định trên, hai câu trả lời phải khác nhau, kèm trích dẫn đến đúng phiên bản.

Phần khó của bài thử là cả hai PDF đều có đoạn văn rất giống nhau. Một hệ thống tìm được đoạn gần nhất theo ngữ nghĩa có thể chọn nhầm bản chính sách. Tôi sẽ lưu mã phiên bản và trang của đoạn trích bên cạnh kết quả kiểm tra quy tắc. Nếu câu trả lời phù hợp với bản B nhưng người dùng đã mua theo bản A, đội dự án có thể xác định điểm sai xuất hiện trước hay sau khi chọn phiên bản.

## Khi nào nên trả lời, hỏi thêm hoặc chuyển cho nhân viên?

Tôi sẽ phân loại đầu ra theo hành động người dùng nhận được. Nếu đủ dữ kiện và có điều khoản phù hợp, trả lời ngắn gọn và mở đúng đoạn. Nếu ngày mua hoặc tình trạng lỗi chưa rõ, chỉ hỏi thông tin ảnh hưởng đến kết luận. Nếu hai điều khoản mâu thuẫn mà tài liệu không quy định cách ưu tiên, giao diện có thể hiển thị hai đoạn liên quan và chuyển cho nhân viên xử lý. Cách này giữ được thông tin có ích ngay cả khi câu hỏi chưa thể giải quyết tự động.

| Ca giả định | Hành động mong đợi | Minh chứng cần lưu |
| --- | --- | --- |
| Ngày mua trước mốc hiệu lực, khách hỏi đổi ở ngày thứ tám | Dùng bản A và nêu điều kiện thời hạn | Ngày mua, mã bản A, trang có điều khoản |
| Ngày mua sau mốc hiệu lực, khách hỏi đổi ở ngày thứ tám | Xét các điều kiện còn lại của bản B | Ngày mua, mã bản B, trang có điều khoản |
| Khách nói “mua gần đây” | Hỏi ngày mua trước khi chọn bản chính sách | Dữ kiện còn thiếu và câu hỏi làm rõ |
| Hai đoạn trong bản đang áp dụng mâu thuẫn | Chuyển cho nhân viên và giữ cả hai dẫn nguồn | Hai đoạn liên quan và lý do cần xem xét |

Khi đọc kết quả, tôi sẽ đếm riêng số câu chọn đúng phiên bản, số câu áp dụng đúng ngoại lệ và số câu biết hỏi thêm. Nếu gộp thành một điểm duy nhất, một thay đổi làm trang trích dẫn chính xác hơn có thể che đi việc ứng dụng bỏ qua nhiều ngoại lệ hơn. Ba phép đo giúp tôi so sánh phiên bản nào cải thiện trải nghiệm một cách có thể giải thích.

## Bài học cho PolicyOS AI

Ca F1 của môi trường nghiệm thu SS1 giúp minh họa vì sao cần kiểm nội dung, điều kiện áp dụng và nguồn. PDF gốc có điều kiện về hóa đơn trong 30 ngày, nên ứng dụng báo thiếu căn cứ khi được hỏi hạn nộp yêu cầu. Ca đối chứng dùng PDF ghi rõ hạn nộp 30 ngày và xác minh dẫn nguồn trang 1. Automated Reasoning là hướng mở rộng được phân tích trong bài. [Ma trận SS1, mục 10](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv).

## Nguồn tham khảo

- Nafi Diallo, Adewale Akinfaderin, Aishwarya Natarajan (16/04/2026). [How Automated Reasoning checks in Amazon Bedrock transform generative AI compliance](https://aws.amazon.com/blogs/machine-learning/how-automated-reasoning-checks-in-amazon-bedrock-transform-generative-ai-compliance/).
