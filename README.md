# Presentasi SIAP-SMAPF

Deck pengenalan **SIAP-SMAPF** (*Sistem Informasi Asesmen & Pembelajaran SMA
Pelita Fajar*) untuk Kepala Sekolah, Wakil Kepala Sekolah, Guru/Admin, dan
Operator. Dipakai sebagai pengantar singkat sebelum sesi **live demo**: slide
hanya menampilkan kerangka, detail operasional dibacakan dari catatan pembicara.

Dibuat dengan [Slidev](https://sli.dev/). Fakta, label tombol, dan istilah
mengacu pada repo `pelita-fajar`:

- `web/docs/guide/` — sumber kebenaran alur & peran
- `web/PRODUCT.md` — positioning produk
- `web/DESIGN.md` — palet, tipografi, hairline, motif langkah

## Isi deck (8 slide)

| # | Slide | Inti |
|---|---|---|
| 1 | Cover | Nama sistem dan agenda sosialisasi |
| 2 | Kilas Balik Pelaksanaan ASAS Ganjil | Angka ujian 26 Nov–10 Des 2026 |
| 3 | Pembagian Tugas & Peran | Guru, operator/admin, murid |
| 4 | Alur Pelaksanaan Asesmen | Lima tahapan: unggah → publish → mulai → kerjakan → rekap |
| 5 | Tampilan & Alur Pengerjaan Murid | Waktu, jawaban, navigasi, pengumpulan |
| 6 | Pemantauan Selama Ujian | Monitor, deteksi 17 jenis (klik untuk daftar), SEB/FEK, tanpa henti otomatis |
| 7 | Pengolahan Hasil Setelah Ujian | Status, uraian, rekap, batas akses |
| 8 | Simulasi Alur Penggunaan Sistem | Empat peragaan + sesi tanya jawab |

Semua slide punya catatan pembicara (tombol `p` untuk presenter mode).

## Menjalankan

Butuh Node.js 20 atau lebih baru.

```bash
npm install
npm run dev          # http://localhost:3030
```

Perintah lain:

```bash
npm run build        # hasil statis di dist/
npm run preview      # cek hasil build
npm run export       # PNG per slide ke export/
npm run export:pdf   # PDF 16:9
```

Navigasi: `spasi` / `→` maju, `←` mundur, `o` overview, `p` presenter mode,
`f` layar penuh.

## Struktur file

| File | Isi |
|---|---|
| `slides.md` | Delapan slide, urutan, catatan pembicara |
| `style.css` | Token dari `DESIGN.md`, tabel, bagan alur, cover, praktik langsung |
| `components/SlideHead.vue` | Header seragam: label bagian, judul, subjudul, garis |
| `components/ViolationCatalog.vue` | Trigger "17 jenis kejadian" + dialog daftar 17 kecurangan |
| `public/images/pelita-fajar.svg` | Logo sekolah (dari `web/public/images/`) |

Ikon memakai set **Lucide** (`@iconify-json/lucide`), sama dengan ikon di
aplikasi, dengan satu ketebalan garis dan ukuran 19–22px. Tipografi memakai
Inter dan Plus Jakarta Sans yang dipin oleh `web/DESIGN.md`, jadi deck dan
aplikasi memakai huruf yang sama.

Kanvas 16:9, 980×552. Header tiap slide isi memakai `SlideHead` supaya jarak dan
urutan elemennya tidak berbeda antar slide: label bagian (huruf kapital kecil),
judul, satu baris konteks, lalu garis pemisah. Baris tabel dijaga satu baris;
kalau sebuah kalimat perlu memotong, pindahkan detailnya ke catatan pembicara.

## Deploy ke GitHub Pages

Workflow ada di `.github/workflows/deploy.yml`. Repo diasumsikan bernama
**`presentasi-siap-smapf`**, sehingga base path-nya `/presentasi-siap-smapf/`.

1. Ganti nama repo (atau ubah `--base` di `build:pages` dan di workflow) bila
   berbeda.
2. Di GitHub: **Settings → Pages → Build and deployment → Source: GitHub
   Actions**.
3. Push ke `main`. Workflow menjalankan `npm run build:pages` dan menerbitkan
   `dist/`.
4. Deck tersedia di `https://<user>.github.io/presentasi-siap-smapf/`.

`build:pages` menyalin `index.html` menjadi `404.html`, supaya URL slide
(`/5`, `/7`, …) tetap terbuka saat di-refresh.

Cek lokal sebelum push:

```bash
npm run build:pages
npm run preview
```

## Catatan isi

- Tidak ada nama murid, no induk, atau angka pemakaian di deck ini.
- `published` (disetujui) berbeda dari **Berjalan** (sudah dimulai). Slide 4
  menyebutnya sebagai satu-satunya hal yang wajib diingat.
- Anti-kecurangan disebut sebagai **deteksi dan pencatatan**, bukan jaminan
  bebas kecurangan.
- Slide 2 memakai angka agregat dari `docs/METRICS.md` (snapshot 11 Des 2026,
  dua akun dummy dikecualikan). Tidak ada nama murid. Kalau angka diperbarui di
  `METRICS.md`, perbarui slide ini dan catatan pembicaranya sekaligus: 372 event
  adalah event tercatat, bukan 372 pelanggaran (versi ter-dedupe 235), dan
  angka nilai dihitung per sesi.
- Menu data induk (pengguna, kelas, mapel) sengaja tidak masuk deck; itu
  pekerjaan admin dan cukup dijelaskan saat demo.
- Slide 6 memakai daftar 17 jenis kejadian dari
  `web/docs/EXAM_SECURITY_CHEAT_DETECTION.md`. Frasa **17 jenis kejadian** pada
  baris Deteksi bisa diklik untuk membuka dialog berisi 17 kecurangan; pilih
  satu di daftar kiri untuk melihat bentuk, cara deteksi, dan akibatnya. Label
  mengikuti `CHEATING_TYPE_LABELS` di `web/src/utils/cheatingEvents.js`, jadi
  istilahnya sama dengan monitor. Baris bawah tetap menyebut monitor 12 detik,
  **SEB/FEK** sebagai kunci perangkat, dan `maxViolations` 999 sehingga
  **tidak ada henti otomatis**; kendala teknis perangkat diselesaikan pengawas
  lewat Buka Akses atau Force End.
