# Roadmap — Dari Aplikasi Sekarang ke Flow Baru

Arah: Opsi B "Dua mode, satu editor" (lihat `usulan-flow-baru.md`). Ukuran usaha: **S** = beberapa hari, **M** = 1–3 minggu, **L** = sebulan+ (satu orang, waktu sisa).

## Yang DIPERTAHANKAN apa adanya
- Workers + KV/R2/D1, auth HMAC/CSRF/rate limit, scrub kunci jawaban.
- Halaman siswa `/p/<slug>` + autosave localStorage + mode cetak.
- Editor soal 11 tipe, panel gambar, koreksi esai, log data + analisis butir, CSV.
- Mode Ujian (token 1–4, receipt, cek hasil), TKA Studio, MCP + audit + kill switch.
- Jalur tempel JSON (kompatibilitas key KV lawas wajib tetap).

## Fase 0 — Beres-beres dasar (± 1–2 minggu, semua S–M)
1. Draf sebelum publish: status `draft/published` di meta; tombol "Pratinjau" memakai halaman siswa yang sama dengan penanda draf. (M)
2. Checklist publikasi otomatis: kunci terisi semua, slot gambar terisi, alokasi waktu wajar. (S)
3. Multi-guru dasar: tabel `users` + login per guru + kepemilikan aplikasi (skema sudah digagas di `plan-google-cbt.md` — pakai bagian `users`/`assessments`-nya dulu, sisanya nanti). (L, pecah jadi 2 rilis)
4. Kebijakan retensi data siswa + ekspor/backup terpusat. (S)

## Fase 1 — Alur buat soal dalam produk (± 2–3 minggu, M)
5. "Asesmen Baru": pilih sumber — AI bawaan dari materi/prompt (gunakan ai-gen yang sudah ada), duplikat aplikasi lama, atau tempel JSON. Gem lama tetap didukung. (M)
6. Bank soal minimal: tabel soal per guru + cari/duplikat ke draf baru. (M)
7. Generate draf esai-AI per jawaban (rubrik sederhana tersimpan; guru memutuskan). (M)

## Fase 2 — Dua mode, satu editor (± 3–4 minggu, L)
8. Roster: impor kelas dari Excel/CSV; siswa tanpa akun — pilih nama dari daftar + token saat Mode Ujian. (M)
9. Jadwal buka–tutup server-side per aplikasi (ditegakkan di endpoint save, bukan hanya UI). (S–M)
10. Satu saklar "Latihan ↔ Ujian" di panel aplikasi yang mengaktifkan roster+token+window bersamaan (menyatukan Mode Ujian yang kini terpisah). (M)
11. Laporan siswa: kartu hasil/receipt diperluas + halaman cek hasil tetap. (S)

## Fase 3 — Analisis → tindak lanjut + kemasan sekolah (± 3–4 minggu, L)
12. Agregat lintas kelas & semester (query D1 baru, tidak ganggu KV lawas). (M)
13. "Buat remedial dari soal terlemah" (duplikat kuis memakai bank soal). (M)
14. Laporan semester PDF + halaman branding sekolah. (M)
15. Billing minimal: status langganan per sekolah + batas kuota paket. (M) — mulai hanya setelah 2+ sekolah kedua tertarik.

## Urutan kenapa begini
- Fase 0 duluan karena **draf+pratinjau** membuang gesekan terbesar harian dan **multi-guru** adalah prasyarat semua hal "sekolah".
- Fase 1 sebelum roster: guru harus dulu jatuh cinta pada kecepatan membuat soal, baru butuh ketegasan ujian.
- Fase 3 (bisnis) terakhir karena penjualan mengikuti produk yang terbukti retensi (jalur adopsi §4 `bisnis-flow.md`).

## Yang sengaja DITUNDA
- Akun/sandi siswa penuh (roster+token cukup, sesuai arah plan-google-cbt fase pertama).
- Proctoring kamera/ai-deteksi tab.
- Multi-tenant penuh (isolasi D1 per sekolah) — baru saat ≥ 5 sekolah.
- Live race / gamifikasi ala Kahoot — bukan pasar kita.
- Chat AI sebagai wajah depan produk (Opsi C) — dipanen pelan sebagai fitur editor.

## Risiko pelaksanaan
- Kompatibilitas KV lawas: setiap perubahan meta wajib tidak merusak `html:`/`meta:`/`quiz:` lama (pelajaran repo: build lolos ≠ runtime aman — uji render sebelum deploy).
- Multi-guru menyentuh auth: ikuti pola hardening yang sudah ada (HMAC, CSRF, rate limit).
- Fase 2 menambah data identitas siswa terstruktur — kebijakan retensi Fase 0 no. 4 harus sudah jalan duluan.
