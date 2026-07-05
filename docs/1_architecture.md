![alt text](image.svg)

---

### 1. The Control Plane (Bộ não điều khiển cụm)

Control Plane có nhiệm vụ đưa ra các quyết định toàn cục cho cụm (ví dụ: lập lịch chạy ứng dụng), cũng như phát hiện và phản hồi các sự kiện trong cụm (ví dụ: tự động bật container mới khi cái cũ sập).

Bộ não này gồm các thành phần chạy trên các máy master:

* **kube-apiserver:** Là **cổng tiếp nhận (gateway)** mọi yêu cầu. Tất cả các thành phần khác, hoặc khi bạn gõ lệnh `kubectl`, đều phải giao tiếp qua ông API Server này. Nó là bộ mặt của Control Plane và được thiết kế để mở rộng theo chiều ngang (scale horizontally).
* **etcd:** Là **cuốn sổ cái (Database)** của K8s. Nó là một kho lưu trữ dữ liệu dạng key-value, có tính nhất quán và tính sẵn sàng cao, chuyên dùng để lưu toàn bộ trạng thái cấu hình của cụm. (Mẹo: K8s luôn cần backup dữ liệu của con etcd này).
* **kube-scheduler:** Người **lập lịch/xếp chỗ**. Khi bạn muốn chạy một container mới, scheduler sẽ nhìn vào lượng tài nguyên còn trống của các máy (Nodes) trong cụm để đưa ra quyết định: *"Nên ném container này vào máy nào chạy cho tối ưu nhất"*.
* **kube-controller-manager:** Người **giám sát và thực thi**. Nó chạy các tiến trình controller chạy ngầm để giữ cho trạng thái thực tế của cụm luôn trùng khớp với trạng thái mong muốn của bạn. Bao gồm:
* *Node controller:* Giám sát xem các máy node có bị mất mạng hay bị sập không.
* *Job controller:* Quản lý các container chạy một lần rồi tắt (one-off tasks).
* *EndpointSlice controller:* Kết nối mạng giữa các Services và Pods.
* *ServiceAccount controller:* Tạo tài khoản và token mặc định cho các không gian tên mới (namespaces).


* **cloud-controller-manager:** Thành phần giúp K8s **giao tiếp với hạ tầng Cloud** (như AWS, GCP, Azure). Nếu bạn chạy K8s local hoặc tự dựng trên VirtualBox, bạn sẽ không thấy thành phần này. Nó giúp K8s tự động tạo ra Load Balancer hoặc ổ đĩa cứng trực tiếp trên Cloud.

---

### 2. Node Components (Thành phần chạy trên các máy thợ - Worker Nodes)

Các thành phần này chạy trên **mọi máy Node** trong cụm, có nhiệm vụ trực tiếp trông nom và duy trì các container đang chạy theo lệnh từ bộ não (Control Plane).

* **kubelet:** Đây là **"ông tổ trưởng"** nằm vùng trên mỗi máy máy node. Kubelet nhận các bản mô tả (PodSpecs) từ API Server gửi xuống và đảm bảo rằng các container được khai báo trong đó đang chạy thực tế và khỏe mạnh. Nó không quản lý các container không do K8s tạo ra.
* **kube-proxy:** Đây là **"anh thợ điện kiêm cảnh sát giao thông mạng"**. Kube-proxy duy trì các luật về mạng (network rules) trên các node. Nhờ nó, các container nằm ở các máy khác nhau vẫn có thể nói chuyện được với nhau, và traffic từ bên ngoài có thể trỏ vào đúng container bên trong cụm.
* **Container Runtime:** Phần mềm đứng sau để **chạy container thực tế**. K8s chỉ điều phối, nó cần một công cụ như `containerd`, `CRI-O`, hoặc bất kỳ cấu trúc nào tuân thủ Kubernetes CRI (Container Runtime Interface) để trực tiếp bật/tắt container.

---

### 3. Addons (Các thành phần bổ trợ mở rộng)

Addons sử dụng các tài nguyên của K8s (DaemonSet, Deployment) để mở rộng tính năng cho cụm:

* **DNS (Domain Name System):** Gần như cụm K8s nào cũng bắt buộc phải có. Nó tự động cấp tên miền nội bộ cho các Service trong cụm, giúp các container gọi nhau bằng tên (ví dụ: `http://postgres-service`) thay vì gọi bằng IP (vì IP container thay đổi liên tục khi bị sập bật lại).
* **Web UI (Dashboard):** Giao diện web trực quan để bạn click chuột xem trạng thái cụm thay vì gõ lệnh.
* **Container Resource Monitoring:** Thu thập các chỉ số (metrics) như CPU/RAM tiêu thụ của container để lưu vào một hệ thống trung tâm (như Prometheus).
* **Cluster-level Logging:** Gom toàn bộ log của các container lưu vào một kho trung tâm để dễ dàng tìm kiếm, phân tích khi xảy ra lỗi.

---

### Tóm lại quy trình hoạt động:

Khi bạn ra lệnh: *"Chạy cho tôi ứng dụng X với 3 container"*:

1. Lệnh gửi tới **kube-apiserver**, ghi nhận vào **etcd**.
2. **kube-scheduler** nhảy vào tính toán xem 3 container này nên đặt ở máy Node nào thì vừa.
3. **kube-controller-manager** canh chừng để đảm bảo lúc nào cũng đủ 3 cái.
4. **kubelet** ở các máy Node được chỉ định sẽ nhận lệnh, gọi **Container Runtime** bật container lên.
5. **kube-proxy** setup đường mạng để 3 container này có thể chia tải và giao tiếp được với thế giới bên ngoài.