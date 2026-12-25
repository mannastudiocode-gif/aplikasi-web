# Skill aplikasi-web

Aturan kerja Claude Code untuk membuat, memeriksa, dan memasang aplikasi web Yii2 + MySQL. Semua aturannya berbahasa Indonesia.

## Memasang

Perlu Claude Code dan Git. Untuk membuat aplikasinya, laptop juga perlu PHP, Composer, dan MySQL; untuk memasang ke server, kunci SSH.

Di Command Prompt Windows:

```
git clone https://github.com/mannastudiocode-gif/aplikasi-web.git "%USERPROFILE%\.claude\skills\aplikasi-web"
```

Di Mac atau Linux:

```
git clone https://github.com/mannastudiocode-gif/aplikasi-web.git ~/.claude/skills/aplikasi-web
```

Setelah itu:
1. Salin `pengaturan.contoh.md` menjadi `pengaturan.md` di folder yang sama, lalu isi. Jangan menulis sandi di sana.
2. Buka sesi Claude Code baru.
3. Minta seperti biasa, misalnya "buatkan aplikasi antrean", atau ketik `/aplikasi-web`.

## Memperbarui

Jalankan `git pull` di folder skill. `pengaturan.md` milik Anda tidak ikut berubah.

## Isi

| Berkas | Isi |
|---|---|
| `SKILL.md` | Aturan utama: urutan kerja, kode, menu, keamanan, pemeriksaan |
| `tampilan.md` | Keterbacaan, warna, animasi, layar muat, tampilan HP |
| `server.md` | Cadangan dan pemasangan ke server |
| `pengaturan.contoh.md` | Isian folder, server, dan izin |

## Perlu diketahui

- Pemeriksaan di browser memerlukan ekstensi Claude in Chrome atau Playwright.
- Agen peninjau menambah pemakaian kuota. Bisa dimatikan di `pengaturan.md`.

## Lisensi

[MIT](LICENSE). Bebas dipakai, diubah, dan dibagikan selama pemberitahuan hak ciptanya disertakan.
