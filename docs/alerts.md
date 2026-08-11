# Template Alert và Runbook

Mỗi alert phải dựa trên triệu chứng người dùng hoặc SLO, không dựa trực tiếp vào tên implementation nội bộ.

## Alert 1

- Tên: high_latency_p95
- Severity: warning
- SLI/SLO liên quan: latency_p95_ms (SLO: P95 < 3000ms)
- Điều kiện và thời gian duy trì: latency_p95 > 3000ms duy trì trong 5 phút
- Ảnh hưởng tới người dùng: Người dùng cảm nhận phản hồi từ AI chậm bất thường
- Ba bước kiểm tra đầu tiên:
  1. Kiểm tra biểu đồ Latency trên Dashboard để xác định thời điểm bắt đầu tăng.
  2. Mở Langfuse tìm các trace có latency cao và kiểm tra thời gian của các span con (retrieve/generate).
  3. Lọc logs theo correlation ID của request chậm để tìm nguyên nhân cụ thể.
- Mitigation tạm thời: Chuyển đổi sang mô hình nhỏ hơn, giảm lượng tài liệu truy vấn RAG hoặc tắt incident `rag_slow` nếu là giả lập.
- Owner: on-call-engineer

## Alert 2

- Tên: elevated_error_rate
- Severity: critical
- SLI/SLO liên quan: error_rate_pct (SLO: Tỉ lệ lỗi < 2.0%)
- Điều kiện và thời gian duy trì: error_rate_pct > 5% duy trì trong 3 phút
- Ảnh hưởng tới người dùng: Người dùng nhận phản hồi lỗi hệ thống (HTTP 500)
- Ba bước kiểm tra đầu tiên:
  1. Xem phân rã lỗi (error_breakdown) trên Dashboard để biết loại lỗi xảy ra.
  2. Mở Langfuse kiểm tra các trace bị lỗi gần nhất để định vị span lỗi.
  3. Tra cứu logs thô tìm thông tin chi tiết lỗi (error_type, detail).
- Mitigation tạm thời: Rollback code hoặc cấu hình prompt gần nhất, tắt incident `tool_fail` nếu là giả lập.
- Owner: on-call-engineer

## Alert 3

- Tên: cost_budget_exceeded
- Severity: warning
- SLI/SLO liên quan: daily_cost_usd (SLO: Chi phí ngày < 2.5 USD)
- Điều kiện và thời gian duy trì: daily_cost_usd > 2.5
- Ảnh hưởng tới người dùng: Không ảnh hưởng trực tiếp đến người dùng nhưng đe dọa ngân sách vận hành
- Ba bước kiểm tra đầu tiên:
  1. Xem tổng quan chi phí trên Dashboard để phát hiện sự tăng vọt.
  2. Mở Langfuse kiểm tra các trace tiêu hao nhiều token nhất gần đây.
  3. Tra cứu logs để xem có request nào lặp lại hoặc bị loop sinh từ.
- Mitigation tạm thời: Áp đặt giới hạn số lượng token sinh ra tối đa (max_tokens) hoặc tắt incident `cost_spike` nếu là giả lập.
- Owner: team-lead
