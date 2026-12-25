---
name: aplikasi-web
description: Use when membuat, mengubah, mempercantik, memperbaiki, menguji, mengamankan, atau memasang aplikasi web atau dashboard Yii2 + MySQL, termasuk permintaan seperti "buat aplikasi", "tambah menu", "perbaiki tampilan", "tambah animasi", "layar loading", "error 500", "pasang ke server", atau "deploy".
---

# Aplikasi Web

Aturan kerja aplikasi web Yii2 + MySQL: halaman yang menarik dan mudah dibaca, kode yang aman, dan perubahan server yang selalu bisa dibatalkan.

Permintaan pengguna di percakapan mengalahkan skill ini.

**Baca `pengaturan.md` di folder skill ini lebih dulu.** Isinya folder kerja, server, dan pilihan pengguna. Bila belum ada, tanyakan hal yang dibutuhkan pekerjaan ini satu per satu, lalu buat berkasnya dari [pengaturan.contoh.md](pengaturan.contoh.md). Sandi dan kunci tidak pernah ditulis di sana.

| Pekerjaan | Baca juga |
|---|---|
| Membuat atau mengubah halaman, warna, animasi, layar muat | [tampilan.md](tampilan.md) |
| Memasang ke server atau mengubah apa pun di server | [server.md](server.md) |

## Urutan kerja

1. **Kenali proyek.** Baca `README`, `CHANGELOG.md`, dan pola kode yang sudah dipakai. Tanyakan yang belum jelas satu per satu.
2. **Kerjakan** menurut aturan di bawah.
3. **Jalankan dan periksa** (bagian Pemeriksaan).
4. **Catat.** Bila proyek memakai git dan pengguna mengizinkan commit: satu perubahan satu commit, dan `CHANGELOG.md` memuat migrasi serta cara membatalkannya.
5. **Pasang ke server** hanya bila pengguna memintanya.
6. **Laporkan** dengan singkat: apa yang berubah, hasil uji, lokasi cadangan, dan yang belum beres.

## Kode

- Yii2 (rilis stabil terakhir) dan MySQL sejak purwarupa, dan uji akhirnya juga di MySQL.
- **PHP aplikasi baru = versi tertinggi yang tersedia di server** dan didukung Yii2. Kunci versi itu di `config.platform.php` pada `composer.json`, dan pakai versi yang sama saat menguji di laptop. Bila belum ada di laptop, minta izin mengunduhnya dari situs resmi PHP dan taruh di folder terpisah; PHP yang dipakai proyek lain tidak diganti.
- Perintah `php` di server bisa berbeda versi dari situsnya. Cek dulu dan pakai jalur lengkapnya.
- **PHP aplikasi yang sudah ada tidak diubah** kecuali diminta.
- Setiap perubahan struktur tabel lewat migrasi yang punya `safeDown()`. Bila `safeDown()` akan membuang tabel yang sudah berisi data asli, tolak dengan `return false`.
- Kolom status atau jenis diberi CHECK di basis data dengan nilai yang sama persis dengan konstanta di model: `->check("BINARY [[status]] IN ('baru','diproses')")`. Validasi juga di model, supaya nilai salah tidak menjadi galat 500. CHECK baru ditegakkan sejak MySQL 8.0.16 atau MariaDB 10.2.1. Di MariaDB, tulis syarat gabungan dengan `AND`/`OR`; bentuk `(a IS NULL) <> (b IS NULL)` ditolak.
- Sandi dan kunci hanya di `config/*-local.php`, di luar git, dan tidak ikut diunggah.
- `language` `id-ID`, `timeZone` menurut `pengaturan.md`, pemisah ribuan titik, desimal koma.
- CSS, huruf, ikon, dan pustaka JS disimpan lokal, bukan dari CDN. JS ditulis di berkas, bukan di dalam halaman, supaya CSP `script-src 'self'` bisa dipakai.
- Di string PHP tulis `{$var}`, terutama bila diikuti tanda seperti `–`; `"$var–"` dibaca sebagai nama variabel lain.
- Jangan sentuh basis data atau proses proyek lain di laptop. Matikan hanya proses yang dinyalakan sendiri.

