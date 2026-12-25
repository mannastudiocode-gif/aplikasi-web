# Tampilan

Halaman harus menarik **dan** mudah dibaca. Bila keduanya bertentangan, keterbacaan menang. Warna dan huruf di bawah adalah bawaan; bila `pengaturan.md` atau instansinya punya gaya sendiri, ikuti yang itu.

## Mudah dibaca

- Teks isi 16px, teks bantu paling kecil 14px, jarak baris 1,5. Baris teks paling panjang sekitar 70 huruf.
- Kontras teks paling sedikit 4,5:1. Kuning tidak dipakai untuk teks di atas putih.
- Satu halaman satu tujuan: judul jelas, satu tombol utama, hal terpenting di layar pertama.
- Kalimat pendek dengan kata sehari-hari. Tombol menyebut tindakannya: "Simpan laporan", bukan "Submit".
- Angka rata kanan dengan lebar tetap (`font-variant-numeric: tabular-nums`). Angka besar diberi satuan dan pembanding.
- Status memakai warna dan tulisan, bukan warna saja.

## Warna dan bentuk

- Biru samudra `#0b6fa4`, `#0a4d70`, `#073850`; latar `#f3f7f9`; aksen kuning `#fbb315`. Hijau dan merah hanya untuk naik, turun, dan peringatan; status seperti Baru atau Selesai memakai biru, kuning, dan abu-abu.
- Huruf Plus Jakarta Sans, diunduh dari Google Fonts lalu disimpan di proyek; angka penting besar dan tebal.
- Kartu putih bersudut 18px, bayangan tipis, jarak lega. Satu panel utama biru tua untuk angka terpenting dan grafiknya.
- Ikon garis dalam kotak warna lembut; naik/turun berbentuk pil.
- Halaman untuk pimpinan: angka besar, kalimat pendek, tanpa tabel panjang.

## Animasi

Setiap animasi harus menjawab satu pertanyaan pengguna: apa yang baru muncul, apa yang berubah, atau ke mana isinya pergi. Bila tidak menjawab apa pun, jangan dibuat.

| Bagian | Gerak | Lama |
|---|---|---|
| Tombol, tautan, kartu yang bisa diklik | warna dan bayangan berubah, tombol sedikit mengecil saat ditekan | 150 ms |
| Menu, modal, pesan | muncul sambil bergeser sedikit dari arah pemicunya | 200 ms |
| Kartu saat halaman dibuka | muncul berurutan, naik 8–12px, jeda 40 ms, paling banyak 8 kartu pertama | 300 ms |
| Grafik | batang tumbuh atau garis tergambar, sekali | 600 ms |
| Angka utama | menghitung naik, sekali, paling banyak 4 angka | 600 ms |
| Baris yang baru disimpan | latar kuning pucat lalu memudar | 1,5 dtk |

- Untuk perpindahan dan ukuran, gerakkan `transform` dan `opacity` saja supaya ringan di HP lama; perubahan warna dan bayangan boleh pada bagian kecil. Mulai cepat lalu melambat: `cubic-bezier(.2,.8,.2,1)`.
- Isi lengkap dan angka akhir sudah ada di HTML dari server. Animasi hanya hiasan di atasnya, sehingga halaman tetap terbaca bila JavaScript gagal.
- Tidak ada gerak pada teks yang sedang dibaca, isian formulir, baris tabel kerja, dan pesan galat. Tidak ada gerak yang berulang terus, kecuali tanda sedang memuat dan gambar pembuka halaman pimpinan, yang diberi tombol berhenti.
- `prefers-reduced-motion: reduce` mematikan semua gerak; isi langsung tampil. Saat dicetak, semua animasi berada di keadaan akhir.

## Layar muat

1. **Pertama dibuka:** logo instansi, nama aplikasi, dan garis kemajuan di atas latar `#f3f7f9`. Hanya sekali per sesi (`sessionStorage`), tampil paling sedikit 0,5 detik supaya tidak berkedip, dan paling lama 1 detik walau halaman belum siap. Animasi isi (kartu, angka, grafik) baru mulai setelah layar ini hilang. Huruf Plus Jakarta dimuat lebih dulu dengan `<link rel="preload">`. Dipasang oleh JavaScript, jadi tidak pernah menutup halaman bila JavaScript gagal.
2. **Pindah halaman:** garis tipis 3px di tepi atas, muncul bila halaman berikutnya belum tampil setelah 150 ms. Halaman berganti halus dengan `@view-transition { navigation: auto; }`; peramban yang belum mendukung cukup berpindah biasa.
3. **Isi yang diambil belakangan:** kerangka abu-abu berbentuk sama dengan isi akhirnya, supaya halaman tidak melompat. Halaman yang sudah lengkap dari server tidak memakai kerangka.
4. **Tombol yang sedang bekerja:** dikunci, bertanda putar, dan tulisannya berubah, misalnya "Menyimpan…".
5. **Lebih dari 10 detik atau gagal:** tampilkan kalimat penjelasan dan tombol "Coba lagi".

Garis dan tombol harus kembali normal pada `pageshow` (tombol Kembali peramban), dan garis tidak muncul untuk unduhan, tab baru, atau tautan `#`.

## Halaman kerja

- Halaman yang dibiarkan terbuka (daftar tugas, loket, layar pantau) memperbarui isinya sendiri. Jangan mengganti isi saat tombol sedang dikirim, dan pertahankan fokus keyboard. Bila sambungan putus atau sesi habis, katakan itu dengan jelas.
- Tindakan yang mudah salah tekan, seperti "Selesai", bisa dibatalkan, dan data yang sudah selesai tetap bisa ditemukan.
- Angka yang sama dihitung dengan cara yang sama di semua halaman.
- Pesan salah tampil di dekat isiannya, dan isian yang sudah diketik tidak hilang.

## Halaman yang selalu ada

- **Masuk:** nama aplikasi, logo instansi, tombol lihat sandi, pesan salah yang jelas, dan latar biru yang menarik. Tidak ada untuk warga di aplikasi laporan.
- **Beranda:** angka terpenting, satu grafik, dan daftar yang perlu dikerjakan hari ini.
- **Halaman keadaan:** data kosong (jelaskan dan beri tombol langkah pertama), tidak ditemukan, tidak berhak, galat, dan sedang perbaikan. Semuanya sewarna dengan aplikasi dan punya jalan kembali.

## Lampiran dan HP

- Video, foto, dan dokumen dibuka dalam satu modal bersama. Isi `src` saat dibuka, lepas saat ditutup, dan sediakan tombol unduh serta "buka di tab baru" di dalamnya.
- Rapi di lebar 390px, tombol paling kecil 44px. Angka pendukung berjajar ringkas dalam satu kartu, tidak bertumpuk satu per satu, supaya daftar kerja cepat terlihat. Menu yang terbuka tidak keluar dari tepi layar, di laptop maupun HP.
- Data contoh diberi tanda jelas sebagai contoh.

## Daftar periksa

- [ ] Tangkapan layar 1366px dan 390px sudah dilihat; tidak ada gulir ke samping.
- [ ] Tujuan halaman dan tombol utamanya langsung terlihat.
- [ ] Layar logo tidak berkedip atau menumpuk dengan isi, hanya muncul sekali, dan tombol Kembali tidak meninggalkan garis muat atau tombol terkunci.
- [ ] Dengan `prefers-reduced-motion` dan dengan JavaScript dimatikan, semua isi tetap terbaca.
- [ ] Keadaan kosong, memuat, galat, dan tidak berhak sudah dicoba.
