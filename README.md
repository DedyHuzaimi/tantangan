# 730 Hari Countdown (PWA)

## Isi
- `index.html`: aplikasi countdown.
- `manifest.webmanifest`: metadata instalasi PWA.
- `sw.js`: service worker untuk cache/offline.
- `icon.svg`: ikon aplikasi.

## Cara menjalankan
1. Ekstrak ZIP.
2. Upload seluruh isi folder ke hosting yang mendukung HTTPS (contoh: GitHub Pages, Netlify, atau hosting web).
3. Buka URL HTTPS dari Chrome Android.
4. Pilih menu browser > **Tambahkan ke layar utama** / **Install app**.
5. Tekan **Aktifkan pengingat** dan izinkan notifikasi.

## Batasan notifikasi
Versi ini meminta izin notifikasi dan mencoba mengirim notifikasi ketika halaman masih berjalan tepat pukul 08.00 WIB. Browser/Android dapat menangguhkan halaman di latar belakang, sehingga ini bukan jaminan pengingat harian saat aplikasi tertutup. Untuk push notification yang benar-benar terjadwal dari server, perlu backend (misalnya Firebase Cloud Messaging) dan scheduler.