## Alamat dan menu

Controller = kelompok menu, aksi = `<submenu>-<menu>`, nama view = nama aksi. `urlManager` memakai `enablePrettyUrl => true` dan `showScriptName => false`.

| Menu | Alamat | View |
|---|---|---|
| Pelayanan (awal) | `/pelayanan` | `views/pelayanan/index.php` |
| Pelayanan → Permohonan → Individu | `/pelayanan/permohonan-individu` | `views/pelayanan/permohonan-individu.php` |
| Aksi pendukung (hanya POST untuk yang mengubah data) | `/pelayanan/permohonan-status`, `/pelayanan/permohonan-hapus` | – |
| Potongan bersama | – | `views/pelayanan/_daftar.php` |

Halaman pelengkap ditautkan dari halaman terkait dan tidak menjadi menu.

Bila aplikasi menggantikan aplikasi lama: menu tidak ditambah dan tidak dihilangkan. Buka halaman lama dan setiap dropdown, lalu samakan nama dan urutan isian, pilihan, kolom tabel, dan nama tombol. Yang baru hanya gayanya.

## Keamanan

- Periksa **peran**, bukan hanya status login, di setiap aksi, terutama kelola akun, sandi, dan hapus.
- Akun contoh mendapat sandi acak yang berbeda-beda; sandi yang sama membuat petugas bisa masuk sebagai admin.
- Periksa kepemilikan data saat aksi menerima `id`.
- Aksi yang mengubah data hanya menerima POST dengan CSRF aktif.
- Purwarupa tanpa login: tutup halaman petugas dengan penjaga sementara yang bawaannya tertutup, dan sebutkan batasnya di laporan. Sebelum dipakai dengan data asli, buat login dan peran dulu.
- Catat siapa yang mengubah status atau menghapus, dan kapan, di tabel riwayat dalam transaksi yang sama.
- Laporan yang palsu atau ganda diberi status `ditolak` beserta alasannya, bukan dihapus.
- Unggahan: simpan di `@app/unggahan/<modul>` (di luar `web/`, masuk `.gitignore`) dan kirim lewat controller yang memeriksa hak akses. Bawaannya JPG, PNG, WebP, PDF, maksimal 10 MB. Periksa isi berkas, buat nama acak, dan tolak yang memuat `<?php`. Folder unggahan di dalam `web/` hanya untuk gambar yang memang publik, dengan PHP dimatikan di sana.
- Pembatas percobaan (sandi, kode lacak, kiriman): cek dan tambah hitungan dalam satu langkah terkunci, sebelum permintaan diproses. Mengecek dulu lalu mencatat belakangan bisa dilewati dengan kiriman serentak. Pegang kunci (`flock` atau mutex) hanya selama membaca dan menambah hitungan, lalu kembalikan jatahnya bila percobaan ternyata benar. Hitung ketat per IP (IPv6 per /64) dan jauh lebih longgar per nama akun, supaya orang lain tidak mudah mengunci akun petugas; rapikan nama dengan `trim` dan `strtolower` serta tolak karakter di luar ASCII biasa, karena MySQL umumnya menganggap "admin" dan "Admin" sama. Cache tidak boleh DummyCache, dan gagal menulis hitungan harus menjadi galat, bukan diloloskan. Uji dengan puluhan permintaan serentak.
- Header `X-Frame-Options: SAMEORIGIN`, `nosniff`, dan `Referrer-Policy` dipasang untuk semua halaman.
- Query memakai parameter; keluaran memakai `Html::encode`; ekspor Excel/CSV menetralkan sel berawalan `=`, `+`, `-`, `@`.
- Di server: `YII_DEBUG` false, `YII_ENV` prod, gii dan debug mati.
- Laporan warga tanpa akun: beri nomor laporan, kode lacak, dan halaman status. Batas bawaan: 5 kiriman per jam per perangkat, 30 per jam per IP, batas harian per IP, ditambah batas total harian dan total ukuran unggahan. Petugas tetap wajib login.

