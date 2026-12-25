# Luyện Gõ Phím - bản phát hành

Repo này **chỉ chứa bản phát hành** (Releases) của Luyện Gõ Phím, một sản phẩm của [TsuMIND](https://game.tsumind.com/luyen-go-phim/).
Mã nguồn được phát triển ở repo riêng. Mọi tệp ở đây sinh tự động, đừng mở PR sửa tay.

- Giới thiệu và tải app: https://game.tsumind.com/luyen-go-phim/
- Luyện gõ phím ngoại tuyến: đo WPM, độ chính xác, theo dõi tiến bộ. Dữ liệu chỉ nằm trên máy của bạn, app không cần mạng.

## Tải về

Vào mục [Releases](../../releases). Bản Android có thẻ `v1.x.y`, bản máy tính có thẻ dạng `vYY.M.DDNN`:

| Nền tảng | Tệp |
| --- | --- |
| Android 7.0+ | `tsumind-luyen-go-phim-<phiên bản>-arm64-v8a.apk` (đa số máy) hoặc `…-armeabi-v7a.apk` (máy cũ 32-bit) |
| Windows 10/11 (x64) | `…-windows-x86-64-setup.exe` (bộ cài) hoặc `…-windows-x86-64.zip` (chạy liền, không cài) |
| Linux x64 | `…-linux-x86-64.AppImage` (chạy liền) hoặc `…-linux-x86-64.tar.gz` |

## Kiểm tra tệp tải về

Mỗi bản phát hành có `SHA256SUMS.txt`:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

Windows (PowerShell): `Get-FileHash .\tệp.exe -Algorithm SHA256`, rồi so với dòng tương ứng.

Bản Windows chưa ký Authenticode nên SmartScreen có thể cảnh báo "Windows protected your PC". Hãy kiểm SHA-256
trước, rồi chọn **More info -> Run anyway**.

## Bảo mật và giấy phép

Báo lỗ hổng bảo mật qua mục Quyền riêng tư / Liên hệ ở https://game.tsumind.com/luyen-go-phim/. Đừng đăng chi tiết lỗ hổng công khai.

`packaging/package.json` là tệp khai báo gói (tên gói, tệp, phụ thuộc) cho kho gói Linux TsuMIND. Giấy phép: [MIT](LICENSE).
