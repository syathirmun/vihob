# 🎵 Vihob — *Vibe Hobby*

> Platform video pendek berbasis **PWA** untuk musisi dan pecinta lagu. Tanpa iklan. Tanpa gift uang. Tempat lagu tumbuh dari kolaborasi lewat **Open Stem**.

**Status:** 💡 Tahap ide / perancangan awal — terbuka untuk kolaborator
**Bahasa utama:** Indonesia (dengan rencana multi-bahasa)

---

## 📌 Daftar Isi

1. [Visi & Misi](#1-visi--misi)
2. [Masalah yang Diselesaikan](#2-masalah-yang-diselesaikan)
3. [Prinsip Inti (Non-Negotiable)](#3-prinsip-inti-non-negotiable)
4. [Identitas Visual](#4-identitas-visual)
5. [Target Pengguna](#5-target-pengguna)
6. [Konsep Utama: Dua Sirkuit](#6-konsep-utama-dua-sirkuit)
7. [Open Stem](#7-open-stem)
8. [Rekan Terdekat](#8-rekan-terdekat)
9. [Algoritma Distribusi](#9-algoritma-distribusi)
10. [Fitur per Fase](#10-fitur-per-fase)
11. [Yang Sengaja Tidak Dibuat](#11-yang-sengaja-tidak-dibuat)
12. [Model Keberlanjutan](#12-model-keberlanjutan-tanpa-iklan--tanpa-gift)
13. [Hak Cipta & Lisensi Musik](#13-hak-cipta--lisensi-musik)
14. [Moderasi & Tata Kelola](#14-moderasi--tata-kelola-komunitas)
15. [Arsitektur Teknis](#15-arsitektur-teknis)
16. [Struktur Repositori](#16-struktur-repositori)
17. [Roadmap](#17-roadmap)
18. [Metrik Keberhasilan](#18-metrik-keberhasilan)
19. [Risiko & Mitigasi](#19-risiko--mitigasi)
20. [Peran yang Dicari](#20-peran-yang-dicari)
21. [Cara Berkontribusi](#21-cara-berkontribusi)
22. [Pertanyaan Terbuka](#22-pertanyaan-terbuka)
23. [Lisensi](#23-lisensi)

---

## 1. Visi & Misi

**Visi:** Menjadi ruang musik yang sehat, tempat musisi dikenal karena karya dan kolaborasinya, bukan karena iklan, uang, atau viralitas semata.

**Misi:**
- Memberi musisi (pemula sampai profesional) tempat memamerkan cover, original, jam session, dan proses kreatif.
- Membuat musisi pemula **tidak pernah mengunggah ke ruang kosong**: setiap karya dipertemukan dengan musisi yang melengkapinya.
- Mengubah potongan-potongan permainan menjadi **lagu utuh** lewat kolaborasi terbuka (Open Stem).
- Membuktikan bahwa platform sosial bisa berjalan tanpa iklan dan tanpa monetisasi per-postingan.

## 2. Masalah yang Diselesaikan

| Masalah di platform saat ini | Pendekatan Vihob |
|---|---|
| Iklan memengaruhi apa yang ditampilkan | Nol iklan, selamanya |
| Gift/uang membuat konten berlomba mengejar donasi | Tidak ada gift uang pada postingan |
| Musisi pemula tenggelam karena tidak viral | **Panggung Pertama**: setiap video dijamin dilihat musisi yang relevan |
| Musik hanya jadi "latar", bukan fokus | Musik adalah konten utama |
| Sulit menemukan drummer/bassis/vokalis untuk berkolaborasi | **Open Stem** + pencarian rekan terdekat |
| Pendengar umum dibanjiri video latihan yang belum matang | **Dua Sirkuit** + kurasi berbasis suasana |
| Aplikasi berat dan harus lewat app store | PWA: ringan, bisa di-install dari browser |

## 3. Prinsip Inti (Non-Negotiable)

1. **Tanpa iklan** — banner, sponsored post, promoted video, dalam bentuk apa pun.
2. **Tanpa gift uang pada postingan** — tidak ada tip, koin, atau hadiah berbayar ke video/kreator.
3. **Musik sebagai pusat** — setiap postingan berhubungan dengan musik/lagu.
4. **Algoritma transparan** — tidak ada penempatan berbayar; logika didokumentasikan terbuka.
5. **Privasi pengguna** — data minimal, tidak dijual, tidak dipakai untuk profil iklan.
6. **Kolaborasi di atas kompetisi** — mekanisme distribusi mengutamakan pertemuan musisi, bukan perlombaan angka.
7. **Open source & berbasis komunitas** — keputusan besar dibahas terbuka di GitHub.

> Prinsip 1 dan 2 bersifat tetap. Perubahan hanya lewat proses tata kelola di bagian 14.

## 4. Identitas Visual

**Nama:** Vihob (dari *vibe hobby*)
**Kesan:** bersih, cerah, tenang, ramah untuk pemula.

| Warna | Peran | Usulan HEX* |
|---|---|---|
| ⚪ Putih bersih | Latar utama, ruang bernapas | `#FFFFFF` |
| 🔵 Biru langit cerah | Warna utama, tombol aksi, tautan | `#4DB8FF` |
| 🟢 Hijau mint lembut | Aksen, lencana, status kolaborasi | `#9FE8C8` |

\*Nilai HEX hanyalah usulan awal; boleh disesuaikan desainer. Pastikan **kontras teks** memenuhi WCAG AA (mis. teks gelap `#1F2D3D` di atas latar terang; hindari teks putih di atas mint muda).

**Arah desain:**
- Antarmuka lapang, sedikit dekorasi, banyak ruang putih.
- Mode terang sebagai default; mode gelap opsional dengan palet yang sama.
- Bentuk membulat, ikon sederhana, animasi halus.
- Token warna dan tipografi disimpan di `packages/ui` agar konsisten.

## 5. Target Pengguna

**Kreator:** musisi pemula/hobi, band independen, drummer, gitaris, bassis, vokalis, keyboardis, produser/beatmaker, pemain instrumen tradisional, guru dan pelajar musik.

**Penikmat:** pencari musik baru di luar arus utama, orang yang ingin belajar alat musik, pendengar yang mencari musik untuk fokus atau menenangkan diri.

**Pasar awal (hipotesis):** Indonesia, dimulai dari komunitas musik kampus, komunitas cover, dan band lokal.

## 6. Konsep Utama: Dua Sirkuit

Vihob memisahkan dua ruang agar pemula bebas berlatih dan pendengar umum nyaman menikmati:

| | 🎛️ **Sirkuit Studio** | 🎤 **Panggung Tenang** |
|---|---|---|
| Untuk siapa | Musisi, kolaborator, pembelajar | Pendengar umum |
| Isi | Video latihan, riff mentah, stem terbuka, demo | Karya solo yang jernih dan lagu hasil kolaborasi Open Stem yang sudah padu |
| Kualitas | Boleh belum rapi, patah-patah | Disaring berdasarkan kenyamanan audio dan sinyal pendengar |
| Tampil di FYP pendengar umum? | Tidak, kecuali dicari | Ya |
| Tujuan | Berlatih, mencari rekan, berkolaborasi | Menikmati dan menemukan musik |

Konten bisa **naik** dari Studio ke Panggung Tenang secara organik (lihat [Jembatan Karier Organik](#95-jembatan-karier-organik)).

## 7. Open Stem

**Open Stem** adalah fitur kolaborasi inti: seorang musisi mengunggah satu "lapisan" (stem) permainan, lalu musisi lain menyambungnya dengan lapisan lain hingga menjadi lagu utuh.

**Contoh alur:**
1. Gitaris mengunggah riff akustik dan menandainya **Open Stem** (BPM, kunci nada, genre, instrumen yang dicari).
2. Sistem menampilkan video itu ke drummer, bassis, dan vokalis yang cocok (lihat Panggung Pertama).
3. Drummer menyambung dengan stem drum yang direkam mengikuti stem gitar.
4. Bassis dan vokalis menyusul. Setiap penyambung membentuk **rantai kolaborasi** (stem tree).
5. Hasil gabungan diputar sebagai satu lagu; semua kontributor tercatat di kredit.

**Aturan dan perilaku:**
- Setiap stem punya **metadata**: BPM, kunci nada, birama, durasi, instrumen, genre.
- Pengunggah asli menentukan **izin penyambungan**: terbuka bagi siapa saja, atau hanya bagi pengikut/rekan terpilih.
- **Kredit otomatis** untuk setiap kontributor; urutan dan peran tertera di halaman lagu.
- Pemilik stem bisa menolak atau menyembunyikan sambungan yang tidak sesuai.
- Pemutaran gabungan dibuat dengan **mixing sederhana** (volume per stem, tombol mute/solo).
- Lagu hasil Open Stem punya halaman sendiri: daftar kontributor, versi, dan riwayat.

**Aspek teknis yang perlu dipikirkan:**
- **Sinkronisasi:** rekaman perlu *click track*/metronom atau audio panduan agar stem sejajar; koreksi latensi perangkat.
- **Rekam sambil mendengar:** pemain mendengar stem sebelumnya lewat headphone saat merekam (Web Audio API / MediaRecorder).
- **Kualitas audio:** unggahan audio terpisah (mis. Opus/AAC) selain video agar mixing lebih bersih.
- **Mixdown di server** untuk versi final dan pemutaran konsisten.

**Aspek hukum:** hak atas stem, pembagian kredit, dan izin sambungan perlu aturan jelas (lihat bagian 13).

## 8. Rekan Terdekat

Pencarian musisi di sekitar pengguna untuk jam session, membentuk band, atau rekaman bersama.

- Filter: instrumen, genre, level, jarak.
- **Opt-in** dan lokasi **perkiraan** (kota/kecamatan), bukan titik tepat.
- Pengguna bisa mengatur siapa yang boleh menghubungi (semua, pengikut, atau tidak ada).
- Profil menampilkan instrumen, genre, status ("mencari band", "terbuka untuk Open Stem").
- Pesan dengan perlindungan spam dan fitur blokir/laporan.
- Langkah keamanan untuk pertemuan langsung: tips keselamatan dan pengingat bertemu di tempat umum.

## 9. Algoritma Distribusi

> Prinsip: algoritma mempertemukan musisi lebih dulu, baru menarik pendengar. Tidak ada sinyal berbayar. Dokumentasi lengkap di `docs/algorithm.md`.

### 9.1 Panggung Pertama (First-Stage Guarantee)
Setiap video baru, termasuk latihan musisi pemula yang tidak viral, **dijamin tampil di layar 50–100 musisi dengan instrumen pelengkap** dan genre serupa.

- Contoh: video gitar akustik mentah otomatis diarahkan ke bassis, drummer, atau vokalis dengan genre serupa.
- Pencocokan memakai: instrumen yang dicari (tag Open Stem), genre, level, BPM/kunci, dan opsional kedekatan lokasi.
- Distribusi awal berlangsung di **Sirkuit Studio**.
- Mekanisme anti-penyalahgunaan: batas unggahan harian, deteksi spam/duplikat, dan syarat kualitas minimum (audio terdengar).
- *Catatan implementasi:* saat jumlah pengguna masih kecil, angka 50–100 dapat berupa target dengan **jaminan minimum yang diturunkan secara bertahap**, bukan angka mutlak. Perlu diputuskan bersama (lihat bagian 22).

### 9.2 Umur Panjang (Evergreen Boost)
Setiap kali musisi baru menyambung video lewat Open Stem, **video asli ikut terangkat kembali** ke permukaan.

- Bobot pengangkatan memperhitungkan kualitas sambungan (bukan sekadar jumlah) agar tidak bisa dimanipulasi.
- Ada batas frekuensi pengangkatan per video supaya feed tetap segar.

### 9.3 Kurasi Berbasis Suasana (Mood & Audio Comfort)
Pendengar umum **tidak disuguhi video latihan yang masih patah-patah**, kecuali mereka mencarinya.

- Panggung Tenang hanya menampilkan karya solo yang jernih dan hasil kolaborasi Open Stem yang sudah padu.
- Penilaian "kenyamanan audio" mempertimbangkan: kejernihan/kebisingan, kestabilan tempo, kesesuaian antar-stem, dan sinyal pendengar.
- Pendengar dapat memilih suasana (mis. santai, fokus, semangat) untuk menyaring FYP.

### 9.4 Pemicu Naik Peringkat
Sebuah video bertahan di FYP pendengar berdasarkan:
- **Durasi dengar sampai habis** (*completion rate*)
- **Pemutaran ulang** (*looping*)
- **Lencana suasana** dari pendengar: *Menenangkan*, *Bikin Fokus*, *Candu* (daftar lencana bisa bertambah)

Pengaman: batas lencana per pengguna, bobot untuk akun yang sudah terverifikasi aktif, dan deteksi pola pemberian yang tidak wajar (mis. kelompok yang saling memberi).

### 9.5 Jembatan Karier Organik
Video musisi pemula yang awalnya hanya beredar di **Sirkuit Studio**, begitu berhasil dikolaborasikan menjadi lagu yang enak didengar, **otomatis dipromosikan ke Panggung Tenang** untuk dinikmati ribuan pendengar umum.

```
Unggah di Studio → Panggung Pertama (50–100 musisi)
      → Open Stem disambung musisi lain
      → Evergreen Boost (video asli terangkat)
      → lolos kurasi suasana & audio
      → naik ke Panggung Tenang (pendengar umum)
```

## 10. Fitur per Fase

### MVP (Fase 1)
- [ ] Registrasi/login (email atau OAuth)
- [ ] Profil musisi (instrumen, genre, level, tautan karya)
- [ ] Unggah video pendek (batas durasi mis. 60–180 detik) dengan tag genre, instrumen, jenis konten
- [ ] **Sirkuit Studio** dengan feed vertikal
- [ ] **Panggung Pertama** versi dasar (pencocokan instrumen + genre)
- [ ] **Open Stem dasar**: tandai video sebagai stem, sambung dengan rekaman baru, pemutaran gabungan
- [ ] Suka, komentar, simpan, bagikan tautan
- [ ] Pencarian: lagu, genre, instrumen, musisi
- [ ] PWA: bisa di-install, cache offline dasar
- [ ] Pelaporan konten

### Fase 2
- [ ] **Panggung Tenang** + kurasi suasana
- [ ] **Evergreen Boost** dan **Jembatan Karier**
- [ ] **Lencana suasana** dan pemicu peringkat (completion rate, looping)
- [ ] **Rekan Terdekat**
- [ ] Kredit kolaborator otomatis dan halaman lagu
- [ ] Mixing: mute/solo per stem
- [ ] Notifikasi push (PWA)
- [ ] Tantangan mingguan bertema

### Fase 3
- [ ] Papan "mencari anggota band"
- [ ] Mode belajar: tutorial dengan penanda waktu (chord/tab)
- [ ] Siaran langsung sesi musik (tanpa gift)
- [ ] Tautan keluar ke platform dengar resmi
- [ ] Multi-bahasa

## 11. Yang Sengaja Tidak Dibuat

- ❌ Iklan dalam bentuk apa pun
- ❌ Gift, koin, tip, atau hadiah berbayar pada postingan
- ❌ Penjualan data pengguna
- ❌ "Boost" atau promosi berbayar
- ❌ Pendapatan kreator berdasarkan tayangan
- ❌ Konten non-musik

## 12. Model Keberlanjutan (Tanpa Iklan & Tanpa Gift)

Opsi yang selaras dengan prinsip inti (bahan diskusi):

| Opsi | Cara kerja | Selaras? | Catatan |
|---|---|---|---|
| **Donasi ke platform** | Sukarela ke proyek/organisasi, bukan ke kreator atau postingan | ✅ | Laporan keuangan terbuka |
| **Langganan opsional (Supporter)** | Fitur tambahan non-jangkauan: penyimpanan stem lebih besar, kualitas audio tinggi, lencana profil | ✅ jika tidak memengaruhi distribusi | Fitur dasar tetap gratis |
| **Hibah & sponsor institusi** | Yayasan musik, lembaga budaya, kampus | ⚠️ | Tanpa hak mengatur konten/algoritma |
| **Layanan institusi** | Versi untuk sekolah musik/komunitas | ✅ | Pendapatan B2B |
| **Merchandise Vihob** | Produk bermerek platform | ✅ | Skala kecil |

**Prinsip keuangan:** biaya dan sumber dana dipublikasikan berkala; tidak ada kontrak yang memberi pihak luar kendali atas feed/algoritma; Panggung Pertama **tidak boleh** dapat dibeli atau dipercepat dengan uang.

**Biaya yang perlu dihitung:** penyimpanan video + audio stem, bandwidth/CDN, transkoding dan mixdown, moderasi, database.

## 13. Hak Cipta & Lisensi Musik

Risiko hukum terbesar proyek, apalagi dengan Open Stem karena karya dibuat banyak orang.

**Pertanyaan yang harus dijawab sebelum peluncuran publik:**
- Bagaimana status lisensi **cover** lagu orang lain?
- Siapa pemilik hak atas **lagu hasil Open Stem** (pembagian kontribusi)?
- Apakah pengunggah stem boleh mencabut izin setelah orang lain menyambung?
- Perlukah kerja sama dengan lembaga manajemen kolektif (di Indonesia mis. LMKN)?
- Seperti apa prosedur takedown yang cepat dan adil?

**Rencana awal (draf):**
1. Dorong **karya original** dan **lisensi terbuka** (mis. Creative Commons) sebagai konten utama Open Stem.
2. Saat unggah, pengguna memilih **jenis hak** (original / cover / berlisensi) dan **lisensi stem** (mis. CC BY, CC BY-SA, semua hak dilindungi tetapi izin sambung diberikan di platform).
3. **Perjanjian kontributor** otomatis: setiap penyambung menyetujui syarat kolaborasi.
4. **Kredit permanen** untuk semua kontributor.
5. Mekanisme takedown terdokumentasi; konsultasi ahli hukum hak cipta sebelum rilis publik.
6. Pertimbangkan *content fingerprinting* di fase lanjut.

> ⚠️ Dokumen ini bukan nasihat hukum. Libatkan penasihat hukum yang paham hak cipta.

## 14. Moderasi & Tata Kelola Komunitas

**Moderasi konten**
- Pedoman komunitas tertulis, mudah dibaca
- Pelaporan pengguna + antrean tinjauan moderator
- Perlindungan anak dan pembatasan usia
- Penanganan ujaran kebencian, pelecehan, spam
- Perlindungan khusus fitur **Rekan Terdekat** (privasi lokasi, pelecehan lewat pesan)

**Tata kelola proyek**
- Keputusan besar lewat **GitHub Discussions / RFC**
- Perubahan prinsip inti memerlukan **persetujuan supermayoritas** (mis. ≥ 75%) pemelihara inti
- Laporan transparansi berkala (laporan, takedown, keuangan)
- Perubahan bobot algoritma dicatat di changelog publik

## 15. Arsitektur Teknis

> Usulan awal, terbuka untuk diskusi.

**Frontend (PWA)**
- React/Next.js atau SvelteKit (diskusikan)
- Service Worker + Web App Manifest
- Pemutar video vertikal, *lazy loading*, *preload* cerdas
- **Web Audio API** untuk mixing/pemutaran multi-stem; **MediaRecorder** untuk rekaman sambil mendengar stem sebelumnya
- Web Push untuk notifikasi

**Backend**
- API: Node.js (NestJS/Fastify) atau Go
- Database: PostgreSQL + Redis
- Model data stem: graf/pohon kolaborasi (`song → stems → parent_stem`)
- Pencarian: Meilisearch / Typesense / Postgres full-text
- Antrean pekerjaan: BullMQ atau sejenisnya

**Media**
- Penyimpanan S3-compatible (Cloudflare R2 / MinIO / Backblaze)
- Transkoding FFmpeg → HLS; ekstraksi audio terpisah per stem
- Mixdown server untuk versi final
- Analisis audio: BPM, kunci nada, tingkat noise (untuk pencocokan dan kurasi)
- CDN untuk pengiriman

**Mesin rekomendasi**
- Modul terpisah: *matcher* (Panggung Pertama), *curator* (Panggung Tenang), *ranker* (completion rate, looping, lencana)
- Tanpa sinyal berbayar; konfigurasi bobot terbuka
- Dokumentasi di `docs/algorithm.md`

**DevOps & keamanan**
- Docker, GitHub Actions
- Observabilitas: log terstruktur, metrik dasar
- Rate limiting, validasi unggahan, pemindaian berkas
- Lokasi pengguna disimpan dalam bentuk kasar

## 16. Struktur Repositori

```
vihob/
├── apps/
│   ├── web/              # PWA (frontend)
│   └── api/              # Backend API
├── packages/
│   ├── ui/               # Komponen UI + token desain (warna, tipografi)
│   ├── audio/            # Logika stem, sinkronisasi, mixing
│   ├── recommender/      # Matcher, curator, ranker
│   ├── config/
│   └── types/
├── infra/
│   ├── docker/
│   └── ci/
├── docs/
│   ├── vision.md
│   ├── design-system.md
│   ├── algorithm.md
│   ├── open-stem.md
│   ├── moderation.md
│   ├── copyright.md
│   └── rfcs/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
└── README.md
```

## 17. Roadmap

| Fase | Fokus | Hasil |
|---|---|---|
| **0 — Perancangan** | Validasi ide, riset musisi, keputusan stack, desain awal | README, RFC, wireframe, design system |
| **1 — MVP** | Unggah, Sirkuit Studio, Panggung Pertama dasar, Open Stem dasar, PWA | Alpha tertutup bersama komunitas kecil |
| **2 — Kolaborasi & Kurasi** | Panggung Tenang, Evergreen, lencana suasana, Rekan Terdekat | Beta terbuka |
| **3 — Pertumbuhan** | Papan band, mode belajar, live, multi-bahasa | Peluncuran publik |
| **4 — Keberlanjutan** | Langganan opsional, donasi, kemitraan | Operasional mandiri |

## 18. Metrik Keberhasilan

Dipilih agar tidak mendorong perilaku adiktif:

- Musisi aktif yang mengunggah per bulan
- **Persentase video baru yang mendapat respons dari musisi lain dalam 7 hari**
- Jumlah **sambungan Open Stem** dan **lagu utuh** yang terbentuk
- Rasio video yang **naik dari Studio ke Panggung Tenang**
- Retensi kreator 30/90 hari
- Waktu respons moderasi
- Rasio biaya operasional yang tertutup donasi/langganan

*Hindari menjadikan "waktu layar" sebagai metrik utama.*

## 19. Risiko & Mitigasi

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Sengketa hak cipta (cover & kepemilikan hasil Open Stem) | Tinggi | Fokus karya original/berlisensi, perjanjian kontributor, takedown cepat, nasihat hukum |
| Jumlah musisi awal terlalu sedikit untuk memenuhi "50–100 musisi" | Tinggi | Mulai dari komunitas niche, jaminan minimum bertahap, undang komunitas secara terarah |
| Biaya video + audio stem membengkak | Tinggi | Batas durasi/ukuran, transkoding efisien, penyimpanan murah |
| Sinkronisasi stem sulit (latensi perangkat berbeda) | Tinggi | Click track, kalibrasi latensi, uji pada perangkat murah |
| Manipulasi algoritma (spam, lencana palsu, sambungan palsu untuk Evergreen) | Sedang | Batas, bobot kualitas, deteksi pola |
| Keamanan fitur Rekan Terdekat | Sedang | Opt-in, lokasi kasar, blokir/lapor, panduan keselamatan |
| Sulit menarik kreator tanpa insentif uang | Sedang | Nilai: dilihat musisi relevan, kolaborasi, jalur ke pendengar umum |
| Tekanan mengubah prinsip inti demi uang | Sedang | Aturan tata kelola, supermayoritas |
| Kontributor kehilangan minat | Sedang | Milestone kecil, dokumentasi baik, `good first issue` |

## 20. Peran yang Dicari

- Frontend / PWA developer (Web Audio, video)
- Backend developer
- Engineer audio/DSP (sinkronisasi, analisis BPM/kunci)
- Engineer ML/rekomendasi
- DevOps / infrastruktur media
- UI/UX designer
- Product / community manager
- Ahli hukum hak cipta (konsultan/relawan)
- Musisi & kurator komunitas (penasihat, penguji awal)
- Penulis dokumentasi & penerjemah

## 21. Cara Berkontribusi

1. **Fork** repositori ini dan buat branch: `git checkout -b fitur/nama-fitur`
2. Baca `CONTRIBUTING.md` dan `CODE_OF_CONDUCT.md`
3. Ambil issue berlabel `good first issue` atau `help wanted`
4. Untuk perubahan besar (terutama algoritma dan Open Stem), buka **RFC** di `docs/rfcs/` atau diskusi di **Discussions**
5. Kirim **Pull Request** dengan deskripsi jelas

**Membantu tanpa kode:** riset musisi, desain, kurasi, uji coba, dokumentasi, masukan hukum.

## 22. Pertanyaan Terbuka

Mohon masukan lewat **GitHub Discussions**:

1. Bagaimana menjamin "50–100 musisi" saat komunitas masih kecil?
2. Bagaimana mengukur **kenyamanan audio** secara objektif (otomatis vs penilaian komunitas)?
3. Siapa pemilik hak atas lagu hasil Open Stem, dan bolehkah stem dicabut setelah disambung?
4. Bagaimana pendekatan legal terbaik untuk **cover lagu**?
5. Apakah **langganan opsional** sejalan dengan semangat "tanpa uang" selama tidak memengaruhi distribusi?
6. Pilihan stack: Next.js vs SvelteKit; Node vs Go?
7. Seberapa kuat **fokus lokal** vs global sejak awal?
8. Bentuk badan hukum: yayasan, koperasi, atau komunitas tanpa badan hukum?

## 23. Lisensi

Usulan: **AGPL-3.0** untuk kode dan **CC BY-SA 4.0** untuk dokumentasi. Masih terbuka untuk diskusi.

---

<p align="center">Vihob — dibuat untuk musisi, oleh komunitas. 🎶</p>
