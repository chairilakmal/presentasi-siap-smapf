---
theme: default
title: SIAP-SMAPF — Penyegaran Alur Asesmen
info: |
  Sosialisasi ulang SIAP-SMAPF bagi guru, tenaga kependidikan, dan operator
  sekolah: rekap pelaksanaan ASAS Ganjil, pembagian peran, alur asesmen, lalu
  praktik langsung.

  Sumber: web/docs/guide/ (sumber kebenaran), docs/METRICS.md, web/PRODUCT.md,
  web/DESIGN.md di repo pelita-fajar.
layout: cover
class: cover-deck
colorSchema: light
aspectRatio: 16/9
canvasWidth: 980
highlighter: shiki
lineNumbers: false
drawings: false
mdc: true
transition: fade
---

<div class="cover-body">
  <img class="cover-mark" src="/images/pelita-fajar.svg" alt="Logo SMA Pelita Fajar" />

<h1>SIAP-SMAPF</h1>

  <p class="cover-sub">Sistem Informasi Asesmen &amp; Pembelajaran SMA Pelita Fajar</p>

  <div class="cover-agenda">
    <p class="cover-topic">Panduan Pelaksanaan Asesmen Berbasis Komputer</p>
  </div>
</div>

<!--
Pembuka. Sesi ini bukan pengenalan dari nol: sebagian besar peserta sudah
memakai sistem pada ASAS Ganjil. Tujuannya menyamakan alur, menyegarkan langkah
yang jarang dipakai, dan menyiapkan praktik langsung.

Satu asesmen tetap berarti satu bundel soal untuk satu mata pelajaran, satu
kelas, pada satu waktu ujian.
-->

---

<SlideHead
  eyebrow="REKAP PELAKSANAAN"
  meta="26 November – 10 Desember 2026"
  title="Kilas Balik Pelaksanaan ASAS Ganjil"
  lead="Ringkasan pemanfaatan sistem pada periode ujian sebelumnya."
/>

<div class="metric-grid">
  <div class="metric">
    <span class="metric-figure">46</span>
    <p class="metric-label"><span class="row-icon i-lucide-layers" aria-hidden="true" />Asesmen</p>
    <p class="metric-note">Dijalankan oleh 14 guru pada 16 mata pelajaran.</p>
  </div>
  <div class="metric">
    <span class="metric-figure">42</span>
    <p class="metric-label"><span class="row-icon i-lucide-users" aria-hidden="true" />Peserta</p>
    <p class="metric-note">Seluruh murid aktif dari kelas X hingga XII.</p>
  </div>
  <div class="metric">
    <span class="metric-figure">430</span>
    <p class="metric-label"><span class="row-icon i-lucide-monitor-check" aria-hidden="true" />Sesi Ujian</p>
    <p class="metric-note">Seluruh sesi selesai dengan durasi rata-rata 50 menit.</p>
  </div>
  <div class="metric">
    <span class="metric-figure">372</span>
    <p class="metric-label"><span class="row-icon i-lucide-shield-exclamation-point" aria-hidden="true" />Percobaan Kecurangan</p>
    <p class="metric-note">Tercatat pada 129 sesi tanpa sesi terkunci. Terbanyak pada Matematika, 4 Des: 27 kali.</p>
  </div>
</div>

<!--
Sumber: docs/METRICS.md. Data per 11 Desember 2026, dua akun dummy dikecualikan.
Angka agregat, tanpa nama murid.

46 paket = 45 kombinasi mapel x kelas unik, karena satu mapel-kelas punya dua
paket. 1.470 butir soal, semuanya pilihan ganda.

42 murid = 100% roster aktif (X 13, XI 15, XII 14). 430 sesi untuk 418 seat,
karena 12 sesi diulang. Semua sesi selesai.

Nilai 63,1% dihitung per sesi, bukan per murid. 122 dari 430 sesi di bawah 50%;
Kimia 35,7%, termasuk 11 sesi yang berhenti di bawah 5 menit dengan skor 0.
Jangan jadikan angka ini dasar perbandingan antar mapel.

372 event BUKAN 372 pelanggaran: satu kejadian bisa memicu beberapa event.
Setelah digabung per sesi dan jenis: 235. Yang paling sering pindah tab dan
reload halaman, yang bisa terpicu kejadian teknis. Konsekuensinya nol: tidak ada
sesi terkunci, tidak ada penghentian paksa.
-->

---

<SlideHead
  eyebrow="PEMBAGIAN PERAN"
  title="Pembagian Tugas & Peran"
  lead="Sinergi antara guru mata pelajaran, operator sekolah, dan murid."
/>

