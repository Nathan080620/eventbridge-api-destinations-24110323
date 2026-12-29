# External System Integration with EventBridge API Destinations

Đồ án cuối kỳ môn **Cloud Computing** (`CLCO330179`) — Trường Đại học Công nghệ Kỹ thuật TP. Hồ Chí Minh (HCMUTE).

- **Sinh viên thực hiện:** Phạm Nhật Tân (`24110323`)
- **Giảng viên hướng dẫn:** ThS. Huỳnh Xuân Phụng
- **Môi trường triển khai:** AWS Academy Learner Lab (`us-east-1` | Account ID: `7673-9812-4947` | `LabRole`)
- **Kho lưu trữ:** `https://github.com/Nathan080620/eventbridge-api-destinations-24110323` (nhánh `main`)

## Tổng quan kiến trúc

Hệ thống điều phối sự kiện hướng sự kiện trên AWS EventBridge theo mô hình mini iPaaS:

- **Custom Event Bus:** `ipaas-custom-bus` (`us-east-1`), gắn tag `Project = EventBridge-APIDestinations`, `Owner = 24110323`.
- **Event Rules:** `rule-order-to-webhooksite`, `rule-order-to-discord` (lọc sự kiện `Source: ipaas.ecommerce.orders`, `DetailType: OrderStatusChanged`).
- **Biến đổi & xác thực:** Input Transformer chuẩn hóa payload (CloudEvents 1.0 / Discord embeds), Connection `conn-webhooksite-basic` lưu thông tin xác thực qua AWS Secrets Manager.
- **API Destinations:** `dest-webhooksite-ce` (HTTPS `POST`, timeout tối đa 5s/lần gọi) và webhook Discord.
- **Xử lý lỗi & giám sát:** Retry policy (`MaximumRetryAttempts = 2`, `MaximumEventAgeInSeconds = 60`), SQS Dead-Letter Queue `ipaas-api-destinations-dlq`, CloudWatch Alarm `alarm-ipaas-dlq-messages` (`ApproximateNumberOfMessagesVisible >= 1` trong 1 phút).

## Tiến độ & Tài liệu báo cáo

| Tuần | File báo cáo | Thư mục minh chứng | Trạng thái |
| :--- | :--- | :--- | :--- |
| Tuần 1 | `BaoCao_Tuan1_24110323.docx` | `docs/evidence/week1/` | Hoàn thành |
| Tuần 2 | `BaoCao_Tuan2_24110323.docx` | `docs/evidence/week2/` | Hoàn thành |
| Tuần 3 | `BaoCao_Tuan3_24110323.docx` | `docs/evidence/week3/` | Hoàn thành |
| Tuần 4 | `BaoCao_Tuan4_24110323.docx` | `docs/evidence/week4/` | Hoàn thành |

## Minh chứng thực hành Tuần 4 (`docs/evidence/week4/`)

1. `01-e2e-final-check.png` — Kiểm thử end-to-end lần cuối (`ORD-2026-004`, `PAID`, `250000 VND`), đối chiếu trên Discord và Webhook.site.
2. `02-dlq-and-alarm-healthy.png` — Xác nhận SQS DLQ `ipaas-api-destinations-dlq` ở `0` message và CloudWatch Alarm `alarm-ipaas-dlq-messages` ở trạng thái `OK`.
3. `03-repo-structure-clean.png` — Cấu trúc thư mục sạch trên nhánh `main` (không còn file tạm `~$*.docx`).
4. `04-lab-cost-or-cleanup.png` — Kiểm soát chi phí / trạng thái tài nguyên trên AWS Academy Learner Lab.

## Hạn chế & Hướng mở rộng

- **Idempotency:** Lưu khóa `EventId` / `orderId` tại phía consumer để chống xử lý trùng lặp khi retry.
- **Archive & Replay:** Bật EventBridge Archive trên `ipaas-custom-bus` để phát lại sự kiện khi đối tác gián đoạn kéo dài.
- **IaC:** Chuẩn hóa triển khai bằng Terraform hoặc CloudFormation thay cho thao tác thủ công trên Console.

## Ghi chú bảo mật

Toàn bộ ảnh minh chứng đã được kiểm tra và che thông tin nhạy cảm (URL Webhook.site riêng tư, token Discord, header `authorization` / Basic Auth), đồng thời loại bỏ file tạm Word (`~$*.docx`) trước khi đẩy lên nhánh `main`.
