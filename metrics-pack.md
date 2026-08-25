# METRICS PACK — AI SUPPORT RADAR
**Khóa học:** AI Product Development — Track 1  
**Học viên:** Nguyễn Đình Quốc  
**Mã học viên (MHV):** 2A202601935  
**Ngày thực hiện:** Day 23  

---

## 00 — Dự án, Persona, Core Job

* **Dự án:** **AI Support Radar** — Hệ thống nhận diện tín hiệu học tập yếu/bế tắc sớm và hỗ trợ Giảng viên/Trợ giảng can thiệp trúng đích cho học viên trong các lớp học trực tuyến/hybrid.
* **Persona:** **Giảng viên / Trợ giảng (Course Instructor / Teaching Assistant)** phụ trách các lớp học thực chiến từ 20 đến 50+ học viên cùng lúc.
* **Core Job (ngôn từ người dùng):**  
  > *"Tôi mất quá nhiều thời gian rà soát thủ công bài vở và lịch sử học tập của hàng chục học viên, nhưng vẫn phát hiện quá trễ những ai đang âm thầm gặp bế tắc, khiến tôi không kịp thời can thiệp trước khi học viên nản lòng hoặc rớt môn."*

---

## 01 — Core Action

### 1.1 Phân biệt bốn khái niệm cốt lõi

| Khái niệm | Câu hỏi định hướng | Định nghĩa cho dự án AI Support Radar |
| :--- | :--- | :--- |
| **Core Job** | User đang cố hoàn thành việc gì? | Phát hiện kịp thời học viên đang bế tắc và can thiệp hỗ trợ trúng đích trước khi hậu quả xảy ra. |
| **Core Action** | User làm gì trong sản phẩm để tiến tới giá trị? | Giảng viên duyệt hồ sơ bằng chứng (Evidence) của học viên được cảnh báo và **xác nhận thực hiện một hành động can thiệp cụ thể** (gửi hướng dẫn bổ trợ, phân công 1:1 TA, điều chỉnh lộ trình). |
| **Core Value** | User nhận được lợi ích gì? | Tiết kiệm 90% thời gian rà soát dữ liệu thủ công; can thiệp sớm 100% học viên có nguy cơ rớt bài, nâng cao tỷ lệ hoàn thành khóa học. |
| **Core Value Event** | Sự kiện nào chứng minh value đã xảy ra? | `intervention_executed` (Giảng viên bấm xác nhận gửi hành động can thiệp thành công). |

---

### 1.2 Core Action Card

| Thành phần | Câu trả lời chi tiết |
| :--- | :--- |
| **Target user** | Giảng viên chính (Lead Instructor) hoặc Trợ giảng phụ trách lớp (Teaching Assistant). |
| **Core job** | Cứu vớt kịp thời các học viên có nguy cơ bỏ cuộc bằng cách can thiệp đúng lúc, đúng chỗ bế tắc. |
| **Core action** | **Xác nhận thực hiện phương án can thiệp học tập (Execute Intervention)** sau khi thẩm định bằng chứng do AI tổng hợp. |
| **Object** | Thẻ cảnh báo học viên nguy cơ (`At-Risk Student Alert Ticket`) kèm Bằng chứng tín hiệu (`Evidence Pack`). |
| **Preconditions** | 1. Hệ thống đã quét và phát hiện ít nhất 1 học viên có tín hiệu bất thường sau buổi học/deadline.<br>2. Giảng viên đã mở thẻ cảnh báo và xem xét bằng chứng/gợi ý can thiệp. |
| **Completion rule** | Giảng viên chọn hoặc tinh chỉnh phương án can thiệp và bấm nút **"Xác nhận can thiệp" (Send Intervention)**; hệ thống lưu trạng thái thành công. |
| **Core value** | Chuyển đổi từ "phát hiện thụ động khi học viên rớt bài" sang "chủ động giải cứu ngay trong 24-48h sau phát sinh bế tắc". |
| **Evidence of value** | Thẻ cảnh báo chuyển sang trạng thái `In-Progress / Resolved`; học viên nhận được thông điệp hỗ trợ và có hoạt động học tập tiếp diễn. |
| **Candidate event** | `intervention_executed` |

---

### 1.3 Tự kiểm 5 tiêu chí Core Action

