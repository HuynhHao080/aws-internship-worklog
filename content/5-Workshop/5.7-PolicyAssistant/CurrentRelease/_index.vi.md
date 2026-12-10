---
title: "Bản chính — chức năng, kiểm chứng và bàn giao"
date: 2026-11-04
weight: 2
menuTitle: "Bản bàn giao"
pre: " <b> 5.1.2. </b> "
---

{{< project-navigation >}}

## Trạng thái bộ nộp tháng 12/2026

**R7-RC2 đã triển khai, nghiệm thu production một phần.** Điểm strict SS1 **60/63**. Ứng viên **63/63 ngoại tuyến** cùng hợp đồng cuối **56 tuyến / 55 JWT** vẫn đóng băng. Change Set chuyển tiếp đã chuẩn bị và chưa thực thi. Migration chờ kết quả PUT legacy hoặc hồ sơ đối soát bền có căn cứ sở hữu. Bằng chứng đăng nhập, trình duyệt, OCR và trả lời giữ đúng phạm vi bản phát hành và fixture đã kiểm.


## Bàn giao cuối R7-RC2 · 08/12/2026 ICT

**Đã triển khai, nghiệm thu production một phần.** API và Worker RC2 đã lên stack public. Public smoke đạt 12/12 và health healthy. [Workshop cuối]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) ghi triển khai, test ngoại tuyến và trình bày bằng F1/C1 lịch sử. Profile B R6 giữ 11/13. Sáu ca API RC2, browser có đăng nhập và upload UI thông thường chưa nghiệm thu live. Hồ sơ nộp cục bộ có bộ SS1 gốc và báo cáo bổ sung as-built.

Các phần bên dưới giữ ngày và bằng chứng của bản phát hành trước.


**Xem văn bản PDF.** Trong thư viện chọn **Xem văn bản**, hoặc mở trích dẫn để tới đúng trang. Có thể tìm không dấu, tô kết quả, nhảy trang và tải TXT. API thật đã qua chín ca với PDF hai trang giả lập và tài khoản thử đã dọn. [Bằng chứng](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/pdf-text-verification.md).

**Model của bản chính:** Global Claude Haiku 5.5. Ứng dụng xếp hạng từ khóa trên văn bản PDF và chính sách. Các báo cáo kiểm thử có ngày bên dưới ghi lại từng bản đã nghiệm thu. [Bằng chứng chuyển model](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/haiku55-migration.md).
# Policy Assistant — bản chính ngày 04/11/2026

## Cập nhật bàn giao · 12/11/2026

- **Khôi phục chính sách.** Mở chính sách tại Quản trị → Chính sách, mở **Bản công bố trước** và khôi phục thành bản nháp để rà soát. Nội dung hiện tại tiếp tục phục vụ khách cho đến lần công bố tiếp theo. Từ bản này, ứng dụng giữ một bản công bố khác nội dung gần nhất cho mỗi chính sách.
- **Hỗ trợ khách hàng.** Khách lọc các yêu cầu đã tải theo phản hồi nhân viên hoặc trạng thái đang mở. Nhân viên có thể đưa yêu cầu chờ lâu nhất lên đầu trong các trang đã tải. Phản hồi công khai xử lý trạng thái chờ của tin nhắn khách.
- **Hỏi đáp.** Khách có thể hỏi tiếp từ lịch sử riêng, đối chiếu đoạn trích, tải câu trả lời dạng TXT và xem lại bản nháp yêu cầu hỗ trợ trước khi gửi.

Bản ứng dụng đạt 341 kiểm thử Python cục bộ và 86 kiểm thử giao diện. Có 11 kiểm thử trực tiếp được bỏ qua trong lượt này. Trước khi nhận khách thật, chủ dự án cần duyệt nội dung shop và tự kiểm tra mô hình thật, email khôi phục và cảnh báo vận hành. [Mã nguồn và danh mục bàn giao](https://github.com/HuynhHao080/aws-policy-assistant/blob/0c96b04204261ae160dd1da8b1d8818a266897fb/docs/FEATURE-STATUS.md) · [CI ứng dụng](https://github.com/HuynhHao080/aws-policy-assistant/actions/runs/43078191728).

**[Bộ hồ sơ nộp]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}})**

**Đề xuất cập nhật 06/11:** [Bài toán, phạm vi, kiến trúc, COST, kế hoạch và rủi ro]({{< relref "/2-Proposal/CurrentSolution" >}}). Phần COST có đầu vào giả định, tổng tiền vẫn chờ Calculator; sơ đồ cần sinh viên tự thiết kế.

