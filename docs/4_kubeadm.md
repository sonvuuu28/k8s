Lựa chọn tuyệt vời! Tự tay cài đặt bằng **`kubeadm`** là cách tốt nhất giúp bạn hiểu sâu sắc kiến trúc của Kubernetes hoạt động như thế nào ở phía dưới hệ điều hành.

Để cài đặt cụm K8s gồm 2 node (**Master** và **Worker**), bạn hãy mở 2 cửa sổ SSH song song và thực hiện theo lộ trình chuẩn dưới đây:

---

### PHẦN 0: CẤU HÌNH MẠNG MÁY ẢO (VIRTUALBOX & NETPLAN)

Để các máy ảo vừa kết nối được Internet (tải thư viện) vừa có thể giao tiếp thông suốt với nhau và với máy host (Windows), chúng ta cần cấu hình **2 Card mạng song song**:
* **Adapter 1 (NAT):** Dùng để truy cập Internet (mặc định).
* **Adapter 2 (Host-only Adapter):** Dùng để kết nối SSH từ Windows và truyền thông nội bộ giữa Master và Worker.

#### A. Thiết lập trên VirtualBox (Thực hiện khi TẮT máy ảo)
1. Tắt máy ảo bằng lệnh: `sudo poweroff`
2. Tại giao diện VirtualBox: Click chuột phải vào VM (`master` và `worker`) -> Chọn **Settings** (Cài đặt) -> Chọn **Network** (Mạng).
3. **Adapter 1:** Giữ nguyên chọn *Attached to: NAT*.
4. **Adapter 2:**
   * Tích chọn **Enable Network Adapter** (Bật card mạng).
   * Mục *Attached to*: Chọn **Host-only Adapter** (Card mạng chỉ kết nối với Host).
   * Nhấn **OK** để lưu lại.

#### B. Kích hoạt Card mạng thứ hai trên Ubuntu (Thực hiện trên CẢ 2 máy)
Sau khi bật lại máy ảo, card mạng thứ hai (thường tên là `enp0s8`) sẽ ở trạng thái `DOWN`. Ta dùng **Netplan** để kích hoạt nó:

1. Tạo file cấu hình mới:
   ```bash
   sudo tee /etc/netplan/99-host-only.yaml <<EOF
   network:
     version: 2
     ethernets:
       enp0s8:
         dhcp4: true
   EOF
   ```
2. Phân quyền và áp dụng cấu hình:
   ```bash
   sudo chmod 600 /etc/netplan/99-host-only.yaml
   sudo netplan apply
   ```
3. Kiểm tra IP mới được cấp:
   ```bash
   ip a
   ```
   *(Bạn sẽ thấy card `enp0s8` ở trạng thái `UP` và có IP dạng `192.168.56.X`)*

---

### PHẦN 1: CẤU HÌNH CHUNG (Chạy trên CẢ HAI máy Master và Worker)

Bạn hãy chạy lần lượt các nhóm lệnh này trên **cả 2 cửa sổ SSH**:

#### 1. Tắt Swap (K8s bắt buộc phải tắt swap để lập lịch tài nguyên chính xác)
```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

#### 2. Load các module mạng của Kernel Linux và cấu hình forwarding
```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# Cấu hình sysctl
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# Áp dụng cấu hình ngay lập tức
sudo sysctl --system
```

#### 3. Cài đặt Container Runtime (containerd)
```bash
sudo apt update
sudo apt install -y containerd

# Cấu hình containerd sử dụng SystemdCgroup (để đồng bộ với Kubelet)
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml

# Khởi động lại dịch vụ
sudo systemctl restart containerd
sudo systemctl enable containerd
```

#### 4. Cài đặt các công cụ Kubeadm, Kubelet và Kubectl
```bash
sudo apt update
sudo apt install -y apt-transport-https ca-certificates curl gpg

# Tải và thêm khóa GPG của Kubernetes
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# Thêm kho tải APT của K8s
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# Cài đặt công cụ
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

