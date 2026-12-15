---
title: "Chuẩn bị môi trường"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## Chọn cách theo bài

1. **Chạy bài trên giao diện.** Dùng trình duyệt, một tài khoản thử đã được cấp quyền và [PDF bảo hành mẫu](/aws-internship-worklog/workshop/policyos-warranty-sample.pdf). Mở đúng môi trường được duyệt cho buổi thực hành. Bài chính bật **Trích nguồn không dùng AI**.
2. **Trình bày bằng minh chứng đã lưu.** Mở [kịch bản demo]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}}), PDF mẫu và [ảnh Console]({{< relref "/5-Workshop/5.3-Architecture#ảnh-console-để-đối-chiếu" >}}). Cách này phù hợp khi không có tài khoản thử.
3. **Tái lập từ mã nguồn.** Chuẩn bị Git, Python 3.12, Node.js 22, AWS SAM CLI và một bản mã nguồn riêng. Phần triển khai lên AWS cần được duyệt riêng về tài khoản, vùng và quyền. [Hướng dẫn tái lập trên Windows](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/reproducibility/README.md)

Bài trình duyệt cần tài khoản thử đã cấp quyền. Nếu tự triển khai trên AWS, chuẩn bị thêm AWS CLI và hồ sơ quyền của tài khoản thử tại **Singapore (ap-southeast-1)**. Người triển khai cần quyền tạo Change Set, chuyển quyền thực thi cho CloudFormation và dọn các tài nguyên của bài. [Mở hướng dẫn triển khai]({{< relref "/5-Workshop/5.4-Deployment" >}}).

## Kiểm đầu vào trước khi làm

- Mở PDF mẫu trên máy và tìm câu **“Warranty returns are accepted within 30 days.”** Tệp có một trang và có lớp văn bản, nên có thể dùng để đối chiếu kết quả mà không cần OCR.
- Kiểm tra địa chỉ môi trường thử và tài khoản được cấp. Ca phân quyền cần hai tài khoản thử riêng. Luồng chính chỉ cần một tài khoản.
- Chuẩn bị chỗ ghi bốn thông tin: tên PDF, chế độ hỏi, trang nguồn và kết quả quan sát. Dùng dữ liệu mẫu khi chụp ảnh.

Muốn chắc mình đang dùng đúng tệp, mở PowerShell tại thư mục đã tải PDF rồi chạy `Get-FileHash -LiteralPath .\policyos-warranty-sample.pdf -Algorithm SHA256`. Kết quả của tệp trong Workshop là `8126defb692df99a6f293ba7226e36261eace6abfad026ee724ba67aceadc921`. Nếu tên tệp hoặc mã băm khác, tải lại PDF từ liên kết ở trên trước khi đối chiếu điều khoản.

## Phiếu chuẩn bị cho bài chính

| Cần xác nhận | Dấu hiệu có thể bắt đầu |
| --- | --- |
| Môi trường và tài khoản | Đăng nhập xong quay lại đúng ứng dụng thử. Trang **Tài liệu của tôi** mở được dưới tài khoản thử. |
| PDF mẫu | Mở trên máy và chọn được dòng chứa **30 days**. Đây là phần văn bản sẽ đối chiếu sau khi xử lý. |
| Phạm vi bài thử | Một PDF, một câu có điều khoản và một câu ngoài phạm vi. Dùng cùng tài liệu trong cả hai câu. |
| Minh chứng | Chuẩn bị ghi thời điểm, chế độ hỏi, tên PDF, trang và đoạn trích. Nếu giao diện báo lỗi, lưu dấu hiệu trước khi thử lại. |

Nếu chỉ đọc theo ảnh, dùng bộ minh chứng đã lưu ở mục 5.8. Ảnh **policy-standard** và **filing-window-clarified** dùng các PDF nghiệm thu riêng. Để tự làm bài, dùng **policyos-warranty-sample.pdf**.

[Pha tiếp theo · Kiến trúc và luồng dữ liệu]({{< relref "/5-Workshop/5.3-Architecture" >}}) · [Bắt đầu Lab 1]({{< relref "/5-Workshop/5.5-Exercises/UploadPdf" >}})