1. **Gần core value (Đạt 5/5):** Hành vi can thiệp xảy ra là bước quyết định đưa giá trị hỗ trợ tới học viên. Nếu chỉ xem radar mà không bấm can thiệp thì học viên vẫn không được giải cứu.
2. **Có thể lặp lại (Đạt 5/5):** Xuất hiện định kỳ sau mỗi buổi học mới hoặc sau mỗi đợt nộp bài lab khi có nhóm học viên mới gặp bế tắc.
3. **Có thể quan sát (Đạt 5/5):** Hệ thống ghi nhận chính xác thời điểm nút "Xác nhận can thiệp" được click và payload được gửi đi thành công.
4. **Có ý nghĩa (Đạt 5/5):** Số lượng can thiệp đúng người tăng lên đồng nghĩa với việc ít học viên bị bỏ rơi hơn, chất lượng vận hành lớp học tốt hơn.
5. **Có thể tác động (Đạt 5/5):** Product team có thể cải thiện độ chính xác của AI Synthesis, rút ngắn thời gian đọc Evidence, hoặc cung cấp mẫu can thiệp 1-click để tăng tỷ lệ thực hiện hành vi.

> **Kết luận:** Core Action `intervention_executed` đạt 5/5 tiêu chí, đứng vững trước các phản biện về UI click thuần túy.

---

## 02 — Nature & Cadence

### 2.1 Action Nature Card

| Thành phần | Câu hỏi phân tích | Trả lời cho AI Support Radar |
| :--- | :--- | :--- |
| **Actor** | Ai thực hiện hành vi? | Giảng viên / Trợ giảng (User cấp độ quản lý lớp). |
| **Intent** | Hành vi bắt đầu từ nhu cầu gì? | Nhu cầu chuẩn bị và rà soát tiến độ học viên trước/sau mỗi buổi học hoặc sau hạn nộp bài tập. |
| **Trigger** | Kích hoạt bởi yếu tố nào? | **Natural Trigger:** Buổi học kết thúc (Session ended) hoặc Hạn nộp bài tập trôi qua (Assignment deadline passed) sinh ra dữ liệu phân tích mới. |
| **Effort** | Mất bao nhiêu thời gian & suy nghĩ? | **Thấp - Trung bình (2-3 phút/học viên):** AI đã gom sẵn Evidence và dự thảo sẵn giải pháp can thiệp; Giảng viên chỉ cần đọc lướt, phê duyệt hoặc sửa nhẹ. |
| **Value timing** | Value xuất hiện khi nào? | **Tức thì (Immediate):** Giảng viên giải tỏa căng thẳng vì không bỏ sót học viên.<br>**Trễ 24-48h (Delayed):** Học viên phản hồi và vượt qua khó khăn. |
| **State** | Dữ liệu/trạng thái nào được giữ lại? | Trạng thái `intervention_logged`, mốc thời gian can thiệp, phân loại lý do bế tắc, và lịch sử theo dõi tiến độ của học viên đó. |
| **Dependency** | Phụ thuộc vào yếu tố nào? | Phụ thuộc vào việc học viên có tương tác với hệ thống học tập để sinh ra log tín hiệu. |
| **Repeat condition** | Điều kiện nào khiến action lặp lại? | Buổi học tiếp theo diễn ra (buổi 2, buổi 3...) hoặc deadline của bài thực hành tiếp theo đến hạn. |

---

### 2.2 Kết luận Cadence

* **Dạng hành vi:** **Theo chu kỳ / Workflow học phần (Session/Cohort-based Workflow)**.
* **Câu kết luận chuẩn template:**
  > *"Đối với **Giảng viên và Trợ giảng phụ trách lớp học**, core action **thực hiện can thiệp học viên có nguy cơ bế tắc (intervention_executed)** thường xuất hiện **2 đến 3 lần mỗi tuần (ngay sau mỗi buổi học hoặc mốc nộp bài lab)** vì **tiến độ học tập và dữ liệu tương tác của lớp học được cập nhật theo từng buổi học cố định**. Do đó, nhịp đo phù hợp là **Session / Weekly Cadence (Nhịp đo theo tuần / theo buổi học)** ở cấp **Active Instructor / Active Cohort**."*

* **Ghi chú Nature vs Nurture:** Không ép Giảng viên phải vào app hàng ngày (Daily) nếu lịch học của lớp chỉ diễn ra vào Thứ Ba và Thứ Năm. Đo theo Daily DAU sẽ tạo ra tín hiệu nhiễu sai bản chất.

---

## 03 — Metric System

