# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Đắc Tuấn Nghĩa, 2A202603442 |
| Cloud và cách triển khai | AWS ECS Fargate, triển khai bằng AWS CLI và CloudFormation |
| Tên lab và Region | `day16-2a202603442`, `us-east-1` |
| Release, provider và model | `v1`, `openai`, `gpt-6.2-sol` |
| Image digest | `sha256:2991c77fce41d0c55a166f25b14627055b480582ae32fa1dbdd9b07bcec48cca` |

Lượt chạy trên tài khoản AWS cá nhân ngày 2026-12-02. Docker Buildx và AWS CLI hoạt động. Cấu hình `.env` xác nhận provider OpenAI và model `gpt-6.2-sol`. Cảnh báo chi phí AWS được cấu hình trước khi triển khai.

## Tạo secret, deploy và kiểm chứng API

Đã chạy `./aws/lab.sh create-secret` và đặt ARN trả về vào `AWS_LLM_SECRET_ARN` trước khi chạy `./aws/lab.sh deploy v1`. AWS ghi nhận secret `day16/day16-2a202603442/llm-api-key/openai` được tạo lúc `2026-12-02T10:16:41.636000+07:00`. Task definition ECS tham chiếu chính secret đó qua `LLM_API_KEY`.

```text
Successfully created/updated stack - day16-2a202603442
Deployed v1 (sha256:2991c77fce41d0c55a166f25b14627055b480582ae32fa1dbdd9b07bcec48cca). Run aws/lab.sh endpoint to get the task URL.
```

AWS xác nhận task Fargate ở trạng thái `RUNNING` và `HEALTHY` với đúng image digest. Lệnh `./aws/lab.sh verify` kiểm tra `/healthz`, `/version` và `/chat`.

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-6.2-sol", "provider": "openai", "request_id": "0ebcb4b9c2f0452aa9d7c5c514650026", "reply": "Theo ghi chú Day 16, quy trình triển khai chatbot gồm 4 bước:\n\n1. **Đóng gói chatbot** thành image container.\n2. **Đẩy image lên kho lưu trữ:** dùng Amazon ECR trên AWS hoặc Artifact Registry trên Google Cloud.\n3. **Triển khai container:** trên AWS, ECS điều phối dịch vụ và Fargate cung cấp tài nguyên chạy; trên Google Cloud, Cloud Run chạy và phục vụ container. Cấp thông tin xác thực khi container khởi động, không nhúng vào image hoặc ghi vào log.\n4. **Theo dõi log:** dùng CloudWatch trên AWS hoặc Cloud Logging trên Google Cloud."}
```

## Đối chiếu log

Dòng `chat_ok` từ CloudWatch khớp `request_id` và release `v1` của phản hồi API. Log ghi nhận 3 lượt gọi tool.

```text
2026-12-02T03:22:16.924000+00:00 INFO:     chat_ok request_id=0ebcb4b9c2f0452aa9d7c5c514650026 version=v1 latency_ms=6526 tool_calls=3
```

## Danh tính, đường request và secret

- Danh tính triển khai là phiên AWS IAM Identity Center của profile `day16-solo`, dùng permission set `AdministratorAccess`. AWS CLI dùng phiên này để tạo secret, điều khiển CloudFormation và đẩy image lên ECR.
- ECS dùng task execution role của stack để kéo image, ghi log CloudWatch và gọi `secretsmanager:GetSecretValue` trên đúng ARN secret đã tạo. Khi khởi động task, ECS đưa giá trị secret vào container qua biến môi trường `LLM_API_KEY`.
- Máy chạy verify gửi HTTP đến IPv4 công cộng của task qua TCP 8080. Security group giới hạn đầu vào theo IPv4 `/32` của máy kiểm tra. Container xử lý request, gọi OpenAI qua HTTPS và ghi kết quả truy vết vào CloudWatch.

## Dọn tài nguyên

Đã dọn stack lab sau khi quay lui về `v1`.

```text
./aws/lab.sh destroy
cleanup_ok lab=day16-2a202603442
```

CloudFormation trả `DELETE_COMPLETE`. Kiểm tra lại cho thấy ECR repository và CloudWatch log group của lượt chạy đã được xóa, với 0 task ECS đang chạy hoặc chờ.

Sau khi dọn stack, đã chạy `aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"`. AWS trả ngày lên lịch xóa dưới đây. Kết quả `describe-secret` xác nhận secret đã được đánh dấu chờ xóa.

```json
{
  "Name": "day16/day16-2a202603442/llm-api-key/openai",
  "DeletionDate": "2027-01-01T10:31:37.210000+07:00"
}
```

## L4 · Phát hành v2 và quay lui

Bảng ghi giá trị thực tế từ `/version` và digest của task Fargate ở trạng thái `HEALTHY` trong cùng lượt chạy.

| Bước | Version trả về | Image digest |
| --- | --- | --- |
| Khởi tạo | `v1` | `sha256:2991c77fce41d0c55a166f25b14627055b480582ae32fa1dbdd9b07bcec48cca` |
| Phát hành | `v2` | `sha256:68592a1fb865f0e1822a6dd52633cc784311092c1aa291937ba6245cc12d27ff` |
| Quay lui | `v1` | `sha256:2991c77fce41d0c55a166f25b14627055b480582ae32fa1dbdd9b07bcec48cca` |

Image `v2` có digest riêng nhờ nhãn OCI `org.opencontainers.image.version=v2`. Sau `./aws/lab.sh deploy v1`, ECS chạy lại đúng digest của `v1` và `/version` trả về `v1`. Lệnh verify và CloudWatch của `v2` có cùng `request_id`. Log ghi nhận 3 lượt gọi tool.

```text
DAY16_SMOKE {"status": "ok", "version": "v2", "model": "gpt-6.2-sol", "provider": "openai", "request_id": "5bdc4d8c2d5347c9877395940cc1098a", "reply": "Theo ghi chú Day 16, quy trình triển khai chatbot gồm 4 bước:\n\n1. **Đóng gói** chatbot thành container image.\n2. **Đẩy image** lên Amazon ECR (AWS) hoặc Artifact Registry (Google Cloud).\n3. **Triển khai container:** trên AWS, ECS điều phối dịch vụ và Fargate cung cấp tài nguyên chạy; trên Google Cloud, Cloud Run chạy và phục vụ chatbot. Cấp thông tin xác thực khi container khởi động, không nhúng vào image.\n4. **Theo dõi nhật ký** qua CloudWatch (AWS) hoặc Cloud Logging (Google Cloud). Không ghi giá trị bí mật vào nhật ký ứng dụng."}
2026-12-02T03:25:50.821000+00:00 INFO:     chat_ok request_id=5bdc4d8c2d5347c9877395940cc1098a version=v2 latency_ms=5660 tool_calls=3
```
