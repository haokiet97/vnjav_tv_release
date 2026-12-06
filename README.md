# VNJav — Release builds (TV + Mobile)

Signed release APKs for the VNJav client, shipped in two flavors from one codebase:

| Flavor | Package | Launcher label | OTA manifest |
| --- | --- | --- | --- |
| Android TV | `tv.vnjav` | VNJav TV | `update.json` |
| Phone / Tablet | `tv.vnjav.mobile` | VNJav | `update-mobile.json` |

🌐 **Trang tải & giới thiệu:** https://haokiet97.github.io/vnjav_tv_release/

## Latest: v1.0.6 (versionCode 7)

| File | Size | SHA-256 |
| --- | --- | --- |
| `vnjav-tv-1.0.6.apk` | 29,869,217 B (~28.5 MB) | `a1bee8fdda2e5796d6ab077be9d722b68c613d68628bc34a58c7c08df646af3f` |
| `vnjav-mobile-1.0.6.apk` | 29,942,487 B (~28.5 MB) | `a013bff97fb153271d4eea59bf06ead64c9b5eb738e875f06afbf62a77c111a7` |

- Direct download (always latest):
  - TV → https://github.com/haokiet97/vnjav_tv_release/releases/latest/download/vnjav-tv-latest.apk
  - Mobile → https://github.com/haokiet97/vnjav_tv_release/releases/latest/download/vnjav-mobile-latest.apk
  - (Bản cố định: [`vnjav-tv-1.0.6.apk`](https://github.com/haokiet97/vnjav_tv_release/releases/download/v1.0.6/vnjav-tv-1.0.6.apk) · [`vnjav-mobile-1.0.6.apk`](https://github.com/haokiet97/vnjav_tv_release/releases/download/v1.0.6/vnjav-mobile-1.0.6.apk))
- OTA manifests: [`update.json`](update.json) (TV) · [`update-mobile.json`](update-mobile.json) (Mobile)
- Checksums: `*.apk.sha256` next to each APK.

### Thay đổi v1.0.6
- **Gộp 1 trình phát (mobile):** trình phát inline ở màn chi tiết và trình phát toàn màn hình landscape
  nay là **cùng một player** — chỉ chuyển portrait ↔ landscape fullscreen, không tạo player mới, không giật,
  giữ nguyên vị trí và trạng thái phát.
- **Đầy đủ điều khiển/gesture (mobile):** toàn màn hình có seekbar, tua ±10s, tốc độ, đổi tỉ lệ, đổi server,
  tap ẩn/hiện, double-tap tua, vuốt sáng/âm lượng, giữ 2x như trước.
- Back: trong toàn màn hình → về portrait (không thoát app); back lần nữa ở portrait → thoát.

## Install

```bash
# Android TV (adb)
adb install -r vnjav-tv-1.0.6.apk

# Phone/tablet (adb)
adb install -r vnjav-mobile-1.0.6.apk
```

On Android TV you can also use the **Downloader** app (AFTVnews) with the **permanent** code **`9126217`**
(`aftv.news/9126217`) — it always serves the latest TV APK
(`releases/latest/download/vnjav-tv-latest.apk`), so the code never needs to change. Or sideload
manually: open the APK on the
device and allow "Install unknown apps" for the browser / file manager.

## Verify signature & checksum

```bash
sha256sum vnjav-tv-1.0.6.apk      # must match the table above

apksigner verify --print-certs vnjav-tv-1.0.6.apk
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
