# MuseHub Android APK Project (Capacitor + GitHub Actions)

Paket proyek ini membungkus aplikasi web **MuseHub** (`www/index.html`) menjadi aplikasi Android (`.apk`) secara otomatis melalui **GitHub Actions** — tanpa perlu menginstal Android Studio di laptop/PC.

## Cara Build `.apk` Otomatis di GitHub (Gratis)

1. Ekstrak file ZIP ini di komputer atau HP Anda.
2. Buat repositori baru di [GitHub](https://github.com/new) (boleh **Private** maupun **Public**).
3. Unggah **semua file dan folder** hasil ekstrak (termasuk folder `.github/workflows/build-apk.yml` dan `www/index.html`) ke repositori tersebut.
   > **Tips:** Jika mengunggah lewat browser, pastikan folder `.github/workflows/build-apk.yml` ikut terunggah, atau buat file `.github/workflows/build-apk.yml` langsung di GitHub lalu tempel isinya.
4. Buka tab **Actions** di repositori GitHub Anda.
5. Pilih workflow **Build MuseHub Android APK** (jika belum berjalan otomatis, klik **Run workflow**).
6. Tunggu ±2–3 menit sampai status berubah menjadi centang hijau (✓).
7. Klik hasil build yang selesai, gulir ke bagian **Artifacts**, lalu unduh **MuseHub-Android-APK**.
8. Ekstrak file ZIP artifact tersebut di HP Android Anda dan instal `MuseHub-v1.3.0.apk`. *(Aktifkan izin "Instal dari sumber tidak dikenal" jika diminta Android).*

## Cara Update Tampilan / Fitur di Masa Depan

- Cukup ganti file `www/index.html` dengan versi terbaru, lalu commit ke branch `main`. GitHub Actions akan otomatis membangun ulang `.apk` baru untuk Anda.

## Build Lokal (Opsional jika punya Node.js & Android SDK)

```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```

File `.apk` akan muncul di `android/app/build/outputs/apk/debug/app-debug.apk`.
