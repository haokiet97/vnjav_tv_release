# VNJav — Release builds (TV + Mobile)

Signed release APKs for the VNJav client, shipped in two flavors from one codebase:

| Flavor | Package | Launcher label | OTA manifest |
| --- | --- | --- | --- |
| Android TV | `tv.vnjav` | VNJav TV | `update.json` |
| Phone / Tablet | `tv.vnjav.mobile` | VNJav | `update-mobile.json` |

🌐 **Trang tải & giới thiệu:** https://haokiet97.github.io/vnjav_tv_release/

## Latest: v1.0.1 (versionCode 2)

| File | Size | SHA-256 |
| --- | --- | --- |
| `vnjav-tv-1.0.1.apk` | 3,360,908 B (3.21 MB) | `0fcdd5d66d1f1ad0165de4f556f76a575648499d4acaee767c61ccef6abf485a` |
| `vnjav-mobile-1.0.1.apk` | 3,335,733 B (3.18 MB) | `a3d0749e6837680542ce16ac72d133d8cb32074a7e4b285ddb8c3466ac28fb0f` |

- Direct download (always latest):
  - TV → https://github.com/haokiet97/vnjav_tv_release/releases/latest/download/vnjav-tv-1.0.1.apk
  - Mobile → https://github.com/haokiet97/vnjav_tv_release/releases/latest/download/vnjav-mobile-1.0.1.apk
- OTA manifests: [`update.json`](update.json) (TV) · [`update-mobile.json`](update-mobile.json) (Mobile)
- Checksums: `*.apk.sha256` next to each APK.

## Install

```bash
# Android TV (adb)
adb install -r vnjav-tv-1.0.1.apk

# Phone/tablet (adb)
adb install -r vnjav-mobile-1.0.1.apk
```

Or sideload manually: open the APK on the device and allow "Install unknown apps" for the
browser / file manager.

## Verify signature & checksum

```bash
sha256sum vnjav-tv-1.0.1.apk      # must match the table above

apksigner verify --print-certs vnjav-tv-1.0.1.apk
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

## License

MIT — see [LICENSE](LICENSE).
