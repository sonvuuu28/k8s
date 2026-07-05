Chúc mừng bạn! Mạng nội bộ K8s đã thông suốt hoàn toàn. Đây là một cột mốc rất lớn trong việc làm chủ hạ tầng mạng ảo K8s.

Dưới đây là tóm tắt ngắn gọn và mạch lạc về **Chuỗi sự cố mạng** chúng ta vừa gặp và cách xử lý để bạn lưu lại làm kinh nghiệm xương máu:

---

### TÓM TẮT SỰ CỐ MẠNG K8S TRÊN VIRTUALBOX & CÁCH XỬ LÝ

Chúng ta đã gặp **2 sự cố mạng liên hoàn** do đặc thù môi trường máy ảo VirtualBox có 2 card mạng (NAT và Host-only):

#### 🚨 Sự cố 1: Lỗi trùng IP nội bộ (`10.0.2.15`) của các Node
* **Hiện tượng:** Lệnh `kubectl port-forward` báo lỗi `pod does not exist` dù Pod đang chạy tốt. Kiểm tra `kubectl get nodes -o wide` thấy cả Master và Worker đều đăng ký chung một IP là `10.0.2.15`. Xảy ra hiện tượng master gửi gói tin worker mà nó thấy ip trùng nhau, nó gửi lại về master luôn.
* **Nguyên nhân:** VirtualBox mặc định cấp IP `10.0.2.15` cho tất cả card NAT của các máy ảo. Kubelet khi chạy lên tự động lấy IP này làm IP đại diện Node. Vì trùng IP, máy Master không thể tìm thấy đường đi tới Kubelet của máy Worker.
* **Cách xử lý:** Ép Kubelet đăng ký bằng IP Host-only (`192.168.56.101` trên Master, `102` trên Worker) bằng cách cấu hình tham số `--node-ip` trong file `/etc/default/kubelet` trên cả 2 máy ảo và restart lại dịch vụ kubelet.

#### 🚨 Sự cố 2: Lỗi đứt gãy đường hầm mạng CNI Flannel
* **Hiện tượng:** Sau khi sửa xong Sự cố 1 (IP Node đã đúng), từ máy Master kết nối trực tiếp sang IP của Pod Postgres ở máy Worker (`nc -zv 10.244.1.8 5432`) vẫn bị treo.
* **Nguyên nhân:** Mặc dù Kubelet đã cập nhật IP mới, nhưng hệ thống mạng **Flannel** vẫn bám vào card NAT (`enp0s3` với IP `10.0.2.15` cũ) để thiết lập đường hầm truyền gói tin (VXLAN Tunnel). Gói tin gửi chéo giữa 2 máy ảo bị rơi mất.
* **Cách xử lý:** Patch cấu hình DaemonSet của Flannel (`kube-flannel-ds`), thêm cờ `--iface=enp0s8` để ép Flannel phải truyền dữ liệu qua card mạng Host-only `enp0s8`, nơi 2 máy ảo thông nhau hoàn toàn.

---

### 🎉 Bước kiểm tra cuối cùng (Từ máy Windows):

Bây giờ hệ thống mạng K8s đã hoạt động hoàn hảo. Bạn hãy test nốt bước kết nối trực tiếp từ Windows:

1. Mở **DBeaver** trên máy Windows của bạn.
2. Tạo kết nối PostgreSQL mới (hoặc sửa kết nối cũ):
   * **Host:** **`10.102.6.44`** (IP ClusterIP của `postgres-service`)
   * **Port:** `5432`
   * **Database:** `my_data_db`
   * **Username/Password:** `db_user` / `SuperSecurePassword123`
3. Nhấp **Test Connection** để tận hưởng thành quả! Bạn sẽ thấy kết nối thành công trực tiếp mà không cần chạy bất kỳ lệnh `port-forward` nào nữa!