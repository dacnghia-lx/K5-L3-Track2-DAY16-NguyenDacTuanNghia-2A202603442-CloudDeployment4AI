# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS ECS Fargate, triển khai bằng AWS CLI và CloudFormation |
| Tên lab và Region | `day16-solo`, `us-east-1` |
| Release, provider và model | `v1`, `openai`, `gpt-6.2-sol` |
| Image digest | `sha256:2991c77fce41d0c55a166f25b14627055b480582ae32fa1dbdd9b07bcec48cca` |

## Deploy và kiểm chứng API

```text
Successfully created/updated stack - day16-solo
Deployed v1 (sha256:2991c77fce41d0c55a166f25b14627055b480582ae32fa1dbdd9b07bcec48cca). Run aws/lab.sh endpoint to get the task URL.
```

ECS xác nhận task Fargate ở trạng thái `RUNNING` và `HEALTHY`. Digest của image đang chạy khớp với digest trong dòng deploy.

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-6.2-sol", "provider": "openai", "request_id": "53c66bd576964bedb36a2c570efdfead", "reply": "Theo ghi chú Day 16, quy trình triển khai chatbot gồm 4 bước:\n\n1. **Đóng gói** chatbot thành image container.\n2. **Đẩy image lên kho lưu trữ:** Amazon ECR trên AWS hoặc Artifact Registry trên Google Cloud.\n3. **Chạy container:** dùng Amazon ECS với Fargate trên AWS hoặc Cloud Run trên Google Cloud. Cấp thông tin xác thực khi container khởi động, không nhúng vào image.\n4. **Theo dõi nhật ký:** dùng CloudWatch trên AWS hoặc Cloud Logging trên Google Cloud. Không ghi giá trị bí mật vào nhật ký ứng dụng."}
```

## Đối chiếu log

CloudWatch nhận dòng `chat_ok` bên dưới. `request_id` khớp với phản hồi API. Release là `v1` và log ghi nhận 3 lượt gọi tool.

```text
2026-11-30T10:11:09.272000+00:00 INFO:     chat_ok request_id=53c66bd576964bedb36a2c570efdfead version=v1 latency_ms=8452 tool_calls=3
```

## Danh tính, đường request và secret

- Danh tính triển khai là phiên AWS IAM Identity Center dùng profile `day16-solo` với permission set `AdministratorAccess`. AWS CLI dùng phiên này để điều khiển CloudFormation, đẩy image lên ECR và lưu key vào SSM Parameter Store.
- ECS dùng task execution role do stack tạo để kéo image từ ECR, ghi log lên CloudWatch và đọc đúng tham số `SecureString` của lượt chạy. Khi khởi động task, ECS đưa giá trị tham số vào container qua biến môi trường `LLM_API_KEY`.
- Máy chạy verify gửi HTTP trực tiếp đến IPv4 công cộng của task Fargate qua TCP 8080. Security group chỉ cho phép IPv4 `/32` của máy kiểm tra. Container xử lý `/healthz`, `/version` và `/chat`. Khi xử lý `/chat`, container gọi OpenAI qua HTTPS và ghi kết quả truy vết vào CloudWatch.

## Dọn tài nguyên

```text
./aws/lab.sh destroy
cleanup_ok lab=day16-solo
```

Kiểm tra sau khi dọn cho thấy stack CloudFormation ở trạng thái `DELETE_COMPLETE`, ECR trả `RepositoryNotFoundException`, và AWS trả về 0 ECS cluster đang hoạt động, 0 CloudWatch log group và 0 tham số SSM của lượt chạy.
