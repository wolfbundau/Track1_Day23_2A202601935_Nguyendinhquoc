# AI SUPPORT LOG — DAY 23 LAB
**Học viên:** Nguyễn Đình Quốc  
**Mã học viên (MHV):** 2A202601935  
**Dự án:** AI Support Radar  

---

### 1. AI đã giúp tôi ở đâu?
* Gợi ý cấu trúc chuẩn hóa danh mục các sự kiện tracking theo định dạng `object_action` (ví dụ: `radar_alert_generated`, `evidence_card_viewed`, `intervention_executed`, `alert_dismissed`).
* Hỗ trợ brainstorm các góc nhìn về Counter-metric (đặc biệt là nguy cơ *False Positive / Instructor Fatigue* khi AI đưa ra quá nhiều cảnh báo không cần thiết).
* Hỗ trợ rà soát các điều kiện nghiệm thu kỹ thuật (Acceptance Criteria) liên quan đến cơ chế chống trùng lặp dữ liệu (Idempotency Key) khi Giảng viên tải lại trang hoặc mạng chậm.

---

### 2. AI sai, hời hợt hoặc đề xuất metric sai nature ở đâu?
* **Đề xuất sai nhịp tự nhiên (Nature):** Ban đầu AI gợi ý đo lường **DAU (Daily Active Users)** và theo dõi **D1 / D7 Retention theo ngày**. Đây là đề xuất sai nghiêm trọng về mặt bản chất vì lớp học chỉ diễn ra 2–3 buổi/tuần; Giảng viên không có lý do tự nhiên để đăng nhập vào những ngày không có lịch dạy hoặc không có deadline bài tập.
* **Đề xuất Core Action hời hợt:** AI từng gợi ý chọn Core Action là `"Giảng viên mở xem radar"` hoặc `"Số câu hỏi AI gợi ý được tạo ra"`. Đây là các output/giao diện hệ thống thuần túy, không chứng minh được giá trị thực tế đã được chuyển giao cho học viên.
* **Đề xuất NSM chung chung:** AI đưa ra North Star Metric dạng tổng lượt click hoặc lượt xem dashboard mà thiếu đi `Quality Threshold` (không kiểm chứng được học viên được can thiệp có thực sự tiến bộ hay không).

---

### 3. Tôi đã tự sửa hoặc quyết định lại điều gì?
* **Chốt lại Core Action thực chất:** Quyết định chọn hành vi **`intervention_executed`** (Xác nhận gửi hành động can thiệp) làm Core Action duy nhất, vì chỉ khi hành vi này diễn ra thì giá trị cứu vớt học viên mới bắt đầu được kích hoạt.
* **Chuẩn hóa Cadence theo Session/Weekly:** Bác bỏ chỉ số Daily, thiết lập nhịp đo theo **Session / Weekly Cadence** dựa trên chu kỳ buổi học thực tế của các lớp học.
* **Bổ sung Quality Threshold vào North Star Metric:** Xây dựng metric **Weekly Resolved At-Risk Students (WRAS)** với điều kiện chặt chẽ: học viên phải có tương tác học tập tích cực trở lại trong vòng 48h sau can thiệp và không bị Giảng viên đánh dấu là cảnh báo sai.
* **Thiết lập Reason to Return nội tại:** Xây dựng Product Loop dựa trên việc lưu trữ trạng thái tiến độ (`Saved State`) của học viên từ buổi học trước, tạo động lực tự nhiên để Giảng viên quay lại vào buổi học tiếp theo mà không cần spam notification.
