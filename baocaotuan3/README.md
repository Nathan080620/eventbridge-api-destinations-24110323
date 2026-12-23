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
| Tuần 2 | Báo cáo Tuần 2 | `docs/evidence/week2/` | Hoàn thành |
| Tuần 3 | `BaoCao_Tuan3_24110323.docx` | `docs/evidence/week3/` | Hoàn thành |

## Minh chứng thực hành Tuần 3 (`docs/evidence/week3/`)

1. `01-dlq-reprocess-or-purge.png` — Đối chiếu và xóa/làm sạch message lỗi `ORD-2026-002` trên SQS DLQ `ipaas-api-destinations-dlq` (`Messages available: 0`).
2. `02-rule-retry-policy.png` — Cấu hình target `dest-webhooksite-ce`, `LabRole`, Input Transformer, Retry Policy (`1 minute`, `2 time(s)`) và DLQ trên `rule-order-to-webhooksite` (đã che endpoint riêng tư).
3. `03-alarm-recovered-ok.png` — CloudWatch Alarm `alarm-ipaas-dlq-messages` phục hồi từ `In alarm` về `OK`.
4. `04-e2e-verify-clean.png` — Kiểm thử end-to-end sau khi khôi phục `dest-webhooksite-ce`, gửi `ORD-2026-003` (`PAID`, `199000 VND`, `FailedEntryCount: 0`) và đối chiếu trên Discord lẫn Webhook.site.

## Ghi chú bảo mật

Khi đẩy lên kho lưu trữ công khai, toàn bộ ảnh minh chứng đã được che các thông tin URL Webhook.site , token Discord, header `authorization` / Basic Auth).