### 3.1 Activation Metric
* **Start Event:** `classroom_connected` (Giảng viên kết nối thành công lớp học vào hệ thống AI Support Radar).
* **Activation Event:** `intervention_executed` (Thực hiện thành công **hành động can thiệp đầu tiên** cho ít nhất 1 học viên có cảnh báo rủi ro).
* **Time Window:** Trong vòng **7 ngày** (hoặc ngay sau buổi học đầu tiên của lớp).
* **Công thức tỷ lệ kích hoạt:**
  $$\text{Activation Rate} = \frac{\text{Số Giảng viên có } \ge 1 \text{ intervention\_executed trong 7 ngày}}{\text{Tổng số Giảng viên kết nối lớp mới (cohort W0)}} \times 100\%$$

---

### 3.2 Engagement Metric (Đo lường độ sâu và tần suất)
1. **Breadth / Coverage (Độ phủ rủi ro):**  
   $$\text{At-Risk Resolution Rate} = \frac{\text{Số cảnh báo học viên đã được can thiệp}}{\text{Tổng số cảnh báo rủi ro hệ thống phát hiện}} \text{ (Mục tiêu: } \ge 80\% \text{ mỗi tuần)}$$
2. **Frequency (Tần suất theo nhịp tự nhiên):**  
   $$\text{Interventions per Active Session} = \text{Số lượt can thiệp trung bình được Giảng viên thực hiện sau mỗi buổi học}$$

---

### 3.3 North Star Metric (NSM)
* **Tên Metric:** **Weekly Resolved At-Risk Students (WRAS)**
* **Định nghĩa:** *Số lượng học viên có nguy cơ bế tắc được Giảng viên can thiệp thành công và ghi nhận có tương tác học tập tích cực trở lại trong tuần.*
* **Cấu trúc 3 thành phần chuẩn:**
  * **Unit of Value:** Học viên có nguy cơ bế tắc được giải cứu (`At-Risk Student Supported`).
  * **Quality Threshold:** Can thiệp trúng đích (Học viên hoàn thành bài tập bù hoặc có hành động học tập tiếp theo trong 48h; không bị Instructor đánh dấu là "Cảnh báo sai").
  * **Frequency:** Tính theo từng tuần học (`Weekly`).

$$\text{NSM} = \sum \text{Students with } (\text{intervention\_executed} \land \text{student\_active\_in\_48h}) \text{ per Week}$$

---

### 3.4 Leading Indicators (Tối đa 3 chỉ số dự báo)
1. **Evidence Review Rate within 24h:** Tỷ lệ cảnh báo rủi ro được Giảng viên mở xem chi tiết bằng chứng trong 24 giờ đầu sau buổi học.  
   *(Lý do dự báo: Giảng viên xem bằng chứng càng nhanh thì xác suất ra quyết định can thiệp kịp thời càng cao).*
2. **AI Recommendation Acceptance Rate:** Tỷ lệ phương án gợi ý can thiệp của AI được Giảng viên chấp thuận hoặc chỉ tinh chỉnh nhẹ (< 20% ký tự).  
   *(Lý do dự báo: Độ tin cậy và tiện lợi của AI cao giúp giảm ma sát ra quyết định, thúc đẩy Giảng viên hành động đều đặn).*
3. **Time-to-First-Intervention:** Thời gian trung bình từ khi hệ thống phát hiện cảnh báo đến khi Giảng viên gửi can thiệp.  
   *(Lý do dự báo: Thời gian càng ngắn chứng minh quy trình can thiệp mượt mà và tạo ra hiệu quả cứu vớt cao nhất).*

---

### 3.5 Counter-Metrics (Chỉ số kiểm soát chống gian lận/tác dụng phụ)
1. **Instructor Dismissal Rate (Tỷ lệ bỏ qua cảnh báo):**  
   Tỷ lệ cảnh báo bị Giảng viên bấm *"Bỏ qua / Đánh dấu AI nhận định sai"*.  
   *Ý nghĩa:* Ngăn chặn AI sinh cảnh báo rác (False Positives) để tăng số lượng can thiệp ảo làm phiền Giảng viên.
2. **Intervention Burden Time (Thời gian xử lý trung bình mỗi ca):**  
   Thời gian Giảng viên phải tiêu tốn để xử lý một ca không được vượt quá **4 phút**.  
   *Ý nghĩa:* Đảm bảo tính năng AI thực sự giải phóng sức lao động; nếu can thiệp nhiều nhưng Giảng viên kiệt sức (fatigue) thì họ sẽ rời bỏ sản phẩm.

---

## 04 — Retention Definition (Đủ 6 thành phần)

