# Flow Sekarang — TQAssesment (pemetaan per Desember 2026)

Sumber: branch `staging` `~/workspace/geminideployer` (produksi asesmen.thibbilqulub.my.id), README.md, docs/panduan-pakai.md, docs/strategi-publish-dan-sosialisasi.md, dan pembacaan struktur `src/`. Dokumen ini deskriptif — bukan kritik; kritik masuk di `usulan-flow-baru.md`.

---

## 1. Peta aktor dan alurnya

### Aktor
| Aktor | Alat yang dipakai | Akun? |
| --- | --- | --- |
| Guru pembuat soal | Gem Gemini (gemini.google.com) + dashboard TQAssesment | Akun Google (Gem) + 1 password dashboard (dibagi) |
| Siswa | Browser/HP, halaman `/p/<slug>` | **Tanpa login** |
| Admin/operator (pemilik) | Dashboard yang sama dengan guru, env/wrangler untuk konfigurasi AI & PPDB | Password dashboard + akses Cloudflare |
| Klien AI eksternal (Claude/ChatGPT/Gemini CLI) | Server MCP `/mcp` & `/api/mcp/cli` | Token/OAuth, default mati |

### Alur utama hari ini (mode kuis biasa)

```
Guru                                     Siswa
─────                                    ─────
1. Buka Gem Gemini                       5. Terima tautan via WA (manual)
2. Tulis permintaan soal                    (Salin WA 1 = link + petunjuk)
   (kisi-kisi, jumlah, tipe)
3. Gem balas: ringkasan + blok JSON
   + daftar slot gambar
4. Tempel JSON ke dashboard →            6. Buka /p/<slug>
   isi Judul → Publikasikan                 modal petunjuk + identitas
   (/p/<slug> langsung hidup)            7. Isi nama/kelas → timer jalan
                                         8. Kerjakan (autosave localStorage)
5a. Panel Gambar: unggah foto /          9. Submit → skor objektif dihitung
    generate AI (slot media:...)            di server
5b. Editor soal: perbaiki teks/
    kunci/bobot/tipe langsung            10. Esai? nilai akhir menunggu
                                             guru koreksi di /p/<slug>/essay
6. Log Data /p/<slug>/data:
   rekap nilai, analisis butir
   (≥ 8 peserta), unduh CSV
7. Koreksi esai /p/<slug>/essay
8. Salin WA 1/2 → sebar ke siswa
   (WA 2 = kode masuk + buka kunci)
```

### Alur mode ujian (adopsi dari `src/exam.ts`, dashboard submenu terpisah)
- Guru/admin menyalakan **Mode Ujian** per aplikasi, dengan rotasi otomatis key dan pesan WhatsApp siap-salin.
- **Token 1** = kode masuk kelas/sesi (gate awal), **Token 4** = kode buka kunci (proctoring lock, diputar admin), **Token 2** = attempt token (runtime), **Token 3** = receipt/kartu hasil yang bisa dicari siswa lewat halaman cek hasil di landing.
- Guru memantau; tanpa kode buka kunci, halaman siswa terkunci (pola proctoring ringan).

### Alur lain yang sudah ada
- **Landing publik** dengan ajakan PPDB (tombol WhatsApp ke panitia, `PPDB_WHATSAPP`) + cek hasil via receipt.
- **TKA Studio** (`/studio`) — generator prompt asesmen/TKA + matriks mapel (pemisah konteks: menyiapkan *prompt*, bukan soal).
- **Generate soal AI di editor** — per soal, bulk ≤ 10, panel chat; rantai provider: BYOK per aplikasi → GoClaw pribadi → default server; preview-diff sebelum simpan.
- **Panel gambar** — unggah (maks 8 MB, 200 file/aplikasi) atau generate AI (6/menit), migrasi KV → R2 otomatis.
- **MCP** — 19 tool baca/tulis untuk klien AI; redaksi nama siswa kecuali Mode Ujian + `mcp:admin`; audit D1; kill switch.

---

## 2. Titik gesek (friction) yang terpetakan

