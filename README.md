# Luyện Gõ Phím - bản phát hành

Repo này **chỉ chứa bản phát hành** (Releases) của Luyện Gõ Phím, một sản phẩm của [TsuMIND](https://game.tsumind.com/luyen-go-phim/).
Mã nguồn được phát triển ở repo riêng. Mọi tệp ở đây sinh tự động, đừng mở PR sửa tay.

- Giới thiệu và tải app: https://game.tsumind.com/luyen-go-phim/
- Luyện gõ phím ngoại tuyến: đo WPM, độ chính xác, theo dõi tiến bộ. Dữ liệu chỉ nằm trên máy của bạn, app không cần mạng.

## Tải về

Vào mục [Releases](../../releases) và tải bản Android mới nhất (thẻ `v1.x.y`):

| Nền tảng | Tệp |
| --- | --- |
| Android 7.0+ | `tsumind-luyen-go-phim-<phiên bản>-arm64-v8a.apk` (đa số máy) hoặc `…-armeabi-v7a.apk` (máy cũ 32-bit) |

Bản máy tính (Windows, Linux) đã **ngừng phát triển** từ 26/12/2026. Bản cuối `v26.12.2601` vẫn còn ở Releases nhưng không còn
được cập nhật. Bản Windows mới sẽ ra sau, dựng từ cùng mã với bản Android.

## Kiểm tra tệp tải về

Mỗi bản phát hành có `SHA256SUMS.txt`:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

APK được ký bằng khoá phát hành của TsuMIND. Vân tay chứng chỉ ký (SHA-256), kiểm bằng `apksigner verify --print-certs <tệp>.apk`:
`62901fd86ad51dcf42396d30e4b2f5e3c02aa41091df181532ff0087543eb8b3`

## Bảo mật và giấy phép

Báo lỗ hổng bảo mật qua mục Quyền riêng tư / Liên hệ ở https://game.tsumind.com/luyen-go-phim/. Đừng đăng chi tiết lỗ hổng công khai.

Giấy phép: [MIT](LICENSE).
