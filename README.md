# VNJav — Release builds (TV + Mobile)

Signed release APKs for the VNJav client, shipped in two flavors from one codebase:

| Flavor | Package | Launcher label | OTA manifest |
| --- | --- | --- | --- |
| Android TV | `tv.vnjav` | VNJav TV | `update.json` |
| Phone / Tablet | `tv.vnjav.mobile` | VNJav | `update-mobile.json` |

🌐 **Trang tải & giới thiệu:** https://haokiet97.github.io/vnjav_tv_release/

## Latest: v1.0.4 (versionCode 5)

| File | Size | SHA-256 |
| --- | --- | --- |
| `vnjav-tv-1.0.4.apk` | 29,866,125 B (~28.5 MB) | `db6a1877e916b6f40f8fb2b00f9831fd1ff310d41eb1ce1df15f769ad16abcf1` |
| `vnjav-mobile-1.0.4.apk` | 29,922,471 B (~28.5 MB) | `79061493b397543a921771469339f3addba06f30c3a40ca4ae9bd7b9dbbc7a77` |

- Direct download (always latest):
  - TV → https://github.com/haokiet97/vnjav_tv_release/releases/latest/download/vnjav-tv-latest.apk
  - Mobile → https://github.com/haokiet97/vnjav_tv_release/releases/latest/download/vnjav-mobile-latest.apk
  - (Bản cố định: [`vnjav-tv-1.0.4.apk`](https://github.com/haokiet97/vnjav_tv_release/releases/download/v1.0.4/vnjav-tv-1.0.4.apk) · [`vnjav-mobile-1.0.4.apk`](https://github.com/haokiet97/vnjav_tv_release/releases/download/v1.0.4/vnjav-mobile-1.0.4.apk))
- OTA manifests: [`update.json`](update.json) (TV) · [`update-mobile.json`](update-mobile.json) (Mobile)
- Checksums: `*.apk.sha256` next to each APK.

### Thay đổi v1.0.4
- **Đăng nhập / Đăng ký (mobile):** tài khoản vnjav (đăng nhập, đăng ký, khôi phục phiên, ghi nhớ đăng
  nhập 1 chạm, đăng xuất). Mở từ icon **Tài khoản** ở Home hoặc mục **Tài khoản** trong Cài đặt.
- **Màn chi tiết:** giữ **màn hình sáng** khi xem video (không tự khoá sau một lúc) + thêm
  **nút tua ±10 giây** (⏪/⏩) quanh nút phát/tạm dừng.
- **Fix mint khi tắt Tor:** khi Tor tắt, mint token qua IP nhà bình thường (trước đây có thể bị chặn).
- Ký cùng chứng chỉ `CN=VNJav` → OTA cập nhật không lỗi chữ ký.

## Install

```bash
# Android TV (adb)
adb install -r vnjav-tv-1.0.4.apk

# Phone/tablet (adb)
adb install -r vnjav-mobile-1.0.4.apk
```

On Android TV you can also use the **Downloader** app (AFTVnews) with the **permanent** code **`9126217`**
(`aftv.news/9126217`) — it always serves the latest TV APK
(`releases/latest/download/vnjav-tv-latest.apk`), so the code never needs to change. Or sideload
manually: open the APK on the
device and allow "Install unknown apps" for the browser / file manager.

## Verify signature & checksum

```bash
sha256sum vnjav-tv-1.0.4.apk      # must match the table above

apksigner verify --print-certs vnjav-tv-1.0.4.apk
# Signer #1 certificate DN: CN=VNJav, OU=Release, O=VNJav, L=Hanoi, C=VN
# Signer #1 certificate SHA-256 digest: c576d58835dd90502e0b9a34ea27c0b43caba6ae85b10fa4415abe0e23188287
```

Both flavors are signed with the **same** release certificate. OTA updates require a matching
signature, so a forged APK cannot upgrade over an install.

> The keystore is NOT stored in this repository.

## Repo layout

```
index.html            # landing / download page (GitHub Pages root)
share.png             # OpenGraph share image
update.json           # OTA manifest — Android TV
update-mobile.json    # OTA manifest — Mobile
apk/                  # mirrored signed APKs + .sha256
LICENSE               # MIT
```

## Release convention (stable Downloader code)

Every release must upload, **in addition** to the versioned APKs, fixed-name assets with identical
contents:

- `vnjav-tv-latest.apk` (+ `.sha256`)
- `vnjav-mobile-latest.apk` (+ `.sha256`)

This keeps `https://github.com/haokiet97/vnjav_tv_release/releases/latest/download/vnjav-tv-latest.apk`
pointing at the newest TV build, so the permanent Downloader code **9126217** (`aftv.news/9126217`)
keeps working across versions without creating a new code.

## License

MIT — see [LICENSE](LICENSE).