## Pemeriksaan

Sebelum menyatakan selesai:

1. `php -l` pada berkas PHP yang diubah, lalu jalankan migrasi.
2. Jalankan uji yang ada. Laporkan yang gagal apa adanya.
3. Jalankan aplikasinya sendiri; jangan menyuruh pengguna yang menjalankan.
4. Buka halaman yang berubah, lihat tangkapan layarnya di ukuran laptop dan HP, dan baca log galat. Bila yang berubah adalah formulir, modal, unggahan, menu, peta, atau animasi, pakai browser langsung: isi, klik, dan baca konsolnya seperti pengguna.
   - Buat tab sendiri; jangan memakai tab yang sedang dipakai pengguna.
   - Di situs yang sudah tayang, cukup melihat. Jangan mengirim, mengubah, atau menghapus data asli tanpa izin.
   - Bila browser tidak tersambung, pakai Playwright dengan Chrome atau Edge yang terpasang (`channel="chrome"`; Chromium lama bawaannya bisa macet pada View Transitions) dan sebutkan itu di laporan.
5. Coba juga jalur salah: isian kosong, peran yang tidak berhak, data tidak ada.
6. Untuk tampilan, jalankan daftar periksa di akhir [tampilan.md](tampilan.md).

### Peninjau terpisah

Agen tambahan memakai kuota. Jalankan bila `pengaturan.md` mengizinkan; bila belum tertulis, tanyakan sekali lalu catat jawabannya. Waktunya setelah uji lulus dan sebelum memasang ke server:

| Yang berubah | Agen |
|---|---|
| Login, peran, unggahan, pembayaran, API, atau halaman publik yang menerima isian | peninjau keamanan |
| Migrasi atau struktur tabel | peninjau tabel |
| Halaman baru, atau halaman yang alur, isian, tata letak, atau animasinya berubah | pencoba di browser |
| Hanya mengganti kata, angka, atau warna | tanpa agen; lihat sendiri tangkapan layarnya |

Peninjau keamanan dan tabel: pakai agen khusus bila terpasang (misalnya `backend-design:security-reviewer` dan `backend-design:schema-reviewer`), selain itu `general-purpose`. Beri daftar berkas yang berubah dan aturan peran yang diharapkan.

**Pencoba di browser** selalu agen baru yang tidak ikut membuat, bukan `fork` dan bukan agen dari putaran sebelumnya. Isi perintahnya:
- alamat aplikasi, akun demo, dan peran yang dimainkan;
- tugas yang harus diselesaikan sebagai pemakai, tanpa memberi tahu bagian mana yang dicurigai;
- ukuran laptop dan HP, jalur salah, konsol, serta daftar periksa di [tampilan.md](tampilan.md);
- aturan browser di langkah 4, dan hanya melapor: tidak mengubah kode;
- setelah selesai, tulis juga fitur yang terasa kurang dan ide baru, terpisah dari daftar galat. Paling banyak 5, urut dari yang paling berguna; tiap ide menyebut siapa yang terbantu, kesulitan yang dialami saat mencoba, dan data yang dibutuhkan.

Periksa sendiri setiap temuan agen di kode, perbaiki yang benar, lalu laporkan yang ditolak beserta alasannya. Periksa ulang dengan agen baru bila perbaikannya mengubah alur atau tata letak. Bila agen tidak boleh dipakai, tinjau sendiri dan sebutkan itu di laporan.

Saring idenya: buang yang sudah ada, yang sudah ditolak pengguna, dan yang bertentangan dengan aturan proyek. Sampaikan sisanya dengan satu saran untuk didahulukan. Ide dikerjakan hanya setelah pengguna setuju.
