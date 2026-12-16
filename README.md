# QLSV - Hệ thống quản lý sinh viên

Toàn bộ dự án nằm trong `QLSV_mang_sang_may_moi.zip`:

- `qlsv_mailwarn_v2/` - bản MVC
- `qlsv_mailwarn_v2_thutuc/` - bản thủ tục
- `qlsv_db.sql` - database
- `xampp-windows-x64-8.5.13-0-VS17-installer.exe` - bộ cài XAMPP (PHP 8.5 + MariaDB)

File zip (~190 MB) lưu bằng **Git LFS**. Git for Windows có sẵn LFS nên `git clone` tải đủ file.
Nếu sau khi clone file zip chỉ nặng vài trăm byte, chạy thêm: `git lfs pull`.

## Tải về

Cần cài [Git](https://git-scm.com/download/win). Repo là Private nên lần đầu clone sẽ hiện cửa sổ đăng nhập GitHub.

```
git clone https://github.com/Giangcbn1/qlsv.git
```

**Không cần cài Git** - dùng `curl` có sẵn trên Windows 10/11 (chỉ chạy được khi repo để **Public**), mở PowerShell và chạy:

```
curl.exe -L -o QLSV_mang_sang_may_moi.zip https://github.com/Giangcbn1/qlsv/raw/main/QLSV_mang_sang_may_moi.zip
```

Cách này tải file zip về ngay thư mục đang đứng (không có thư mục `qlsv`), nên ở các bước dưới bỏ phần `qlsv\` trong đường dẫn.

Hoặc dùng trình duyệt: mở repo trên web, bấm vào `QLSV_mang_sang_may_moi.zip` → nút **Download** (tải thẳng file zip).
Đừng dùng **Code → Download ZIP**: cách đó chỉ tải được file trỏ LFS vài trăm byte, không phải zip thật.

## Chạy trên máy mới

1. Giải nén `qlsv\QLSV_mang_sang_may_moi.zip` (chuột phải → Extract All), hoặc bằng PowerShell
   (chạy ở cùng chỗ đã gõ `git clone`):
   ```
   Expand-Archive qlsv\QLSV_mang_sang_may_moi.zip -DestinationPath qlsv_giai_nen
   ```
2. Chạy `xampp-windows-x64-8.5.13-0-VS17-installer.exe` trong thư mục vừa giải nén, cài vào `C:\xampp`
   (gặp cảnh báo UAC thì bấm OK). Mở XAMPP Control Panel, **Start** Apache và MySQL.
3. Chép 2 thư mục `qlsv_mailwarn_v2` và `qlsv_mailwarn_v2_thutuc` vào `C:\xampp\htdocs\`:
   ```
   Copy-Item -Recurse qlsv_giai_nen\qlsv_mailwarn_v2, qlsv_giai_nen\qlsv_mailwarn_v2_thutuc C:\xampp\htdocs\
   ```
4. http://localhost/phpmyadmin → Import → `qlsv_db.sql`.
5. Mở http://localhost/qlsv_mailwarn_v2 hoặc http://localhost/qlsv_mailwarn_v2_thutuc, đăng nhập `admin` / `admin123`.
