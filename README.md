# AttendanceHub-releases

Kho này **chỉ dùng để đăng bản phát hành** của FastdoApp (AttendanceHub — ứng dụng kết nối máy chấm công).

- Mỗi bản là 1 GitHub Release `vX.Y.Z`, gồm 2 file: bộ cài `FastdoApp-Setup-x86-<version>-<commit>.exe` và `version.json`.
- Tính năng tự cập nhật trong app đọc: `https://github.com/hoc245/AttendanceHub-releases/releases/latest/download/version.json`
  (`version`, `url` bộ cài, `sha256`, `notes`). App chỉ cài khi SHA-256 của file tải về khớp.
- Kho này **không chứa mã nguồn**. Mã nguồn nằm ở repo riêng (private).
