# Dotify untuk Windows

Catat jam kerja Dotify langsung dari ikon di dekat jam Windows. Khusus karyawan DOT: diperlukan akun Dotify untuk masuk.

- Mulai dan hentikan timer tanpa membuka browser. Tekan `Ctrl+Alt+D` dari aplikasi mana pun.
- Lihat jam kerja hari ini, minggu ini, dan riwayatnya.
- Atur pengingat mulai dan selesai kerja.

Timer hanya berjalan kalau kamu menekannya. Dotify tidak pernah memulai atau menghentikan timer sendiri.

Hari kerja yang belum punya catatan ditandai di halaman Minggu, tetapi belum bisa diisi dari aplikasi ini.

## Memasang

Perlu Windows 10 versi 2004 atau lebih baru, 64-bit. Tidak perlu hak admin.

1. Unduh berkas `Dotify-…-Pemasang.exe` dari [rilis terbaru](https://github.com/ahmadrio/dotify-windows-release/releases/latest).
2. Buka berkasnya, lalu klik **Pasang**.
3. Dotify terbuka. Klik **Login ke Dotify**, lalu masuk dengan akun DOT-mu di browser.

**Kalau Windows menampilkan "Windows protected your PC":** pemasang ini belum memakai sertifikat Windows. Pastikan berkasnya berasal dari halaman ini. Cocokkan dulu SHA-256-nya dengan yang tertulis di halaman rilis:

```powershell
Get-FileHash "$HOME\Downloads\Dotify-*-Pemasang.exe"
```

Kalau sama, klik **More info**, lalu **Run anyway**. Kalau berbeda, hapus berkasnya dan jangan dibuka.

## Memperbarui

Unduh pemasang versi baru, lalu buka. Dotify tidak perlu dihapus dulu. Login, pengaturan, dan timer yang sedang berjalan tidak berubah.

## Menghapus

Buka **Settings → Apps → Installed apps**, cari **Dotify**, lalu pilih **Uninstall**. Login dan pengaturan di komputer ikut terhapus. Catatan jam kerjamu di server tetap ada.

Untuk Mac, lihat [dotify-mac-release](https://github.com/ahmadrio/dotify-mac-release).
