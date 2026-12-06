# RegistrationTool

Ứng dụng desktop Avalonia trên .NET 10 để chuẩn bị dữ liệu offline, xác nhận mapping trường và điền một bản ghi vào form được phép. Ứng dụng không tự gửi form, không thao tác/giải CAPTCHA và không tự chuyển tài khoản.

## Yêu cầu

- Windows 10/11 x64.
- .NET SDK 10 để build/test. Bản publish self-contained không yêu cầu cài .NET Runtime.
- Chromium do Microsoft Playwright tải và quản lý. Chromium không được gộp vào exe; cần cài một lần cho mỗi tài khoản Windows.

## Sử dụng

1. Chạy `RegistrationTool.Desktop.exe`.
2. Chọn **Mở form local demo** để mở fixture cục bộ trên Chromium, hoặc nhập URL HTTP/HTTPS và xác nhận bạn có quyền sử dụng trước khi mở.
3. Tạo dữ liệu demo offline (nếu password để trống, demo dùng `123123`) hoặc nhập đúng 100 email hợp lệ, duy nhất và nhập password.
4. Chọn các trường cần điền, chọn `Username`, `Email` hoặc `Password`, rồi xác nhận từng dòng.
5. Tạo session, chọn một record, nhập password trong UI nếu cần và chọn **Auto Fill bản ghi đang chọn**.
6. Tự kiểm tra form và tự thao tác CAPTCHA/Submit. Sau đó chọn trạng thái phù hợp và **Next Account**.
7. Stop xóa password khỏi memory; session và tiến độ đã lưu vẫn có thể khôi phục. **Xóa session đã lưu** xóa dữ liệu SQLite.
8. **Xuất CSV** ghi file ra Desktop theo schema `Index,Username,Email,Status,UpdatedAt` (UTF-8 BOM).

Nút **Hiện mật khẩu / Ẩn mật khẩu** đổi chế độ hiển thị của ô password. Password chỉ tồn tại trong memory của phiên, có thể đổi trực tiếp ở ô này khi session đang chạy, và không được lưu vào database, CSV hoặc log. Khi Stop/đóng app, buffer ký tự nội bộ được xóa và tham chiếu UI được làm rỗng; .NET/Playwright có thể đã tạo chuỗi tạm thời không thể xóa chắc chắn khỏi memory ngay lập tức. Database nằm tại `%LOCALAPPDATA%\RegistrationTool\registration.db`; log kỹ thuật được ghi tại `%LOCALAPPDATA%\RegistrationTool\application.log` và chỉ gồm sự kiện tĩnh đã lọc.

## Cài Chromium

Trong thư mục publish, mở PowerShell và chạy:

```powershell
pwsh -ExecutionPolicy Bypass -File .\playwright.ps1 install chromium
```

Nếu máy không có `pwsh`, có thể chạy file bằng Windows PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File .\playwright.ps1 install chromium
```

Lệnh tải Chromium từ CDN Playwright và cài vào cache người dùng. Không cần browser extension.

## Build và kiểm thử

```powershell
dotnet restore .\RegistrationTool.slnx -r win-x64
dotnet build .\RegistrationTool.slnx --no-restore
dotnet test .\RegistrationTool.slnx --no-restore
```

Các test browser chạy headless trên loopback/local fixture. Máy test cần cài Chromium trước:

```powershell
powershell -ExecutionPolicy Bypass -File .\src\RegistrationTool.Desktop\bin\Debug\net10.0\win-x64\playwright.ps1 install chromium
```

## Publish Windows x64

```powershell
dotnet publish .\src\RegistrationTool.Desktop\RegistrationTool.Desktop.csproj -c Release -r win-x64 --self-contained true
```

Thư mục kết quả mặc định là `src\RegistrationTool.Desktop\bin\Release\net10.0\win-x64\publish\`. Phân phối toàn bộ thư mục, không chỉ file exe. Người dùng cài Chromium theo bước trên trước lần chạy đầu.

## Giới hạn môi trường

Mặc định nghiệm thu trên form local. Chỉ mở URL hệ thống bên ngoài khi có quyền sử dụng. Hỗ trợ mapping cho input text/email/password và textarea; không hỗ trợ iframe, select, checkbox, custom controls, hidden fields, CAPTCHA hay nút submit. Người dùng luôn tự xác nhận kết quả đăng ký.