| Thành phần | Định nghĩa chi tiết |
| :--- | :--- |
| **1. Unit** | **Active Instructor Account** (Tài khoản Giảng viên / Trợ giảng có lớp đang mở). |
| **2. Cohort Entry Event** | `first_intervention_executed` (Thực hiện can thiệp đầu tiên thành công trong tuần W0). |
| **3. Return Event** | Thực hiện ít nhất một hành động can thiệp có giá trị: `intervention_executed` trong tuần đánh giá. |
| **4. Window** | **Weekly Bracket** (Tuần $W_1, W_2, W_3, \dots, W_8$ tương ứng với độ dài khóa học 8 tuần). |
| **5. Threshold** | $\ge 1$ lần `intervention_executed` thành công trong mỗi tuần lớp học có lịch học. |
| **6. Segment** | Giảng viên đang trực tiếp phụ trách ít nhất 1 lớp học đang diễn ra (Active Cohort). *(Loại trừ giảng viên đang trong giai đoạn nghỉ giữa hai khóa).* |

---

## 05 — Product Loop

### 5.1 Loại Loop chính
* **Workflow & Progress Loop (Vòng lặp quy trình công việc kết hợp tiến trình tích lũy)**

---

### 5.2 Sơ đồ Loop 2 chu kỳ

```mermaid
flowchart TD
    subgraph Chu Kỳ 1 (Buổi học N)
        T1["1. Natural Trigger: Buổi học N kết thúc, học viên gặp bế tắc khi làm lab"] --> CA1["2. Core Action: Giảng viên duyệt Evidence & bấm 'Xác nhận can thiệp'"]
        CA1 --> IV1["3. Immediate Value: Giải tỏa lo lắng bỏ sót học viên, can thiệp xong trong 3 phút"]
        IV1 --> SS1["4. Saved State / Investment: Lưu Intervention Log, gắn tag theo dõi hồ sơ học viên"]
    end

    subgraph Chu Kỳ 2 (Buổi học N+1)
        SS1 --> T2["5. Next Natural Trigger: Buổi học N+1 diễn ra, dữ liệu mới đối chiếu với Log cũ"]
        T2 --> CA2["6. Next Core Action: Xem kết quả hồi phục của học viên cũ & can thiệp ca mới"]
        CA2 --> RV2["7. Repeat Value: Lớp học giữ vững sĩ số, tích lũy kho tri thức 'Mẫu can thiệp hiệu quả'"]
    end

    style CA1 fill:#10b981,stroke:#047857,stroke-width:2px,color:#fff
    style CA2 fill:#10b981,stroke:#047857,stroke-width:2px,color:#fff
    style IV1 fill:#3b82f6,stroke:#1d4ed8,stroke-width:2px,color:#fff
    style RV2 fill:#3b82f6,stroke:#1d4ed8,stroke-width:2px,color:#fff
```

* **Reason to return không cần Notification:** Giảng viên chủ động quay lại vì **Saved State** (hồ sơ theo dõi tiến bộ của học viên cũ đã được lưu lại từ buổi trước) sẽ hiển thị ngay khi bắt đầu buổi học mới để Giảng viên biết học viên mình hỗ trợ đã vượt qua bế tắc hay chưa.

---

### 5.3 Metric Hypothesis (Giả thuyết định lượng)
> *"Nếu **Workflow & Progress Loop** này hoạt động đúng thiết kế, chỉ số **Weekly Resolved At-Risk Students (NSM)** sẽ tăng **30%** và **W4 Cohort Retention của Giảng viên** sẽ đạt mức **$\ge 75\%$** trong vòng **6 tuần thử nghiệm**, vì Giảng viên nhìn thấy rõ kết quả học viên tiến bộ sau can thiệp ở buổi học kế tiếp mà không tốn nhiều công sức chuẩn bị."*

---

## 06 — Tracking Nhanh (Core Events & Acceptance Criteria)

### 6.1 Bảng danh mục Core Events (5 Events chuẩn `object_action`)

