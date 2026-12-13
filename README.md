# Billing Wifiku

Aplikasi billing pelanggan WiFi (Capacitor, Android).

## Cara build APK lewat GitHub
1. Buat repository baru di GitHub, lalu upload seluruh isi folder ini (termasuk folder `.github`).
2. Buka tab **Actions**. Build jalan otomatis setiap push, atau klik **Build APK → Run workflow**.
3. Setelah selesai (sekitar 5–8 menit), buka run-nya dan unduh **Billing-Wifiku-APK** di bagian *Artifacts*.
4. Ekstrak zip-nya, lalu pasang `Billing-Wifiku.apk` di HP (izinkan "pasang dari sumber tidak dikenal").

## Mengubah aplikasi
Semua kode aplikasi ada di `www/index.html`. Ikon ada di folder `assets/`.

## Printer thermal 58 mm (Blueprint Eco 58)
Di aplikasi: **Pengaturan → Printer → Cari printer**, pilih printer dari daftar (jika diminta PIN: 0000 atau 1234).
Izinkan akses Bluetooth/lokasi saat diminta. Memakai Bluetooth klasik (SPP) lewat plugin `@e-is/capacitor-bluetooth-serial`.
