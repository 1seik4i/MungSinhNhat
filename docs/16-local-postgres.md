# PostgreSQL local bằng Docker

Chạy các lệnh từ thư mục `MungSinhNhat-master`.

Thông tin kết nối được lưu trong `.env` (không commit file này):

- Host: `127.0.0.1`
- Port: `5433`
- Database: `cmsn_birthday`
- User: `cmsn`
- Password: xem `POSTGRES_PASSWORD` trong `.env`.

Khởi động PostgreSQL rồi chạy ứng dụng:

```powershell
docker compose up -d --wait
npm.cmd run dev
```

Mở http://localhost:5173/. Backend tự khởi tạo schema khi API cần database được gọi. Có thể gọi `/api/platform/fortune-catalog` để khởi tạo schema và bộ 100 quẻ hệ thống.

Kiểm tra trạng thái và truy cập SQL:

```powershell
docker compose ps
docker compose exec postgres psql -U cmsn -d cmsn_birthday
```

Dừng container và giữ dữ liệu:

```powershell
docker compose stop
```

Dữ liệu nằm trong volume `cmsn-birthday_postgres_data`. Không chạy `docker compose down -v` nếu muốn giữ dữ liệu. Đổi `POSTGRES_PASSWORD` trong `.env` sau khi volume đã được tạo không tự đổi mật khẩu trong PostgreSQL.

Đăng ký tài khoản vẫn cần khóa Cloudflare Turnstile hợp lệ. Mật khẩu `ADMIN_PASSWORD` không tự tạo tài khoản cho nền tảng tài khoản mới.