### Ketergantungan luar
1. **Gem Gemini adalah langkah 1** — membutuhkan akun Google, kualitas output tidak dijamin, dan hasilnya **teks yang harus disalin-tempel**. Kesalahan umum: JSON terpotong, ada teks tambahan, jumlah/tipe soal menyimpang (sudah diakui di FAQ panduan).
2. **Distribusi via WhatsApp manual** — guru menyalin pesan lalu menyebar ke grup WA per kelas. Tidak ada daftar distribusi per kelas, tidak ada status "siswa X sudah mengerjakan" yang terlihat guru tanpa membuka log data.
3. **Gambar tiga jalur** (AI panel, Gemini + unduh + unggah, foto sendiri) — fleksibel tapi menambah keputusan; slot kosong baru ketahuan setelah publish.

### Langkah manual & rawan salah
4. **Tempel JSON** — satu-satunya pintu masuk kuis; tidak ada draf/bank soal, tidak ada pratinjau sebelum publish (pratinjau baru setelah jadi), tidak ada versi/kamera perubahan.
5. **Identitas siswa diketik bebas** — typo, nama fiktif, kelas tidak konsisten; rekap & CSV menyimpan apa adanya; nama disamarkan di MCP kecuali Mode Ujian.
6. **Koreksi esai satu-satu** — nilai akhir tertunda sampai semua esai dinilai; tidak ada rubrik tersimpan, tidak ada draf nilai AI (hanya nilai objektif otomatis).
7. **Analisis butir butuh ≥ 8 peserta** dan dipandang per aplikasi; tidak ada agregat lintas kelas/semester.

### Ketergantungan infrastruktur & biaya
8. **Satu password dashboard dibagi** — tidak ada peran guru, tidak ada kepemilikan aplikasi per guru; siapa pun dengan password melihat & bisa mengubah semua aplikasi (terdokumentasi di strategi publish: "kepemilikan asesmen dan isolasi antar guru" masih rencana).
9. **AI butuh env/BYOK** — default server atau GoClaw env-only; jika kuota API habis, fitur generate turun diam-diam (rate limit ada tapi fallback terbatas).
10. **Kuota Cloudflare free tier** — KV 1.000 tulis/hari (sengaja dijauhkan di dev), D1, R2; monitor manual lewat `scripts/kv-media-usage.mjs`.

### Risiko yang teridentifikasi
11. **Kecurangan pada mode biasa**: link publik + tanpa login → tautan bisa diteruskan ke luar kelas, dikerjakan bersama, dibuka di dua tab; autosave localStorage bisa dimanfaatkan; tidak ada jadwal (window buka–tutup) di mode biasa; timer hanya berjalan setelah identitas tapi tidak ada penegakan server terhadap window waktu. Mode ujian menutup sebagian (kode masuk, kunci, receipt) tapi terpisah dari mode biasa.
12. **Data nilai**: D1 `app_records` menyimpan payload + skor; tidak ada retensi/penghapusan terjadwal, tidak ada persetujuan pemrosesan data siswa (risiko kepatuhan disebut sendiri di strategi publish), tidak ada backup/ekspor terpusat selain CSV per aplikasi.
13. **Kunci jawaban**: sudah di-scrub dari halaman admin + `no-store`, tapi payload kuis tetap terkirim ke browser siswa saat mengerjakan — inspeksi jaringan pada kuis dengan kunci inline tetap risiko klasik kuis client-side.
14. **Bus factor**: seluruh operasi bergantung pada satu pemilik (password, env, deploy wrangler). Panduan `/panduan` bagus untuk guru, tapi onboarding guru baru tetap butuh pendampingan orang.

---

## 3. Yang sudah kuat (dipertahankan)
- Penilaian **dihitung di server** (skor tidak bisa dipalsukan dari browser) — jarang pada alat sekelas ini.
- **Editor soal 11 tipe** mengurangi ketergantungan balik ke Gem untuk koreksi kecil.
- **Analisis butir** (kesukaran, daya beda, pengecoh) + catatan otomatis "daya beda negatif = mungkin kunci salah" — nilai tambah pedagogis yang pembanding besar tidak beri gratis.
- **Mode ujian bertoken + receipt** dan **MCP server ber-audit** — dua fondasi langka yang bisa jadi diferensiasi jika dirawat.
- Biaya infrastruktur sangat rendah (Workers + KV/R2/D1) dan seluruh stack milik sendiri (bukan plugin pihak ketiga).
