# VNJav — Release builds (TV + Mobile)

Signed release APKs for the VNJav client, shipped in two flavors from one codebase:

| Flavor | Package | Launcher label | OTA manifest |
| --- | --- | --- | --- |
| Android TV | `tv.vnjav` | VNJav TV | `update.json` |
| Phone / Tablet | `tv.vnjav.mobile` | VNJav | `update-mobile.json` |

🌐 **Trang tải & giới thiệu:** https://haokiet97.github.io/vnjav_tv_release/

## Latest: v1.0.5 (versionCode 6)

| File | Size | SHA-256 |
| --- | --- | --- |
| `vnjav-tv-1.0.5.apk` | 29,869,217 B (~28.5 MB) | `dfe5eba0a235a1a912f1f43f4c498c3446952da3ad200d100bd30bdc45679d4a` |
| `vnjav-mobile-1.0.5.apk` | 29,941,943 B (~28.5 MB) | `e914902043974e4d89a3953ce118427939fb3f3e12ae9e9fb3c480ece0f8608b` |

- Direct download (always latest):
  - TV → https://github.com/haokiet97/vnjav_tv_release/releases/latest/download/vnjav-tv-latest.apk
  - Mobile → https://github.com/haokiet97/vnjav_tv_release/releases/latest/download/vnjav-mobile-latest.apk
  - (Bản cố định: [`vnjav-tv-1.0.5.apk`](https://github.com/haokiet97/vnjav_tv_release/releases/download/v1.0.5/vnjav-tv-1.0.5.apk) · [`vnjav-mobile-1.0.5.apk`](https://github.com/haokiet97/vnjav_tv_release/releases/download/v1.0.5/vnjav-mobile-1.0.5.apk))
- OTA manifests: [`update.json`](update.json) (TV) · [`update-mobile.json`](update-mobile.json) (Mobile)
- Checksums: `*.apk.sha256` next to each APK.

### Thay đổi v1.0.5
- **Popup khởi động lại Tor khi hết lượt:** khi hết 5 lượt xem (gate key theo IP) và đang bật mint qua Tor,
  app hiện popup hỏi có khởi động lại Tor để lấy lượt mới. Bấm xác nhận → app tự restart Tor, chờ kết nối
  tới exit IP mới rồi **tự động phát lại** trên IP mới — không cần vào Cài đặt thủ công.
- Hết lượt khi **tắt** mint qua Tor → vẫn hiện thông báo cũ (không popup).

## Install

```bash
# Android TV (adb)
adb install -r vnjav-tv-1.0.5.apk

# Phone/tablet (adb)
adb install -r vnjav-mobile-1.0.5.apk
```

On Android TV you can also use the **Downloader** app (AFTVnews) with the **permanent** code **`9126217`**
(`aftv.news/9126217`) — it always serves the latest TV APK
(`releases/latest/download/vnjav-tv-latest.apk`), so the code never needs to change. Or sideload
manually: open the APK on the
device and allow "Install unknown apps" for the browser / file manager.

## Verify signature & checksum

```bash
sha256sum vnjav-tv-1.0.5.apk      # must match the table above

apksigner verify --print-certs vnjav-tv-1.0.5.apk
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
