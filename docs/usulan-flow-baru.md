# Usulan Flow Baru — TQAssesment

Prinsip desain: (1) jangan rusak yang sudah dipakai guru sekarang; (2) satu produk, dua ketegasan mode — *latihan* santai, *ujian* ketat; (3) AI tetap asisten, guru tetap pemegang kendali (sesuai strategi publish internal).

---

## 1. Workflow ujung-ke-ujung yang diusulkan

```
① BUAT        Guru buka "Asesmen Baru" → pilih sumber:
              a) prompt/materi ke AI bawaan (peran Gem digeser ke dalam produk),
              b) ambil dari BANK SOAL / duplikat aplikasi lama,
              c) tempel JSON (jalur lama, tetap ada untuk pengguna mahir)
② REVIEW      Draf (belum publik) → pratinjau persis tampilan siswa →
              checklist wajib: jumlah soal, kunci terisi, slot gambar terisi,
              alokasi waktu → guru centang "saya sudah cek" → Publish
③ DISTRIBUSI  Pilih mode:
              • LATIHAN: link /p/<slug> + pesan WA siap-salin (flow sekarang)
              • UJIAN: pilih kelas (roster) + jadwal buka–tutup + token masuk
                (reuse Mode Ujian yang ada) → daftar siswa dapat kode personal
④ KERJAKAN    Siswa latihan: identitas bebas seperti sekarang.
              Siswa ujian: pilih nama dari daftar kelas + token → jadwal & timer
              ditegakkan server → receipt sama seperti sekarang
⑤ NILAI       Objektif otomatis (server) → esai: tumpukan koreksi dengan
              rubrik tersimpan + draf nilai AI per esai (guru yang memutuskan)
⑥ ANALISIS    Per aplikasi (seperti sekarang) + agregat lintas kelas & semester
⑦ TINDAK      Tombol aksi dari analisis: "buat remedial" (duplikat kuis dengan
   LANJUT     soal terlemah), "kirim rekap ke ortu/WA", "kirim ke kepsek (PDF)"
```

Perubahan kunci dibanding flow sekarang:
- **Draf sebelum publish** (②) — menghilangkan risiko "sudah tayang baru ketahuan slot gambar kosong".
- **AI di dalam produk** (①) — guru tidak perlu pindah ke gemini.google.com; jalur Gem lama tetap didukung (JSON tempel), tapi bukan lagi satu-satunya pintu.
- **Bank soal** (①) — soal pernah buat tidak pernah hilang; reuse = alasan guru balik.
- **Roster + jadwal sebagai pilihan** (③④) — kelas diimpor sekali (Excel), dipakai untuk semua ujian berikutnya; latihan tetap tanpa roster.
- **Analisis → aksi** (⑦) — laporan tidak berhenti di angka; remedial dan rekap dibuat dari data yang sudah ada di D1.

## 2. Peran pengguna

| Peran | Bisa apa | Catatan |
| --- | --- | --- |
| Pemilik/operator | semua + konfigurasi AI, tagihan, sekolah | = pemilik sekarang |
| Guru | draf, bank soal pribadi, publish di "kelas"-nya, lihat nilai kelasnya | kepemilikan per guru; isolasi menjadi syarat sebelum banyak guru |
| Siswa | mengerjakan; ujian: identitas dari roster | tidak dibuatkan akun sandi; roster + token cukup |
| Klien AI (MCP) | baca/tulis sesuai scope sekarang | sudah ada, pertahankan |

## 3. Tiga opsi arah (trade-off)

### Opsi A — "Rapikan rumah" (evolusi minimal)
Fokus: draf+pratinjau, bank soal, AI dalam produk, multi-guru dasar, perbaikan koreksi esai. Mode ujian dipertahankan apa adanya.
- **Plus**: usaha kecil–sedang, risiko rendah, guru lama tidak merasa pindah produk; cepat terasa (3–4 rilis kecil).
- **Minus**: anti-cheat dan identitas masih lemah pada mode latihan; pembeda bisnis terbatas pada fitur, belum pada kemasan sekolah.
- **Cocok bila**: prioritas 6 bulan adalah retensi guru pengguna sekarang, bukan menambah sekolah.

### Opsi B — "Dua mode, satu editor" (hibrida latihan↔ujian) ✅ rekomendasi
Fokus: Opsi A **plus** jadwalkan roster sebagai lapisan opsional yang menyatu dengan editor: satu kuis bisa "Mode Latihan" atau "Mode Ujian (roster+token+window)" dengan saklar yang sama. Identitas ujian terverifikasi, latihan tetap link bebas.
- **Plus**: menjawab risiko kecurangan & identitas tanpa membebani kasus harian; memanfaatkan aset yang sudah ada (Mode Ujian, receipt, token) alih-alih membangun dari nol; posisi jelas vs Forms (harian) dan CBT lokal (sumatif ringan).
- **Minus**: perlu model data roster/kelas dan import Excel; ujian menuntut disiplin operasional (kebocoran token dsb.); usaha sedang.
- **Cocok bila**: mau tumbuh dari 1 sekolah ke beberapa sekolah tanpa mengubah produk dua kali.

### Opsi C — "AI-first copilot" (menggeser inti ke AI)
Fokus: satu kotak percakapan "materi → asesmen lengkap → review → publish", dengan editor dan MCP sebagai lapisan lanjutan; pasar guru yang nyaman dengan AI.
- **Plus**: diferensiasi paling tajam; biaya konten guru turun drastis; sejalan dengan investasi MCP/GoClaw yang sudah ada.
- **Minus**: pasar utama (guru awam Indonesia) belum nyaman percakapan; kualitas/tanggung jawab konten bergeser ke mesin — bertentangan dengan prinsip "guru memegang kendali"; beban biaya AI pada pemilik bila tidak BYOK.
- **Cocok bila**: target pengguna adalah guru-tech enthusiast & komunitas TKA, bukan sekolah luas.

**Rekomendasi: Opsi B**, dengan elemen Opsi A sebagai tahap awalnya sendiri (draf+pratinjau+multi-guru adalah prasyarat) dan elemen Opsi C dipanen pelan-pelan lewat fitur "generate draf dari materi" di dalam editor — bukan sebagai wajah depan produk.

## 4. Metrik keberhasilan flow baru

- Waktu guru dari "punya materi" → "kuis tayang" turun dari ±30 menit (buka Gem, tempel, cek slot) ke <10 menit untuk kasus standar.
- % aplikasi yang dipublish tanpa revisi pasca-tayang naik (efek draf+checklist).
- Untuk ujian: 100% kiriman terikat identitas roster (nol nama fiktif), receipt terkumpul semua.
- Guru aktif mingguan (≥1 asesmen/minggu) dan jumlah aplikasi per guru per semester naik — indikator reuse/bank soal bekerja.
