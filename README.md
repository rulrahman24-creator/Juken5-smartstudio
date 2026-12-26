# JukenSmartStudio v2.0 (Dual Bluetooth: BRT JUKEN + BE_SCANNER O2)

Proyek resmi **JukenSmartStudio** (`com.jukensmart.studio`) yang di-upgrade langsung agar mendukung:
1. **Protokol Read-Only Juken 5+ (`1609` / `160A` / `160B`)** lewat BT SPP (`26:03:02:01:A6:2A`) & USB OTG (FTDI/CH340).
2. **Dual Bluetooth serentak ke `BE_SCANNER` (`68:09:47:5F:30:5A`)** untuk membaca `O2 VOLT`, `O2 STFT`, dan tegangan aki asli secara real-time.
3. **UI Live Tuning Speedo + GPS Speedometer** (Tachometer Arc 0–10.000 RPM, Shift Warning, TPS Bar, Spektrum O2/AFR, 6 Gauge Tiles, Tandai Titik Berebet, Shortcut ke Juken 5+).
4. **AFR Matrix 21×61 + Data Logger CSV Gabungan** (tersimpan di `Downloads/JukenSmartStudio/` & tombol Share CSV, plus tombol `COPY FC 21x61` & `SAVE .TSV`).
5. **Auto-Build APK di GitHub Actions** (`.github/workflows/build-apk.yml`) → langsung menghasilkan artifact **`JukenSmartStudio-debug-apk`** (`app-debug.apk`).

## Cara Build APK Lewat GitHub (Langsung dari HP / Browser)
1. Ekstrak **`JukenSmartStudio-GitHub-Ready.zip`**.
2. Upload/timpa seluruh isi folder `JukenSmartStudio/` (termasuk folder `.github/workflows/build-apk.yml`) ke repository GitHub `JukenSmartStudio` kamu.
3. Buka tab **Actions** di GitHub → klik workflow **Build JukenSmartStudio Debug APK** (otomatis jalan saat push, atau klik **Run workflow**).
4. Tunggu ~2–3 menit sampai hijau → scroll ke bawah bagian **Artifacts** → unduh **`JukenSmartStudio-debug-apk`** lalu ekstrak dan install `app-debug.apk` di HP.