**Bản trước — phối hợp hỗ trợ:** [Nhận việc, bàn giao và ghi chú nội bộ]({{< relref "/5-Workshop/5.7-PolicyAssistant/SupportTeam" >}}) đã lên bản chính: **322 Python / 67 frontend / 20 kiểm tra HTTP đạt**, 3 tài khoản QA và yêu cầu thử đã dọn; 40 tệp frontend và 6 Lambda khớp artifact. Không gọi model, PDF/OCR hay email. Các đoạn bên dưới giữ bằng chứng của các bản trước.

**Mở rộng mới ngày05/11:** [Chính sách có thời hạn và kiểm soát nguồn AI]({{< relref "/5-Workshop/5.7-PolicyAssistant/PolicyValidity" >}}) đã triển khai:298Python/59frontend đạt,16API checks và cleanup đạt. Phần mới có demo tái lập về ngàyUTC+7, draft isolation, pagination và thay nguồn trước lưu; không thêm dịch vụ AWS hay gọi model trong lượt nghiệm thu live. Các số liệu31files/251tests dưới đây là snapshot trước mở rộng này.

> Công bố 05/11/2026 sau khi chủ dự án cho phép push/deploy: mã ứng dụng `82f37d2` đã lên GitHub và [CI đạt](https://github.com/HuynhHao080/aws-policy-assistant/actions/runs/42050386735); worklog `a48cd06` đã [deploy GitHub Pages thành công](https://github.com/HuynhHao080/aws-internship-worklog/actions/runs/42049972955). Frontend bản chính AWS đã xuất bản lại, invalidation hoàn tất; 31 file frontend và 6 Lambda khớp hash artifact. CloudFormation báo không có cập nhật backend cần thực hiện; không tạo thêm dịch vụ hoặc tăng budget/quota/model. Đây không phải lượt kiểm thử model, visual browser, tải hoặc phục hồi mới. Các nhận định “chưa push/local” trong phần lịch sử mô tả thời điểm trước công bố. [Báo cáo công bố](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/PUBLICATION-2026-11-05.md).

Ứng dụng: [Policy Assistant](https://djreo5eptvwk5.cloudfront.net/). Repo ứng dụng: `HuynhHao080/aws-policy-assistant`, thư mục làm việc `[local checkout]`. Repo worklog riêng: `HuynhHao080/aws-internship-worklog`. Mã local chưa push không tự xuất hiện trong source public. Hướng dẫn này có AI hỗ trợ; không phải nhật ký sinh viên đã tự thực hiện hoặc quyết định nghiệm thu của FCAJ.

Ngày 05/11, người dùng yêu cầu đồng bộ checkout `[local checkout]` từ mã nguồn ứng dụng chính. Đây là thư mục checkout thứ hai của cùng repo GitHub, không phải worklog hoặc đích AWS mới. Đồng bộ local không tự commit/push hay công bố site; các tài liệu lịch sử và config riêng được giữ/sao lưu theo báo cáo đồng bộ.

## Bài toán và giới hạn sản phẩm

Hỗ trợ shop nhỏ trả lời câu hỏi chính sách bằng nguồn công khai và tài liệu riêng của khách, đồng thời chuyển câu hỏi thiếu thông tin sang nhân viên qua yêu cầu hỗ trợ có đồng ý chia sẻ. Hiện là một shop dùng nội dung DEMO hư cấu; không có tích hợp đơn hàng/thanh toán, không tự hoàn tiền, không tự quyết định nguyên nhân hỏng hoặc cam kết pháp lý. Chưa có đơn vị vận hành/chính sách thật được phê duyệt.

## Chức năng đã có và cách tự kiểm tra

| Luồng | Hành vi và ranh giới cần trình bày |
|---|---|
| Tài khoản | Cognito tự đăng ký, xác nhận email, đăng nhập PKCE, quên mật khẩu; quyền quản trị kiểm ở backend |
| PDF riêng | Upload tối đa 10 MiB, 100 trang text hoặc 10 trang scan; phiên bản S3 được chốt; trạng thái lỗi rõ ràng; thư viện/đổi tên/tải/xóa theo chủ sở hữu |
| Xử lý nền | Stream metadata → dispatcher → SQS → worker; parser cô lập quyền; Textract cho scan; recovery, retry và DLQ |
| Hỏi đáp | Xếp hạng từ khóa, chọn chính sách/PDF/cả hai. Global Claude Haiku 5.5 trả lời kèm trích dẫn. |
| Lịch sử | Riêng từng tài khoản, tối đa 30 ngày, xuất JSON/xóa; bản ghi hết hạn bị ẩn dù TTL chưa dọn |
| Chính sách | Draft tách bản published; publish/archive/restore/discard có revision và audit; admin không vì có vai trò mà đọc được PDF khách |
| Hỗ trợ | Khách đồng ý trước khi gửi, category/mã đơn do khách nhập chưa xác minh; trao đổi trong app; nhân viên lọc, đổi trạng thái/priority; không tự gửi email hoặc đính kèm PDF/lịch sử |
| Shop | Draft/publish/withdraw/discard thông tin liên hệ; mode live yêu cầu thông tin và xác nhận; cấu hình shop không tự là nguồn AI |
| Chất lượng | Helpful/not-helpful và lý do cố định, đổi/rút đánh giá; revision, retry không đếm trùng; dashboard admin chỉ số tổng hợp/tháng hiện tại hoặc trước theo UTC, xuất JSON |
| Xóa tài khoản | Chặn truy cập trước, dọn dữ liệu và mọi phiên bản object bất đồng bộ; tổng hợp không định danh có thể còn sau khi xóa lịch sử |

Nguồn mã để đọc: `policy_assistant/app.py`, `assistant.py`, `pipeline.py`, `quality.py`, `tickets.py`, `shop.py`, `policy_admin.py`, `pdf_parser.py`, `template.yaml`, `frontend/src/`. Hợp đồng API và runbook trong `docs/api-contract.md`, `docs/production-runbook.md`. Kiểm tra tên route hiện hành trước khi viết snippet; không dùng tên endpoint tự suy đoán.

## Luồng dữ liệu để sinh viên tự vẽ kiến trúc

Frontend S3 private qua CloudFront HTTPS; Cognito cấp identity, API Gateway kiểm JWT, Lambda kiểm quyền trên từng tài nguyên. PDF vào S3 private theo owner và version; metadata lưu DynamoDB rồi dispatch xử lý nền. Parser không có quyền dịch vụ tùy ý. Nguồn text/vector được truy hồi có giới hạn trước khi gọi model; kết quả/history và bộ đếm chất lượng cập nhật bằng transaction có guard khi xóa tài khoản.

Stack, lưu trữ và OCR ở Singapore. Global Claude Haiku 5.5 có thể xử lý câu hỏi và đoạn trích ở các vùng AWS khác.

**Ghi chú lịch sử tháng 11.** Sơ đồ SS1 gốc hiện có trong bộ nộp cuối. Phần sau giữ checklist thiết kế của mốc trước. Sinh viên tự thiết kế/vẽ với [icon AWS chính thức](https://aws.amazon.com/architecture/icons/), đánh dấu trust boundary, dữ liệu riêng/chung, sync/async, retry/DLQ và liên vùng. Mỗi mũi tên cần tự giải thích payload, quyền và xử lý lỗi; không nộp worksheet AI làm sơ đồ tự thiết kế.

## Kiểm chứng đã ghi nhận — không phải chạy mới khi build worklog

[Tải bản bằng chứng đã lọc](/aws-internship-worklog/evidence/policy-assistant-2026-11-04.json). File chỉ xuất schema cho phép và hash báo cáo nguồn; không sao chép JWT, ID khách hoặc câu hỏi/câu trả lời. Thời điểm kiểm tra có trong JSON.

| Loại | Kết quả báo cáo release 04/11 | Phạm vi |
|---|---|---|
| Python 3.12 | 251 PASS, 11 SKIP | Kiểm thử local/mocked; live opt-in không bật |
| Frontend | 54 PASS và build | Node/DOM synthetic, không thay nghiệm thu hình ảnh trình duyệt |
| API chất lượng thật | 15 kiểm tra PASS | Hai identity tạm, fixture năm 2000 không hiển thị dashboard bình thường; lưu bằng helper operator và gọi feedback API thật; không gọi model/PDF/email |
| Dọn fixture | PASS trong báo cáo | Xóa hai identity, history và cohort tạm; không seed tháng thật |
| Artifact | 6 Lambda, 31 frontend files | Đối chiếu hash/metadata release; không phải screenshot, benchmark hoặc xác nhận đăng nhập mới |

Code SHA-256: `974197f606822d42a51a922694a30de95be06ac57a5a4ff30c1837089ab94273`. Không có kết quả mới cho load, khôi phục backup, email cảnh báo, độ chính xác model hoặc visual browser. Lịch sử B4/B5/B5-R7 và CI tháng 10 thuộc môi trường cũ, giữ nguyên.

## Tái lập local và đồng bộ worklog

Dùng Python 3.12, Node 26, AWS SAM CLI. Trong repo ứng dụng, thực hiện các bước README: cài `policy_assistant/requirements.txt` và `tests/requirements.txt`; `npm ci --prefix frontend --ignore-scripts`; `npm run build --prefix frontend`; `npm test --prefix frontend`; `python -m pytest tests -q`; `sam validate --lint --region ap-southeast-1`; `sam build`. Các bước unit/build không chứng minh cấu hình AWS đang deploy. Không bật biến live test hay chạy smoke/model khi chỉ cần kiểm tra local. Config mẫu không có backend thật và sẽ vô hiệu hóa đăng nhập.

```powershell
# Repo ứng dụng: kiểm tra drift, không ghi vào AWS/Git/site
python scripts/sync_fcaj_worklog.py --worklog [local checkout]
# Áp dụng phần kỹ thuật có quản lý; backup trước mọi lần sửa
python scripts/sync_fcaj_worklog.py --worklog [local checkout]
# Repo worklog, Hugo extended đúng phiên bản CI
hugo --minify
```

Công cụ chỉ sửa block có marker trong danh sách trang được phép, các trang hướng dẫn có quản lý và JSON đã lọc. Không sửa nhật ký daily, ảnh, thông tin cá nhân hay tự đăng blog; không push/deploy. Backup/manifest nằm ở `.deployment/worklog-sync-*` trong repo ứng dụng. Dùng Hugo extended **0.167.0** theo workflow; kiểm checksum bản tải chính thức trước khi chạy.

## Demo 7 phút — sinh viên chưa quay/thực hiện bản này

| Phút | Thao tác cần tự làm và giải thích |
|---|---|
| 0–1 | Nêu bài toán shop và nhãn DEMO; tự giải thích sơ đồ |
| 1–2 | Tài khoản A upload PDF tổng hợp, theo dõi processing; chỉ nói OCR nếu thật sự dùng PDF scan |
| 2–3 | Hỏi câu có nguồn và câu thiếu quy định; mở nguồn/trang, giải thích phạm vi truy hồi |
| 3–4 | Tài khoản B không đọc được PDF/history của A; không quay token/presigned URL |
| 4–5 | Gửi hỗ trợ có đồng ý, nhân viên phản hồi; chứng minh không tự đính kèm dữ liệu riêng |
| 5–6 | Đánh giá/đổi/rút phản hồi; admin xem số tổng hợp, giải thích không đồng nghĩa accuracy |
| 6–7 | Draft/publish, audit, chi phí và giới hạn; chỉ dùng số đo đúng nguồn/ngày |

Đây là kế hoạch, không phải evidence đã PASS. Không dùng fixture API có latency giả làm đầu ra model hay kết quả đo thực. Không chạy fault/poison/load hoặc xóa tài nguyên giữa bài demo. Cleanup tài nguyên cloud cần phạm vi riêng và đối soát dữ liệu/version/retained storage trước khi thực hiện; không có cleanup mới trong lần đồng bộ này.

## COST hiện tại — đầu vào chuẩn bị, chưa có Calculator

Ngân sách mục tiêu 30–50 USD/tháng. Dự toán test cũ là mốc lịch sử.

Giả định dự toán gồm 50 MAU, 100 PDF/tháng, 200 trang OCR, 1.000 câu trả lời × 8.000 input và tối đa 900 output token.

Dùng [AWS Pricing Calculator](https://calculator.aws/) và [giá Bedrock](https://aws.amazon.com/bedrock/pricing/) cho Global Haiku 5.5 từ Singapore. Tính cả lưu trữ, OCR, API, DynamoDB, Lambda, hàng đợi, log, cảnh báo và truyền dữ liệu.

## Các việc cá nhân còn chờ

### Kiểm tra bàn giao bổ sung — 05/11/2026

Bản mã nguồn đã được đóng gói, kiểm manifest/checksum và giải nén vào thư mục mới. Cài dependency trong venv Python 3.12 riêng và `npm ci` theo lockfile: **273 kiểm thử Python PASS, 11 live SKIP; 54 frontend PASS; SAM build cả sáu function và validate/lint PASS**. Lần build đầu chọn nhầm Python 3.13 từ PATH đã thất bại; chọn đúng thư mục Python 3.12 rồi build lại đạt, không hạ yêu cầu runtime.

Đây là nghiệm thu local mới, gồm 22 kiểm thử công cụ đồng bộ/đóng gói bổ sung; không thay số 251/54/15 của release cloud lịch sử phía trên. Dùng toolchain hệ thống và cache tải package chung, không phải máy/container/account AWS mới. Không chạy model hoặc kiểm thử AWS trực tiếp. Mã source được đóng gói bằng `scripts/source_bundle.py`, loại config thật, credentials, build/dependency và Git history; pattern scan không phải kiểm toán bí mật đầy đủ. Hướng dẫn và báo cáo trong repo ứng dụng: `docs/reproducibility/README.md`, `VERIFICATION-2026-11-05.md`, `requirements-verified-2026-11-05.txt`. CI đã thêm bước kiểm tra archive local; chưa có lần chạy GitHub CI mới hoặc xuất bản công khai.

Ba blog 3.4–3.6 là bản nháp; cần tự rà soát kỹ thuật, bổ sung đóng góp thật, đăng rồi lưu URL/ngày. Minh chứng office/sự kiện, ngày thực tập, sơ đồ tự vẽ, Calculator và video demo phải có evidence thật. Không tạo ngày/ảnh/điểm tự đánh giá thay sinh viên. Đọc [quy định workshop](https://hcm-rules.awsfcaj.com/3-project/) và [tiêu chí chấm](https://hcm-rules.awsfcaj.com/5-scoring/) trước nộp; không suy ra điểm hoặc eligibility từ test counts.

### Chuẩn bị nghiệm thu trước hạn QUEST 26

Ứng viên đóng băng 19d15c0 đã được triển khai trên stack nghiệm thu riêng. Sau bốn lần rollback, CloudFormation giữ tài nguyên đã tạo thành công và khôi phục tại chỗ stage API. Đã xác minh 56 tuyến, 55 JWT, sáu Lambda, bảy bảng, hai DLQ và chín alarm. Frontend công khai, health, cách ly tenant và hai trang OCR tiếng Anh đạt. E1 và E2 từ chối đúng. F1, C1, O1 và O2 vẫn trả lời từ chối trong lượt kiểm thử ứng viên, nên nghiệm thu AI đầu cuối còn một phần. R7-RC2 giữ mức strict 60/63. Demo dùng bằng chứng F1 và C1 lịch sử của R6.

Chromium xác minh riêng PKCE S256, tải PDF qua giao diện, đăng xuất và bố cục desktop/mobile. Đã quan sát luồng xử lý từ stream đến Worker, Parser và S3, khôi phục lease và đối soát PUT mất xác nhận. Native Dispatch DLQ đạt. Native Document DLQ đạt sau ba lần Worker timeout. Đã quan sát alarm gửi action tới SNS. Việc nhận email vẫn chưa xác minh.

### Kết quả runtime · 11/12/2026

Commit `3c4de49` chạy trên stack nghiệm thu riêng sau hai cập nhật chỉ đổi mã API Lambda. 68 ID tài nguyên giữ nguyên, với 56 tuyến và 55 JWT. Ứng dụng có xác thực xác nhận C1 trang 2 và O2 trang 1. E1/E2 từ chối đúng. F1 gốc nêu điều kiện hóa đơn. Một điều khoản tổng hợp ghi rõ hạn nộp đã cho câu trả lời 30 ngày, dẫn trang 1. O1 vẫn từ chối sau lần cập nhật OCR. Mở dẫn nguồn trong trình duyệt, OTP đăng ký và email SNS còn chờ xác minh. Đã chạy phản hồi, trả lời của nhân viên hỗ trợ và xuất bản chính sách với dữ liệu tổng hợp. R7-RC2 production giữ nguyên.

### Bằng chứng nghiệm thu cuối · 11/12/2026

Commit `8d52458` chạy trên stack nghiệm thu, giữ 68 ID tài nguyên, 56 tuyến và 55 JWT. Ma trận 63 dòng ghi 63 PASS, 0 PARTIAL, 0 FAIL. Đăng ký công khai, OTP qua email và bộ đếm Signup Guard đã xác minh. Trình duyệt mở đúng trang trích dẫn và khớp phiên bản, checksum cùng kiểm tra cách ly tenant. Fixture F1 gốc quy định điều kiện hóa đơn. Fixture riêng ghi rõ hạn nộp và xác nhận đáp án 30 ngày. O1 đạt sau xử lý phần trích dẫn lặp của mô hình. Người nhận đã xác nhận email SNS khớp mã của cảnh báo CloudWatch trên stack nghiệm thu. QUEST 26 hoàn tất 63/63. Stack production giữ nguyên.
