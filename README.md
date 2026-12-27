# DinhQuy Launcher

Launcher Minecraft Java cho Android, hướng tới máy cấu hình thấp.

> Đây là **bản sửa đổi không chính thức** của [ZalithLauncher2](https://github.com/ZalithLauncher/ZalithLauncher2) 2.9.3, không liên quan tới tác giả gốc.

## Đã thay đổi
- Tên, applicationId (`com.dinhquy.launcher`), icon và màu tím mặc định
- Độ phân giải mặc định 75%
- Gợi ý xử lý lỗi mã 1 và 6 (chưa phải bản sửa lỗi)
- Bổ sung một phần tiếng Việt
- GitHub Actions build APK arm64 (debug)

## Build APK
1. Đẩy source lên GitHub.
2. Mở tab **Actions**, chọn **Build DinhQuy Launcher**.
3. Chạy xong, tải artifact `DinhQuyLauncher-arm64-debug`, giải nén và cài APK.

Đăng nhập Microsoft và CurseForge có thể cần secrets `OAUTH_CLIENT_ID`, `CURSEFORGE_API_KEY` của riêng bạn (workflow hiện chưa truyền vào).

## Gợi ý cho máy 4GB RAM
RAM game 1024–1536 MB, độ phân giải 60–75%, render distance 6, simulation distance 5.

## Giấy phép
GPL-3.0, xem [LICENSE](LICENSE). Bản quyền mã gốc thuộc các tác giả ZalithLauncher2.