<div class="rows is-role">
  <div class="row">
    <span class="row-icon i-lucide-book-open-text" aria-hidden="true" />
    <h3>Guru</h3>
    <p class="row-text">Menyusun naskah soal dan meninjau hasil asesmen.</p>
    <span class="row-meta">/guru/asesmen</span>
  </div>
  <div class="row">
    <span class="row-icon i-lucide-shield-check" aria-hidden="true" />
    <h3>Operator / Admin</h3>
    <p class="row-text">Mengesahkan asesmen, mengatur peserta, dan membuka sesi.</p>
    <span class="row-meta">/admin/asesmen</span>
  </div>
  <div class="row">
    <span class="row-icon i-lucide-user-round" aria-hidden="true" />
    <h3>Murid</h3>
    <p class="row-text">Mengerjakan asesmen dan meninjau riwayat pengerjaan.</p>
    <span class="row-meta">/asesmen</span>
  </div>
</div>

<p class="keyline">Pemantauan dilakukan bersama: guru memantau asesmen miliknya, sedangkan admin memantau seluruh asesmen.</p>

<!--
Guru: hanya melihat asesmen miliknya. Rekap nilai dibatasi penugasan kelas dan
mapel, jadi bila guru belum ditugaskan, cakupannya kosong.

Operator/Admin: seluruh asesmen, data induk, dan rekap. Di luar deck ada peran
Superadmin yang menambah satu hal: mempromosikan guru menjadi admin. Sebut
sebagai peran teknis bila ditanya.

Murid: hanya tiga menu (beranda, riwayat, profil). Tidak ada data kelas atau
nilai mentah di akunnya.

Akun: password awal murid dan guru baru adalah No Induk. Reset password
mengembalikannya ke No Induk.
-->

---

<SlideHead
  eyebrow="LIMA TAHAPAN"
  title="Alur Pelaksanaan Asesmen"
  lead="Lima tahapan utama mulai dari penyusunan naskah hingga rekapitulasi nilai."
/>

<div class="flow-figure">
  <div class="flow-chart">
    <div class="fc-node">
      <span class="row-icon i-lucide-file-up" aria-hidden="true" />
      <p class="fc-actor">Guru</p>
      <h3>Unggah naskah</h3>
    </div>
    <span class="fc-arrow i-lucide-arrow-right" aria-hidden="true" />
    <div class="fc-node">
      <span class="row-icon i-lucide-badge-check" aria-hidden="true" />
      <p class="fc-actor">Admin</p>
      <h3>Publish</h3>
    </div>
    <span class="fc-arrow i-lucide-arrow-right" aria-hidden="true" />
    <div class="fc-node is-gate">
      <span class="row-icon i-lucide-play" aria-hidden="true" />
      <p class="fc-actor">Admin</p>
      <h3>Mulai</h3>
    </div>
    <span class="fc-arrow i-lucide-arrow-right" aria-hidden="true" />
    <div class="fc-node">
      <span class="row-icon i-lucide-monitor-play" aria-hidden="true" />
      <p class="fc-actor">Murid</p>
      <h3>Kerjakan</h3>
    </div>
    <span class="fc-arrow i-lucide-arrow-right" aria-hidden="true" />
    <div class="fc-node">
      <span class="row-icon i-lucide-file-spreadsheet" aria-hidden="true" />
      <p class="fc-actor">Admin dan guru</p>
      <h3>Rekap nilai</h3>
    </div>
  </div>

  <p class="fc-caption"><strong>Publish belum berarti ujian dibuka.</strong> Murid dapat masuk setelah admin menekan Mulai.</p>
</div>

<!--
Unggah naskah: guru mengisi nama, kelas, mapel, durasi, lalu mengunggah DOCX.
Mapel dipilih di form, bukan ditulis di dokumen, jadi satu berkas tidak bisa
salah mapel. Pratinjau membaca berkas tanpa menyimpan; Simpan Draft baru aktif
bila tidak ada Error Format.

Publish: admin meninjau lalu menerbitkan, meminta revisi (dengan catatan dan
nomor soal yang ditandai), atau menolak dengan alasan. Guru yang menerima
revisi hanya mengedit soal yang ditandai, lalu mengajukan ulang.

Mulai: admin menentukan peserta dan durasi, lalu membuka sesi. Inilah gerbangnya:
status published saja belum cukup.

Kerjakan: murid membuka kartu asesmen, membaca ketentuan, lalu memulai. Waktu
baru berjalan setelah tombol mulai ditekan.

Rekap nilai: monitor sesi, riwayat setelah sesi ditutup, lalu unduh Rekap Nilai
per kelas dan periode.
-->

---

<SlideHead
  eyebrow="SUDUT PANDANG MURID"
  title="Tampilan & Alur Pengerjaan Murid"
  lead="Pengalaman murid saat mengakses dan menyelesaikan soal ujian."
/>

