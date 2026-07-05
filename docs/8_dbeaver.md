### Bước 1: Tạo đường ống dẫn mạng trên máy MASTER

Bạn mở terminal SSH của máy **Master** và gõ lệnh sau:

```bash
kubectl port-forward --address 0.0.0.0 svc/postgres-service 5432:5432
```
* **Giải thích:** 
  * Lệnh này sẽ mở cổng `5432` trên máy Master để hứng kết nối từ Windows.
  * Tham số `--address 0.0.0.0` bắt buộc phải có để cho phép các máy bên ngoài (như Windows) truy cập được vào cổng này của máy ảo.
  * *Lưu ý:* Terminal sẽ giữ nguyên trạng thái để duy trì kết nối (không gõ thêm lệnh khác được). Khi nào muốn tắt, bạn chỉ cần nhấn **`Ctrl + C`**.

---

### Bước 2: Cấu hình kết nối trên DBeaver (máy Windows)

Mở DBeaver trên Windows, tạo một Connection mới loại **PostgreSQL** và điền thông số:

* **Host:** **`192.168.56.101`** (Địa chỉ IP Host-only của máy Master)
* **Port:** **`5432`**
* **Database:** **`my_data_db`**
* **Username:** **`db_user`**
* **Password:** **`SuperSecurePassword123`**
