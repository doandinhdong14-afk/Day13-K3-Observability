# Báo cáo Day 13 Observability

## 1. Thông tin nhóm

- Tên nhóm: Nhóm 13 (K3 Observability)
- Repository URL: https://github.com/doandinhdong14-afk/Day13-K3-Observability
- Commit SHA cuối:
- Thành viên và vai trò:
  1. Đoàn Đình Đông (MSSV: 2A202601900, Github: @doandinhdong14-afk) - Nhóm trưởng / QA & Chief Investigator
  2. Bùi Tiến Phát (MSSV: 2A202601861, Github: @higo-ai) - Security Engineer (PII Scrubbing & Regex)
  3. Trần Hoài Nam (MSSV: 2A202601751, Github: @namksnb2002-droid) - API & Middleware Engineer (Correlation ID)
  4. Dương Hải Long (MSSV: 2A202601607, Github: @duonghailongk6-cmd) - Metrics & Dashboard Engineer
  5. Đặng Quang Minh (MSSV: 2A202601459, Github: @MinhCris) - SRE & Alerts Engineer (SLO & Runbook)

## 2. Kết quả kỹ thuật

- Điểm `validate_logs.py`: 100/100 (Minh chứng: ![validate_logs](evidence/validate_logs.png))
- Tổng số traces:
- Số PII leak còn lại: 0 (Đã che phủ Email, SĐT, Số thẻ)
- Link/đường dẫn dashboard:

## 3. Logging và tracing

- Evidence correlation ID: Mã correlation_id định dạng `req-<8hex>` được truyền qua các request (Minh chứng: `evidence/validate_logs.png` và `evidence/sample_logs.jsonl`).
- Evidence PII redaction: Tự động che mờ PII với các nhãn `[REDACTED_EMAIL]`, `[REDACTED_PHONE_VN]`, `[REDACTED_CREDIT_CARD]` (Minh chứng: ![log_evidence](evidence/log_evidence.png)).
- Sự khác biệt lớn nhất giữa log baseline (CP0) và log CP1:
  1. CP0: Thiếu correlation_id, thiếu metadata context và có nguy cơ lộ dữ liệu nhạy cảm thô.
  2. CP1: Đã truyền mã `req-<8hex>` duy nhất xuyên suốt, làm giàu context (`user_id_hash`, `session_id`, `feature`, `model`, `env`) và tự động che mờ PII.
- Tại sao bước gọi `clear_contextvars()` ở đầu middleware lại bắt buộc: Structlog sử dụng Python `contextvars` để lưu thông tin log theo request. Nếu không gọi `clear_contextvars()` ở đầu mỗi request mới, hệ thống có thể tái sử dụng dữ liệu context cũ của request trước đó, gây rò rỉ thông tin (data leakage) giữa các yêu cầu khác nhau.
- Evidence trace waterfall:
- Giải thích một span đáng chú ý:

## 4. Prompt versioning

- Prompt name:
- Version/label baseline:
- Version/label candidate:
- Trace ID của mỗi version:
- Bằng chứng đổi label hoặc rollback:

## 5. Dashboard, SLO và alerts

- Kết quả `validate_dashboard.py`: HỢP LỆ: 6/6 panel có trong dashboard contract.
- Evidence dashboard: Xem ảnh chụp dashboard trong thư mục `submission/evidence/dashboard.png` (do nhóm trưởng dựng và nộp chung).
- SLO đã chọn và lý do:
  1. `latency_p95_ms` (mục tiêu <= 3000ms): Đảm bảo 95% yêu cầu phản hồi dưới 3 giây để tối ưu trải nghiệm người dùng.
  2. `error_rate_pct` (mục tiêu <= 2.0%): Đảm bảo hệ thống hoạt động ổn định và tin cậy cao.
  3. `daily_cost_usd` (mục tiêu <= 2.5 USD): Giữ chi phí LLM trong giới hạn ngân sách ngày.
  4. `quality_score_avg` (mục tiêu >= 0.75): Đảm bảo chất lượng phản hồi từ AI đáp ứng yêu cầu nghiệp vụ.
- Alert rules và runbook: Đã hoàn thiện 3 quy tắc cảnh báo symptom-based tại `config/alert_rules.yaml` và tài liệu runbook xử lý tương ứng tại docs/alerts.md.
- Tại sao cảnh báo nên được thiết kế dựa trên triệu chứng (Symptom-based) thay vì lỗi hệ thống hay tên hàm cụ thể: 
  1. Giảm thiểu cảnh báo giả (Alert Fatigue): Lỗi hệ thống nội bộ nhỏ hoặc lỗi hàm có thể tự phục hồi (retry) mà không ảnh hưởng tới người dùng. Cảnh báo dựa trên triệu chứng (như chậm, lỗi 500) đảm bảo chỉ khi trải nghiệm người dùng thực sự bị ảnh hưởng thì đội ngũ vận hành mới bị đánh thức.
  2. Tập trung vào tác động nghiệp vụ (Business Impact): Giúp phân biệt nhanh mức độ nghiêm trọng (Severity) dựa trên việc người dùng có bị gián đoạn dịch vụ hay không, thay vì phải phân tích hàng trăm loại lỗi kỹ thuật ở tầng dưới.

