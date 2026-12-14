---
title: "Các bài Blog kỹ thuật"
lastmod: 2026-12-14
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Ba bài viết ghi lại những câu hỏi tôi gặp khi làm **PolicyOS AI** và tham gia các buổi chia sẻ của **First Cloud AI Journey**.

## 3.1. [Lambda chạy được 30 phút rồi, có nên bỏ SQS khi xử lý PDF?](3.1-blog1/)

Khi Lambda có thể chạy lâu hơn, SQS còn vai trò gì trong luồng xử lý PDF? Bài viết lấy ca Worker hết giờ của PolicyOS AI để giải thích cách SQS giao lại tác vụ và khi nào tin nhắn đi vào hàng đợi lỗi.

Đăng ngày 13/12/2026 · [Xem bài viết trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2369825047115787)

## 3.2. [Một web server Node.js chạy thẳng trên Lambda thì khác gì?](3.2-blog2/)

Từ dashboard mẫu của AWS, bài viết giải thích cách một server Node.js gửi cập nhật qua Server-Sent Events (SSE). Phần cuối đề xuất cách so sánh SSE với polling trên màn hình theo dõi PDF của PolicyOS AI.

Đăng ngày 14/12/2026 · [Xem bài viết trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2370421620389463)

## 3.3. [AI dẫn đúng trang PDF, nhưng có áp dụng đúng điều khoản không?](3.3-blog3/)

Một câu trả lời có thể trích đúng trang nhưng vẫn bỏ sót ngoại lệ trong chính sách. Bài viết dùng tình huống này để giải thích cách kiểm tra theo quy tắc trong Amazon Bedrock và khi nào nên từ chối trả lời vì thiếu căn cứ.

Đăng ngày 14/12/2026 · [Xem bài viết trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2370440450387580)
