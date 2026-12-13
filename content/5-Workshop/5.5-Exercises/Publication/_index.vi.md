---
title: "Soạn, duyệt và công bố chính sách"
weight: 6
chapter: false
pre: " <b> 5.5.6. </b> "
---

## Chuẩn bị vai trò và tài liệu thử

Bài này cần môi trường thử đã duyệt thay đổi và các vai trò có quyền soạn, duyệt, công bố. Dùng một mã thử chưa có, ví dụ `LAB-WARRANTY`, và một tài khoản khách riêng để đối chiếu. Chọn ngày hiệu lực phù hợp với buổi thử. Giữ mã **LAB** và ghi rõ điều khoản là dữ liệu tổng hợp để phân biệt với chính sách dùng thật.

## Đi qua từng trạng thái

1. Trong **Quản trị → Chính sách**, tạo mục thử với nội dung như “Yêu cầu bảo hành mẫu được tiếp nhận trong 30 ngày kể từ ngày mua”, rồi lưu bản nháp.
2. Ở phiên khách, tìm theo mã thử trong **Chính sách chung**. Kiểm mục nháp chưa xuất hiện. Nếu đang sửa chính sách thử đã công bố, đối chiếu khách vẫn thấy bản đang áp dụng.
3. Quay lại bản đã lưu, chọn **Gửi duyệt**. Dùng vai trò được cấp để **Duyệt bản nháp**. Đọc lại mã, nội dung và mốc hiệu lực trước khi chọn **Công bố bản đã duyệt**.
4. Ở phiên khách, làm mới danh sách và mở đúng mã thử. Kiểm phiên bản có hiệu lực và mở điều khoản gốc. Nếu thử qua trợ lý, chọn nguồn chính sách này và dùng chế độ trích nguồn để đối chiếu.
5. Sau buổi thử, người có quyền xử lý trạng thái của chính sách thử theo kế hoạch dọn. Nếu phạm vi đã duyệt gồm ngừng công bố, mở lại phiên khách để xác nhận mục đó ngừng xuất hiện.

![Mã LAB-WARRANTY trong trang quản trị, ở trạng thái bản nháp đã lưu và chưa công bố](/aws-internship-worklog/images/policy-assistant/workshop-local/06-policy-saved-draft.png)

*Ảnh chụp trên máy với dữ liệu mô phỏng. Trang quản trị cho thấy **LAB-WARRANTY** đã lưu nháp và chưa công bố.*

![Tài khoản khách mở mã LAB-WARRANTY và đọc điều khoản bảo hành mẫu có hiệu lực](/aws-internship-worklog/images/policy-assistant/workshop-local/07-policy-effective-customer.png)

*Trong cùng bài mô phỏng, phiên khách mở đúng mã **LAB-WARRANTY** sau khi công bố, thấy ngày bắt đầu hiệu lực và điều khoản 30 ngày.*

| Trạng thái | Điều cần kiểm |
| --- | --- |
| Đã lưu nháp, đang duyệt hoặc đã duyệt | Bản nháp vẫn chưa trở thành nội dung phục vụ khách. |
| Đã công bố và đang có hiệu lực | Tài khoản khách mở được đúng mã thử và đọc được nội dung đã duyệt. |
| Đã ngừng công bố | Kiểm lại bằng phiên khách và ghi thời điểm thay đổi. |

[Tiếp theo · Giám sát và xử lý sự cố]({{< relref "/5-Workshop/5.6-Operations" >}}) · [Đối chiếu ngày hiệu lực]({{< relref "/5-Workshop/5.7-PolicyAssistant/PolicyValidity" >}}) · [Kết quả năm luồng SS1]({{< relref "/5-Workshop/5.8-Evidence#đối-chiếu-năm-luồng-nghiệp-vụ" >}})
