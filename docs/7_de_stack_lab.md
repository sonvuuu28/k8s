# Thực hành DE Stack trên K8s: PostgreSQL + dbt (Tách file dự án chuyên nghiệp)

Trong thực tế, việc nhồi nhét toàn bộ file cấu hình dbt (`profiles.yml`, `dbt_project.yml`) và code SQL vào trong một chuỗi lệnh shell dài dòng của file K8s YAML rất khó đọc và bảo trì.

Chúng ta sẽ làm theo cách chuẩn mực của K8s: **Tách các file dbt ra riêng biệt**, nạp chúng vào K8s dưới dạng **ConfigMaps**, sau đó **Mount (gắn)** các ConfigMap này vào container chạy dbt như các ổ đĩa ảo.

Mô hình cấu trúc thư mục làm việc trên máy Windows:
```text
d:\2026\K8s\manifests\
  ├── postgres/
  │     └── postgres.yaml
  └── dbt/
        ├── dbt.yaml         <-- File Job K8s rút gọn
        ├── dbt_project.yml  <-- File cấu hình dbt
        ├── profiles.yml     <-- File kết nối database
        └── models/
              └── my_first_model.sql  <-- Code SQL transform
```

---

## Bước 1: Tạo các file cấu hình dbt riêng biệt

Chúng ta sẽ tạo các file cấu hình dbt riêng tại thư mục `manifests/dbt/` trên Windows (các file này đã được tự động tạo sẵn cho bạn):
1. [profiles.yml](file:///d:/2026/K8s/manifests/dbt/profiles.yml): Cấu hình kết nối tới Postgres qua Host-domain `postgres-service`.
2. [dbt_project.yml](file:///d:/2026/K8s/manifests/dbt/dbt_project.yml): Cấu hình chung của dự án dbt.
3. [my_first_model.sql](file:///d:/2026/K8s/manifests/dbt/models/my_first_model.sql): File SQL mẫu chứa lệnh SELECT dữ liệu.

---

## Bước 2: Viết file cấu hình Job K8s rút gọn (`manifests/dbt/dbt.yaml`)

Lúc này, file K8s Job [dbt.yaml](file:///d:/2026/K8s/manifests/dbt/dbt.yaml) của chúng ta sẽ cực kỳ ngắn gọn và sạch sẽ:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: dbt-transform-job
spec:
  template:
    spec:
      containers:
      - name: dbt
        image: ghcr.io/dbt-labs/dbt-postgres:1.7.3
        workingDir: /usr/app
        command:
        - sh
        - -c
        - "dbt debug && dbt run" # Câu lệnh chạy cực kỳ ngắn gọn!
        env:
        - name: DBT_PROFILES_DIR
          value: /usr/app
        volumeMounts:
        # Gắn file profiles.yml và dbt_project.yml vào thư mục app
        - name: dbt-config-volume
          mountPath: /usr/app
        # Gắn các file SQL vào thư mục app/models
        - name: dbt-models-volume
          mountPath: /usr/app/models
      restartPolicy: Never
      volumes:
      # Lấy dữ liệu từ ConfigMap dbt-project-config
      - name: dbt-config-volume
        configMap:
          name: dbt-project-config
      # Lấy dữ liệu từ ConfigMap dbt-models-config
      - name: dbt-models-volume
        configMap:
          name: dbt-models-config
  backoffLimit: 2
```

---

## Bước 3: Đẩy code lên máy Master và khởi động

### 1. Copy thư mục manifests sang máy ảo Master
Mở PowerShell trên Windows và chạy lệnh:
```powershell
scp -P 2222 -r "D:\2026\K8s\manifests" master@127.0.0.1:/home/master/
```

### 2. Tạo ConfigMaps từ các file riêng biệt (Chạy trên máy Master)
SSH vào máy **Master**, di chuyển tới thư mục dbt và chạy các lệnh sau:
```bash
cd ~/manifests/dbt

# Tạo ConfigMap cho 2 file cấu hình chính
kubectl create configmap dbt-project-config --from-file=profiles.yml --from-file=dbt_project.yml

# Tạo ConfigMap cho thư mục models chứa code SQL
kubectl create configmap dbt-models-config --from-file=models/my_first_model.sql
```

### 3. Khởi chạy Job dbt
```bash
kubectl apply -f dbt.yaml
```

---

## Bước 4: Kiểm tra kết quả

Xem log của dbt sau khi chạy xong:
```bash
kubectl logs -l job-name=dbt-transform-job
```
Bạn sẽ thấy dbt kiểm tra kết nối (debug OK) và chạy biên dịch SQL thành công rực rỡ, hệt như cách vận hành chuyên nghiệp tại doanh nghiệp!
