# QLSV - Hệ thống quản lý sinh viên

Toàn bộ dự án nằm trong `QLSV_mang_sang_may_moi.zip`:

- `qlsv_mailwarn_v2/` - bản MVC
- `qlsv_mailwarn_v2_thutuc/` - bản thủ tục
- `qlsv_db.sql` - database

## Chạy trên máy mới

1. Cài XAMPP vào `C:\xampp`, Start Apache và MySQL.
2. Giải nén zip, chép 2 thư mục vào `C:\xampp\htdocs\`.
3. http://localhost/phpmyadmin → Import → `qlsv_db.sql`.
4. Mở http://localhost/qlsv_mailwarn_v2 hoặc http://localhost/qlsv_mailwarn_v2_thutuc, đăng nhập `admin` / `admin123`.
