---
title: "Nhật ký Tuần 12"
menuTitle: "Nhật ký Tuần 12"
date: 2026-09-20
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

## Mục tiêu trong tuần {#mục-tiêu-tuần-12}

- Đọc Dockerfile và theo dõi cách tạo, chạy và lưu container image.
- Tìm hiểu cách ECS chạy task, duy trì service và phân phối lưu lượng khi dùng Fargate.

## Công việc trong tuần {#công-việc-triển-khai-trong-tuần}

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Container, image và máy ảo** <br> - Đối chiếu container dùng chung kernel của máy chủ với máy ảo có hệ điều hành khách riêng. <br> - Đọc ví dụ kéo `nginx:latest` từ Docker Hub và dùng `docker images` để kiểm tra image đã có trên máy. <br> - Phân biệt image chứa bản đóng gói ứng dụng với container là phiên bản được tạo từ image để chạy. | [14/09/2026](#thứ-hai-14092026) | 14/09/2026 | [Docker và container cơ bản](https://000067.awsfcaj.com/vi/3-containersanddocker/3.1-dockerbasic/) |
| 3 | **Đọc Dockerfile và cấu hình khi chạy** <br> - Đọc Dockerfile của bài Nginx để xác định image nền trong `FROM` và vị trí `COPY` trang `index.html`. <br> - Theo dõi bước `docker build`, sau đó xem cách ánh xạ cổng máy chủ vào cổng container để mở ứng dụng từ trình duyệt. <br> - Phân biệt volume dùng để lưu hoặc chia sẻ dữ liệu với biến môi trường dùng để truyền cấu hình khi chạy. | [15/09/2026](#thứ-ba-15092026) | 15/09/2026 | [Dockerfile và container image](https://000067.awsfcaj.com/vi/3-containersanddocker/3.2-containerimage/) |
| 4 | **Đưa image lên Amazon ECR** <br> - Xem cách bài lab tạo repository riêng cho frontend và backend. Xác định mục đích của URI và image tag khi chọn phiên bản. <br> - Theo dõi thứ tự xác thực Docker với ECR, gắn tag theo URI repository và dùng `docker push`. Kiểm tra tag vừa đẩy trong danh sách image. <br> - Đối chiếu việc pull lại một tag cụ thể với nhu cầu dọn image cũ bằng lifecycle policy. | [16/09/2026](#thứ-tư-16092026) | 16/09/2026 | [Đẩy Docker image lên ECR](https://000015.awsfcaj.com/vi/8-push-image/8.1-use-ecr/) |
| 5 | **Cluster, task definition và ECS service** <br> - Đọc cấu hình task backend để xác định image, cổng và tài nguyên cấp cho container. <br> - Mô tả quan hệ giữa cluster, task definition, task đang chạy và service. Xác định vai trò của container instance khi dùng EC2. <br> - Đọc cấu hình **Desired tasks** của service và xem ECS làm gì khi số task đang chạy thấp hơn số mong muốn. | [17/09/2026](#thứ-năm-17092026) | 17/09/2026 | [Task definition cho backend](https://000016.awsfcaj.com/vi/6-create-task-definition/6.1-backend-task-definition/) <br> [Cấu hình ECS service](https://000016.awsfcaj.com/vi/8-create-ecs-services/8.1-rolling-service-scaling-with-backend/) |
| 6 | **Chọn Fargate và phác thảo kiến trúc** <br> - Đọc ví dụ Fargate để xác định CPU, bộ nhớ, subnet và log group của task. So sánh với ECS on EC2, nơi nhóm vận hành còn phải quản lý các máy chủ chạy container. <br> - Phác thảo luồng người dùng → ALB → ECS service → task, với image được lấy từ ECR và log gửi tới CloudWatch. <br> - Xem cách bài lab gắn service với ALB và tăng desired count để chạy nhiều task. | [18/09/2026](#thứ-sáu-18092026) | 18/09/2026 | [Triển khai container với Fargate](https://000067.awsfcaj.com/vi/5-amazonecsandawsfargate/) <br> [ALB và ECS service](https://000067.awsfcaj.com/vi/6-alb/) |
| 7 | **CloudThinker × FCAJ Prove It, Day 03: OPERATE · Prove It Arena** <br> - Thi đấu sự kiện cùng Team **HCM15 (Tyrex)** <br> - Thực hiện rapid review trên một cloud environment hoàn toàn mới và phản ứng với incident inject trong điều kiện giới hạn thời gian <br> - Phân chia vai trò, xây dựng Environment Map, kiểm tra competing hypotheses, thu thập evidence kèm timestamp và xây dựng Causal Graph <br> - Hoàn thành **Investigation Dossier** và Final Defence, đồng thời thực hành kỹ năng **Agentic Cloud Operator** <br> - Kết quả riêng của Day 03 chưa đạt kỳ vọng, cho thấy nhóm cần cải thiện việc phân chia vai trò, quản lý thời gian, kiểm chứng evidence và bảo vệ kết luận <br> - Dựa trên kết quả tổng hợp của cả ba ngày, nhóm nhận giải **Nhóm HCM có bài thi ấn tượng nhất** | [19/09/2026](#thứ-bảy-19092026) | 19/09/2026 | [Bài thu hoạch sự kiện]({{< relref "/4-EventParticipated/4.1-Event1#day-03--operate--prove-it-arena" >}}) <br> [Trang sự kiện trên Luma](https://luma.com/362tn8vt) |

## Kết quả trong tuần {#kết-quả-tuần-12}

- Lần hành trình của container từ Dockerfile đến image trên ECR và tác vụ trên ECS Fargate.
- Trong buổi bảo vệ Prove It, nhóm trình bày nhận xét cùng sơ đồ môi trường và mốc thời gian của bằng chứng.

### Ghi chép theo ngày

#### Thứ Hai (14/09/2026)

Tôi nhớ image là gói dùng để tạo container, còn container là một bản đang chạy từ gói đó. So với máy ảo có hệ điều hành khách riêng, ví dụ này giúp tôi hiểu phần kernel dùng chung.

Danh sách image trong ví dụ giúp tôi biết bản đóng gói nào đã có trên máy. Khi chạy container, tôi xem cổng và trạng thái để hiểu bản đó đang phục vụ ra sao.

#### Thứ Ba (15/09/2026)

Tôi đọc Dockerfile Nginx để tìm image nền và tệp chép vào image. Tới lúc chạy, tôi xem riêng cổng ánh xạ, biến môi trường và volume.

FROM chọn image nền, còn COPY đưa nội dung vào image. Nếu trang trong ví dụ chưa mở, tôi sẽ xem cả vị trí tệp trong Dockerfile và cổng ánh xạ lúc chạy.

#### Thứ Tư (16/09/2026)

Tôi lần các bước xác thực, gắn tag và push image lên ECR. URI repository với tag là hai chỗ tôi kiểm khi cần biết bản nào sẽ được dùng lại.

Khi repo frontend và backend tách riêng, tôi xem tên repo và tag trước khi theo bước đẩy image. Phần lifecycle trong bài cho tôi một nơi để rà các bản cũ theo thời gian.

#### Thứ Năm (17/09/2026)

Tôi đọc task definition theo image, cổng và tài nguyên cấp cho container. Qua ECS service, tôi hiểu Desired tasks là số task service cần duy trì.

Qua Desired tasks, tôi xem được số task mà service muốn duy trì. Nếu cần giải thích một task đang chạy bản nào, tôi quay lại image và tài nguyên trong task definition.

#### Thứ Sáu (18/09/2026)

Tôi lần đường từ ALB tới ECS service và task trên Fargate. Tôi ghi image lấy từ đâu, log đi về đâu và đối chiếu phần máy chủ cần tự quản lý khi dùng ECS trên EC2.

Tôi vẽ đường ECR tới task và CloudWatch nhận log, rồi vẽ đường người dùng qua ALB tới task. Tách hai đường này giúp tôi chọn chỗ cần kiểm khi đọc ví dụ có lỗi.

#### Thứ Bảy (19/09/2026)

Ở buổi OPERATE, HCM15 làm bản đồ môi trường, thu bằng chứng theo thời điểm rồi bảo vệ kết luận. Nhóm hoàn thành Investigation Dossier và nhận giải **Nhóm HCM có bài thi ấn tượng nhất** dựa trên cả ba buổi.

Bản đồ môi trường cho nhóm cách gọi chung tên tài nguyên. Sau khi ghi mốc thời gian của các bằng chứng, nhóm dùng Causal Graph để giải thích kết luận lúc bảo vệ.

### Ghi chú thực hành

#### Các điểm kiểm từ container image đến ứng dụng {#từ-image-tới-ứng-dụng-em-coi-những-chỗ-nào}

Tôi đọc theo thứ tự **Dockerfile → image trong ECR → task definition → ECS service → task trên Fargate**. Tới phần người dùng truy cập, tôi lần từ ALB về service và task. Hai đường này giúp tôi biết lúc nào cần xem phiên bản image, lúc nào cần xem chỗ chuyển lưu lượng.

[Hồ sơ Prove It]({{< relref "/4-EventParticipated/4.1-Event1" >}})

#### Ví dụ đọc luồng triển khai Nginx {#ví-dụ-ôn-tập--đọc-đường-đưa-một-bản-nginx-mới-lên-chạy}

Tôi giả sử sửa index.html trong ví dụ Nginx rồi muốn đọc lại các bước triển khai. Tôi xem Dockerfile có đưa đúng tệp vào image, xác định repo và tag mình định dùng, rồi xem task definition đang trỏ tới bản image nào. Từ trình duyệt, tôi lần từ ALB về service và task để biết yêu cầu tới đâu.

Nếu trang vẫn hiện nội dung cũ, tôi sẽ kiểm cả đường đóng gói lẫn đường vào ứng dụng. Repo có image cần dùng là một mốc. Task đang chạy bản nào và ALB đang chuyển lưu lượng tới đâu là hai mốc khác. Cách đặt bằng chứng ở đúng khâu giống điều nhóm tôi tập trong buổi Prove It cuối.

{{< worklog-navigation >}}