<div class="rows">
  <div class="row">
    <span class="row-icon i-lucide-timer" aria-hidden="true" />
    <h3>Waktu</h3>
    <p class="row-text">Waktu berjalan setelah murid menekan tombol mulai.</p>
  </div>
  <div class="row">
    <span class="row-icon i-lucide-save-check" aria-hidden="true" />
    <h3>Jawaban</h3>
    <p class="row-text">Jawaban tersimpan otomatis, tanpa tombol simpan.</p>
  </div>
  <div class="row">
    <span class="row-icon i-lucide-layout-grid" aria-hidden="true" />
    <h3>Navigasi</h3>
    <p class="row-text">Peta nomor soal dan penanda ragu-ragu.</p>
  </div>
  <div class="row">
    <span class="row-icon i-lucide-send" aria-hidden="true" />
    <h3>Pengumpulan</h3>
    <p class="row-text">Rekap jawaban muncul sebelum murid mengumpulkan.</p>
  </div>
</div>

<!--
Alur murid: kartu asesmen, halaman pengantar, lalu Mulai Mengerjakan. Bila sesi
sempat terhenti, tombolnya berbunyi Lanjutkan dan Mulai Ujian, dan waktu tidak
direset.

Di halaman pengerjaan: Soal X / N, sisa waktu, indikator keamanan, tombol
Kumpulkan, serta menu Muat ulang soal yang tidak menghapus jawaban.

Di bawah 10 menit tersisa, muncul peringatan waktu hampir habis agar murid
memeriksa soal yang masih ragu atau kosong.

Bila paket memakai Batasi 1x akses, sesi tidak bisa diulang. Server menolak
dengan pesan single_access_exhausted.
-->

---

<SlideHead
  eyebrow="PENGAWASAN UJIAN"
  title="Pemantauan Selama Ujian Berlangsung"
  lead="Kendali pengawas dan operator dalam memastikan kelancaran sesi."
/>

<div class="rows">
  <div class="row">
    <span class="row-icon i-lucide-monitor-activity" aria-hidden="true" />
    <h3>Monitor</h3>
    <p class="row-text">Data sesi diperbarui otomatis setiap 12 detik.</p>
  </div>
  <div class="row">
    <span class="row-icon i-lucide-shield-exclamation-point" aria-hidden="true" />
    <h3>Deteksi</h3>
    <ViolationCatalog class="row-text" />
  </div>
  <div class="row">
    <span class="row-icon i-lucide-lock-keyhole" aria-hidden="true" />
    <h3>Pembatasan</h3>
    <p class="row-text">SEB/FEK membatasi akses melalui aplikasi ujian.</p>
  </div>
  <div class="row">
    <span class="row-icon i-lucide-monitor-stop" aria-hidden="true" />
    <h3>Batas</h3>
    <p class="row-text">Ujian tidak berhenti otomatis karena jumlah pelanggaran.</p>
  </div>
</div>

<p class="keyline">Kendala teknis pada perangkat murid ditangani pengawas melalui <strong>Buka Akses</strong> atau penghentian sesi.</p>

<!--
Monitor dipakai guru dan admin, dengan cakupan berbeda. Filter "Hanya dengan
pelanggaran" membantu saat sesi ramai.

Frasa "17 jenis kejadian" pada baris Deteksi bisa diklik. Dialognya memuat
daftar 17 jenis kecurangan: pilih satu di kolom kiri untuk melihat bentuk
kecurangannya, cara sistem mendeteksinya, dan akibat yang tercatat. Panah
atas/bawah berpindah jenis; Esc atau klik di luar dialog menutupnya. Label
mengikuti monitor agar guru dan admin memakai istilah yang sama.

Tidak ada batas jumlah pelanggaran yang menghentikan ujian. Di pengaturan ujian,
maxViolations diset 999 dan komentarnya sendiri: "just for display, no
auto-submit". Ujian berhenti karena murid mengumpulkan, waktu habis, atau
pengawas menekan Force End.

Yang mengunci sesi hanya kejadian tertentu: keluar layar penuh (toleransi tiga
kali), keluar halaman di desktop, dan split screen bila penguncian diaktifkan.
Split screen sendiri sudah diblokir lapisan pelindung yang tidak bisa ditutup
manual.

SEB/FEK adalah pembatasan paling kuat: paket dengan Wajib SEB/FEK hanya bisa
dibuka dari aplikasi kiosk, bukan peramban biasa.

Bentuk kecurangan yang tercatat sengaja dipisahkan dari "hukuman": sistem ini
mendeteksi dan mencatat, bukan menghukum otomatis. Beberapa deteksi nonaktif
bawaan (kursor keluar area, ubah ukuran jendela) justru karena terlalu sensitif.

