# VNJav — Release builds (TV + Mobile)

Signed release APKs for the VNJav client, shipped in two flavors from one codebase:

| Flavor | Package | Launcher label | OTA manifest |
| --- | --- | --- | --- |
| Android TV | `tv.vnjav` | VNJav TV | `update.json` |
| Phone / Tablet | `tv.vnjav.mobile` | VNJav | `update-mobile.json` |

🌐 **Trang tải & giới thiệu:** https://haokiet97.github.io/vnjav_tv_release/

## Latest: v1.0.2 (versionCode 3)

| File | Size | SHA-256 |
| --- | --- | --- |
| `vnjav-tv-1.0.2.apk` | 3,364,604 B (3.21 MB) | `a76fcd3369688ef7f8454b4711c174c4bc64300f6f3fbebcf78241e9f818f219` |
| `vnjav-mobile-1.0.2.apk` | 3,383,798 B (3.23 MB) | `17d39fdf34b4074ec7f7344435dc3daeeaf2038c6b3f86b78d90f42ebd92903a` |

- Direct download (always latest):
  - TV → https://github.com/haokiet97/vnjav_tv_release/releases/latest/download/vnjav-tv-1.0.2.apk
  - Mobile → https://github.com/haokiet97/vnjav_tv_release/releases/latest/download/vnjav-mobile-1.0.2.apk
- OTA manifests: [`update.json`](update.json) (TV) · [`update-mobile.json`](update-mobile.json) (Mobile)
- Checksums: `*.apk.sha256` next to each APK.

### Thay đổi v1.0.2
- **Mobile — trình phát nâng cấp:** cử chỉ chạm (tap ẩn/hiện, double-tap tua ±10s, nhấn giữ 2x),
  vuốt trái = độ sáng / phải = âm lượng, tự ẩn điều khiển, tốc độ phát, tỉ lệ khung hình,
  toàn màn hình (immersive), giữ sáng màn hình.
- **Mobile — phát video ngay ở màn chi tiết:** khung 16:9 phát inline, có thanh tua; chạm để mở
  toàn màn hình (landscape) và tiếp tục đúng vị trí đang xem.
- **Tối ưu giới hạn lượt:** tái dùng token phát còn hạn, cache theo hạn token; chỉ báo "hết lượt"
  khi thực sự không còn nguồn phát.
- Ổn định build/test; đồng bộ versionCode cho OTA.

## Install

```bash
# Android TV (adb)
adb install -r vnjav-tv-1.0.2.apk

# Phone/tablet (adb)
adb install -r vnjav-mobile-1.0.2.apk
```

On Android TV you can also use the **Downloader** app (AFTVnews) with the **permanent** code **`9126217`**
(`aftv.news/9126217`) — it always serves the latest TV APK
(`releases/latest/download/vnjav-tv-latest.apk`), so the code never needs to change. Or sideload
manually: open the APK on the
device and allow "Install unknown apps" for the browser / file manager.

## Verify signature & checksum

```bash
sha256sum vnjav-tv-1.0.2.apk      # must match the table above

apksigner verify --print-certs vnjav-tv-1.0.2.apk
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
