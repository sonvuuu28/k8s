# Bảng tra cứu nhanh câu lệnh Kubernetes & Linux (Cheat Sheet)

Bảng tổng hợp các câu lệnh thực chiến nhất giúp Data Engineer quản lý, giám sát và khắc phục sự cố trên cụm K8s.

---

### 1. Quản lý Hạ tầng & Mạng (Nodes & Network)

| Lệnh | Ý nghĩa / Công dụng |
| :--- | :--- |
| `kubectl get nodes` | Xem danh sách các Node trong cụm |
| `kubectl get nodes -o wide` | Xem danh sách Node kèm IP Host-only, OS, kernel... |
| `kubectl cluster-info` | Xem thông tin chung của cụm (IP API Server) |
| `kubectl api-resources` | Tra cứu danh sách tài nguyên và apiVersion tương ứng của chúng |
| `hostname -I` | *(Linux)* Xem nhanh tất cả các địa chỉ IP của máy ảo |
| `ip a` | *(Linux)* Xem chi tiết cấu hình các card mạng |
| `sudo ss -tulpn` | *(Linux)* Kiểm tra các cổng (Port) đang lắng nghe trên máy |


---

### 2. Quản lý Ứng dụng K8s (Pods, Deployments, Services)

| Lệnh | Ý nghĩa / Công dụng |
| :--- | :--- |
| `kubectl get pods` | Xem các Pods đang chạy ở namespace mặc định |
| `kubectl get pods -o wide` | Xem các Pods kèm IP nội bộ và Node đang chạy |
| `kubectl get pods -A` | Xem tất cả các Pods trong toàn bộ các namespace |
| `kubectl get deployments` | Xem danh sách các Deployment |
| `kubectl get svc` | Xem danh sách các Service và cổng NodePort được mở |

---

### 3. Debug & Kiểm tra log (Cực kỳ quan trọng)

| Lệnh | Ý nghĩa / Công dụng |
| :--- | :--- |
| `kubectl describe pod <tên_pod>` | Xem chi tiết cấu hình và lịch sử sự kiện của Pod (để tìm lỗi khởi tạo) |
| `kubectl logs <tên_pod>` | Xem log của một ứng dụng (Spark, Airflow...) |
| `kubectl logs -f <tên_pod>` | Xem log thời gian thực (real-time stream log - giống `tail -f`) |
| `kubectl exec -it <tên_pod> -- bash` | Chui vào terminal bên trong Container (dùng `sh` nếu không có `bash`) |

---

### 4. Triển khai & Quản lý bằng file cấu hình (YAML & Imperative)

| Lệnh | Ý nghĩa / Công dụng |
| :--- | :--- |
| `kubectl apply -f <tên_file>.yaml` | Áp dụng (deploy/update) cấu hình từ file YAML |
| `kubectl create deployment <tên_app> --image=<image> --replicas=<số>` | Tạo nhanh Deployment chạy số lượng bản sao mong muốn |
| `kubectl expose deployment <tên_app> --port=<cổng> --type=NodePort` | Mở cổng NodePort để Windows truy cập vào ứng dụng |
| `kubectl delete service <tên_service>` | Xóa một Service |
| `kubectl delete deployment <tên_deployment>` | Xóa một Deployment (tự động xóa sạch các Pod con đi kèm) |

---

### 5. Hệ thống & Dịch vụ (System & Service Debugging)

| Lệnh | Ý nghĩa / Công dụng |
| :--- | :--- |
| `scp -P 2222 -r "D:\2026\K8s\manifests" master@127.0.0.1:/home/master/` | *(Windows)* Copy thư mục/file từ máy Windows vào máy ảo Master |
| `free -h` | *(Linux)* Kiểm tra RAM và trạng thái Swap (đảm bảo Swap = 0B) |
| `df -h` | *(Linux)* Xem dung lượng ổ cứng còn trống |
| `htop` | *(Linux)* Xem tài nguyên CPU/RAM realtime (gõ `top` nếu máy chưa cài) |
| `sudo ufw status` \| `sudo ufw disable` | *(Linux)* Xem trạng thái tường lửa / Tắt tường lửa Ubuntu |
| `sudo journalctl -u kubelet -f` | *(Linux)* Xem log lỗi chạy ngầm của dịch vụ Kubelet (khi node NotReady) |
| `sudo systemctl restart <dịch_vụ>` | *(Linux)* Khởi động lại dịch vụ (`kubelet` hoặc `containerd`) |
| `sudo crictl images` | *(Linux)* Xem danh sách các Image đã tải về máy Node |
| `sudo crictl rmi <tên_hoặc_id_image>` | *(Linux)* Xóa một Image cụ thể trên máy Node |
| `sudo crictl rmi --prune` | *(Linux)* Dọn sạch các Image không sử dụng để giải phóng ổ đĩa |