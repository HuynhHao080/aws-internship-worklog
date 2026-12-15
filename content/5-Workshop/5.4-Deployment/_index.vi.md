---
title: "Build và triển khai bằng AWS SAM"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## Chuẩn bị bản build

1. Mở thư mục mã nguồn ứng dụng ở phiên bản cần kiểm. Commit nghiệm thu riêng là [`8d52458`](https://github.com/HuynhHao080/aws-policy-assistant/commit/8d52458ca378d666d7d89ccf3c9820a2082e19f8). Dùng Python 3.12 để khớp runtime Lambda và cài dependency theo lockfile của frontend. [Lệnh, môi trường Windows và điều kiện tái lập](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/reproducibility/README.md)
2. Tại thư mục gốc ứng dụng, chạy từng lệnh sau khi đã chuẩn bị dependency. Ghi phiên bản mã nguồn cùng kết quả build.

   ```powershell
   npm ci --prefix frontend --ignore-scripts
   npm run build --prefix frontend
   sam build --template-file template.yaml
   sam validate --lint --region ap-southeast-1
   ```

Kiểm tra `frontend/dist/index.html` có tham chiếu tới các tệp JS/CSS sinh ra trong `frontend/dist/assets`. SAM ghi template của bản build vào `.aws-sam/build/template.yaml`. Giữ lại commit và kết quả của từng lệnh để khi xem Change Set có thể đối chiếu đúng bản build.

## Đọc trình tự triển khai

1. Với môi trường thử được cấp, xác định đúng tài khoản, Region, tên stack và gói phát hành trước khi chuẩn bị CloudFormation Change Set. Dừng nếu phạm vi ảnh hưởng tới tài nguyên đang phục vụ người dùng.
2. Xem tài nguyên và quyền sẽ được tạo hoặc thay đổi. Đối chiếu phạm vi dự kiến với sơ đồ, số tuyến API và bộ xác thực. Ghi lại phiên bản artifact trước khi quyết định áp dụng Change Set.
3. Sau khi stack hoàn tất, nối cấu hình frontend với API và Cognito của **chính môi trường đó**, rồi công bố qua S3 và CloudFront trong phạm vi đã duyệt.
4. Kiểm trang khách và phản hồi **`GET /health` HTTP 200 với `status=healthy`**. Kiểm luồng đăng nhập, tải và hỏi PDF theo các bài ở mục 5.5.

Kết quả build cho biết gói tạo được. Kết quả khi chạy trên AWS nằm trong [biên bản triển khai theo môi trường](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/DEPLOYMENT.md). Bản trình bày có thể dùng các biên bản này.

## Theo từng bước trên stack thực hành riêng

1. Mở [template AWS SAM tại commit nghiệm thu](https://github.com/HuynhHao080/aws-policy-assistant/blob/8d52458ca378d666d7d89ccf3c9820a2082e19f8/template.yaml). Xem mục `Parameters` để xác định đầu vào của stack. Với stack mới, kiểm `UseLegacyTableNames=false` để dùng tên bảng riêng. Đặt `NotificationEmail` và `MonthlyBudgetUSD` theo buổi thử. Bài PDF có lớp chữ chỉ cần chế độ trích nguồn, nên có thể để Bedrock và Textract tắt.
2. Với tài khoản thử đã cấp quyền, chọn **CloudFormation → Change sets** và mở bản xem trước tương ứng với gói triển khai đã chuẩn bị. Kiểm template, quyền, tham số và danh sách tài nguyên. Với stack thử mới, phạm vi chỉ gồm tài nguyên mới của bài. Người triển khai áp dụng Change Set và theo dõi **Events** đến khi hoàn tất.
3. Dùng **Outputs** của stack thử để thiết lập frontend theo bảng bên dưới. Mở `FrontendUrl`, rồi kiểm hai tuyến bằng PowerShell. Lấy URL API từ output `PolicyAssistantApiUrl` của chính stack đó.


~~~powershell
$LabApi = (Read-Host 'PolicyAssistantApiUrl of the approved lab stack').TrimEnd('/')
curl.exe -i "$LabApi/health"
curl.exe -i "$LabApi/me"
~~~

Kỳ vọng `/health` trả `200` với `status=healthy` và `/me` trả `401` khi chưa đăng nhập. Sang mục 5.5 để kiểm đăng nhập, xử lý PDF và mở dẫn nguồn. [Xem quy trình đóng gói]({{< relref "/5-Workshop/5.2-Preparation" >}}) · [Đọc biên bản triển khai SS1](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/DEPLOYMENT.md)

## Kiểm trước và sau khi triển khai

| Mốc | Điều kiện đối chiếu |
| --- | --- |
| Trước khi áp dụng Change Set | Kiểm trạng thái của Change Set và xem từng mục thêm, sửa, xóa hoặc thay thế. Đối chiếu đúng stack, template, tham số và phiên bản artifact đã duyệt. [AWS CloudFormation Change Sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html) |
| Sau khi stack hoàn tất | Mở **CloudFormation → Stack info / Events** để xác nhận trạng thái và xem nguyên nhân nếu có lỗi. Đối chiếu **Outputs** với cấu hình frontend của cùng môi trường. |
| Sau khi mở frontend | Kiểm trang khách và kết quả `/health`. Đăng nhập, tải và hỏi PDF là các bước kiểm riêng trong 5.5. |

Đối chiếu `frontend/dist/config.json` trước khi công bố. Script build chép `frontend/config.json` nếu tệp này có sẵn, nên cần kiểm tra bản build có trỏ sang một môi trường cũ hay không.

| Giá trị frontend | Nguồn đối chiếu |
| --- | --- |
| `apiBase` | Output `PolicyAssistantApiUrl`. Giữ nguyên phần stage trong URL, ví dụ `/Prod/` khi output có phần này. |
| `region`, `userPoolId`, `clientId` | Region của stack và hai output `UserPoolId`, `UserPoolClientId`. |
| `authDomain` | Output `CognitoDomainUrl` dùng HTTPS. |
| Địa chỉ trang web và chuyển hướng đăng nhập | Output `FrontendUrl` và địa chỉ callback đã cho phép trên Cognito app client của cùng môi trường. |

[![CloudFormation hiển thị trạng thái UPDATE_COMPLETE của stack SS1](/aws-internship-worklog/images/policy-assistant/ss1-console/a1-stack-status.jpg)](/aws-internship-worklog/images/policy-assistant/ss1-console/a1-stack-status.jpg)

*Ảnh nghiệm thu ghi nhận UPDATE_COMPLETE của stack SS1 tại thời điểm chụp. Kết quả kiểm tính năng xem ở mục 5.8.*

[Tiếp theo · Thực hành trên ứng dụng]({{< relref "/5-Workshop/5.5-Exercises" >}})
