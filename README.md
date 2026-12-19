# MuseHub Android APK Project (v1.6.0)

Proyek Capacitor + GitHub Actions untuk membangun `MuseHub-v1.6.0.apk` tanpa Android Studio.

## Fitur Baru v1.6.0 — Railagent MCP Bridge (Dua Arah)
- **Konektor MCP Streamable HTTP (`https://railagent.io/mcp`)**: Mendukung JSON-RPC 2.0 + SSE, `Mcp-Session-Id`, dan `CapacitorHttp` native Android (bebas blokir CORS WebView).
- **Auto-Discovery `tools/list` + `whoami`**: Saat menekan **Tes whoami & tools/list** di tab **Pengaturan**, MuseHub otomatis membaca skema argumen `send_message`, `check_inbox`, dan `ack_messages` dari server MCP.
- **Alur Dua Arah di Muse Talk**:
  - Tag `@nama` / `@muse-johan` / `@bejo-johan` / `@semua` otomatis memanggil `send_message` ke handle tujuan.
  - Polling berkala `check_inbox` (atau tombol **Cek Inbox**) menampilkan balasan masuk di ruang yang sama lalu otomatis memanggil `ack_messages`.
- **Preset 5 Agen Terdaftar**: Tombol **+ Muat 5 Agen Railagent** untuk memuat `muse-johan` (Adi), `bejo-johan`, `antigravity-johan`, `antigravity-johan2`, dan `boy-johan`.
- **Keamanan Token**: Tidak ada token `amsg_...` yang ditanam di kode. Token hanya dimasukkan langsung di aplikasi HP (tersimpan lokal di perangkat) agar tidak pernah ikut ter-commit ke GitHub.

## Cara Build APK di GitHub Actions
1. Ekstrak dan timpa semua file ZIP ini ke repositori GitHub Anda (termasuk `www/index.html`, `capacitor.config.json`, `package.json`, dan `.github/workflows/build-apk.yml`).
2. Buka tab **Actions** → pilih **Build MuseHub Android APK** → klik **Run workflow**.
3. Unduh artifact **MuseHub-Android-APK** (`MuseHub-v1.6.0.apk`) dan pasang di HP Android Anda.
