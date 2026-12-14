# Riset Pembanding — Workflow & Bisnis Platform Asesmen Sekolah

> Basis: pengetahuan pelatihan (cutoff awal 2025) + dokumen internal `strategi-publish-dan-sosialisasi.md`. **Semua nama produk, harga, dan nama fitur di bawah perlu verifikasi ulang sebelum dipakai untuk keputusan bisnis** — produk ini berubah cepat. Penanda 🔎 = perlu verifikasi.

Cara membaca: kita tidak meniru satu platform; kita memanen pola yang terbukti dan menyisihkan pola yang mahal/ketat regulasinya.

---

## 1. Quizizz (kini Wayground) 🔎

- **Onboarding guru**: daftar gratis email/Google → langsung bisa buat kuis; template + import dari dokumen (dulu "import dari PDF/slide").
- **Bank soal**: pustaka publik raksasa buatan komunitas + duplikasi-ke-pribadi; kurikulum terkurasi berbayar.
- **Distribusi**: kode game/link via LMS (Google Classroom dkk.) atau kelas yang sudah diimpor; tugas live maupun homework dengan tenggat.
- **Anti-cheat**: shuffle soal/jawaban, timer, mode "meme off", pembatasan jendela; proctoring penuh tidak ada (klaim "manual lockdown" saja).
- **Laporan**: skor per siswa, akurasi per soal, ekspor; rekap lintas kuis di plan berbayar.
- **Model bisnis**: freemium. Guru gratis dengan batas; **District/School license** per-siswa-tahun (kisaran puluhan ribu rupiah/siswa/tahun di pasaran serupa 🔎); add-on AI (generate soal dari materi) masuk paket berbayar.
- **Pelajaran untuk kita**: bank soal + import materi = alasan guru balik tiap minggu; laporan lintas kuis = alasan kepala sekolah membeli.

## 2. Kahoot! 🔎

- **Onboarding**: sangat mudah, tapi inti produknya *live game* di kelas (satu layar, semua balapan) — cocok seminar/motivasi, kurang cocok ulangan serius.
- **Distribusi**: pin game + link; homework mode ada tapi sekunder.
- **Anti-cheat**: hampir tidak ada (by design, soal terlihat bersama).
- **Laporan**: dasar gratis, laporan detail berbayar.
- **Model bisnis**: freemium guru → sekolah/enterprise; harga sekolah relatif mahal, banyak sekolah berhenti di gratis.
- **Pelajaran**: jangan tiru format live-race untuk asesmen sumatif; tapi momen "wow" saat sosialisasi ke guru & orang tua sangat efektif.

## 3. Google Forms (+ add-on seperti Autoproctor/ExtendedForms) 🔎

- **Onboarding**: guru Indonesia sudah familiar (banyak yang ini standar de-facto).
- **Distribusi**: link/short URL via Classroom/WA; tanpa daftar kelas, sama lemahnya dengan kita.
- **Anti-cheat**: fitur bawaan minim (shuffle, satu respons); add-on pihak ketiga menambah timer, kamera, deteksi keluar tab — tapi perlu izin OAuth akun guru (kepercayaan rendah) dan kualitasnya bervariasi.
- **Laporan**: ke Sheets; analisis butir tidak ada (harus formula manual).
- **Model bisnis**: gratis (Google) + add-on berlangganan; biaya sebenarnya adalah waktu guru merakit sendiri.
- **Pelajaran**: kompetitor terbesar kita di lapangan bukan produk berbayar, tapi **Forms + WA**. Nilai kita harus bisa diucapkan guru: "Forms bisa, tapi analisis butir, gambar slot, koreksi esai, dan kartu hasil sudah jadi di sini."

## 4. CBT sekolah Indonesia (aplikasi CBT ANBK-style, e-Ujian, RK Cell CBT, dll.) 🔎

- **Onboarding**: operator sekolah import roster (Excel/PDSS-like), jadwal ujian, ruang/sesi.
- **Distribusi**: siswa login di lab dengan NISN/NIS + token paket soal; satu aplikasi desktop/server lokal atau cloud.
- **Anti-cheat**: login terdaftar + token + pengawas + jadwal server + browser kunci (aplikasi desktop); berat di prosedur, ringan di UX.
- **Laporan**: rekap cepat, berkas jawaban untuk dinas; analisis butir umumnya tidak ada.
- **Model bisnis**: lisensi per sekolah/tahun (Rp500rb–jutaan) + jasa instalasi/pelatihan; banyak dijual via komunitas operator.
- **Pelajaran**: pola roster+token+jadwal+receipt adalah standar yang sudah dipahami operator Indonesia — dan kita **sudah punya setengahnya** (token, receipt, mode ujian). Analisis butir adalah celah mereka yang bisa jadi keunggulan kita.

## 5. LMS madrasah / kemenag (Ruang Kreatif/Kreatif Madrasah, Moodle sekolah) 🔎

- **Onboarding**: akun terpusat dari dinas; guru sering dipaksa tapi jarangnya dipakai rutin karena berat dan tidak spesifik asesmen.
- **Bank soal & kuis**: Moodle punya quiz engine kuat (kategori soal, versi, analisis butir statistik) tapi UI membingungkan guru awam.
- **Model bisnis**: subsidi pemerintah/kemenag; untuk vendor pihak ketiga, jalurnya integrasi/proyek, bukan langganan guru.
- **Pelajaran**: jangan berharap menggantikan LMS; posisikan diri sebagai **alat asesmen yang hasilnya bisa dikirim/diimpor** ke ekosistem dinas (CSV/PDF sesuai format yang diminta).

## 6. Pola lintas pembanding yang konsisten

| Pola | Siapa memakainya | Implikasi buat kita |
| --- | --- | --- |
| Freemium guru → lisensi sekolah | Quizizz, Kahoot | Jalur bisnis paling terbukti untuk pasar sekolah |
| Import materi → kuis otomatis | Quizizz, Tools AI baru | Kita sudah setengah jalan lewat Gem+editor; rapikan jadi satu alur dalam produk |
| Roster + token + jadwal untuk ujian serius | CBT Indonesia | Standar ekspektasi operator; kita sudah punya token & receipt |
| Analisis butir sebagai fitur premium | Moodle (gratis tapi rumit), platform international | Di Indonesia hampir tidak ada yang murah+mudah — celah jelas |
| Anti-cheat bertingkat (ringan untuk latihan, berat untuk ujian) | Semua | Satu produk, dua mode — bukan dua produk |

---

## 7. Posisi relatif TQAssesment (kesimpulan riset)

**Unggul sekarang:** analisis butir otomatis, editor 11 tipe, gambar slot AI, penilaian server-side, receipt/cek hasil, biaya operasi sangat rendah, MCP (guru power-user).

**Kalah sekarang:** bank soal & reuse, distribusi per kelas (roster), jadwal/window, identitas terverifikasi, kolaborasi multi-guru, kemasan laporan untuk orang tua/kepala sekolah, dan brand/kepercayaan.

**Celah pasar yang paling realistis dijangkau:** "Forms+WA yang beres-beres sendiri" — alat asesmen harian guru Indonesia yang tidak butuh lab komputer, tidak butuh akun siswa, tapi tetap menghasilkan analisis butir dan bukti hasil (receipt). Mode ujian serius jadi lapis kedua, bukan pintu depan.
