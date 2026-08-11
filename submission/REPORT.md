# Báo cáo Day 13 Observability

## 1. Thông tin nhóm

- Tên nhóm:
- Repository URL: https://github.com/doandinhdong14-afk/Day13-K3-Observability
- Commit SHA cuối:
- Thành viên và vai trò:
  1. Đoàn Đình Đông (MSSV: 2A202601900, Github: @doandinhdong14-afk) - Nhóm trưởng / QA & Chief Investigator
  2. Bùi Tiến Phát (MSSV: 2A202601861, Github: @higo-ai) - Security Engineer (PII Scrubbing & Regex)
  3. Trần Hoài Nam (MSSV: 2A202601751, Github: @namksnb2002-droid) - API & Middleware Engineer (Correlation ID)
  4. Dương Hải Long (MSSV: 2A202601607, Github: @duonghailongk6-cmd) - Metrics & Dashboard Engineer
  5. Đặng Quang Minh (MSSV: 2A202601459, Github: @MinhCris) - SRE & Alerts Engineer (SLO & Runbook)

## 2. Kết quả kỹ thuật

- Điểm `validate_logs.py`: 100/100 (Đạt điểm tối đa CP1 — Xem minh chứng: ![Validator 100/100](evidence/validate_logs.png))
- Tổng số traces:
- Số PII leak còn lại: 0 (Đã che phủ hoàn toàn Email, SĐT, Số thẻ)
- Link/đường dẫn dashboard:

## 3. Logging và tracing

- Evidence correlation ID: Đã tạo và truyền correlation_id định dạng `req-<8hex>` qua mọi request (Xem `submission/evidence/validate_logs.png` và `sample_logs.jsonl`).
- Evidence PII redaction: Tự động che mờ PII với các nhãn `[REDACTED_EMAIL]`, `[REDACTED_PHONE_VN]`, `[REDACTED_CREDIT_CARD]`.
- Sự khác biệt lớn nhất giữa log baseline (CP0) và log CP1:
  1. CP0: Thiếu correlation_id, thiếu metadata context và có nguy cơ lộ dữ liệu nhạy cảm thô.
  2. CP1 (100/100 điểm): Đã truyền mã `req-<8hex>` duy nhất xuyên suốt, làm giàu context (`user_id_hash`, `session_id`, `feature`, `model`, `env`) và tự động che mờ 100% PII.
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

- Kết quả `validate_dashboard.py`:
- Evidence dashboard:
- SLO đã chọn và lý do:
- Alert rules và runbook:

## 6. Điều tra challenge

- Challenge ID:
- Triệu chứng từ metrics:
- Trace ID liên quan:
- Log line/correlation ID liên quan:
- Root cause:
- Fix action:
- Preventive measure:

## 7. Đóng góp cá nhân

Với mỗi thành viên, ghi rõ nhiệm vụ và link commit/PR tương ứng.

| Thành viên | Phần việc | Commit/PR | Điều đã học |
|---|---|---|---|
| Đoàn Đình Đông (`@doandinhdong14-afk`) | Chạy load test, gộp nhánh Git, dẫn dắt điều tra sự cố Challenge và báo cáo tổng hợp | | |
| Bùi Tiến Phát (`@higo-ai`) | CP1 PII Scrubbing, regex patterns che Email/SĐT/Thẻ và test không lộ PII | | |
| Trần Hoài Nam (`@namksnb2002-droid`) | CP1 Middleware, gán Correlation ID và bổ sung exception handler | | |
| Dương Hải Long (`@duonghailongk6-cmd`) | CP1/CP2 đo đếm error_rate_pct và thiết kế spec Dashboard 6 nhóm chỉ số | | |
| Đặng Quang Minh (`@MinhCris`) | CP2 SLO, Alert rules và Alert Runbook xử lý sự cố | | |
