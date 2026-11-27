# AttendanceHub-releases

Kho này **chỉ dùng để đăng bản phát hành** của FastdoApp (AttendanceHub — ứng dụng kết nối máy chấm công).

- Mỗi bản là 1 GitHub Release `vX.Y.Z`, gồm 2 file: bộ cài `FastdoApp-Setup-x86-<version>-<commit>.exe` và `version.json`.
- Tính năng tự cập nhật trong app đọc: `https://github.com/hoc245/AttendanceHub-releases/releases/latest/download/version.json`
  (`version`, `url` bộ cài, `sha256`, `notes`). App chỉ cài khi SHA-256 của file tải về khớp.
- Kho này **không chứa mã nguồn**. Mã nguồn nằm ở repo riêng (private).

## Mật khẩu trang Hệ thống

- Từ 3.2.2 **không có mật khẩu mặc định**. Lần đầu mở trang Hệ thống, app bắt tự đặt mật khẩu (ít nhất 6 ký tự, nhập 2 lần).
  Máy nâng cấp từ bản cũ mà chưa từng đổi mật khẩu cũng phải đặt mới. Máy đã đổi mật khẩu thì giữ nguyên.
- **Quên mật khẩu:** người có quyền quản trị máy mở `%ProgramData%\FastdoApp\config.json`, xoá dòng `AdminPasswordSha256`
  (hoặc để `""`), lưu lại, rồi mở trang Hệ thống để đặt mật khẩu mới.

## Cài lần đầu / máy đang chạy 3.2.0

Tải file `FastdoApp-Setup-x86-*.exe` ở release mới nhất và cài tay một lần (Windows có thể cảnh báo SmartScreen vì bộ cài
chưa ký số). Các bản sau app tự kiểm tra và hỏi cập nhật.
