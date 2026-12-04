---
title: "Nhật ký Tuần 12"
menuTitle: "Nhật ký Tuần 12"
date: 2026-09-20
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu Tuần 12:

- Đọc Dockerfile và theo dõi cách tạo, chạy và lưu container image.
- Tìm hiểu cách ECS chạy task, duy trì service và phân phối lưu lượng khi dùng Fargate.

### Công việc triển khai trong tuần:

| Thứ | **Nội dung công việc** | Ngày bắt đầu | Hoàn thành dự kiến | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | **Container, image và máy ảo** <br> - Đối chiếu container dùng chung kernel của máy chủ với máy ảo có hệ điều hành khách riêng. <br> - Đọc ví dụ kéo `nginx:latest` từ Docker Hub và dùng `docker images` để kiểm tra image đã có trên máy. <br> - Phân biệt image chứa bản đóng gói ứng dụng với container là phiên bản được tạo từ image để chạy. | 14/09/2026 | 14/09/2026 | [Docker và container cơ bản](https://000067.awsfcaj.com/vi/3-containersanddocker/3.1-dockerbasic/) |
| 3 | **Đọc Dockerfile và cấu hình khi chạy** <br> - Đọc Dockerfile của bài Nginx để xác định image nền trong `FROM` và vị trí `COPY` trang `index.html`. <br> - Theo dõi bước `docker build`, sau đó xem cách ánh xạ cổng máy chủ vào cổng container để mở ứng dụng từ trình duyệt. <br> - Phân biệt volume dùng để lưu hoặc chia sẻ dữ liệu với biến môi trường dùng để truyền cấu hình khi chạy. | 15/09/2026 | 15/09/2026 | [Dockerfile và container image](https://000067.awsfcaj.com/vi/3-containersanddocker/3.2-containerimage/) |
| 4 | **Đưa image lên Amazon ECR** <br> - Xem cách bài lab tạo repository riêng cho frontend và backend. Xác định mục đích của URI và image tag khi chọn phiên bản. <br> - Theo dõi thứ tự xác thực Docker với ECR, gắn tag theo URI repository và dùng `docker push`. Kiểm tra tag vừa đẩy trong danh sách image. <br> - Đối chiếu việc pull lại một tag cụ thể với nhu cầu dọn image cũ bằng lifecycle policy. | 16/09/2026 | 16/09/2026 | [Đẩy Docker image lên ECR](https://000015.awsfcaj.com/vi/8-push-image/8.1-use-ecr/) |
| 5 | **Cluster, task definition và ECS service** <br> - Đọc cấu hình task backend để xác định image, cổng và tài nguyên cấp cho container. <br> - Mô tả quan hệ giữa cluster, task definition, task đang chạy và service. Xác định vai trò của container instance khi dùng EC2. <br> - Đọc cấu hình **Desired tasks** của service và xem ECS làm gì khi số task đang chạy thấp hơn số mong muốn. | 17/09/2026 | 17/09/2026 | [Task definition cho backend](https://000016.awsfcaj.com/vi/6-create-task-definition/6.1-backend-task-definition/) <br> [Cấu hình ECS service](https://000016.awsfcaj.com/vi/8-create-ecs-services/8.1-rolling-service-scaling-with-backend/) |
| 6 | **Chọn Fargate và phác thảo kiến trúc** <br> - Đọc ví dụ Fargate để xác định CPU, bộ nhớ, subnet và log group của task. So sánh với ECS on EC2, nơi nhóm vận hành còn phải quản lý các máy chủ chạy container. <br> - Phác thảo luồng người dùng → ALB → ECS service → task, với image được lấy từ ECR và log gửi tới CloudWatch. <br> - Xem cách bài lab gắn service với ALB và tăng desired count để chạy nhiều task. | 18/09/2026 | 18/09/2026 | [Triển khai container với Fargate](https://000067.awsfcaj.com/vi/5-amazonecsandawsfargate/) <br> [ALB và ECS service](https://000067.awsfcaj.com/vi/6-alb/) |
| 7 | **CloudThinker × FCAJ Prove It, Day 03: OPERATE · Prove It Arena** <br> - Thi đấu sự kiện cùng Team **HCM15 (Tyrex)** <br> - Thực hiện rapid review trên một cloud environment hoàn toàn mới và phản ứng với incident inject trong điều kiện giới hạn thời gian <br> - Phân chia vai trò, xây dựng Environment Map, kiểm tra competing hypotheses, thu thập evidence kèm timestamp và xây dựng Causal Graph <br> - Hoàn thành **Investigation Dossier** và Final Defence, đồng thời thực hành kỹ năng **Agentic Cloud Operator** <br> - Kết quả riêng của Day 03 chưa đạt kỳ vọng, cho thấy nhóm cần cải thiện việc phân chia vai trò, quản lý thời gian, kiểm chứng evidence và bảo vệ kết luận <br> - Dựa trên kết quả tổng hợp của cả ba ngày, nhóm nhận giải **Nhóm HCM có bài thi ấn tượng nhất** | 19/09/2026 | 19/09/2026 | [Bài thu hoạch sự kiện]({{< relref "/4-EventParticipated/4.1-Event1#day-03--operate--prove-it-arena" >}}) <br> [Trang sự kiện trên Luma](https://luma.com/362tn8vt) |

### Kết quả Tuần 12:

#### Thứ Hai (14/09/2026)

- Phân biệt image là gói dùng để tạo container, còn container là phiên bản chạy của gói đó.
- So sánh việc container dùng chung kernel với máy ảo có hệ điều hành khách riêng.

#### Thứ Ba (15/09/2026)

- Đọc Dockerfile của ví dụ Nginx để xác định image nền và tệp đưa vào image.
- Khi đọc cấu hình chạy, phân biệt cổng ánh xạ, biến môi trường và volume theo mục đích sử dụng.

#### Thứ Tư (16/09/2026)

- Theo dõi chuỗi xác thực, gắn tag và push image lên ECR.
- Dùng URI repository và tag để xác định đúng phiên bản image khi triển khai hoặc tải lại.

#### Thứ Năm (17/09/2026)

- Đọc task definition để xác định image, cổng và tài nguyên cấp cho container.
- Giải thích cách ECS service duy trì số task mong muốn trong cluster.

#### Thứ Sáu (18/09/2026)

- Theo dõi đường đi từ ALB đến ECS service rồi tới task chạy trên Fargate.
- Xác định nơi lấy image, nơi gửi log và phần quản lý máy chủ khác với ECS on EC2.

#### Thứ Bảy (19/09/2026)

- Cùng HCM15 lập bản đồ môi trường, thu bằng chứng theo thời điểm và bảo vệ kết luận trong phần Final Defence.
- Nhóm hoàn thành Investigation Dossier và nhận giải **Nhóm HCM có bài thi ấn tượng nhất** dựa trên kết quả của cả ba buổi.
