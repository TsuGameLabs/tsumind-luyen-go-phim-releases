# Luyện Gõ Phím - bản phát hành

Repo này **chỉ chứa bản phát hành** (Releases) của Luyện Gõ Phím, một sản phẩm của [TsuMIND](https://game.tsumind.com/luyen-go-phim/).
Mã nguồn được phát triển ở repo riêng. Mọi tệp ở đây sinh tự động, đừng mở PR sửa tay.

- Giới thiệu và tải app: https://game.tsumind.com/luyen-go-phim/
- Luyện gõ phím trên điện thoại Android và máy tính Windows: đo WPM, độ chính xác, theo dõi tiến bộ. Dữ liệu chỉ nằm trên máy của bạn; app chỉ nối mạng để kiểm và
  tải bản mới.

## Tải về

Vào mục [Releases](../../releases), chọn bản mới nhất:

| Nền tảng | Tệp |
| --- | --- |
| Android 7.0 trở lên | `tsumind-luyen-go-phim-<phiên bản>-arm64-v8a.apk` (đa số máy) hoặc `…-armeabi-v7a.apk` (máy cũ 32-bit) |
| Windows 10 và 11, 64-bit (từ `v1.2.0`) | `tsumind-luyen-go-phim_<phiên bản>_windows-x64-setup.exe` |

Bộ cài Windows không cần quyền quản trị. Tệp chưa có chữ ký số Authenticode nên Windows SmartScreen có thể cảnh báo; hãy kiểm SHA-256 như bên dưới
trước khi chạy.

Bản máy tính cũ `v26.12.2601` (Windows, Linux) vẫn ở Releases nhưng không còn được cập nhật.

## Kiểm tra tệp tải về

Mỗi bản phát hành có `SHA256SUMS.txt`.

Trên Linux, macOS:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

Trên Windows, mở PowerShell ở thư mục chứa tệp vừa tải rồi so kết quả với dòng cùng tên tệp:

```powershell
Get-FileHash .\tsumind-luyen-go-phim_*_windows-x64-setup.exe -Algorithm SHA256
```

APK được ký bằng khoá phát hành của TsuMIND. Vân tay chứng chỉ ký (SHA-256), kiểm bằng `apksigner verify --print-certs <tệp>.apk`:
`62901fd86ad51dcf42396d30e4b2f5e3c02aa41091df181532ff0087543eb8b3`

## Bảo mật và giấy phép

Báo lỗ hổng bảo mật qua mục Quyền riêng tư / Liên hệ ở https://game.tsumind.com/luyen-go-phim/. Đừng đăng chi tiết lỗ hổng công khai.

Giấy phép: [MIT](LICENSE).
