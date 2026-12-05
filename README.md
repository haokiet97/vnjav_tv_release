# VNJav TV — Release builds

Signed release APKs for the Android TV client (`tv.vnjav`).

## Latest: v1.0.0
- APK: `apk/vnjav-tv-1.0.0.apk` (signed, R8-minified, v2 scheme)
- Checksum: `apk/vnjav-tv-1.0.0.apk.sha256`
- OTA manifest: `update.json`

## Install
```bash
adb install -r apk/vnjav-tv-1.0.0.apk
```

## Verify signature
```bash
apksigner verify --print-certs apk/vnjav-tv-1.0.0.apk
# CN=VNJav, OU=Release, O=VNJav
# SHA-256: c576d58835dd90502e0b9a34ea27c0b43caba6ae85b10fa4415abe0e23188287
```

> Keystore is NOT stored in this repo.