| STT | Tên Event | Ý nghĩa (Hành vi/Value đại diện) | Thời điểm ghi nhận chính xác | Metric sử dụng |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `radar_alert_generated` | Hệ thống AI quét và phát hiện một học viên có nguy cơ bế tắc sau buổi học. | Ngay khi pipeline phân tích tín hiệu xử lý xong và ghi bản ghi vào cơ sở dữ liệu. | Total At-Risk Alerts, At-Risk Resolution Rate |
| 2 | `evidence_card_viewed` | Giảng viên mở và đọc thẻ chi tiết bằng chứng/nguyên nhân bế tắc của học viên. | Khi modal/trang chi tiết Evidence hiển thị trên màn hình Giảng viên $\ge 2$ giây. | Evidence Review Rate within 24h (Leading) |
| 3 | `intervention_executed` | **(Core Action Event)** Giảng viên bấm xác nhận gửi hành động can thiệp tới học viên. | Khi API gửi can thiệp trả về mã `HTTP 200 OK` và lưu thành công vào cơ sở dữ liệu. | Activation Rate, NSM, Retention, Coverage Rate |
| 4 | `alert_dismissed` | Giảng viên chủ động bấm bỏ qua cảnh báo vì nhận định không cần can thiệp. | Khi Giảng viên chọn lý do bỏ qua và bấm nút "Dismiss Alert" thành công. | Instructor Dismissal Rate (Counter-metric) |
| 5 | `student_outcome_recovered` | Học viên được can thiệp hoàn thành bài lab bù hoặc tham gia tích cực buổi tiếp theo. | Khi hệ thống ghi nhận tương tác học tập hợp lệ đầu tiên của học viên trong vòng 48h sau can thiệp. | Weekly Resolved At-Risk Students (NSM Quality threshold) |

---

### 6.2 Tiêu chí nghiệm thu Tracking (Acceptance Criteria)

1. **Tiêu chí 1 (Xác nhận hoàn tất thực tế — Không bắn event sớm):**  
   *Event `intervention_executed` CHỈ ĐƯỢC PHÉP BẮN RA khi Giảng viên đã nhấn nút "Xác nhận can thiệp" cuối cùng và hệ thống nhận phản hồi thành công (HTTP 200/Success). Mọi thao tác mở form soạn thảo, sửa nội dung nháp, hoặc nhấn nút nhưng gặp sự cố mạng/lỗi server (HTTP 4xx, 5xx) TUYỆT ĐỐI KHÔNG được phát sinh event này.*

2. **Tiêu chí 2 (Chống trùng lặp do reload / retry — Idempotency):**  
   *Với mỗi bộ khóa `{instructor_id, student_id, alert_id, session_id}`, hệ thống chỉ ghi nhận duy nhất 01 event `intervention_executed`. Thao tác tải lại trang (F5), double click nút submit, hoặc retry request do mạng chập chờn phải được chặn qua cơ chế `idempotency_key` và không được phép tăng thêm lượt đếm event.*

---

## 07 — Revision & Reflection (Tự soi lỗi & Điều chỉnh)

### 7.1 Checklist tự kiểm định

| Câu hỏi kiểm tra | Đánh giá | Ghi chú giải trình |
| :--- | :---: | :--- |
| Core action không phải thao tác giao diện hay output hệ thống? | **ĐẠT** | Là hành vi `intervention_executed` (chốt quyết định hỗ trợ), không phải chỉ là "xem radar" hay "AI tạo cảnh báo". |
| Activation không phải "xem hướng dẫn" hay "đăng nhập"? | **ĐẠT** | Bắt buộc phải hoàn thành 1 ca can thiệp thực tế đầu tiên. |
| Frequency không cao hơn nhu cầu thật? | **ĐẠT** | Nhịp đo là Session/Weekly (2-3 lần/tuần theo lịch học), không ép Daily DAU. |
| Loop có reason to return ngoài notification? | **ĐẠT** | Quay lại vì muốn xem tiến trình học viên cũ từ buổi trước để tiếp tục dạy buổi mới. |
| Retention không dùng chung một window cho mọi cadence? | **ĐẠT** | Sử dụng Weekly Cohort Bracket chuẩn theo nhịp tuần học. |
| Mọi event đều map về một metric và ngược lại? | **ĐẠT** | 5/5 events đều map chính xác vào NSM, Activation, Leading và Counter metrics. |

### 7.2 Ghi chú điều chỉnh quan trọng (Revision Rationale)
* **Thay đổi ban đầu:** Ban đầu cân nhắc chọn Core Action là *"Giảng viên xem báo cáo Radar"* (`radar_report_viewed`).
* **Lý do điều chỉnh:** Nếu Giảng viên chỉ xem báo cáo rồi tắt đi mà không thực hiện hành động hỗ trợ nào, học viên bế tắc vẫn không nhận được sự giúp đỡ nào từ sản phẩm $\rightarrow$ Core value không xảy ra. Do đó đã chuyển sang **`intervention_executed`** để đảm bảo gắn liền với việc chuyển hóa giá trị thực cho người học.
