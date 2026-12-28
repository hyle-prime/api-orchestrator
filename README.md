# API Orchestrator

Chatbot đọc hội thoại tiếng Việt, chọn API phù hợp từ [SSI FastConnect Trading](https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/danh-sach-cac-api) và trích xuất tham số có căn cứ. Khi thiếu thông tin, chatbot hỏi lại người dùng.

**Trạng thái · Thiết kế 0.1** — Kho hiện chứa tài liệu và hợp đồng OpenAPI. Chưa có máy chủ chạy được hay số đo tải thực tế. Phạm vi demo chỉ đề xuất API, không gửi lệnh đến SSI.

## Ví dụ hội thoại

| Lượt | Người dùng | Kết quả dự kiến |
|---|---|---|
| 1 | Tôi mua tối đa bao nhiêu FPT? | `NEED_MORE_INFO` · Đã có mã FPT, cần tài khoản và giá |
| 2 | Tài khoản 0041691, giá 120000 | `READY` · GET `/api/v2/Trading/maxBuyQty` với đủ ba tham số |

Dữ liệu trên là giả. Kết quả mô tả cách tra cứu, chưa tính số cổ phiếu có thể mua.

## Tài liệu cho nhóm

| Tài liệu | Nội dung |
|---|---|
| [01 · Yêu cầu](docs/01-requirements.md) | Phạm vi demo, quyết định cần chốt và 12 ca nghiệm thu |
| [02 · Kiến trúc](docs/02-system-architecture.md) | Sơ đồ triển khai, luồng chat, ranh giới Backend và AI |
| [03 · Dữ liệu](docs/03-database-design.md) | ERD, ràng buộc, phân trang và chống xử lý trùng |
| [04 · OpenAPI 3.1](docs/04-api-contract.yaml) | Giao thức cho Frontend, Backend và AI Service, kèm dữ liệu mẫu |
| [05 · Tải và bảo mật](docs/05-scalability-security.md) | Kịch bản k6, kiểm soát chi phí, theo dõi và xử lý lỗi |

## Tích hợp

- **Frontend** dùng ba ví dụ của `POST /api/v1/orchestrate` để dựng các trạng thái trả lời.
- **Backend** triển khai luồng với AI giả lập trước, kiểm tra quyền, nguồn tham số và phiên bản danh mục.
- **AI** chuẩn hóa danh mục và trả ứng viên qua `POST /internal/v1/infer`. Đây là đường dẫn nội bộ.

Trước khi đo tải, nhóm cần thống nhất số yêu cầu mỗi giây, số yêu cầu đồng thời, thời gian duy trì và ngân sách gọi model.