#### 5. Cấu hình IP mạng Host-only cho Kubelet (BẮT BUỘC khi chạy VirtualBox)
Mặc định trong VirtualBox, các máy ảo đều có card NAT với IP trùng nhau là `10.0.2.15`. Kubelet sẽ tự lấy IP này làm IP đại diện, dẫn đến lỗi kết nối giữa Master và Worker (gây lỗi khi chạy `kubectl port-forward`, `logs`, `exec`).

Để khắc phục, ta cấu hình ép Kubelet sử dụng đúng IP Host-only:

* **Trên máy ảo MASTER:**
  ```bash
  echo "KUBELET_EXTRA_ARGS=--node-ip=192.168.56.101" | sudo tee /etc/default/kubelet
  sudo systemctl restart kubelet
  ```

* **Trên máy ảo WORKER:**
  ```bash
  echo "KUBELET_EXTRA_ARGS=--node-ip=192.168.56.102" | sudo tee /etc/default/kubelet
  sudo systemctl restart kubelet
  ```



---

### PHẦN 2: KHỞI TẠO CỤM (Chỉ chạy trên máy MASTER)

Bạn quay lại cửa sổ SSH của máy **Master** và thực hiện:

#### 1. Khởi tạo cụm
```bash
# Sử dụng tham số --apiserver-advertise-address là IP Host-only của máy Master (thay bằng IP thực tế của Master)
sudo kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=192.168.56.X
```
*(Quá trình này sẽ mất khoảng 1-3 phút để tải các Docker Image của Control Plane như apiserver, etcd về máy).*

#### 2. Cấu hình quyền chạy lệnh `kubectl` cho tài khoản thường
Sau khi lệnh trên chạy xong, nó sẽ in ra một số lệnh cấu hình, hãy copy và chạy chúng:
```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

#### 3. Cài đặt CNI Plugin (Mạng nội bộ cho Pod - chọn Flannel)
Để các Pod có thể nói chuyện được với nhau, chạy lệnh sau trên máy Master:
```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```
> **CNI Flannel là gì?**
> * **CNI** (Container Network Interface) là bộ tiêu chuẩn mạng của K8s.
> * **Flannel** là phần mềm CNI giúp tự động cấp IP cho các Pod và tạo đường hầm mạng ảo (VXLAN) giúp các Pod nằm ở các máy ảo khác nhau (Master/Worker) kết nối trực tiếp được với nhau.
>
> **⚠️ LƯU Ý BẮT BUỘC (Cho môi trường máy ảo VirtualBox):**
> Mặc định Flannel sẽ bám nhầm vào card NAT (`enp0s3` - IP `10.0.2.15`), khiến các Pod giữa hai node không thể nói chuyện với nhau. Bạn **phải chạy thêm lệnh sau** trên máy Master để ép Flannel truyền dữ liệu qua card Host-only (`enp0s8`):
> ```bash
> kubectl patch ds kube-flannel-ds -n kube-flannel --type='json' -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--iface=enp0s8"}]'
> ```


---

### PHẦN 3: KẾT NỐI WORKER NODE (Chỉ chạy trên máy WORKER)

1. Khi lệnh `kubeadm init` ở phần 2 chạy xong trên máy Master, ở cuối màn hình sẽ in ra một câu lệnh **`kubeadm join`** dạng như sau:
   ```bash
   sudo kubeadm join 192.168.56.X:6443 --token xxxxx.xxxxxxxxxx \
       --discovery-token-ca-cert-hash sha256:xxxxxxxxxxxxxxxxxxxxxx
   ```
2. Bạn hãy **copy toàn bộ câu lệnh `kubeadm join` đó**, paste sang cửa sổ SSH của máy **Worker** và nhấn **Enter**.

---

### PHẦN 4: KIỂM TRA KẾT QUẢ (Chạy trên máy MASTER)

Sau khi Worker join thành công, bạn quay lại máy **Master** và gõ lệnh:
```bash
kubectl get nodes
```
Nếu bạn thấy cả 2 node hiển thị trạng thái `Ready` là cụm Kubernetes của bạn đã sẵn sàng hoạt động!