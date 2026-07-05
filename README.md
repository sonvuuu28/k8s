# Kubernetes dành cho Data Engineer (DE) - Học gì và Ứng dụng ra sao?

Là một **Data Engineer (DE)**, bạn không cần phải học Kubernetes (K8s) sâu như một DevOps Engineer (không cần thiết kế mạng CNI phức tạp, cấu hình CI/CD Infra, hay cài đặt Cluster từ đầu). 

Thay vào đó, bạn tập trung vào việc **sử dụng K8s làm nền tảng để chạy, điều phối và tối ưu hóa các ứng dụng Big Data**. Hầu hết các công cụ trong Modern Data Stack hiện nay đều chạy trên K8s.

---

## 1. Ứng dụng thực tế của K8s trong Data Engineering

Dưới đây là các kịch bản thực tế nhất mà một DE sẽ gặp và ứng dụng K8s hàng ngày:

### 1.1. Chạy Distributed Computing (Spark, Flink, Trino on K8s)
* **Vấn đề cũ (Hadoop YARN/EC2):** Trước đây khi chạy Spark, bạn phải dựng cụm Hadoop YARN hoặc các cụm EC2 chạy 24/7 cực kỳ tốn kém, hoặc mất thời gian khởi động máy ảo mới.
* **Giải pháp K8s:** Spark hỗ trợ chạy trực tiếp trên K8s (Spark on Kubernetes). 
  * Khi bạn submit một Spark Job, Spark Driver (chạy trong 1 Pod) sẽ gọi K8s API để tạo nhanh hàng chục **Executor Pods** để tính toán song song.
  * Sau khi tính toán xong và lưu kết quả vào S3/GCS, các Executor Pods này sẽ **tự động bị xóa** để trả lại tài nguyên cho Cluster. Điều này giúp tối ưu hóa chi phí (Cost Optimization) cực kỳ lớn.

### 1.2. Cách mạng hóa Data Orchestrator (Airflow, Dagster, Prefect)
* **Vấn đề cũ (Celery Executor / Local Executor):** Bạn chạy tất cả các task của Airflow trên cùng một máy chủ. Nếu Task A cài thư viện python phiên bản cũ gây xung đột với Task B, hệ thống sẽ lỗi. Hoặc một task nặng ngốn RAM làm sập luôn toàn bộ Airflow.
* **Giải pháp K8s:** Sử dụng **KubernetesPodOperator** trong Airflow.
  * Mỗi Task trong DAG của bạn giờ đây là một **Docker Container độc lập** chạy trong một Pod riêng.
  * Task A chạy Python 3.8 + Pandas 1.2, Task B chạy Python 3.11 + Pandas 2.0. Không lo xung đột dependency.
  * Mỗi Task có thể được giới hạn tài nguyên (Ví dụ: Task cào dữ liệu chỉ cần 0.5 CPU, Task tính toán ML cần 8 CPU + GPU). Khi chạy xong, Pod tự hủy.

### 1.3. Vận hành các Platform Dữ liệu (Kafka, Debezium, ClickHouse, Postgres)
* Thay vì cài đặt thủ công, bạn sử dụng các **K8s Operators** (như Strimzi cho Apache Kafka, CloudNativePG cho PostgreSQL) để tự động hóa hoàn toàn việc cài đặt, sao lưu, và mở rộng quy mô (scaling) các cụm cơ sở dữ liệu và hàng đợi tin nhắn.

---

## 2. Lộ trình học K8s thực chiến cho Data Engineer

Để không bị ngợp giữa "bể" kiến thức K8s, bạn hãy chia lộ trình học làm 3 giai đoạn:

```
┌─────────────────────────────────┐
│ Giai đoạn 1: Khái niệm Cơ Bản   │ -> Đọc log, debug pipeline, viết Dockerfile
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│ Giai đoạn 2: Quản lý Tài Nguyên │ -> Cấu hình CPU/RAM (OOM), Persistent Storage
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│ Giai đoạn 3: Vận hành & Helm     │ -> Deploy Airflow/Spark bằng Helm & Operators
└─────────────────────────────────┘
```

### Giai đoạn 1: Làm chủ khái niệm cơ bản & Debug lỗi cơ bản (Bắt buộc)
* **Cần học:**
  * **Pod:** Đơn vị cơ bản chứa container chạy code python/scala của bạn.
  * **Deployment:** Cách K8s duy trì các service chạy liên tục (như Airflow Webserver).
  * **Service & Ingress:** Cách kết nối từ ngoài internet vào dashboard của Airflow/Spark UI hoặc cách các service gọi nhau.
  * **ConfigMap & Secret:** Cách truyền biến môi trường, mật khẩu database vào code mà không lưu đè (hardcode) trong source code.
* **Kỹ năng thực hành:**
  * Sử dụng thành thạo công cụ dòng lệnh `kubectl`.
  * Xem log của Data pipeline: `kubectl logs -f <pod-name>`
  * Kiểm tra trạng thái Pod xem có bị lỗi không: `kubectl get pods`, `kubectl describe pod <pod-name>`

### Giai đoạn 2: Quản lý Tài nguyên & Lưu trữ dữ liệu (Rất quan trọng)
Vì các tác vụ của DE thường xử lý lượng dữ liệu khổng lồ, việc quản lý tài nguyên là sống còn:
* **Cần học:**
  * **Resource Requests & Limits:** Thiết lập giới hạn tối đa CPU/RAM mà một Spark Executor hoặc Airflow Task được phép dùng. Nếu không thiết lập, một task lỗi có thể ngốn sạch RAM của cả Cluster (gây lỗi Out-Of-Memory - OOM).
  * **Persistent Volumes (PV) & Persistent Volume Claims (PVC):** Container mặc định là tạm thời (stateless). Khi nó tắt đi, dữ liệu lưu trong đó sẽ mất. DE cần hiểu cách gắn ổ đĩa ngoài (như AWS EBS, Google Persistent Disk) vào Pod để lưu trữ dữ liệu bền vững (stateful) cho database/Kafka.

### Giai đoạn 3: Đóng gói và Triển khai các công cụ Data (Helm & Operator)
* **Helm (K8s Package Manager):** Thay vì tự viết hàng trăm dòng cấu hình YAML để dựng Airflow, bạn chỉ cần dùng Helm để cài đặt với 1 lệnh:
  ```bash
  helm install my-airflow apache-airflow/airflow
  ```
* **K8s Operators:** Hiểu cách sử dụng `SparkApplication` (qua Spark-on-k8s Operator) để định nghĩa một job Spark chạy trên K8s thay vì viết các đoạn code shell script `spark-submit` thủ công.

---

## 3. Bản đồ công nghệ K8s mà DE thường gặp

| Mảng công việc | Công cụ gốc | Cách chạy/quản lý trên K8s |
| :--- | :--- | :--- |
| **Orchestration** | Apache Airflow | [Airflow Helm Chart](https://airflow.apache.org/docs/helm-chart/stable/index.html), KubernetesPodOperator |
| **Data Processing** | Apache Spark | [Spark-on-k8s Operator](https://github.com/GoogleCloudPlatform/spark-on-k8s-operator) |
| **Streaming** | Apache Kafka | [Strimzi Operator (Kafka on K8s)](https://strimzi.io/) |
| **Query Engine** | Trino / Presto | [Trino Helm Chart](https://github.com/trinodb/charts) |
| **CI/CD & GitOps** | ArgoCD | Tự động đồng bộ hóa hạ tầng data từ Git repo lên K8s Cluster |
