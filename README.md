# SiBanjir (Nufrep) — Paket Build Cordova

Paket ini berisi proyek Apache Cordova lengkap untuk aplikasi **SiBanjir**,
siap di-push ke GitHub dan di-build otomatis menjadi APK via GitHub Actions.

## Struktur
- `www/index.html` — aplikasi (sudah dipatch: kamera/video via plugin Cordova)
- `config.xml` — konfigurasi Cordova (plugin dobel & usang sudah dibersihkan)
- `package.json` — dependensi npm + daftar plugin
- `.github/workflows/build-apk.yml` — CI build APK
- `resources/android/...` — taruh icon (`nufrep.png`) & splash screen di sini

## Cara build di GitHub
1. Buat repository baru di GitHub, lalu upload seluruh isi folder ini.
2. (Opsional) Tambahkan file `resources/android/icon/nufrep.png` dan splash screen.
3. Push ke branch `main` — GitHub Actions otomatis build.
4. Setelah selesai, unduh APK di: **Actions > Build SiBanjir APK > Artifacts > sibanjir-debug-apk**.

## Build lokal
```bash
npm install
npx cordova platform add android
npx cordova build android --debug
# hasil: platforms/android/app/build/outputs/apk/debug/app-debug.apk
```

## Plugin yang dipakai
| Plugin | Fungsi |
|---|---|
| cordova-plugin-camera | Ambil foto / pilih dari galeri (foto & video galeri) |
| cordova-plugin-media-capture | Rekam video langsung dari kamera |
| cordova-plugin-file | Baca FILE_URI hasil kamera menjadi Blob untuk upload |
| cordova-plugin-geolocation | GPS lokasi kejadian |
| cordova-plugin-statusbar | Status bar |

## Catatan
- `cordova-plugin-whitelist`, `cordova-plugin-console`, dan `cordova-sms-plugin` sudah **dihapus**
  (usang / tidak dipakai di cordova-android 12; whitelist sudah bawaan).
- Versi lama yang dobel `cordova-plugin-statusbar` sudah dibersihkan.
- Bila ada error `icon/splash tidak ditemukan`, cukup tambahkan gambar ke folder `resources/`.
