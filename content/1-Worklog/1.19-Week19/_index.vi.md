---
title: "Nhật ký Tuần 19"
menuTitle: "Nhật ký Tuần 19"
date: 2026-11-08
weight: 19
chapter: false
pre: " <b> 1.19. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-19}

- Đối chiếu bản phát hành PolicyOS AI với kết quả CI và các tệp đã kiểm tra trên AWS.
- Kiểm tra chính sách nào được dùng làm nguồn tra cứu theo ngày hiệu lực và trạng thái công bố.

## Công việc trong tuần {#công-việc-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 4 | **Đọc lại bản chính đầu tháng 11** <br> - Ghi bản ứng dụng và nhóm tính năng đã có để làm mốc đối chiếu. | [04/11/2026](#thứ-tư-04112026) | 04/11/2026 | [Hồ sơ bản chính]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) |
| 5 | **Phát hành và đối chiếu bản triển khai** <br> - Kiểm tra kết quả CI và xác nhận CloudFront đã làm mới bộ nhớ đệm sau khi cập nhật giao diện. <br> - Đối chiếu dấu kiểm tra của các tệp frontend và gói Lambda với bản đã kiểm tra. Hồ sơ mở rộng ngày 05/11 ghi nhận 37 tệp frontend và 6 gói Lambda khớp. <br><br> **Kiểm tra hiệu lực và cách ly bản nháp** <br> - Đối chiếu ngày bắt đầu và kết thúc theo giờ Việt Nam (UTC+7). Nguồn chưa đến ngày áp dụng, đã hết hạn hoặc có ngày không hợp lệ bị loại khỏi tra cứu. <br> - Kiểm tra việc lưu bản nháp không đổi bản đã công bố. Trước khi lưu câu trả lời, hệ thống kiểm tra lại nguồn được dẫn để phát hiện thay đổi. | [05/11/2026](#thứ-năm-05112026) | 05/11/2026 | [Hồ sơ phát hành và bàn giao]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) <br> [Kiểm tra hiệu lực chính sách]({{< relref "/5-Workshop/5.7-PolicyAssistant/PolicyValidity" >}}) |
| 6 | **Rà hồ sơ phối hợp hỗ trợ** <br> - Xem cách nhận việc, bàn giao và ghi chú nội bộ trong luồng hỗ trợ. | [06/11/2026](#thứ-sáu-06112026) | 06/11/2026 | [Phối hợp hỗ trợ]({{< relref "/5-Workshop/5.7-PolicyAssistant/SupportTeam" >}}) |

## Kết quả trong tuần {#kết-quả-tuần-19}

- Đối chiếu bản phát hành và ngày hiệu lực theo giờ Việt Nam. Trong đợt ngày 05/11, hồ sơ ghi 16 ca API trên AWS.
- Rà lại việc khách vẫn thấy bản đã công bố khi quản trị viên lưu nháp, và phạm vi của quyền bàn giao yêu cầu hỗ trợ.

### Ghi chép theo ngày

#### Thứ Tư (04/11/2026)

**Đọc lại bản chính đầu tháng 11.** Tôi lấy hồ sơ bản chính ngày 04/11 làm mốc đầu tuần. Tôi ghi riêng phần đăng nhập, tài liệu riêng và chính sách công bố để khi xem bản cập nhật kế tiếp biết mình đang so thay đổi ở đâu. Lúc đó tôi muốn trả lời được một câu đơn giản: nếu khách thấy kết quả khác, mình sẽ bắt đầu xem từ bản ứng dụng hay từ điều khoản đang áp dụng?

[Hồ sơ bản chính]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}})

#### Thứ Năm (05/11/2026)

Tôi chia việc rà bản phát hành ra hai phần. Với giao diện, tôi đối chiếu CI, trạng thái làm mới bộ nhớ đệm CloudFront và hồ sơ 37 tệp. Với backend, tôi xem hồ sơ sáu gói Lambda đã đối chiếu ở mốc mở rộng ngày 05/11.

Sau đó tôi xem chính sách theo ngày hiệu lực UTC+7 và kiểm bản nháp riêng có ảnh hưởng nguồn đang công bố không. Hồ sơ ghi 16 ca API trên AWS đạt ở phạm vi quyền, tra cứu và lưu bản nháp. Tôi dùng dòng kết quả này cho đúng đợt, bên cạnh dữ liệu nhận diện bản phát hành.

#### Thứ Sáu (06/11/2026)

**Rà hồ sơ phối hợp hỗ trợ.** Tôi xem lại phần nhân viên nhận yêu cầu, bàn giao và ghi chú cho nhau. Một chỗ dễ hiểu lầm là nhận được yêu cầu hỗ trợ thì có quyền xem PDF của khách. Tôi ghi rõ phần bàn giao công việc chỉ áp dụng trong luồng hỗ trợ, còn quyền xem tài liệu riêng vẫn phải kiểm theo đúng người sở hữu. Hồ sơ cập nhật cùng ngày có 20 lượt kiểm HTTP đạt trong phạm vi kiểm của đợt đó.

[Phối hợp hỗ trợ]({{< relref "/5-Workshop/5.7-PolicyAssistant/SupportTeam" >}})

### Ghi chú thực hành

#### Đối chiếu bản phát hành với chính sách đang hiệu lực {#em-đối-chiếu-bản-đang-chạy-và-điều-khoản-đang-có-hiệu-lực}

Tôi tách phần này thành hai câu hỏi. **Bản nào đang chạy?** Tôi xem hồ sơ tệp giao diện, gói Lambda và trạng thái làm mới CloudFront tương ứng. **Nguồn nào đang được tra cứu?** Tôi xem trạng thái công bố và ngày hiệu lực theo giờ Việt Nam. Hai câu hỏi giúp tôi lần tới phần triển khai hoặc phần dữ liệu khi thấy kết quả bất thường.

Ví dụ tôi giả sử bản nháp có một ngày hiệu lực mới, còn khách đang hỏi trong thời gian áp dụng của bản công bố cũ. Tôi sẽ xem nội dung khách nhận được đến từ bản nào, rồi kiểm ngày theo UTC+7. Số tệp khớp trong hồ sơ phát hành và số ca API đạt là hai loại bằng chứng tôi lưu riêng.

#### Kiểm tra sát thời điểm chuyển hiệu lực {#em-kiểm-thêm-sát-mốc-hiệu-lực}

Khi thử điều khoản có ngày bắt đầu, tôi muốn đặt hai lượt hỏi sát trước và sau mốc chuyển ngày theo giờ Việt Nam. Tôi ghi trạng thái công bố và phiên bản ở cạnh kết quả để nếu nguồn đổi thì biết đang vướng ở ngày hiệu lực hay vì chọn nhầm bản. Đây là bài kiểm tôi rút ra từ hồ sơ, dùng để giải thích vì sao cùng một câu hỏi có thể ra kết quả khác ở hai thời điểm.

{{< worklog-navigation >}}
