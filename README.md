# SV1 — Source Systems

Bài tập lớn môn **Nhập môn Tích hợp hệ thống**, Chủ đề 03: **So sánh Data Replication và Data Federation**. SV1 cung cấp hai API nguồn độc lập: Academic và Finance. Chi tiết endpoint nằm trong [API Contract](docs/API_CONTRACT_SV1.md).

## Cấu trúc

```text
sv1-source-systems/
├── academic-service/                 # Academic API :3001
├── finance-service/                  # Finance API :3002
├── database/
│   ├── 01_academic_db.sql
│   ├── 02_finance_db.sql
│   └── 03_reset_demo.sql
├── docs/
│   └── API_CONTRACT_SV1.md
└── postman/
    ├── SV1_Source_Systems.postman_collection.json
    └── SV1_Local.postman_environment.json
```

## Yêu cầu

- Windows 11 và PowerShell
- Node.js 24 LTS
- MySQL 8.0.16 trở lên (khuyến nghị MySQL 8+)
- Postman (để chạy collection)

## Cài đặt database và dữ liệu mẫu

Mở PowerShell tại thư mục gốc `sv1-source-systems`. Thiết lập UTF-8 không BOM cho nội dung gửi tới chương trình native, tránh lỗi dấu tiếng Việt khi nạp SQL:

```powershell
$OutputEncoding = New-Object System.Text.UTF8Encoding $false
[Console]::OutputEncoding = New-Object System.Text.UTF8Encoding $false
```

Nhập mật khẩu MySQL root khi được hỏi. Nạp lần lượt hai script khởi tạo (có tạo database, tài khoản ứng dụng và dữ liệu mẫu):

```powershell
cmd /c "mysql -u root -p --default-character-set=utf8mb4 < database\01_academic_db.sql"
cmd /c "mysql -u root -p --default-character-set=utf8mb4 < database\02_finance_db.sql"
```

Các script đặt hai DB về UTC. Tài khoản ban đầu được tạo trong SQL là `academic_user` / `academic_pass_123` (chỉ SELECT trên `academic_db`) và `finance_user` / `finance_pass_123` (SELECT, UPDATE trên `finance_db.tuition_fees`). Khi chạy service, cấu hình các biến `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` trong file `.env` tại từng thư mục service; mặc định host là `127.0.0.1`, port MySQL là `3306`. Ví dụ cấu hình service:

```dotenv
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=academic_user
DB_PASSWORD=academic_pass_123
DB_NAME=academic_db
PORT=3001
```

Finance dùng cấu hình tương ứng với `finance_user`, `finance_pass_123`, `finance_db` và `PORT=3002`. `.env` không được commit.

## Chạy hai API song song

Mở hai cửa sổ PowerShell tại thư mục gốc dự án:

```powershell
Set-Location .\academic-service
npm install
npm start
```

```powershell
Set-Location .\finance-service
npm install
npm start
```

Kiểm tra `http://localhost:3001/health` và `http://localhost:3002/health`; cả hai cần trả HTTP 200 với `status: "UP"` và `database: "CONNECTED"`.

## Chạy Postman

1. Import `postman\SV1_Source_Systems.postman_collection.json` và `postman\SV1_Local.postman_environment.json` vào Postman.
2. Chọn environment **SV1 Local**.
3. Đảm bảo cả hai API và MySQL đang chạy, sau đó chạy collection bằng Collection Runner theo thứ tự mặc định. Chạy trên dữ liệu mẫu baseline để các bước F8-F10 có kết quả như mong đợi; F13 khôi phục tổng học phí SV230002 về 15.000.000.
4. Nhóm `03. Error Scenario (Manual Demo - 503)` dành cho demo bằng tay, không phải nhóm tự động assertion toàn nhóm.

## Demo Finance tạm ngừng và reset

Để mô phỏng Finance mất quyền đọc/ghi, chạy trong MySQL với tài khoản quản trị. Thu hồi quyền trên cả host mà SQL khởi tạo đã cấp:

```sql
REVOKE SELECT, UPDATE ON finance_db.tuition_fees FROM 'finance_user'@'localhost';
REVOKE SELECT, UPDATE ON finance_db.tuition_fees FROM 'finance_user'@'127.0.0.1';
FLUSH PRIVILEGES;
```

Finance API có thể tiếp tục chạy nhưng truy vấn DB trả 503 `DATABASE_UNAVAILABLE`. Gọi E1 để xem trạng thái Finance; gọi E2 để xác nhận Academic vẫn hoạt động độc lập. Khôi phục quyền sau demo:

```sql
GRANT SELECT, UPDATE ON finance_db.tuition_fees TO 'finance_user'@'localhost';
GRANT SELECT, UPDATE ON finance_db.tuition_fees TO 'finance_user'@'127.0.0.1';
FLUSH PRIVILEGES;
```

Đưa dữ liệu Finance về baseline chạy script `database\03_reset_demo.sql` bằng MySQL:

```powershell
cmd /c "mysql -u root -p --default-character-set=utf8mb4 < database\03_reset_demo.sql"
```

Script reset khôi phục 20 bản ghi học phí mẫu và quyền của `finance_user`; dữ liệu Academic không bị thay đổi.
