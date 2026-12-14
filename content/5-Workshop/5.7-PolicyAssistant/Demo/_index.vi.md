---
title: "Demo PolicyOS AI"
date: 2026-10-21
weight: 4
menuTitle: "Demo"
pre: " <b> 5.1.4. </b> "
disableToc: true
---

{{< project-navigation >}}

## Kịch bản trình bày 5–7 phút

Mở sẵn [bài thực hành dẫn nguồn]({{< relref "/5-Workshop/5.5-Exercises/Citations" >}}), [sơ đồ kiến trúc]({{< relref "/5-Workshop/5.3-Architecture" >}}) và [bảng minh chứng]({{< relref "/5-Workshop/5.8-Evidence" >}}). Mỗi tab trả lời một câu hỏi của người xem: người dùng thao tác thế nào, dữ liệu đi qua đâu và phần nào đã được kiểm chứng.

| Thời gian | Nội dung và tài liệu mở |
| --- | --- |
| 0:00–0:45 | Nêu bài toán: khách cần biết một điều khoản có áp dụng cho mình và đọc được trang gốc. |
| 0:45–2:00 | Dùng [sơ đồ SS1](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png) để đi từ Cognito, API và S3 qua SQS, Worker tới trang nguồn. |
| 2:00–4:20 | Mở ảnh local của PDF mẫu và chỉ câu **30 ngày ở trang 1**, sau đó mở ảnh câu hỏi phí giao hàng nhận phản hồi thiếu căn cứ. Khi dẫn hồ sơ SS1, nói rõ **30 ngày ở trang 1** là ca đối chứng có điều khoản rõ và **7 ngày làm việc ở trang 2** là C1. F1 gốc báo thiếu căn cứ. |
| 4:20–5:30 | Trình bày [ảnh Console và kết quả nghiệm thu]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#9-bằng-chứng-để-đối-chiếu" >}}). Giải thích JWT xác thực người dùng và API kiểm quyền sở hữu PDF. |
| 5:30–6:30 | Giải thích giả định của [dự toán AWS]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}}) và phạm vi riêng của R7-RC2 so với SS1. |

Dùng ảnh và kết quả đã lưu khi trình bày theo kịch bản này. Có thể mở [video demo Workshop]({{< relref "/5-Workshop/5.8-Evidence#video-demo-ss1" >}}) khi trình bày ngoại tuyến. Các thao tác đăng nhập, tải PDF hoặc gửi câu hỏi thuộc bài thực hành khi có môi trường và tài khoản được duyệt.

Mở [bài thực hành với hai PDF gốc]({{< relref "/5-Workshop/5.8-Evidence#thu-voi-pdf-goc" >}}) nếu muốn dành một phút hỏi đáp cùng người xem. Tạm dừng ở tình huống điện thoại Samsung còn trong 14 ngày nhưng nứt màn hình do rơi. Mở trang 2 để kiểm ngoại lệ, rồi đối chiếu trang 3 để giải thích vì sao cần đọc cả hai điều khoản.

Nếu còn một phút, mở [bài tự kiểm dẫn nguồn]({{< relref "/5-Workshop/5.8-Evidence#tu-kiem-dan-nguon" >}}). Đọc câu hỏi về hạn nộp trước, cho người xem chọn có đủ căn cứ hay chưa, rồi đối chiếu với điều kiện hóa đơn của F1. Dùng C1 để nhắc đọc đúng đơn vị ngày làm việc.

Nếu cần giải thích ba luồng còn lại, dùng [bảng năm luồng nghiệp vụ]({{< relref "/5-Workshop/5.8-Evidence#đối-chiếu-năm-luồng-nghiệp-vụ" >}}). Nêu một điểm kiểm cho mỗi luồng: đánh giá gắn với đúng câu trả lời, hỗ trợ có xác nhận chia sẻ, và bản nháp chỉ xuất hiện với khách sau khi công bố và đến hiệu lực.

<details>
<summary>Tài liệu lịch sử</summary>

Giữ lại các ghi chép và liên kết của những bản trước để đối chiếu theo ngày.

<!-- policy-assistant-managed:begin -->
## Bản chính — cập nhật tài liệu 06/11/2026

**Model của bản chính:** Global Claude Haiku 5.5. Ứng dụng xếp hạng từ khóa trên văn bản PDF và chính sách. Các báo cáo kiểm thử có ngày bên dưới ghi lại từng bản đã nghiệm thu. [Bằng chứng chuyển model](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/haiku55-migration.md).

