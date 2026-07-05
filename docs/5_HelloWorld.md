Để bắt đầu thực hành K8s ngay lập tức, chúng ta sẽ làm một bài Lab "Hello World" kinh điển: **Triển khai một dịch vụ Web Nginx trên cụm K8s vừa dựng**.

Bài Lab này sẽ giúp bạn thấy cách K8s tự động ném Container sang máy **Worker** để chạy, tự cấp IP cho các Pod, và cách kết nối từ trình duyệt Windows vào ứng dụng trong K8s.

Bạn hãy chạy các lệnh sau **trên máy Master**:

---

### Bước 1: Tạo một Deployment (Chạy 2 container Nginx)
Chúng ta sẽ yêu cầu K8s tạo ra 2 bản sao (replicas) của container Nginx:
```bash
kubectl create deployment web-nginx-name --image=nginx --replicas=2
```

---

### Bước 2: Kiểm tra xem các Container (Pod) đang chạy ở đâu
Bạn gõ lệnh sau để xem chi tiết các Pod đang khởi chạy:
```bash
kubectl get pods -o wide
```
* **Hãy chú ý cột `NODE`:** Bạn sẽ thấy K8s tự động đẩy các Pod này sang máy **`worker`** để chạy chứ không chạy trên `master` (vì master chỉ làm nhiệm vụ điều phối).
* **Chú ý cột `IP`:** Mỗi Pod sẽ được cấp 1 IP riêng biệt nằm trong dải `10.244.x.x` mà bạn đã thiết lập trước đó.

---

### Bước 3: Tạo Service để public Webserver ra ngoài
Mặc định, các IP `10.244.x.x` của Pod chỉ có các máy trong cụm K8s gọi được cho nhau. Để máy Windows của bạn truy cập được vào web Nginx, chúng ta cần tạo một **Service** loại **NodePort** (mở cổng trên máy ảo):

```bash
kubectl expose deployment web-nginx-name --port=80 --type=NodePort
```

---

### Bước 4: Lấy cổng truy cập (NodePort)
Hãy gõ lệnh xem thông tin Service vừa tạo:
```bash
kubectl get svc
```
Kết quả hiển thị sẽ tương tự như sau:
```text
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP        10m
web-nginx    NodePort    10.108.35.210   <none>        80:31456/TCP   5s
```
*Bạn nhìn vào cột **`PORT(S)`** của dòng `web-nginx`, sẽ thấy dạng `80:3XXXX/TCP` (Ví dụ trong hình là `31456`). Số **`3XXXX`** này chính là cổng mà K8s mở ra trên máy ảo của bạn.*

---

### Bước 5: Mở trình duyệt trên Windows kiểm tra thành quả!
Mở Chrome hoặc Edge trên máy Windows của bạn, truy cập vào đường dẫn:
```text
http://192.168.56.101:3XXXX
(Trong đó 192.168.56.101 là IP Host-only của máy Master, 3XXXX là cổng bạn vừa lấy được ở Bước 4)
```
Nếu màn hình hiển thị trang **`Welcome to nginx!`** nghĩa là bạn đã triển khai thành công ứng dụng đầu tiên lên cụm K8s của mình!