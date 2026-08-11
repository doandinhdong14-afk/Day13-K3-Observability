# Yêu cầu dashboard

Contract có thể kiểm tra bằng máy nằm tại `config/dashboard.yaml`. Hướng dẫn dựng và kiểm tra runtime nằm tại [DASHBOARD_SETUP.md](DASHBOARD_SETUP.md).

Dashboard chính cần đủ 6 nhóm thông tin:

1. **Latency (Độ trễ)**
   - Tên panel: Latency percentiles
   - Đơn vị: ms
   - Nguồn dữ liệu: `data/logs.jsonl` (trường `latency_ms` khi event là `response_sent`)
   - Phép tổng hợp: P50, P95, P99
   - Khoảng thời gian mặc định: 60 phút
   - Threshold / SLO line: P95 <= 3000ms
   - Công cụ sử dụng: Grafana / Streamlit

2. **Traffic (Lưu lượng)**
   - Tên panel: Request traffic
   - Đơn vị: requests_per_minute
   - Nguồn dữ liệu: `data/logs.jsonl` (trường `event` khi event là `request_received`)
   - Phép tổng hợp: count, rate_per_minute
   - Khoảng thời gian mặc định: 60 phút
   - Threshold / SLO line: >= 1 requests_per_minute
   - Công cụ sử dụng: Grafana / Streamlit

3. **Errors (Tỷ lệ lỗi)**
   - Tên panel: Error rate and breakdown
   - Đơn vị: percent (%)
   - Nguồn dữ liệu: `data/logs.jsonl` (trường `error_type` khi event là `request_failed` hoặc `request_received`)
   - Phép tổng hợp: `error_rate_pct` (số lượng failed / số lượng received * 100) và count_by_value
   - Khoảng thời gian mặc định: 60 phút
   - Threshold / SLO line: error_rate_pct <= 2%
   - Công cụ sử dụng: Grafana / Streamlit

4. **Cost (Chi phí)**
   - Tên panel: Cost over time
   - Đơn vị: USD ($)
   - Nguồn dữ liệu: `data/logs.jsonl` (trường `cost_usd` khi event là `response_sent`)
   - Phép tổng hợp: sum_by_minute, total (tổng toàn cửa sổ)
   - Khoảng thời gian mặc định: 60 phút
   - Threshold / SLO line: total <= 2.5 USD
   - Công cụ sử dụng: Grafana / Streamlit

5. **Tokens (Số lượng token)**
   - Tên panel: Input and output tokens
   - Đơn vị: tokens
   - Nguồn dữ liệu: `data/logs.jsonl` (trường `tokens_in` và `tokens_out` khi event là `response_sent`)
   - Phép tổng hợp: sum_by_field
   - Khoảng thời gian mặc định: 60 phút
   - Threshold / SLO line: total_tokens <= 50000 tokens
   - Công cụ sử dụng: Grafana / Streamlit

6. **Quality (Chất lượng)**
   - Tên panel: Quality proxy
   - Đơn vị: score_0_to_1 (0.0 đến 1.0)
   - Nguồn dữ liệu: `data/logs.jsonl` (trường `quality_score` khi event là `response_sent`)
   - Phép tổng hợp: mean (trung bình)
   - Khoảng thời gian mặc định: 60 phút
   - Threshold / SLO line: mean >= 0.75
   - Công cụ sử dụng: Grafana / Streamlit

Tiêu chuẩn trình bày:

- Khoảng thời gian mặc định: 1 giờ.
- Tự refresh mỗi 15–30 giây nếu công cụ hỗ trợ.
- Có threshold hoặc SLO line.
- Ghi rõ đơn vị.
- Chỉ giữ 6–8 panel quan trọng ở lớp chính.
- Screenshot phải nhìn được tên panel và khoảng thời gian.

Kiểm tra contract trước khi chụp evidence:

```bash
python scripts/validate_dashboard.py
```
