# External System Integration with EventBridge API Destinations

- **Sinh viên thực hiện:** Phạm Nhật Tân
- **MSSV:** 24110323
- **Lớp học phần:** CLCO330179
- **Giảng viên hướng dẫn:** ThS. Huỳnh Xuân Phụng
- **Môi trường triển khai:** AWS Academy Learner Lab (`us-east-1` | Account ID: `7673-9812-4947` | `LabRole`)

## Cấu trúc thư mục

- `diagrams/`: Sơ đồ kiến trúc hệ thống (`.drawio` và `.png`).
- `schemas/`: Cấu trúc JSON Schema sự kiện đầu vào và mẫu dữ liệu.
- `docs/evidence/week1/`: Ảnh chụp màn hình minh chứng hạ tầng AWS Tuần 1.
- `docs/evidence/week2/`: Ảnh chụp màn hình minh chứng tích hợp, DLQ và giám sát Tuần 2:
  - `01-connections.png`
  - `02-api-destinations.png`
  - `03-rules-targets.png`
  - `04-webhook-success.png` *(đã che giá trị header `authorization`)*
  - `05-sqs-dlq-message.png`
  - `06-cloudwatch-alarm.png`
- `BaoCao_Tuan2_24110323.docx`: Báo cáo tổng kết thực hành Tuần 2.

## Tóm tắt kết quả Tuần 2

- **Kiểm thử luồng thành công (`ORD-2026-001`):** Gửi sự kiện qua `ipaas-custom-bus` tới `dest-webhooksite-ce` (Webhook.site) và `rule-order-to-discord` (Discord).
- **Kiểm thử lỗi & DLQ (`ORD-2026-002`):** Giả lập lỗi endpoint để xác nhận cô lập lỗi và kiểm tra message rơi vào SQS DLQ `ipaas-api-destinations-dlq`.
- **Giám sát CloudWatch Alarm:** Cấu hình `alarm-ipaas-dlq-messages` theo dõi `ApproximateNumberOfMessagesVisible` (`AWS/SQS`, `Maximum >= 1` trong `1 minute`) và xác nhận trạng thái `In alarm`.

## Lưu ý bảo mật

- Không lưu URL Webhook.site riêng tư, token Discord, credential/Basic Auth gốc, file nén tạm (`week2-evidence-04-06.zip`) hoặc file `.env` trong kho lưu trữ công khai.