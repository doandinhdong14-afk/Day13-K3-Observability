# Báo cáo Day 13 Observability

## 1. Thông tin nhóm

- Tên nhóm: Nhóm 13 (K3 Observability)
- Repository URL: https://github.com/doandinhdong14-afk/Day13-K3-Observability
- Commit SHA cuối:
- Thành viên và vai trò:
  1. **Đoàn Đình Đông** (MSSV: 2A202601900 - Github: `doandinhdong14-afk`): QA & Chief Investigator (Lead)
  2. **Trần Hoài Nam** (MSSV: 2A202601751 - Github: `namksnb2002-droid`): API & Middleware Engineer
  3. **Bùi Tiến Phát** (MSSV: 2A202601861 - Github: `higo-ai`): Security Engineer (PII)
  4. **Dương Hải Long** (MSSV: 2A202601607 - Github: `duonghailongk6-cmd`): Metrics & Dashboard Engineer
  5. **Đặng Quang Minh** (MSSV: 2A202601459 - Github: `MinhCris`): SRE & Alerts Engineer


## 2. Kết quả kỹ thuật

- Điểm `validate_logs.py`:
- Tổng số traces:
- Số PII leak còn lại:
- Link/đường dẫn dashboard:

## 3. Logging và tracing

- Evidence correlation ID:
- Evidence PII redaction:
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

| Thành viên | Vai trò | Phần việc chính | Commit/PR |
|---|---|---|---|
| **Đoàn Đình Đông** | QA & Chief Investigator (Lead) | Chạy load test (`scripts/load_test.py`), bọc trace RAG/LLM, gộp nhánh Git, dẫn dắt điều tra Challenge (CP3) & tổng hợp báo cáo | |
| **Bùi Tiến Phát** | Security Engineer | Cấu hình PII Scrubbing, bổ sung Regex patterns che Email/SĐT/Số thẻ (`app/pii.py`, `app/logging_config.py`), kiểm chứng log (`scripts/validate_logs.py`) | |
| **Trần Hoài Nam** | API & Middleware | Cấu hình Middleware, gán Correlation ID (`app/middleware.py`), enrich context log (`app/main.py`), bổ sung exception handler | |
| **Dương Hải Long** | Metrics & Dashboard | Đo đếm tỷ lệ lỗi `error_rate_pct` (`app/metrics.py`), thiết kế spec Dashboard 6 nhóm chỉ số (`docs/dashboard-spec.md`) | |
| **Đặng Quang Minh** | SRE & Alerts Engineer | Cấu hình chỉ số SLO (`config/slo.yaml`), viết 3 quy tắc cảnh báo (`config/alert_rules.yaml`), viết hướng dẫn Runbook (`docs/alerts.md`) | |