Catatan untuk rincian split screen: split screen yang sudah aktif sebelum ujian
dimulai ditolak di halaman pengantar; yang terdeteksi di dalam ujian adalah
split screen yang dibuka setelah soal tampil. Pada perangkat yang salah ukur,
murid tidak bisa melanjutkan dari perangkat itu — jalan keluarnya Force End
dari dashboard, bukan tombol di halaman ujian.

Kendala perangkat nyata: ada murid yang tidak bisa melanjutkan dari
perangkatnya, misalnya split screen salah ukur atau aplikasi kiosk gagal jalan.
Jalan keluarnya bukan tombol di halaman ujian, melainkan pengawas: Buka Akses
untuk gangguan teknis, Force End untuk kecurangan. Catat alasannya.
-->

---

<SlideHead
  eyebrow="EVALUASI & PENILAIAN"
  title="Pengolahan Hasil Setelah Ujian Selesai"
  lead="Langkah pemeriksaan jawaban dan pengunduhan rekapitulasi nilai."
/>

<div class="rows">
  <div class="row">
    <span class="row-icon i-lucide-circle-check" aria-hidden="true" />
    <h3>Status</h3>
    <p class="row-text">Murid melihat jumlah jawaban dan waktu pengumpulan.</p>
  </div>
  <div class="row">
    <span class="row-icon i-lucide-pen-line" aria-hidden="true" />
    <h3>Uraian</h3>
    <p class="row-text">Jawaban uraian dinilai manual melalui menu Nilai.</p>
  </div>
  <div class="row">
    <span class="row-icon i-lucide-file-spreadsheet" aria-hidden="true" />
    <h3>Rekap</h3>
    <p class="row-text">Rekap Nilai diunduh sebagai Excel per kelas dan periode.</p>
  </div>
  <div class="row">
    <span class="row-icon i-lucide-lock" aria-hidden="true" />
    <h3>Batas</h3>
    <p class="row-text">Skor dan kunci jawaban hanya untuk guru dan admin.</p>
  </div>
</div>

<p class="keyline">Akun murid tidak menampilkan skor maupun kunci jawaban, sesuai rancangan untuk ujian final.</p>

<!--
Rekap memakai kelas murid pada tanggal kuis selesai, bukan kelas saat ini, jadi
kenaikan kelas tidak merusak laporan lama.

Guru hanya bisa mengekspor kelas dan mapel yang menjadi penugasannya.

Isi berkas: lembar Rekap, satu lembar per kelas, Detail, dan Informasi.

Hasil versi staf menampilkan rincian per soal dan kunci. Tidak ada narasi
pembahasan, karena paket asesmen tidak menyimpannya.

Kalau ditanya kenapa murid tidak melihat nilai: ini keputusan rancangan untuk
ujian final, bukan kekurangan sistem.
-->

---
class: demo-slide
---

<SlideHead
  eyebrow="PRAKTIK LANGSUNG"
  title="Simulasi Alur Penggunaan Sistem"
  lead="Urutan peragaan aplikasi dari unggah naskah soal hingga rekapitulasi nilai."
/>

<div class="demo-grid">
  <div class="demo-item">
    <span class="row-icon i-lucide-file-up" aria-hidden="true" />
    <span class="t">Guru menyiapkan naskah soal</span>
    <span class="d">Mengunggah dokumen, memeriksa Error Format, lalu menyimpan draf.</span>
  </div>
  <div class="demo-item">
    <span class="row-icon i-lucide-badge-check" aria-hidden="true" />
    <span class="t">Operator menerbitkan dan membuka sesi</span>
    <span class="d">Menekan Publish, mengatur peserta, lalu memulai ujian.</span>
  </div>
  <div class="demo-item">
    <span class="row-icon i-lucide-monitor-play" aria-hidden="true" />
    <span class="t">Murid mengerjakan asesmen</span>
    <span class="d">Menjawab soal, menandai ragu-ragu, lalu mengumpulkan jawaban.</span>
  </div>
  <div class="demo-item">
    <span class="row-icon i-lucide-file-spreadsheet" aria-hidden="true" />
    <span class="t">Pengolahan hasil ujian</span>
    <span class="d">Memantau sesi, meninjau riwayat, lalu mengunduh Rekap Nilai.</span>
  </div>
</div>

<p class="demo-foot">Sesi diskusi dan tanya jawab akan dibuka setelah peragaan selesai.</p>

<!--
Jalankan berurutan agar alurnya terlihat utuh. Setelah tiap langkah, tunjukkan
efeknya di layar berikutnya, bukan menjelaskan ulang dari awal.

Checkpoint yang sering ditanya:
1. Error Format muncul saat pratinjau, sebelum draf disimpan.
2. Publish mengunci pengaturan untuk guru, tetapi admin masih bisa mengubah.
3. Kartu asesmen baru muncul di akun murid setelah Mulai ditekan.
4. Rekap diunduh sebagai berkas Excel, bukan tampilan tabel di layar.
-->