**[Bộ hồ sơ nộp]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}})**

**Bản chính là [Policy Assistant](https://djreo5eptvwk5.cloudfront.net/). Các phần tháng 10 bên dưới là lịch sử của môi trường test khác.**

- Đọc [đề xuất hiện tại]({{< relref "/2-Proposal/CurrentSolution" >}}) để xem bài toán, phạm vi, kiến trúc cần tự vẽ, kế hoạch chốt, đầu vào COST và rủi ro. [Chương bản chính]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) giữ danh mục và bằng chứng qua từng release.
- Đã có đăng ký công khai, PDF riêng/text/OCR, hỏi đáp có nguồn, lịch sử, draft/publish/hiệu lực chính sách, thông tin shop, đánh giá tổng hợp và hỗ trợ có consent. [Phối hợp hỗ trợ]({{< relref "/5-Workshop/5.7-PolicyAssistant/SupportTeam" >}}) bổ sung nhận việc/bàn giao/ghi chú nội bộ; không tự tạo quyền nhân viên hạn chế hoặc quyền đọc PDF khách.
- Snapshot runtime gần nhất: **322 Python đạt, 11 live bỏ qua; 67 frontend đạt; 20 HTTP checks đạt**, ba tài khoản QA và yêu cầu thử đã dọn. 40 tệp frontend và 6 Lambda khớp artifact. Timestamp UTC 05/11 tương ứng 06/11 Việt Nam; không phải lần chạy mới khi mở trang. Không gọi model/PDF/OCR/email trong đợt HTTP này. [Báo cáo](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/support-team-verification.md), [CI ứng dụng](https://github.com/HuynhHao080/aws-policy-assistant/actions/runs/42072920395).
- Nội dung shop vẫn **DEMO**; còn chờ chính sách thật được phê duyệt, browser/accuracy/tải/restore/email theo phạm vi. Budget 50 USD chỉ cảnh báo; dự toán 6,63 USD/budget 20 USD bên dưới thuộc môi trường cũ, không dùng làm giá bản hiện tại.
- Đây là ghi chép của bản tháng 11. Sơ đồ, video và các minh chứng dùng khi trình bày nằm tại [minh chứng cuối kỳ]({{< relref "/5-Workshop/5.8-Evidence" >}}).

Nội dung có AI hỗ trợ; sinh viên phải tự rà soát, thực hiện và giải thích. Kết quả DOM không phải visual browser; artifact/CI không phải accuracy hoặc SLA. Giữ nguyên mọi FAIL/PASS và ảnh lịch sử đúng môi trường.

### Tài liệu lịch sử bên dưới
<!-- policy-assistant-managed:end -->

> Hiện trạng 23/10/2026: B4 API/SDK 19 PASS; B5 FAIL lịch sử; B5-R7 browser 10 PASS; D3-A đã containment; D11 publish sanitized history/CI FAIL; D15 CI 19/19 steps PASS. Demo test: [https://d3ataim7dfsl7t.cloudfront.net/](https://d3ataim7dfsl7t.cloudfront.net/). Không production-ready; không chạy login/upload/poison mới nếu chưa có phê duyệt phù hợp.

# Demo và bảo vệ 5–7 phút

**Môi trường test đã triển khai và được nghiệm thu trong phạm vi B5-R7.** D17 chỉ cập nhật tài liệu, không xác minh lại availability hoặc tạo dữ liệu AWS mới. Nếu dùng local phải giữ nhãn OFFLINE. Không dùng stack cũ để mô tả release test. Môi trường vẫn duy trì; chưa có ngày cleanup được duyệt.

| Thời gian | Thao tác / lời giải thích | Bằng chứng |
|---|---|---|
| 0:00–0:40 | Bài toán tra chính sách chung và thư viện tài liệu riêng; kiểm byte/hash PDF, không AI/OCR/RAG | UI, môi trường/revision đúng |
| 0:40–1:40 | Sơ đồ chính bạn vẽ: Cognito/API/Lambda, hai bảng, S3/version, SQS/worker/DLQ/recovery, CloudWatch | File chỉnh sửa/ngày, icon AWS chính thức |
| 1:40–3:10 | Alice login trực tiếp, POL-001/refund, upload PDF tổng hợp nhỏ, processed/download/library | State/hash gốc-worker-download khớp; quay sau khi xóa ô mật khẩu |
| 3:10–4:10 | Logout, Bob login, library riêng và ID Alice trả 404 | UI/HTTP thật, giải thích JWT khác ownership |
| 4:10–5:10 | Evidence đã chạy: từ chối quá size/sai định dạng, retry/DLQ; không chờ queue ngay giữa bài nói ngắn | Ngày/query window/mapping; phân biệt direct Invoke mixed event và redrive SQS |
| 5:10–6:10 | Dashboard/alarm nguyên trạng thái, gross 6,63 USD theo giả định và giới hạn chi phí | Bảng giá có ngày, tài nguyên thật; stack cũ/thuế/usage vượt tải tính riêng |
| 6:10–6:40 | Kết quả đo và giới hạn Scan/eventual index/enqueue-recovery/byte check | Ma trận thực tế, phần chưa đạt rõ ràng |

Không quay Network, Authorization, mật khẩu, auth response đầy đủ, signed URL/POST field hoặc tài liệu thật của người khác. Dùng file tổng hợp và evidence an toàn.

## Câu hỏi bảo vệ

| Câu hỏi | Ý cần tự giải thích |
|---|---|
| Vì sao HTTP API/Lambda/DynamoDB? | Managed cho tải nhỏ, không VM chờ; GetItem hiệu quả, Scan tốn theo dữ liệu đọc trước lọc và có giới hạn |
| JWT kiểm ở đâu? | Gateway issuer/audience, Lambda nhận sub authorizer; unit/direct Invoke không chứng minh chữ ký JWT |
| Vì sao Bob 404? | Owner check ở backend, list/cursor cũng gắn owner; CORS/ẩn nút không cấp quyền |
| S3 có kiểm Cognito? | Không; signed capability tạm, IAM/policy ràng buộc; ai giữ capability có thể dùng đến hết hạn |
| POST/versioning để làm gì? | Chặn key/MIME/size tại storage, chốt version để overwrite không thay byte đã nộp; header không phải quét mã độc/parser |
| Retry/trùng có làm sai state? | At-least-once, conditional state/attempt, partial failure, số lần nhận/DLQ; phân biệt input sai vĩnh viễn và lỗi dịch vụ tạm |
| Metadata → SQS atomic không? | Không; index đến hạn + recovery sửa crash gap và tạo duplicate an toàn; outage kéo dài cần operator |
| Chứng minh partial failure thế nào? | Nêu chính xác direct Lambda mixed event với dependency thật và SQS BatchSize 1 redrive riêng; không nhận là natural mixed batch |
| Errors bằng 0 có nghĩa không lỗi? | Không; partial response/caught HTTP 500 có thể invocation thành công; xem HTTP/log/queue/DLQ |
| Test tách hệ thống cũ ra sao? | Stack/bảng prefix/bucket/user riêng, data ARN giới hạn, không migrate hoặc sửa tài nguyên đang có |
| 6,63 USD gồm gì? | Một tháng tải giả định gồm monitoring, trước ưu đãi/thuế; stack cũ, extras và usage thật tách riêng |
| Rollback/cleanup? | Dừng rollout lỗi, phục hồi artifact/config tương thích đã duyệt; giữ data, chỉ xóa theo inventory và chủ sở hữu đồng ý |

## Tự vẽ kiến trúc

Tải [icon AWS chính thức](https://aws.amazon.com/architecture/icons/), đọc `docs/architecture-self-draw.md`. Chính bạn vẽ từng box ứng với resource thật; ghi protocol/identity/data từng mũi tên; vùng global/regional/auth/owner/capability; đường retry/DLQ/recovery. Giữ file chỉnh sửa/ngày và tự luyện giải thích không đọc câu trả lời AI. Mermaid/PNG tham khảo của trợ lý không được nộp làm thiết kế của sinh viên. Chỉ chèn endpoint/sơ đồ thật khi đã có.

## Budget và quyền thao tác

Budget toàn account 20 USD/tháng không phải hard spending cap; Budget test 10 USD theo tag PENDING. Dùng evidence đã lưu cho retry/DLQ. Không tạo message hoặc xóa dữ liệu để làm đẹp alarm; mọi cleanup/Retain cần phê duyệt riêng.

</details>
