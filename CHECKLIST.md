# 📋 CHECKLIST TIẾN ĐỘ BÀI LAB 13 — Observability cho AI System

> File này dùng để theo dõi tiến độ các bước làm bài Lab 13. Cập nhật dấu `[x]` khi hoàn thành từng mục.

---

## 🛠️ Phase 0: Cài đặt Môi trường & Khởi tạo (Baseline)
- [x] **0.1.** Tạo và kích hoạt môi trường ảo Python (`.venv`)
- [x] **0.2.** Cài đặt các thư viện cần thiết từ `requirements.txt`
- [x] **0.3.** Tạo file cấu hình `.env` từ `.env.example`
- [x] **0.4.** Khởi chạy ứng dụng Web API (`uvicorn app.main:app`)
- [x] **0.5.** Chạy script gửi dữ liệu mẫu (`load_test.py`)
- [x] **0.6.** Chạy validator ban đầu (`validate_logs.py`) để ghi nhận điểm baseline (Đạt 30/100 Baseline)

---

## 🔒 Phase 1: Ghi Log Chuẩn & Che Dữ liệu Nhạy cảm (PII)
- [x] **1.1.** Cấu hình mã định danh theo vết (`correlation_id`) cho từng yêu cầu API (Role Nam ✅)
- [x] **1.2.** Bổ sung đầy đủ metadata bắt buộc vào Log (`user_id_hash`, `session_id`, `feature`, `model`, `env`) (Role Nam ✅)
- [x] **1.3.** Triển khai cơ chế tự động che/ẩn PII (Email, Số điện thoại, Số thẻ ngân hàng) trong dữ liệu Log (Role Phát ✅)
- [x] **1.4.** Kiểm tra lại log: Chạy `validate_logs.py` đạt tối thiểu 80/100 điểm (🎉 Đạt 100/100 tuyệt đối!)
- [x] **1.5.** Lưu minh chứng Log hợp lệ & Log đã ẩn PII vào thư mục `submission/evidence/`

---

## 📊 Phase 2: Tracing, Prompt Versioning & Dashboard Metrics
- [x] **2.1.** Cấu hình kết nối Langfuse (Cloud hoặc Local) để theo dõi Trace
- [x] **2.2.** Tạo và tạo luồng gửi Request sinh ra tối thiểu 10 Traces trên Langfuse
- [x] **2.3.** Thiết lập Quản lý phiên bản Prompt (Prompt v1/v2) và gắn Label/Metadata vào Trace
- [x] **2.4.** Thực hiện thao tác chuyển đổi Label / Rollback phiên bản Prompt và chụp minh chứng
- [x] **2.5.** Kiểm tra Dashboard contract: Chạy `validate_dashboard.py` đạt kết quả `HỢP LỆ: 6/6 panel` (Đã kiểm tra thành công)
- [x] **2.6.** Lưu đầy đủ minh chứng Trace, Rollback & Dashboard vào thư mục `submission/evidence/`

---

## 🕵️‍♂️ Phase 3: Điều tra Sự cố (Challenge chính thức)
- [x] **3.1.** Nhận file bài tập chính thức `config/challenge.json` từ BTC (Lab Coach)
- [x] **3.2.** Kích hoạt incident và gửi tải kiểm thử challenge
- [x] **3.3.** Thực hiện quy trình điều tra: **Metrics (Chỉ số) ➔ Traces (Dấu vết) ➔ Logs (Nhật ký)**
- [x] **3.4.** Xác định nguyên nhân gốc rễ (Root Cause) và đề xuất phương án khắc phục & phòng ngừa

---

## 📝 Phase 4: Tổng hợp Báo cáo & Nộp bài
- [x] **4.1.** Hoàn thiện nội dung file `submission/REPORT.md` (Đã điền thông tin nhóm, điểm số, bằng chứng và đóng góp cá nhân)
- [x] **4.2.** Kiểm tra an toàn: Đảm bảo không chứa Secret Key, API Key hay thông tin cá nhân trong Git
- [x] **4.3.** Chạy bộ kiểm thử tự động `pytest` để đảm bảo code hoạt động chính xác (Đã chạy đạt 22/22 bài test)
- [x] **4.4.** Commit toàn bộ thay đổi lên Github repo cá nhân (Đã commit toàn bộ lên nhánh local `nam`)
- [ ] **4.5.** Nộp đường dẫn Repo Github và Mã Commit SHA trên hệ thống Vlearn (Nhóm trưởng sẽ đẩy nhánh chính lên main và nộp bài)
