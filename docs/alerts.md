# Template Alert và Runbook

Mỗi alert phải dựa trên triệu chứng người dùng hoặc SLO, không dựa trực tiếp vào tên implementation nội bộ.

Định nghĩa máy đọc được của 3 alert nằm tại [`config/alert_rules.yaml`](../config/alert_rules.yaml); mục tiêu SLI/SLO nằm tại [`config/slo.yaml`](../config/slo.yaml).

| Alert | Severity | SLI/SLO | Điều kiện | Phản ứng | Owner |
|---|---|---|---|---|---|
| [high_latency_p95](#alert-1) | warning | `latency_p95_ms` | `latency_p95 > 3000ms` duy trì 5 phút | Page | on-call-engineer |
| [elevated_error_rate](#alert-2) | critical | `error_rate_pct` | `error_rate_pct > 5%` duy trì 3 phút | Page | on-call-engineer |
| [cost_budget_exceeded](#alert-3) | warning | `daily_cost_usd` | `total_cost_usd` trong ngày `> 2.5 USD` | Ticket | team-lead |

Luồng điều tra chung áp dụng cho cả 3 alert: **Metrics → Traces → Logs → Root cause**. Metrics trả lời "hệ thống đang có triệu chứng gì", traces trả lời "chậm/lỗi ở span nào", logs theo `correlation_id` trả lời "chính xác request nào và vì sao".

## Alert 1

- Tên: high_latency_p95
- Severity: warning
- SLI/SLO liên quan: `latency_p95_ms` (SLO: P95 <= 3000ms, target 99.5%)
- Điều kiện và thời gian duy trì: `latency_p95 > 3000ms` duy trì trong 5 phút liên tục. Cửa sổ 5 phút để một truy vấn dài cá biệt hoặc cold start không đánh thức on-call.
- Ảnh hưởng tới người dùng: Người dùng cảm nhận trợ lý AI phản hồi chậm bất thường, phải chờ quá 3 giây; nếu kéo dài, client phía trên có thể timeout và bỏ request.
- Ba bước kiểm tra đầu tiên:
  1. **Metrics — xác nhận triệu chứng và mức độ.** Gọi `curl -s http://127.0.0.1:8000/metrics` và đối chiếu panel *Latency percentiles* trên dashboard. So sánh `latency_p50` với `latency_p95`: nếu P50 vẫn bình thường mà chỉ P95/P99 tăng thì là hiện tượng đuôi dài (một phần request bị chậm); nếu cả P50 tăng theo thì toàn bộ luồng xử lý đang chậm. Ghi lại thời điểm bắt đầu tăng để giới hạn phạm vi tìm kiếm.
  2. **Traces — khoanh vùng span bất thường.** Mở Langfuse, lọc trace trong khung thời gian ở bước 1 và sắp xếp theo latency giảm dần. Mở trace chậm nhất và đọc waterfall các span con (`retrieve`, `generate`) để xem thời gian dồn vào span nào. Ghi lại `correlation_id` của trace đó.
  3. **Logs — chứng minh nguyên nhân trên request cụ thể.** Lọc `data/logs.jsonl` theo `correlation_id` vừa lấy, ví dụ `grep req-xxxxxxxx data/logs.jsonl`, rồi đọc `latency_ms` trong event `response_sent`. Đối chiếu độ trễ đo tại server với độ trễ client đo được: nếu client lớn hơn server nhiều lần thì request đã phải xếp hàng chờ (event loop bị chặn) chứ không phải bản thân request xử lý chậm.
- Mitigation tạm thời: Tắt sự cố giả lập nếu đang bật (`python scripts/inject_incident.py --scenario rag_slow --disable`); giảm số tài liệu RAG truy vấn mỗi request hoặc chuyển tạm sang model nhỏ hơn để kéo P95 về dưới ngưỡng, sau đó mới xử lý nguyên nhân gốc.
- Owner: on-call-engineer

## Alert 2

- Tên: elevated_error_rate
- Severity: critical
- SLI/SLO liên quan: `error_rate_pct` (SLO: tỉ lệ lỗi <= 2.0%, target 99.0%)
- Điều kiện và thời gian duy trì: `error_rate_pct > 5%` duy trì trong 3 phút liên tục. Ngưỡng cao hơn SLO (2%) để tách lỗi lẻ tẻ tự phục hồi khỏi sự cố thật; cửa sổ ngắn hơn Alert 1 vì lỗi làm mất dịch vụ hoàn toàn.
- Ảnh hưởng tới người dùng: Người dùng nhận về lỗi HTTP 500 thay vì câu trả lời — mất dịch vụ hoàn toàn với phần request bị ảnh hưởng, nặng hơn nhiều so với việc chỉ phản hồi chậm.
- Ba bước kiểm tra đầu tiên:
  1. **Metrics — xác định loại lỗi đang chiếm ưu thế.** Gọi `curl -s http://127.0.0.1:8000/metrics` và đọc `error_rate_pct` cùng `error_breakdown`. `error_breakdown` cho biết ngay lỗi tập trung vào một `error_type` duy nhất (thường là một thành phần hỏng) hay rải đều nhiều loại (thường là hạ tầng hoặc dependency chung).
  2. **Traces — định vị span phát sinh lỗi.** Mở Langfuse, lọc các trace có trạng thái lỗi trong khung thời gian alert kích hoạt. Xác định span đầu tiên bị lỗi trong waterfall — đó là điểm phát sinh, các span lỗi phía sau thường chỉ là hệ quả lan truyền.
  3. **Logs — đọc chi tiết lỗi và đối chiếu mốc thời gian.** Lọc `data/logs.jsonl` theo event `request_failed` (`grep request_failed data/logs.jsonl`) để đọc `error_type` và `payload.detail`. Đối chiếu `ts` của lỗi đầu tiên với thời điểm deploy hoặc thời điểm đổi `prompt_label` gần nhất; nếu trùng khớp thì thay đổi đó là nghi phạm số một.
- Mitigation tạm thời: Tắt sự cố giả lập nếu đang bật (`python scripts/inject_incident.py --scenario tool_fail --disable`); rollback prompt về label ổn định trước đó hoặc revert commit deploy gần nhất để khôi phục dịch vụ trước, điều tra nguyên nhân sau.
- Owner: on-call-engineer

## Alert 3

- Tên: cost_budget_exceeded
- Severity: warning
- SLI/SLO liên quan: `daily_cost_usd` (SLO: chi phí ngày <= 2.5 USD)
- Điều kiện và thời gian duy trì: `total_cost_usd` cộng dồn trong ngày `> 2.5 USD`. Không đặt thời gian duy trì vì chi phí là số cộng dồn — đã vượt là vượt, không thể tự quay về dưới ngưỡng.
- Ảnh hưởng tới người dùng: Không gián đoạn dịch vụ ngay lập tức, nhưng khi cạn ngân sách thì hệ thống buộc phải hạ cấp model hoặc chặn request, khi đó toàn bộ người dùng bị ảnh hưởng. Vì vậy alert này định tuyến thành ticket cho team-lead thay vì đánh thức on-call.
- Ba bước kiểm tra đầu tiên:
  1. **Metrics — phân biệt tăng lưu lượng hay tăng chi phí mỗi request.** Gọi `curl -s http://127.0.0.1:8000/metrics` và so sánh ba số: `traffic`, `avg_cost_usd` và `total_cost_usd`. Nếu `traffic` tăng mà `avg_cost_usd` giữ nguyên thì đơn giản là nhiều người dùng hơn; nếu `avg_cost_usd` tăng thì bản thân mỗi request đang đắt lên — đây mới là bất thường cần điều tra.
  2. **Traces — tìm request tiêu tốn token bất thường.** Mở Langfuse, sắp xếp trace theo tổng token giảm dần trong khung thời gian alert. Kiểm tra `prompt_version`/`prompt_label` của các trace đắt nhất: một prompt mới dài hơn hoặc sinh câu trả lời dài hơn là nguyên nhân phổ biến nhất.
  3. **Logs — định lượng phần token tăng thêm.** Lọc `data/logs.jsonl` theo event `response_sent` và so sánh `tokens_in` với `tokens_out`. `tokens_in` tăng chỉ ra prompt hoặc context RAG bị phình; `tokens_out` tăng chỉ ra model sinh câu trả lời dài bất thường hoặc bị lặp vòng. Đối chiếu `session_id` để phát hiện một phiên gửi request lặp lại nhiều lần.
- Mitigation tạm thời: Tắt sự cố giả lập nếu đang bật (`python scripts/inject_incident.py --scenario cost_spike --disable`); đặt giới hạn `max_tokens` cho phần sinh, cắt bớt số tài liệu đưa vào context, hoặc rollback về prompt version rẻ hơn cho tới khi tối ưu xong.
- Owner: team-lead

## Sau khi xử lý sự cố

Áp dụng cho cả 3 alert, sau khi đã thực hiện mitigation:

1. **Xác nhận đã phục hồi:** gọi lại `curl -s http://127.0.0.1:8000/metrics` và theo dõi chỉ số vi phạm quay về dưới ngưỡng ít nhất bằng đúng cửa sổ `for` của alert (5 phút với Alert 1, 3 phút với Alert 2) trước khi tuyên bố hết sự cố.
2. **Kiểm tra chất lượng log:** chạy `python scripts/validate_logs.py` để chắc chắn log trong lúc sự cố vẫn đủ `correlation_id`, đủ metadata và không rò rỉ PII.
3. **Leo thang (escalate):** nếu sau 15 phút mitigation mà triệu chứng không giảm, hoặc alert critical kéo dài quá 30 phút, chuyển sự cố lên nhóm trưởng (`@doandinhdong14-afk`) để huy động thêm người điều tra.
4. **Ghi lại:** lưu `correlation_id`, trace ID và ảnh chụp dashboard tại thời điểm sự cố vào `submission/evidence/`, rồi cập nhật root cause cùng biện pháp phòng ngừa vào `submission/REPORT.md`.
