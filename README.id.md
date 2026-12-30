# Visual Value

[繁體中文](README.md) · [English](README.en.md) · **Bahasa Indonesia** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

Kumpulan skill Codex sumber terbuka untuk konsultan merek, desainer, dan tim pemasaran. Susun panduan merek dari materi klien, rencanakan seri konten, lalu gunakan Canva MCP bila perlu untuk membuat dan meninjau desain.

[Unduh ZIP](https://github.com/Josh404DR/visual-value/archive/refs/heads/main.zip) · [Berkontribusi](CONTRIBUTING.md) · [Pertanyaan dan saran](https://github.com/Josh404DR/visual-value/issues)

## Mengembangkan desain dari referensi

- **Reference Match** — Buat 1 gambar sesuai gaya referensi atau 2 untuk perbandingan
- **Creative Exploration** — Jelajahi 8 gaya dalam gambar terpisah
- **Campaign Series** — Kembangkan gaya pilihan menjadi 6 gambar secara bawaan, biasanya 6–12

> $visual-value Foto 1 adalah produk saya. Tiru pencahayaan dari belakang pada foto 2. Buat 8 desain untuk feed Instagram. Jawab dalam bahasa Indonesia dan gunakan judul berbahasa Inggris.

> Gabungkan pencahayaan desain 3 dengan tipografi desain 7 untuk 4 Instagram Story.

**Pertanyaan untuk klien**

Siapa target audiensnya dan tindakan apa yang Anda harapkan dari mereka? Mohon kirim foto produk, referensi beserta detail yang Anda sukai, platform, ukuran, jumlah desain, bahasa teks, materi wajib dan hal yang perlu dihindari.

## Mulai di sini

Unduh dan ekstrak ZIP atau jalankan perintah berikut.

```sh
git clone https://github.com/Josh404DR/visual-value.git
cd visual-value
```

Lampirkan foto produk dan katakan “Bantu carikan ide.” Gambar dibuat langsung. Pertanyaan hanya diajukan jika informasi penting kurang. Hubungkan Canva saat perlu desain yang bisa diedit.

Buka folder proyek yang berisi `AGENTS.md` di Codex. Coba perintah ini tanpa data klien atau akun Canva.

> $visual-value Gunakan merek fiktif di examples/print-club.md untuk merencanakan tiga konten visual. Tuliskan judul, komposisi, daftar foto yang diperlukan, dan informasi yang belum tersedia untuk setiap konten. Jangan buat gambarnya dulu.

Jika skill tidak muncul, pastikan folder tersembunyi `.agents` ikut diekstrak, lalu buka kembali proyek. Anda juga bisa meminta Codex membaca SKILL.md melalui tautan di bawah.

## Menambahkan klien

> $visual-value Buat profil klien oak-room, studio desain interior yang menyasar pemilik rumah kecil. Tonjolkan kemudahan bergerak antarruang. Sebutkan informasi tambahan yang perlu saya berikan.

Simpan foto yang boleh digunakan di `clients/oak-room/assets/` dan karya referensi di `clients/oak-room/references/`. Lalu coba perintah berikut.

> $visual-value Analisis referensi oak-room. Pisahkan hasil pengamatan dari panduan yang sudah disetujui. Usulkan dua arah visual beserta kelebihan dan kekurangannya.

> $poster-brief Rencanakan enam unggahan sesuai panduan oak-room yang sudah disetujui. Simpan tabel produksi di `clients/oak-room/campaigns/spring/production.csv`

| Skill | Fungsi |
|---|---|
| [visual-production](.agents/skills/visual-production/SKILL.md) | Secara bawaan, buat dua iklan 4:5 dengan komposisi berbeda dari foto produk. Memerlukan alat gambar. |
| [visual-value](.agents/skills/visual-value/SKILL.md) | Analisis merek, profil klien, strategi visual, dan riwayat revisi |
| [poster-brief](.agents/skills/poster-brief/SKILL.md) | Naskah, komposisi, seri konten, dan tabel produksi |
| [canva-delivery](.agents/skills/canva-delivery/SKILL.md) | Pembuatan desain di Canva, pratinjau, pemeriksaan, dan ekspor |

[Panduan industri](industries/) mencakup kuliner, interior, kecantikan, dan perangkat lunak. Gunakan panduan umum untuk bidang lain. Tambahkan kolom pada [templat](templates/) sesuai kebutuhan proyek.

## Menghubungkan Canva (opsional)

Hubungkan Canva melalui pengaturan MCP di Codex menggunakan https://mcp.canva.com/mcp lalu masuk ke akun Anda. Pastikan desain yang dituju dapat dibuka. Fitur bergantung pada alat yang tersedia dan izin akun.

> $canva-delivery Gunakan tabel produksi spring milik oak-room. Periksa templat dan foto, lalu buat desain pertama saja pada salinan templat. Tampilkan pratinjau dan tunggu persetujuan saya.

## Data dan lisensi

Secara default Git mengabaikan `clients/` dan `outputs/`. Pengaturan ini tidak menyediakan enkripsi, cadangan, atau kontrol akses. Pastikan klien mengizinkan pemrosesan materi oleh AI atau alat eksternal. Periksa `git diff --cached` sebelum commit. Dalam diskusi publik, gunakan contoh fiktif atau materi yang diizinkan.

Proyek ini menggunakan [Lisensi MIT](LICENSE).
