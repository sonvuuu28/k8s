### Cách Thiết lập (Setup) Kubernetes Cluster

Việc thiết lập Kubernetes (K8s) phụ thuộc hoàn toàn vào mục đích sử dụng và hạ tầng bạn đang có. Có thể chia làm 3 nhóm chính: **Local (Học tập/Dev)**, **On-Premise (Tự dựng trên máy chủ vật lý)**, và **Managed Cloud (Dùng dịch vụ đám mây)**.

---

### 1. Môi trường Local (Học tập & Phát triển)

Đây là cách nhanh nhất và đơn giản nhất, chạy trực tiếp trên laptop/PC của bạn thông qua Docker.

#### Cách A: Dùng **Kind** (Kubernetes in Docker)
* Kind chạy các node K8s dưới dạng các Docker Container. Nó cực kỳ nhẹ và nhanh.
* **Các bước setup:**
  1. Cài đặt **Docker Desktop** (hoặc Docker Engine).
  2. Cài đặt công cụ dòng lệnh **kubectl** (để quản lý K8s).
  3. Cài đặt **Kind** CLI qua Homebrew (Mac), Chocolatey (Windows) hoặc tải file binary trực tiếp.
  4. Chạy lệnh tạo cụm:
     ```bash
     kind create cluster --name my-cluster
     ```
  5. Kiểm tra kết nối: `kubectl cluster-info`

#### Cách B: Dùng **Minikube**
* Minikube chạy K8s trong một máy ảo (VM) hoặc trong container.
* **Các bước setup:**
  1. Cài đặt Docker hoặc Hypervisor (VirtualBox, VMware).
  2. Tải Minikube CLI.
  3. Chạy lệnh:
     ```bash
     minikube start
     ```

---

### 2. Môi trường On-Premise (Tự dựng trên máy chủ vật lý / VM)

Nếu doanh nghiệp của bạn tự mua máy chủ (Bare-metal) hoặc tự tạo máy ảo (VMware, VirtualBox) và muốn tự cấu hình K8s:

#### Cách A: Dùng **K3s (bởi Rancher)** - Cực nhanh và nhẹ
* Đây là lựa chọn tuyệt vời cho các cụm máy chủ nhỏ hoặc môi trường Test/Staging.
* **Các bước setup:**
  1. Trên máy **Master**: Chạy lệnh cài đặt
     ```bash
     curl -sfL https://get.k3s.io | sh -
     ```
  2. Lấy Token kết nối tại `/var/lib/rancher/k3s/server/node-token` trên máy Master.
  3. Trên các máy **Worker**: Chạy lệnh join vào cụm
     ```bash
     curl -sfL https://get.k3s.io | K3S_URL=https://<IP_MAY_MASTER>:6443 K3S_TOKEN=<TOKEN> sh -
     ```

#### Cách B: Dùng **Kubeadm** - Chuẩn Production truyền thống
* Đây là cách dựng K8s chuẩn chỉ, giúp bạn hiểu sâu về hạ tầng mạng và các thành phần của K8s.
* **Các bước setup sơ bộ:**
  1. Cài đặt **Container Runtime** (ví dụ: `containerd`) trên tất cả các máy.
  2. Cài đặt **kubeadm, kubelet, kubectl** trên tất cả các máy.
  3. Trên máy **Master**: Chạy lệnh khởi tạo
     ```bash
     kubeadm init --pod-network-cidr=10.244.0.0/16
     ```
  4. Cấu hình **CNI Plugin** (mạng nội bộ cho Pod, ví dụ: Calico, Flannel) trên máy Master.
  5. Trên các máy **Worker**: Chạy lệnh `kubeadm join` (lệnh này được tạo ra sau khi chạy xong bước 3 ở máy Master) để kết nối vào cụm.

---

### 3. Môi trường Managed Cloud K8s (Thực tế tại doanh nghiệp)

Hầu hết các công ty chạy ứng dụng thực tế trên Cloud sẽ chọn phương án này. Bạn chỉ cần trả tiền cho các Cloud Providers (như AWS, GCP, Azure), họ sẽ tự động thiết lập và quản lý phần Control Plane (Master Node) cho bạn.

* **Dịch vụ phổ biến:** **AWS EKS** (Elastic Kubernetes Service), **GCP GKE** (Google Kubernetes Engine), **Azure AKS** (Azure Kubernetes Service).
* **Đặc điểm:**
  * Bạn không cần tự cài đặt API Server, etcd, Scheduler,... Cloud Provider cam kết độ sẵn sàng cao (SLA) cho bộ não này.
  * Bạn chỉ cần chọn số lượng và cấu hình của các máy Worker Nodes (ví dụ: chọn 3 máy ảo EC2 loại `t3.medium`).
  * Tích hợp sẵn dịch vụ Load Balancer và Auto-scaling của Cloud.
* **Các bước setup:**
  1. Vào bảng điều khiển (Console) của Cloud, bấm tạo cluster (hoặc dùng các công cụ tự động hóa như Terraform).
  2. Tải cấu hình kết nối (file `kubeconfig`) về máy cá nhân của bạn.
  3. Sử dụng `kubectl` kết nối trực tiếp lên Cloud để triển khai ứng dụng.
