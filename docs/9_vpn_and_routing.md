# Hướng dẫn kết nối trực tiếp từ Windows vào cụm K8s (Không cần Port-Forward)

Khi làm việc thực tế, bạn sẽ bật VPN để laptop Windows của mình kết nối trực tiếp vào địa chỉ IP nội bộ (`ClusterIP`) của K8s. 

Trong môi trường Lab của bạn, có **2 cách** để làm được việc này:

* **Cách 1 (Mẹo cực nhanh - Static Route):** Không cần cài đặt VPN. Chúng ta chỉ cần chỉ đường (thêm dòng định tuyến) trên Windows để Windows tự động gửi gói tin vào máy ảo Master. Master sẽ lo phần còn lại. (Khuyên dùng vì chỉ mất 1 phút cấu hình).
* **Cách 2 (Mô phỏng doanh nghiệp - WireGuard VPN):** Cài đặt một VPN Server thực sự (WireGuard) lên máy Master, sau đó dùng Client trên Windows để kết nối vào.

---

## CÁCH 1: Cấu hình định tuyến tĩnh (Static Route) - 1 phút xong

Vì máy Windows và máy Master đã thông nhau qua dải mạng Host-only (`192.168.56.X`), ta chỉ cần bảo máy Windows: *"Nếu muốn kết nối tới dải IP K8s, hãy gửi gói tin cho máy Master `192.168.56.101` trung chuyển giúp"*.

### Bước 1: Mở PowerShell trên Windows bằng quyền Admin
Click chuột phải vào nút Start của Windows -> Chọn **Terminal (Admin)** hoặc **PowerShell (Admin)**.

### Bước 2: Chạy lệnh thêm đường đi (Route)
Bạn chạy 2 lệnh sau:

```powershell
# 1. Định tuyến dải IP của Service (ClusterIP) qua máy Master
route -p add 10.96.0.0 mask 255.240.0.0 192.168.56.101

# 2. Định tuyến dải IP của Pod (Flannel) qua máy Master (nếu muốn ping trực tiếp tới Pod)
route -p add 10.244.0.0 mask 255.255.0.0 192.168.56.101
```
*(Tham số `-p` nghĩa là Persistent - giúp Windows ghi nhớ đường đi này kể cả khi bạn khởi động lại máy tính).*

### Bước 3: Thử nghiệm kết nối trực tiếp
Bây giờ, bạn tắt hoàn toàn tất cả các lệnh `kubectl port-forward` đang chạy trên máy Master đi. 

Mở **DBeaver** trên Windows và sửa cấu hình Host thành:
* **Host:** **`10.102.6.44`** (Điền trực tiếp IP ClusterIP của `postgres-service` mà bạn thấy khi gõ `kubectl get svc`).
* **Port:** `5432`
* **Username/Password:** `db_user` / `SuperSecurePassword123`

Bấm **Test Connection** $\rightarrow$ Kết nối sẽ thành công ngay lập tức! Bạn đã thông mạng trực tiếp với cụm K8s.

### Cách xóa đường định tuyến này (Khi không dùng nữa)
Nếu sau này bạn đã học xong, xóa hết máy ảo K8s và muốn dọn dẹp sạch sẽ bảng mạng của Windows, bạn chỉ cần mở PowerShell (Admin) trên Windows và chạy lệnh:
```powershell
route delete 10.96.0.0
route delete 10.244.0.0
```

---


## CÁCH 2: Cài đặt VPN chuyên nghiệp bằng WireGuard (Mô phỏng doanh nghiệp)

Nếu bạn muốn trải nghiệm thực tế quy trình bật/tắt VPN của doanh nghiệp, chúng ta sẽ cài **WireGuard** (giao thức VPN hiện đại, siêu nhanh và nhẹ nhất hiện nay) lên máy Master.

### Bước 1: Cài đặt WireGuard trên máy Master (Ubuntu)
SSH vào máy **Master** và chạy:
```bash
sudo apt update
sudo apt install -y wireguard
```

### Bước 2: Tạo khóa bảo mật (Private/Public Key)
Chạy lệnh tạo khóa cho VPN Server:
```bash
wg genkey | sudo tee /etc/wireguard/server.key | wg pubkey | sudo tee /etc/wireguard/server.pub
```

### Bước 3: Cấu hình WireGuard Server
Tạo file cấu hình `/etc/wireguard/wg0.conf`:
```bash
sudo nano /etc/wireguard/wg0.conf
```
Paste nội dung sau vào (giả sử VPN cấp dải IP `10.8.0.0/24` cho các máy kết nối):
```ini
[Interface]
Address = 10.8.0.1/24
SaveConfig = true
ListenPort = 51820
PrivateKey = <NỘI_DUNG_FILE_server.key>

# Cấu hình NAT để cho phép Client đi qua máy Master kết nối vào K8s ClusterIP
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o enp0s8 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o enp0s8 -j MASQUERADE
```
*(Thay thế `<NỘI_DUNG_FILE_server.key>` bằng chuỗi ký tự trong file `/etc/wireguard/server.key`)*.

Khởi động VPN Server:
```bash
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
```

### Bước 4: Cấu hình trên Client (Windows)
1. Tải và cài đặt phần mềm **WireGuard for Windows** từ trang chủ.
2. Tạo một file cấu hình client mới (ví dụ `k8s-vpn.conf`) trên Windows với nội dung:
```ini
[Interface]
PrivateKey = <Khóa_Private_của_Client>
Address = 10.8.0.2/24

[Peer]
PublicKey = <NỘI_DUNG_FILE_server.pub>
Endpoint = 192.168.56.101:51820
AllowedIPs = 10.8.0.0/24, 10.96.0.0/12, 10.244.0.0/16
```
*(Trong mục `AllowedIPs`, ta khai báo dải IP của K8s. Khi bạn bật VPN, Windows sẽ chỉ chuyển hướng các gói tin đi tới K8s vào VPN, còn lướt web, xem Youtube bình thường vẫn đi bằng mạng nhà bạn - gọi là cơ chế Split Tunneling)*.

3. Khai báo Client trong phần cấu hình Server trên Master và restart lại service là bạn có thể bật VPN kết nối trực tiếp!