## 6. Điều tra challenge

- Challenge ID: `day13-k3-observability-v1`
- Triệu chứng từ metrics: Độ trễ P95 đo từ phía client tăng vọt lên tới hơn 13.2 giây (vượt xa ngưỡng SLO 3.0 giây).
- Trace ID liên quan: `req-cdb62486`, `req-27d33b84`
- Log line/correlation ID liên quan: `req-27d33b84`. Log `response_sent` ghi nhận `latency_ms: 2651` trong khi client đo được 10626.6ms do hiện tượng hàng đợi nghẽn cổ chai (Head-of-line blocking).
- Root cause: Sự cố `rag_slow` kích hoạt hàm ngủ đồng bộ `time.sleep(2.5)` trong tiến trình RAG của hàm `retrieve()` (`app/mock_rag.py`). Do FastAPI chạy đơn luồng (event loop), tác vụ đồng bộ này đã chặn luồng xử lý chính của server, khiến 5 request đồng thời phải xếp hàng chờ đợi lũy tiến (tổng độ trễ tăng từ 2.6s lên tới hơn 13s cho request cuối).
- Fix action: Chuyển đổi hàm `retrieve()` thành bất đồng bộ (`async def retrieve`) và thay thế bằng `await asyncio.sleep(2.5)` để giải phóng luồng chính, cho phép các request khác được xử lý song song.
- Preventive measure:
  1. Tích hợp thư viện phát hiện blocking code trong môi trường phát triển (như kích hoạt chế độ debug của asyncio).
  2. Bổ sung các bài kiểm thử hiệu năng (load test) với độ đồng thời cao vào luồng CI/CD để phát hiện lỗi nghẽn luồng trước khi deploy lên production.
- Bằng chứng kỹ thuật khẳng định chắc chắn Root Cause:
  * Việc đối chiếu chéo (Correlation) giữa 3 lớp: Metrics chỉ ra độ trễ P95 tăng vọt; Traces chỉ ra span con `retrieve` kéo dài 2.5s; Logs lọc theo `correlation_id` cho thấy độ lệch lớn giữa latency đo tại server (2.6s) và client (10.6s). Sự bất đối xứng này khẳng định luồng xử lý chính (event loop) bị block.
- Khó khăn nếu chỉ ghi metrics mà không có log chi tiết:
  * Metrics chỉ cảnh báo "hệ thống bị chậm" (triệu chứng) nhưng không thể chỉ ra request cụ thể nào bị ảnh hưởng hoặc vị trí đoạn code gây nghẽn. Không có log chi tiết và correlation ID, việc khoanh vùng sự cố sẽ như mò kim đáy bể, làm kéo dài thời gian phục hồi hệ thống (MTTR).

## 7. Đóng góp cá nhân

| Thành viên | Vai trò | Phần việc chính | Commit/PR | Điều đã học |
|---|---|---|---|---|
| Đoàn Đình Đông (`@doandinhdong14-afk`) | QA & Chief Investigator (Lead) | Chạy load test, gộp nhánh Git, dẫn dắt điều tra sự cố Challenge và báo cáo tổng hợp | | |
| Bùi Tiến Phát (`@higo-ai`) | Security Engineer | CP1 PII Scrubbing, regex patterns che Email/SĐT/Thẻ và test không lộ PII | `3f10da3`, `6f3960f` | Hiểu cách cấu hình bộ lọc đệ quy để che PII trong JSON log và cách chẩn đoán lỗi block event loop của FastAPI. |
| Trần Hoài Nam (`@namksnb2002-droid`) | API & Middleware Engineer | CP1 Middleware, gán Correlation ID định danh từng request (`app/middleware.py`), enrich context log (`app/main.py`), đính kèm `x-request-id` header và exception handler | `b981fe1` | Nắm vững cách xây dựng middleware gán Correlation ID truyền xuyên suốt request, tránh rò rỉ contextvars và xử lý ngoại lệ trong FastAPI. |
| Dương Hải Long (`@duonghailongk6-cmd`) | Metrics & Dashboard Engineer | CP1/CP2 đo đếm error_rate_pct và thiết kế spec Dashboard 6 nhóm chỉ số | | |
| Đặng Quang Minh (`@MinhCris`) | SRE & Alerts Engineer | CP2 SLO, Alert rules và Alert Runbook xử lý sự cố | | |
