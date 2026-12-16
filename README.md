# QLSV - Hệ thống quản lý sinh viên

Toàn bộ dự án nằm trong `QLSV_mang_sang_may_moi.zip`:

- `qlsv_mailwarn_v2/` - bản MVC
- `qlsv_mailwarn_v2_thutuc/` - bản thủ tục
- `qlsv_db.sql` - database

## Tải về

Cần cài [Git](https://git-scm.com/download/win). Repo là Private nên lần đầu clone sẽ hiện cửa sổ đăng nhập GitHub.

```
git clone https://github.com/Giangcbn1/qlsv.git
```

Hoặc không cần Git: mở repo trên web → **Code** → **Download ZIP**.

## Chạy trên máy mới

1. Cài XAMPP vào `C:\xampp`, Start Apache và MySQL.
2. Giải nén `qlsv\QLSV_mang_sang_may_moi.zip`, chép 2 thư mục vào `C:\xampp\htdocs\`.
   Hoặc dùng PowerShell (chạy ở cùng chỗ đã gõ `git clone`):
   ```
   Expand-Archive qlsv\QLSV_mang_sang_may_moi.zip -DestinationPath qlsv_giai_nen
   Copy-Item -Recurse qlsv_giai_nen\qlsv_mailwarn_v2, qlsv_giai_nen\qlsv_mailwarn_v2_thutuc C:\xampp\htdocs\
   ```
3. http://localhost/phpmyadmin → Import → `qlsv_db.sql`.
4. Mở http://localhost/qlsv_mailwarn_v2 hoặc http://localhost/qlsv_mailwarn_v2_thutuc, đăng nhập `admin` / `admin123`.
