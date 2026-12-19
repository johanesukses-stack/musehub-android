# MuseHub Android APK Project (v1.5.0)

Proyek Capacitor + GitHub Actions untuk membangun `MuseHub-v1.5.0.apk` tanpa perlu menginstal Android Studio di laptop.

## Fitur Baru v1.5.0
- **Tab Browser Multi-Akun**: Login ke halaman web **Muse** dan AI lain (Gemini, ChatGPT, Claude, DeepSeek, Grok, Perplexity) langsung dari dalam aplikasi.
- **Native Chrome Custom Tab (`@capacitor/browser`)**: Tombol **Buka In-App** membuka sesi login di Chrome Custom Tab Android agar cookie & login Google/Muse tersimpan aman (mengatasi blokir *iframe* dari situs besar).
- **Status Per-Akun**: Simpan URL login web per akun dan tandai status **Web Login** yang langsung tampil di kartu akun beranda.
- **100% Self-Contained UI**: Seluruh CSS, ikon SVG, dan grafik tertanam langsung di `www/index.html` tanpa bergantung pada CDN eksternal.

## Cara Build APK di GitHub Actions
1. Ekstrak seluruh isi ZIP ini ke repositori GitHub Anda (timpa file lama termasuk `package.json`, `www/index.html`, dan `.github/workflows/build-apk.yml`).
2. Buka tab **Actions** → pilih **Build MuseHub Android APK** → klik **Run workflow**.
3. Setelah selesai, unduh artifact **MuseHub-Android-APK** (`MuseHub-v1.5.0.apk`) dan pasang di HP Android Anda.

## Catatan Keamanan
- Jangan memasukkan kata sandi Muse ke situs pihak ketiga tidak resmi. Gunakan URL resmi Muse atau Chrome Custom Tab (**Buka In-App**) saat login.
