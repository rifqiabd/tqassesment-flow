# Bisnis Flow — Siapa Membayar, Paket Apa, Adopsi ke Mana

**Positioning produk:** TQAssesment — dari SMK Thibbil Qulub Assimbani. Produk asesmen yang **dibuat dan dipakai nyata di sekolah sendiri**, lalu dipasarkan publik ke sekolah/madrasah lain. Repo riset ini (dan nantinya repo aplikasi) berada di GitHub **rifqiabd** dan akan dipublikasikan — merek sekolah adalah aset kepercayaannya.

> Angka rupiah di dokumen ini adalah **asumsi kerja yang perlu divalidasi** dengan survei ke 3–5 guru/operator; bukan hasil riset pasar.

---

## 1. Struktur biaya (basis sekarang, Cloudflare)

| Komponen | Paket | Biaya kira-kira | Catatan |
| --- | --- | --- | --- |
| Workers + KV + D1 + R2 | Paid plan | **USD 5/bln (≈ Rp 85 rb/bln)** | Free tier bisa untuk 1–2 sekolah, paid untuk nyaman |
| Domain | — | Rp 150–200 rb/tahun | sudah ada |
| Generate soal/gambar AI | BYOK (guru bayar sendiri) | Rp 0 utk pemilik | model sekarang; default server pakai kuota pemilik |
| AI server-side (jika dipakai) | API provider | variabel, bisa jadi komponen biaya terbesar | jadikan BYOK default, server = bonus |
| Waktu pemilik (pendampingan guru, koreksi esai tidak; deploy) | — | tidak diuangkan sekarang | jangan dilupakan saat menetapkan harga |

Kesimpulan: biaya tetap sangat kecil. **Batas pertumbuhan bukan infrastruktur, tapi waktu pemilik.** Setiap fitur yang mengurangi pendampingan manual (panduan dalam produk, onboarding mandiri) bernilai lebih dari penghematan server.

## 2. Paket yang diusulkan

| | **Guru** (gratis) | **Sekolah Aktif** (langganan) | **Sekolah/TKA+** (tahunan) |
| --- | --- | --- | --- |
| Harga | Rp 0 | ± Rp 300–500 rb/bln per sekolah 🔎 | ± Rp 2–4 jt/tahun 🔎 |
| Jumlah guru | 1 | ≤ 10 guru | tak terbatas |
| Asesmen aktif | 5 paralel | tak terbatas | tak terbatas |
| Bank soal | 200 soal | tak terbatas | tak terbatas |
| Roster & mode ujian | — (token manual saja) | ✔ | ✔ + branding sekolah di halaman siswa |
| Analisis butir | ✔ | ✔ + agregat lintas kelas | ✔ + laporan semester PDF |
| AI generate | BYOK | kuota bulanan termasuk | kuota lebih besar |
| Dukungan | panduan + WA grup | prioritas WA | pendampingan + pelatihan guru 1× |

Desain harga: **gratis selamanya untuk guru perorangan** (jalur adopsi), uang dari sekolah yang membeli untuk *banyak guru sekaligus + bukti hasil* (laporan kepsek, receipt, analisis semester). Ini pola terbukti Quizizz/dkk. (lihat `riset-pembanding.md` §6).

## 3. Keunggulan yang dijual (dan ke siapa)

- **Ke guru:** "Forms + WA, tapi beres-beres sendiri" — gambar slot, koreksi esai dengan rubrik, analisis butir gratis.
- **Ke operator/kepsek:** bukti hasil yang bisa ditunjukkan — receipt siswa, rekap kelas, analisis butir per semester; tanpa lab komputer (beda dengan CBT lokal).
- **Ke komunitas TKA/madrasah:** TKA Studio + pemetaan ranah kognitif yang sudah ada; materi lokal (Pusmendik 2025) sebagai naskah jawaban soal yang jarang dimiliki pembanding global.
- **Kepercayaan merek sekolah:** "dibuat & dipakai nyata di SMK Thibbil Qulub Assimbani" — bukan startup tanpa pengguna. Guru yang lihat demo melihat alat yang setiap hari dipakai sekolah nyata, dengan kop, konteks TKA/madrasah, dan bahasa guru Indonesia. Ini keunggulan yang tidak bisa dibeli pembanding global.

Diferensiasi yang sulit ditiru pembanding global: **konteks Indonesia** (WIB, TKA, bahasa, pola WA, PPDB) + **analisis butir ramah guru** + **biaya operasi rendah** sehingga bisa memberi gratis di lapis bawah + **branding sekolah pemakai nyata**.

## 4. Jalur pemasaran publik & adopsi

Repo dipublikasikan atas nama GitHub **rifqiabd** dengan branding SMK — marketing dimulai dari sini:

1. **Repo publik + README ber-branding** — "TQAssesment, dibuat & dipakai nyata di SMK Thibbil Qulub Assimbani"; repo adalah brosur teknis sekaligus bukti karya (portofolio sekolah, bukan startup anonim).
2. **Landing publik + demo yang boleh dicoba** — landing asesmen.thibbilqulub.my.id sudah ada; tambah halaman "untuk sekolah lain" (penjelasan singkat, demo kuis contoh, tombol WA). Demo memakai kuis contoh, bukan data siswa asli.
3. **Buktikan retensi** di sekolah sendiri: guru rutin ≥ 1 asesmen/minggu selama 1 semester. (Tanpa ini, semua pemasaran gagal.)
4. **Kumpulkan bukti**: 2–3 studi kasus satu halaman ber-kop SMK (sebelum–sesudah; guru menemukan kunci salah lewat analisis butir → diperbaiki → nilai kelas naik).
5. **Sekolah kedua lewat guru & komunitas**: guru yang pindah sekolah/mengajar les adalah pembawa alat (kode referral → 3 bulan paket Sekolah Aktif gratis); presentasi 60 menit di komunitas guru/madrasah/TKA → pilot 5–10 guru → konversi ke langganan sekolah.
6. **Baru setelah 3–5 sekolah berbayar**: lisensi kabupaten/kemenag atau kemitraan bimbel — jangan sebelum siap operasional multi-tenant.

> Catatan repo publik: sebelum publikasi, pastikan repo riset & aplikasi bebas rahasia (kredensial, nilai env, data siswa). Semua file env/secret tetap di luar git.

## 5. P&L kira-kira pada tiga skenario 🔎

| Skenario | Pendapatan/tahun | Biaya/tahun | Catatan |
| --- | --- | --- | --- |
| Sekarang (1 sekolah, gratis) | 0 | ≈ Rp 1,2 jt (domain+workers+waktu) | investasi produk |
| 5 sekolah berbayar + 200 guru gratis | ≈ Rp 18–24 jt | ≈ Rp 4–6 jt (infra naik, AI kuota, waktu pemilik ↑) | margin masih didominasi waktu |
| 20 sekolah + 1 kontrak kemenag/bimbel | ≈ Rp 80–150 jt | ≈ Rp 20–40 jt + **tenaga kedua wajib** | titik di mana pemilik tidak bisa sendirian |

Risiko bisnis utama: (a) guru gratis banyak tapi konversi sekolah lambat — mitigasi: jadikan fitur "bukti hasil" eksklusif paket berbayar; (b) biaya AI melonjak jika kuota gratis dipakai boros — mitigasi: BYOK default + rate limit (sudah ada); (c) regulasi data siswa — mitigasi: retensi + kebijakan privasi sederhana sebelum multisekolah.
