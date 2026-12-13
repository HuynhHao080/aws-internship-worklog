---
title: "Các bài Blog kỹ thuật"
lastmod: 2026-12-13
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Tôi viết ba bài này từ những câu hỏi gặp khi làm **PolicyOS AI** và từ các buổi chia sẻ của **First Cloud AI Journey**. Mỗi bài bắt đầu bằng một vấn đề cụ thể, đối chiếu với tài liệu AWS và giải thích cách áp dụng vào dự án.

## 3.1. [Lambda chạy được 30 phút rồi, có nên bỏ SQS khi xử lý PDF?](3.1-blog1/)

Giới hạn chạy dài hơn giúp Worker có thêm thời gian xử lý. Bài viết giải thích vì sao SQS vẫn cần thiết để xếp hàng, thử lại và lần dấu một PDF bị kẹt. Tôi dùng ca Worker hết giờ của PolicyOS AI để minh họa.

## 3.2. [Một web server Node.js chạy thẳng trên Lambda thì khác gì?](3.2-blog2/)

Từ ví dụ dashboard của AWS, tôi giải thích cách Server-Sent Events gửi cập nhật qua một kết nối HTTP. Sau đó tôi đề xuất cách so sánh SSE với polling cho màn hình theo dõi PDF của PolicyOS AI.

## 3.3. [AI dẫn đúng trang PDF, nhưng có áp dụng đúng điều khoản không?](3.3-blog3/)

Bài viết đi từ một ca mở đúng trang nguồn đến tình huống câu trả lời bỏ qua ngoại lệ. Tôi phân tích cách kiểm tra theo quy tắc trong Amazon Bedrock và liên hệ với một ca thiếu căn cứ trong PolicyOS AI.

*Ba bài hiện có trên Worklog. Tôi sẽ bổ sung liên kết sau khi đăng bài lên AWS Study Group.*
