---
title: "Minh chứng sinh viên cần bổ sung"
weight: 3
date: 2026-10-21
---

> **Ghi chép tháng 10–11/2026.** Dùng [trang hồ sơ cuối kỳ]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) để xem bản hiện tại. [Nhật ký 24 tuần]({{< relref "/1-Worklog" >}}), [ba bài đã đăng]({{< relref "/3-BlogsPosted" >}}) và [minh chứng Workshop]({{< relref "/5-Workshop/5.8-Evidence" >}}) được cập nhật ở các trang riêng.

### Ghi chép tại thời điểm rà soát

<!-- policy-assistant-managed:begin -->
## Bản chính — cập nhật tài liệu 06/11/2026

**Model của bản chính:** Global Claude Haiku 5.5. Ứng dụng xếp hạng từ khóa trên văn bản PDF và chính sách. Các báo cáo kiểm thử có ngày bên dưới ghi lại từng bản đã nghiệm thu. [Bằng chứng chuyển model](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/haiku55-migration.md).

**[Bộ hồ sơ nộp]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}})**

**Bản chính là [Policy Assistant](https://djreo5eptvwk5.cloudfront.net/). Các phần tháng 10 bên dưới là lịch sử của môi trường test khác.**

- Đọc [đề xuất hiện tại]({{< relref "/2-Proposal/CurrentSolution" >}}) để xem bài toán, phạm vi, kiến trúc cần tự vẽ, kế hoạch chốt, đầu vào COST và rủi ro. [Chương bản chính]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) giữ danh mục và bằng chứng qua từng release.
- Đã có đăng ký công khai, PDF riêng/text/OCR, hỏi đáp có nguồn, lịch sử, draft/publish/hiệu lực chính sách, thông tin shop, đánh giá tổng hợp và hỗ trợ có consent. [Phối hợp hỗ trợ]({{< relref "/5-Workshop/5.7-PolicyAssistant/SupportTeam" >}}) bổ sung nhận việc/bàn giao/ghi chú nội bộ; không tự tạo quyền nhân viên hạn chế hoặc quyền đọc PDF khách.
- Snapshot runtime gần nhất: **322 Python đạt, 11 live bỏ qua; 67 frontend đạt; 20 HTTP checks đạt**, ba tài khoản QA và yêu cầu thử đã dọn. 40 tệp frontend và 6 Lambda khớp artifact. Timestamp UTC 05/11 tương ứng 06/11 Việt Nam; không phải lần chạy mới khi mở trang. Không gọi model/PDF/OCR/email trong đợt HTTP này. [Báo cáo](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/support-team-verification.md), [CI ứng dụng](https://github.com/HuynhHao080/aws-policy-assistant/actions/runs/42072920395).
- Nội dung shop vẫn **DEMO**; còn chờ chính sách thật được phê duyệt, browser/accuracy/tải/restore/email theo phạm vi. Budget 50 USD chỉ cảnh báo; dự toán 6,63 USD/budget 20 USD bên dưới thuộc môi trường cũ, không dùng làm giá bản hiện tại.
- Ba blog đã đăng, minh chứng office/sự kiện, sơ đồ tự vẽ, Pricing Calculator và video còn chờ evidence cá nhân. Bản thảo kỹ thuật không phải bài đã đăng. Không sửa ngày thực tập, daily worklog hoặc tạo ảnh/điểm thay sinh viên.

Nội dung có AI hỗ trợ; sinh viên phải tự rà soát, thực hiện và giải thích. Kết quả DOM không phải visual browser; artifact/CI không phải accuracy hoặc SLA. Giữ nguyên mọi FAIL/PASS và ảnh lịch sử đúng môi trường.

### Tài liệu lịch sử bên dưới
<!-- policy-assistant-managed:end -->

# Điều kiện nộp bài — không tạo minh chứng giả

Phiên phát triển này chưa xác minh độc lập buổi office hoặc sự kiện nào. Điều đó không có nghĩa bạn chưa tham gia, mà là chưa có minh chứng được đối soát. Bonus còn phụ thuộc thái độ, chuyên cần và chất lượng workshop; sửa code không bảo đảm được.

| Yêu cầu | Sinh viên cần cung cấp | Trạng thái |
|---|---|---|
| Thông tin sinh viên | Giữ profile/liên hệ/ảnh theo D17; đối soát độ chính xác và quyền ảnh người khác | Chủ dự án đã đồng ý công khai thông tin cá nhân; phần khác chưa có evidence vẫn PENDING |
| Giai đoạn 12 tuần | Ngày đầu/cuối thật, đối chiếu profile tháng 7–12 và 25 tuần nguồn | Chờ bổ sung |
| Daily Worklog | Mỗi ngày thật: việc, kết quả, commit/lab/ghi chú có ngày, tồn đọng | Giữ dòng lịch sử, chưa xác minh |
| Ba blog | Đọc/chỉnh bản thảo, tự đăng khi phù hợp, bổ sung ba URL/ngày thật khác nhau | Có ba bản thảo Việt/Anh; chưa đăng |
| Kiến trúc tự thiết kế | Tự vẽ icon AWS, file chỉnh sửa/ngày và giải thích lựa chọn | Có hướng dẫn; thiếu bản tự vẽ |
| Demo AWS | [Frontend test](https://d3ataim7dfsl7t.cloudfront.net/) và evidence AWS đã lọc | B4 19 PASS; B5 FAIL lịch sử; B5-R7 10 PASS; D15 CI 19/19 steps PASS; không production-ready |
| Tự đánh giá | Xác nhận/thay bảng xếp loại mẫu, nêu hiểu biết/đóng góp của mình | Bản nháp |
| Sharing/Feedback | Trải nghiệm thật, xác nhận/bỏ lời kể mentor/phúc lợi/hợp tác chưa đúng | Nội dung mẫu chưa xác minh |

## Office — tối thiểu 10 buổi thật

Mỗi dòng cần ngày/địa điểm/thao tác thật, ảnh/check-in/record gốc và quyền công khai. Để trống phần chưa có. Không bịa ngày, không tự dùng ảnh sự kiện làm bằng chứng office khi thiếu bối cảnh.

| Buổi | Ngày/địa điểm thật | Minh chứng gốc/reference | Sinh viên xác nhận |
|---|---|---|---|
| 1 | Cần bổ sung | Cần bổ sung | Chưa |
| 2 | Cần bổ sung | Cần bổ sung | Chưa |
| 3 | Cần bổ sung | Cần bổ sung | Chưa |
| 4 | Cần bổ sung | Cần bổ sung | Chưa |
| 5 | Cần bổ sung | Cần bổ sung | Chưa |
| 6 | Cần bổ sung | Cần bổ sung | Chưa |
| 7 | Cần bổ sung | Cần bổ sung | Chưa |
| 8 | Cần bổ sung | Cần bổ sung | Chưa |
| 9 | Cần bổ sung | Cần bổ sung | Chưa |
| 10 | Cần bổ sung | Cần bổ sung | Chưa |

## Sự kiện — tối thiểu 3 sự kiện thật

| Sự kiện | Tên/ngày thật | Ảnh check-in rõ mặt + nguồn sự kiện | Điều học được |
|---|---|---|---|
| 1 | Cần bổ sung | Cần bổ sung | Cần bổ sung |
| 2 | Cần bổ sung | Cần bổ sung | Cần bổ sung |
| 3 | Cần bổ sung | Cần bổ sung | Cần bổ sung |

Giữ hai trang/ảnh sự kiện có sẵn nhưng không tự tính đạt. Cần caption/ngày thật/check-in rõ mặt bạn và quyền công khai ảnh có người khác. Không tạo sự kiện hoặc ảnh thứ ba giả.

## Các nguy cơ mất điểm

Thiếu blog HOẶC daily có thể làm Worklog = 0; thiếu architecture HOẶC trình bày Proposal/Workshop làm Workshop = 0; không có sản phẩm thật làm Demo = 0; thiếu COST làm Trình bày = 0. Sơ đồ hoàn toàn AI không thay phần tự thiết kế. Website đã có dự toán có ngày và hướng dẫn tái lập, nhưng minh chứng sinh viên và điều kiện vận hành/production còn mở; demo AWS đã đạt trong phạm vi B4/B5-R7.

## Đối soát D17

Legacy identity đã disabled/global sign-out; ứng dụng đã publish lịch sử sanitized và CI sửa thành công. Không cần tạo lại các bước AWS đã PASS. Quyền công khai liên hệ/ảnh của chủ dự án đã được chấp thuận; không tự coi đó là quyền dùng thông tin riêng của người khác. Các ledger office/sự kiện/blog/kiến trúc chưa có bằng chứng vẫn PENDING. AWS test chưa cleanup và chưa có ngày kết thúc được duyệt.

Ảnh nhóm sự kiện và ảnh minh họa lab cũ được giữ nguyên theo D17. Chúng không tự chứng minh chuyên cần/việc đã làm trong kỳ hiện tại; chủ dự án cần đối soát nguồn ảnh, quyền công khai người khác và các định danh tài khoản không thuộc mình trước publication. Không có ảnh nào bị tự xóa hoặc làm mờ.
