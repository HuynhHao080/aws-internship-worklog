---
title: "Kiểm tra quyền và chế độ AI"
weight: 3
chapter: false
pre: " <b> 5.5.3. </b> "
---

## Kiểm tra hiển thị theo tài khoản

1. Trong hồ sơ trình duyệt thứ nhất, đăng nhập tài khoản thử A. Mở PDF của A và kiểm văn bản trang 1 để xác nhận bài đang dùng đúng tài liệu.
2. Trong hồ sơ trình duyệt thứ hai, đăng nhập tài khoản thử B. Xác nhận đang ở phiên B rồi mở **Tài liệu của tôi** và bộ chọn **Nguồn tra cứu**. Ghi xem PDF của A có xuất hiện ở từng nơi hay không.
3. Đối chiếu kết quả kiểm quyền API ở [ma trận nghiệm thu SS1](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv). Hai quan sát có phạm vi khác nhau: danh sách trên giao diện cho thấy B thấy gì, còn ca API cho thấy yêu cầu truy cập chéo thực sự bị từ chối. Hai vai trò trong bài có thể được thao tác lần lượt bởi một người.

## Thử chế độ AI khi có duyệt chi phí

Từ PDF mẫu, mở **Hỏi từ PDF này**, bỏ chọn **Trích nguồn không dùng AI** và gửi một câu hỏi về thời hạn bảo hành. Đối chiếu **30 ngày**, **trang 1** và câu trích tương ứng. Nếu kết nối bị gián đoạn, kiểm tra lịch sử để biết câu hỏi đã được ghi nhận trước khi quyết định gửi thêm.

Quan sát lần thử theo đúng môi trường. Ca trích nguồn không dùng AI ở 5.5.2 và ca hỏi AI có chế độ khác nhau.

## Đọc kết quả OCR theo từng trang {#ocr}

Khi muốn tìm hiểu OCR, bắt đầu từ ca đã lưu ở [ma trận SS1, mục 19 và 53](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv). Bài PDF mẫu ở 5.5.1 dùng lớp văn bản. Ca OCR dùng một PDF scan riêng, có hai trang và có bằng chứng Textract chạy thực tế.

1. **Đọc ảnh gốc và văn bản trích theo từng trang.** Mở đúng PDF bằng **Xem văn bản**. Đối chiếu câu loại trừ sản phẩm điện tử ở trang 1 và thời gian xử lý tối đa **5 ngày làm việc** ở trang 2.
2. **Đối chiếu luôn câu trả lời và nguồn.** Nếu có ca hỏi AI đã được duyệt, kiểm câu về thời gian xử lý dẫn đúng trang 2 và câu về loại trừ dẫn đúng trang 1. Thiếu từ phủ định, nhầm **ngày làm việc** thành **ngày** hoặc dẫn nhầm trang đều làm ca tương ứng chưa đạt.
3. **Ghi riêng ba kết quả.** Lưu dấu vết Textract gắn với đúng tài liệu và phiên bản nếu người vận hành có quyền xem, mức khớp văn bản theo trang, và mức khớp câu trả lời với trang nguồn. Nếu chỉ xem minh chứng hoặc chỉ kiểm văn bản, ghi rõ ca AI của buổi thực hành chưa chạy.

## Đối chiếu hai lớp quyền

| Ca | Kỳ vọng |
| --- | --- |
| A mở PDF của A | Đọc được văn bản và mở đúng dẫn nguồn trong phạm vi của A. |
| B mở thư viện của B | Không thấy PDF riêng của A. Ghi riêng kết quả kiểm hiển thị và kết quả kiểm API có trong hồ sơ SS1. |
| Mở lại câu AI đã lưu | Chỉ tài khoản có quyền mở được lịch sử riêng của mình và đi từ bản ghi đã lưu tới trang nguồn. |

[![Ứng dụng hiển thị nguồn đã chọn và trạng thái sẵn sàng](/aws-internship-worklog/images/policy-assistant/ss1-browser/selected-source.png)](/aws-internship-worklog/images/policy-assistant/ss1-browser/selected-source.png)

*Ảnh SS1 cho thấy một PDF được chọn trong phạm vi Chỉ PDF đã chọn. Ảnh minh họa chọn phạm vi của ca AI đã nghiệm thu.*

[Mở ảnh lịch sử hỏi đáp trên điện thoại](/aws-internship-worklog/images/policy-assistant/ss1-browser/mobile-history.png). Ảnh thể hiện màn hình lịch sử của phiên thử SS1; ca kiểm phân quyền nằm trong biên bản riêng.

[Tiếp theo · Đánh giá câu trả lời]({{< relref "/5-Workshop/5.5-Exercises/Feedback" >}}) · [Giám sát và xử lý sự cố]({{< relref "/5-Workshop/5.6-Operations" >}})
