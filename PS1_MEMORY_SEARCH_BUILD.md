# PS1 Memory Search — build tanpa PC

Branch kerja: `feature/ps1-memory-search`

Workflow GitHub Actions sudah disiapkan. Untuk memulai build dari Android:

1. Unduh arsip `ps1-memory-search-patch.zip` yang disediakan di percakapan ini.
2. Buka repositori Lemuroid pada branch `feature/ps1-memory-search`.
3. Pilih **Add file → Upload files**.
4. Unggah arsip itu ke direktori utama repositori dengan nama persis `ps1-memory-search-patch.zip`, lalu commit ke branch fitur ini.
5. Buka tab **Actions**. Workflow **Build PS1 Memory Search APK** akan berjalan otomatis setelah arsip masuk.
6. Jika build berhasil, unduh artifact `lemuroid-ps1-memory-search-debug` dari halaman run tersebut.

Fitur ini ditambahkan ke Lemuroid dan hanya ditampilkan saat game PS1 memakai core PCSX-ReARMed. Ini bukan patch untuk ePSXe. Build yang dihasilkan adalah APK debug dan belum dianggap tervalidasi di perangkat sampai dipasang dan diuji.
