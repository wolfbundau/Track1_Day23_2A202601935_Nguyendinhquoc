# Track 1 — Day 23: Core Action, Nature & Metrics Pack

* **Học viên:** Nguyễn Đình Quốc
* **Mã học viên (MHV):** `2A202601935`
* **Dự án thực hiện:** **AI Support Radar** (Hệ thống phát hiện sớm học viên bế tắc và hỗ trợ Giảng viên can thiệp trúng đích)
* **Tệp Metrics Pack chi tiết:**[ [metrics-pack.md](file:///d:/AITHUCCHIEN/Kh%C3%B3a%20h%E1%BB%8Dc/Track1_Day23_2A202601935_Nguyendinhquoc/metrics-pack.md)](https://github.com/wolfbundau/Track1_Day23_2A202601935_Nguyendinhquoc/blob/main/metrics-pack.md)
* **Nhật ký tương tác AI:** [ai-support-log.md](file:///d:/AITHUCCHIEN/Kh%C3%B3a%20h%E1%BB%8Dc/Track1_Day23_2A202601935_Nguyendinhquoc/ai-support-log.md)

---

## 1. Tổng quan cấu trúc bài nộp

| Mục | Nội dung chính |
| :--- | :--- |
| **00 — Phạm vi** | Dự án: AI Support Radar; Persona: Course Instructor / TA; Core Job: Phát hiện sớm và can thiệp kịp thời trước khi học viên nản lòng/rớt môn. |
| **01 — Core Action** | Hành vi `intervention_executed` (Xác nhận gửi hành động can thiệp) — Đạt 5/5 tiêu chí tự kiểm. |
| **02 — Nature & Cadence** | Nhịp đo **Session / Weekly Cadence** (2–3 lần/tuần theo lịch học cố định), tuyệt đối không ép Daily DAU. |
| **03 — Metric System** | Activation: Thực hiện can thiệp đầu tiên trong 7 ngày; NSM: **Weekly Resolved At-Risk Students (WRAS)**; Kèm 3 Leading Indicators & 2 Counter-metrics. |
| **04 — Retention Definition** | Chuẩn 6 thành phần: Unit, Cohort Entry, Return Event, Weekly Window, Threshold $\ge 1$, Active Cohort Segment. |
| **05 — Product Loop** | Workflow & Progress Loop 2 chu kỳ với cơ chế *Saved State* tạo động lực quay lại tự nhiên mà không phụ thuộc notification. |
| **06 — Tracking nhanh** | 5 Core Events chuẩn `object_action` kèm 2 tiêu chí nghiệm thu chống bắn event sớm và chống duplicate (Idempotency). |
| **07 — Revision** | Giải trình rationale chuyển đổi từ `radar_report_viewed` sang `intervention_executed`. |

---

## 2. Điều tôi mang về áp dụng cho dự án thật

1. **"Nature quyết định Metric, không phải thói quen làm dashboard":**  
   Không được áp đặt máy móc các chỉ số như DAU hay D1/D7 Retention cho các sản phẩm B2B hoặc EdTech có chu kỳ theo buổi/tuần. Nhịp độ xuất hiện nhu cầu thật của người dùng trong đời sống mới là yếu tố quyết định cửa sổ đo lường.

2. **"Core Action phải là nơi chuyển giao giá trị, không phải output AI":**  
   Một hệ thống AI tổng hợp thông tin rất thông minh không có nghĩa là người dùng đã nhận được giá trị nếu họ không thực hiện hành động dựa trên thông tin đó. Việc đo lường phải tập trung vào hành vi ra quyết định/hành động (`intervention_executed`) chứ không dừng lại ở lượt xem hay lượt sinh prompt.

3. **"Mọi North Star Metric đều phải có Counter-metric đi kèm":**  
   Tối ưu hóa số lượng can thiệp mà không kiểm soát tỷ lệ cảnh báo sai (False Positive) hoặc thời gian xử lý mỗi ca (Burden Time) sẽ dẫn đến việc làm phiền giảng viên và gây kiệt sức vận hành.
