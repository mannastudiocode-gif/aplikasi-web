# Memasang ke server

Alamat, akun, dan susunan folder ada di `pengaturan.md`. Pasang hanya bila pengguna memintanya.

1. **Izin masuk.** Pakai kunci SSH. Jangan meminta sandi lewat chat dan jangan membacanya dari berkas. Bila kunci tidak bisa dipakai, pengguna menjalankan skripnya sendiri.
2. **Bandingkan.** Cocokkan md5 berkas server dan lokal. Bila server lebih baru, tarik dulu ke lokal.
3. **Cadangkan** kode, dan basis data bila ada migrasi atau perubahan data. Unduh ke folder cadangan di laptop dengan nama `<aplikasi>-<tanggal>-<perubahan>`, lalu uji arsipnya (`gzip -t`). Tanpa cadangan yang teruji, jangan lanjut.
4. **Pasang.** Pakai skrip pasang milik proyek bila ada. Bila tidak ada, unggah hanya berkas yang berubah: taruh di folder sementara server, periksa `php -l` dengan versi PHP situsnya, lalu pindahkan sekaligus. Bila ada migrasi, jalankan `<jalur php situs> yii migrate` setelah berkas dipindahkan.
5. **Periksa** situsnya: halaman utama, halaman yang berubah, dan log galat. Bila rusak, pulihkan dari cadangan dulu, baru cari sebabnya.
6. **Laporkan** berkas yang dipasang dan lokasi cadangannya.

Jebakan yang sering terjadi:
- Header CSP di `web/.htaccess` bisa menimpa `config/web.php`; ubah keduanya bersamaan.
- Git Bash di Windows mengubah jalur `/home/...`; pakai PowerShell atau `MSYS_NO_PATHCONV=1`.
- Folder unggahan di server berisi berkas asli pengguna; jangan tertimpa, terhapus, atau terlewat dari cadangan.
- Di hosting bersama, `exec()` dan crontab sering mati; cek dulu sebelum membuat tugas berkala.
- Skrip yang hanya menimpa meninggalkan berkas lama yang sudah dihapus di laptop.
- Uji di situs yang tayang tidak boleh mengunci akun atau alamat pengguna; pakai nama uji dan sesedikit mungkin percobaan.
