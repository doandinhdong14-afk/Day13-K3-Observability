# Checklist Tiến độ Lab 13 — Observability

> **Ghi chú**: Checklist này giúp theo dõi tiến độ hoàn thành các công việc trong Lab 13.

---

## 📌 Checkpoint 0: Setup Môi trường & Chạy thử
- [x] 0.1. Tạo môi trường ảo Python (`.venv`) và cài đặt thư viện (`requirements.txt`).
- [x] 0.2. Tạo file cấu hình `.env` từ `.env.example`.
- [x] 0.3. Khởi chạy ứng dụng FastAPI và gửi thử request giả lập (`load_test.py`).
- [x] 0.4. Kiểm tra điểm khởi đầu (Baseline) bằng script `validate_logs.py` & `validate_dashboard.py`.

---

## 📌 Checkpoint 1: Logging & Bảo mật PII (Che thông tin nhạy cảm)
- [x] 1.1. Cấu hình tự động gán Mã định danh request (`correlation_id`) xuyên suốt (Role Nam ✅).
- [x] 1.2. Thêm metadata vào log (`user_id_hash`, `session_id`, `feature`, `model`, `env`) (Role Nam ✅).
- [ ] 1.3. Cấu hình bộ lọc PII che Email, Số điện thoại, Số thẻ tín dụng, CCCD thành `[REDACTED_...]`.
- [ ] 1.4. Chạy `validate_logs.py` đạt tối thiểu 80/100 điểm.
- [ ] 1.5. Chụp ảnh/lưu log bằng chứng vào `submission/evidence/`.

---

## 📌 Checkpoint 2: Tracing, Prompt Versioning & Dashboard
- [ ] 2.1. Cấu hình kết nối Langfuse trong `app/tracing.py` để theo dõi trace waterfall.
- [ ] 2.2. Tạo 2 phiên bản Prompt (v1 và v2) với label `production`/`staging` trong Langfuse.
- [ ] 2.3. Chạy ứng dụng để sinh ra tối thiểu 10 Traces có metadata đầy đủ.
- [ ] 2.4. Thực hiện 1 thao tác đổi label hoặc rollback prompt trên Langfuse.
- [ ] 2.5. Hoàn thiện các panel chỉ số trong `app/metrics.py`.
- [x] 2.6. Chạy `validate_dashboard.py` báo hợp lệ 6/6 panel.
- [ ] 2.7. Chụp ảnh Dashboard, SLO, Alert rules và bằng chứng rollback vào `submission/evidence/`.

---

## 📌 Checkpoint 3: Điều tra Sự cố (Challenge Incident)
- [ ] 3.1. Kích hoạt tình huống sự cố (Practice hoặc Challenge chính thức từ Lab Coach).
- [ ] 3.2. Quan sát biểu đồ Metrics để phát hiện điểm bất thường (triệu chứng).
- [ ] 3.3. Mở Trace ID tương ứng trên Langfuse để khoanh vùng bước bị chậm/lỗi.
- [ ] 3.4. Kiểm tra Log JSON để tìm nguyên nhân gốc rễ (Root cause).
- [ ] 3.5. Đề xuất cách sửa lỗi (Fix action) và giải pháp ngăn ngừa (Preventive measure).

---

## 📌 Checkpoint 4: Báo cáo & Nộp bài
- [ ] 4.1. Điền đầy đủ thông tin vào báo cáo `submission/REPORT.md`.
- [ ] 4.2. Kiểm tra toàn bộ bằng chứng hình ảnh/log trong `submission/evidence/`.
- [ ] 4.3. Chạy kiểm tra tự động cuối cùng (`python -m pytest -q`).
- [ ] 4.4. Kiểm tra không để lộ secret/API key/file `.env` trước khi commit Git.
- [ ] 4.5. Push code lên GitHub và nộp Link Repository + Commit SHA lên hệ thống Codelabs.
