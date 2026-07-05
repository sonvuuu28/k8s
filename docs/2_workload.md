### 1. Deployment (Stateless - Chạy liên tục, không lưu data)

* **Bản chất:** Dành cho các ứng dụng mà các container giống hệt nhau và có thể thay thế nhau bất cứ lúc nào.
* **Đặc điểm:** Nếu container sập, K8s xóa luôn và bật cái mới tinh từ Image gốc. Không giữ lại gì của container cũ.
* **Ví dụ:** Web Frontend, API (FastAPI, Node.js), Microservices.

### 2. StatefulSet (Stateful - Chạy liên tục, CÓ lưu data)

* **Bản chất:** Dành cho các ứng dụng nặng về dữ liệu, yêu cầu mỗi container phải có danh tính và ổ đĩa riêng.
* **Đặc điểm:** Các container được đánh số thứ tự cố định (`app-0`, `app-1`). Nếu container sập, K8s bật cái mới nhưng **gắn đúng ổ đĩa cũ** vào để không mất dữ liệu.
* **Ví dụ:** Database (PostgreSQL, ClickHouse), Message Broker (Kafka).

### 3. Job (Chạy một lần rồi tắt)

* **Bản chất:** Dành cho các tác vụ tính toán hoặc xử lý một công việc cụ thể từ A đến Z.
* **Đặc điểm:** Container bật lên $\rightarrow$ xử lý xong việc $\rightarrow$ tự động tắt đi để giải phóng CPU/RAM. K8s **xóa compute nhưng giữ lại xác Pod để bạn vào xem Log**.
* **Ví dụ:** Script chạy cào data, script biến đổi dữ liệu ETL, script backup database.

### 4. CronJob (Lập lịch chạy định kỳ)

* **Bản chất:** Y hệt như `Job` nhưng được cài đặt dòng thời gian để tự động lặp lại.
* **Đặc điểm:** Dựa vào cấu hình thời gian (giống crontab của Linux) để tự động đẻ ra các `Job` vào đúng giờ.
* **Ví dụ:** Cứ 12h đêm tự bật script tổng hợp báo cáo ngày, hoặc cứ mỗi tiếng tự check và dọn rác hệ thống.

---

> **Mẹo nhớ nhanh:** > * Cần app chạy 24/7? $\rightarrow$ Chọn **Deployment** (không data) hoặc **StatefulSet** (có data).
> * Cần làm xong rồi nghỉ? $\rightarrow$ Chọn **Job** (chạy ngay) hoặc **CronJob** (hẹn giờ chạy).
> 
>