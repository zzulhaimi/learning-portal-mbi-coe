# PRD: Learning Portal MBI CoE
Tarikh: 06/12/2026 | Versi: 1.0 | Pemilik: Zulhaimi Zulkifli, Senior L&D Manager, MBI Center of Excellence

## 1. Overview
Learning Portal MBI CoE ialah laman e-pembelajaran percuma untuk pensyarah/fasilitator dan peserta. Peserta daftar dengan akaun Google, menonton kuliah video (YouTube Unlisted), menanda khatam, membuka nota PDF, bertanya soalan dan menerima sijil khatam siri. Pemilik (admin) mengurus kandungan, kategori, guru, kod kelas dan tetapan laman melalui panel. Sistem dibina daripada templat `lms-percuma` yang sudah diuji (Cloudflare Workers + D1, pelan percuma, kos RM0).

## 2. Masalah Semasa
Belum dinyatakan secara terperinci oleh pemilik (lihat Andaian A-02). Andaian kerja: kuliah dan bahan latihan tersebar (rakaman, slaid, PDF) tanpa satu tempat untuk peserta menonton, menjejak kemajuan dan mendapat bukti penyertaan. Jika ada angka sebenar (bilangan peserta, jam urus tadbir seminggu), letakkan di sini pada versi 1.1.

## 3. Product Goal
1. Satu laman tunggal untuk semua kuliah, dengan kos hosting RM0 pada 300 hingga 1,000 peserta.
2. Peserta boleh mula belajar dalam kurang 1 minit selepas membuka pautan (log masuk Google sahaja, tiada borang pendaftaran).
3. Admin boleh menambah satu kuliah baharu (pautan YouTube + nota PDF) dalam kurang 5 minit tanpa bantuan teknikal.
4. Peserta yang khatam satu siri boleh mendapat sijil bercetak bernama dengan penandatangan Zulhaimi Zulkifli.

## 4. Pengguna & Role
| ID | Role | Siapa | Apa yang mereka perlu buat |
|----|------|-------|----------------------------|
| R-01 | Pelawat | Sesiapa yang belum log masuk | Lihat senarai siri; tonton kuliah yang ditanda "tonton tanpa log masuk" sahaja |
| R-02 | Peserta | Sesiapa yang log masuk dengan Google | Tonton kuliah, tanda khatam, buka nota, tanya soalan, lapor kandungan, dapat sijil, tebus kod kelas |
| R-03 | Guru | Fasilitator/pensyarah tambahan | Urus siri dan kuliah sendiri; penerbitan perlu kelulusan admin |
| R-04 | Admin | Zulhaimi Zulkifli (`zzulhaimi@gmail.com`) dan admin tambahan | Semua: kandungan, guru, kelulusan, pengguna, laporan, kod kelas, tetapan |

## 5. Features
| ID | Feature | Penerangan | Role | Keutamaan | Hasil yang dijangka |
|----|---------|-----------|------|-----------|--------------------|
| F-01 | Log masuk Google | Daftar dan log masuk dengan satu butang; sesi disimpan 30 hari (boleh ubah) | R-01, R-02, R-03, R-04 | Wajib | Pengguna baharu terus masuk tanpa kata laluan |
| F-02 | Katalog siri dan kategori | Laman utama menyenaraikan siri (thumbnail, huraian, guru) dan penapis kategori | R-01, R-02 | Wajib | Peserta jumpa siri dalam 2 klik |
| F-03 | Pemain kuliah YouTube | Video Unlisted dimainkan dalam laman; khatam ditanda automatik bila video tamat | R-01 (pratonton), R-02 | Wajib | Khatam direkod tanpa tindakan peserta |
| F-04 | Kemajuan peserta | Senarai kuliah selesai dan peratus siri | R-02 | Wajib | Peserta nampak kemajuan sendiri |
| F-05 | Nota PDF | Pautan fail Google Drive; dialih ke Drive selepas semakan kelayakan di server | R-02 | Wajib | Hanya peserta layak dan sudah log masuk boleh membuka |
| F-06 | Soal jawab | Peserta bertanya pada setiap kuliah; guru/admin menjawab; soalan boleh disembunyikan | R-02, R-03, R-04 | Penting | Soalan dijawab dalam satu tempat |
| F-07 | Lapor kandungan | Butang Lapor pada kuliah dan soalan; admin menyemak status | R-02, R-04 | Penting | Laporan sampai ke tab Laporan |
| F-08 | Sijil khatam siri | Sijil bercetak `/sijil/<kod>` bila semua kuliah siri selesai; penandatangan Zulhaimi Zulkifli, Senior L&D Manager, MBI Center of Excellence | R-02, R-04 | Wajib | Sijil boleh dicetak/PDF dan disahkan melalui kod |
| F-09 | Kod kelas (golongan) | Siri boleh dihadkan kepada kumpulan; peserta tebus kod untuk akses | R-02, R-04 | Wajib | Siri tertutup tidak nampak kepada yang tiada kod |
| F-10 | Panel siri dan kuliah | Cipta/sunting/terbit siri dan kuliah, thumbnail, nota, urutan | R-03, R-04 | Wajib | Kuliah baharu siap dalam kurang 5 minit |
| F-11 | Kategori | Admin cipta kategori; siri dipilih ke dalam kategori | R-04 | Penting | Penapis kategori berfungsi |
| F-12 | Pasukan guru dan kelulusan | Admin tambah guru, isi profil (kelayakan, institusi, bio, gambar); kandungan guru menunggu kelulusan | R-03, R-04 | Penting | Kad guru dipaparkan pada siri |
| F-13 | Tetapan laman | Nama, tagline, teks hero, warna tema (biru), penafian, notis privasi, emel hubungan, suis sijil dan kod kelas | R-04 | Wajib | Perubahan kekal tanpa sentuh kod |
| F-14 | Pengurusan pengguna | Senarai pengguna, eksport CSV, sekat akaun | R-04 | Penting | Admin boleh sekat dan eksport |
| F-15 | Halaman privasi | `/privasi` dihidang oleh server, berisi notis privasi dan emel hubungan | R-01 | Wajib | Sedia untuk pengesahan jenama Google |
| F-16 | Pasang di telefon (PWA) | Ikon dan manifest, boleh dipasang di skrin utama | R-01, R-02 | Penting | Boleh dipasang di Android dan iOS |
| F-17 | Artikel | Halaman artikel awam untuk pengumuman atau panduan | R-04 | Tambahan | Tidak diaktifkan pada fasa awal |

Semua "Wajib" dan "Penting" masuk dalam delivery asal. F-17 ialah add-on (modul sedia ada dalam templat, dibiar tanpa kandungan).

## 6. Di Luar Skop
- Bayaran, langganan dan harga (tiada sistem bayaran).
- Muat naik fail terus (video atau PDF) ke laman; memerlukan R2 dan pendaftaran kad. Semua media melalui YouTube dan pautan Google Drive.
- Bahagian Rujukan teks Arab (RTL) tidak digunakan; medan dibiar kosong dan tidak dipaparkan bila kosong.
- Sandaran harian automatik ke R2 (lihat BSD seksyen 8 untuk cara sandaran alternatif).
- Domain sendiri (guna alamat `workers.dev`; boleh ditambah kemudian).
- Kuiz bertanda, peperiksaan, gred dan integrasi HRIS/LDAP/SSO korporat.
- Kandungan video dikunci rapat: sesiapa yang ada pautan YouTube Unlisted boleh membukanya di luar laman.

## 7. Kriteria Penerimaan
- F-01 siap bila akaun Google lain (bukan admin), di telefon, boleh daftar dan log keluar masuk.
- F-02 siap bila penapis kategori menunjukkan hanya siri dalam kategori itu.
- F-03 siap bila video YouTube Unlisted dimainkan dan kuliah ditanda khatam sendiri di akhir video.
- F-05 siap bila pelawat/peserta tidak layak tidak nampak pautan nota, dan peserta layak dialihkan ke Drive.
- F-08 siap bila peserta khatam semua kuliah siri, butang sijil muncul, sijil memaparkan nama peserta, tajuk siri dan penandatangan yang betul, dan boleh dicetak ke PDF.
- F-09 siap bila siri terhad tidak muncul kepada peserta tanpa kod, dan muncul selepas kod sah ditebus.
- F-10 siap bila admin menambah siri dan 3 kuliah, menerbitkan, dan peserta nampak serta menonton.
- F-13 siap bila perubahan nama, warna dan penafian muncul di laman tanpa deploy semula.
- F-15 siap bila `https://<alamat>/privasi` memaparkan emel hubungan yang diisi.

## 8. Andaian
- A-01: Nama laman "Learning Portal MBI CoE", nama pendek "MBI CoE", Worker `learning-portal-mbi-coe`. Ejaan "MBI Center of Excellence" dinormalkan (pemilik menaip "CEnter").
- A-02: Subjek kursus belum dinyatakan. Andaian: latihan korporat dan pembangunan (L&D). Kategori awal dicadangkan: Kepimpinan, Kemahiran Insaniah, Teknikal. Boleh diubah di panel.
- A-03: Bilangan siri awal dianggar 5 hingga 15 dengan 50 hingga 150 kuliah. Perlu disahkan.
- A-04: Sesiapa dengan akaun Google boleh mendaftar sebagai peserta (tiada sekatan domain). Jika kandungan hanya untuk kakitangan tertentu, gunakan kod kelas (F-09) dan lihat Soalan Terbuka S-01.
- A-05: Skala: 300 hingga 1,000 peserta, kebanyakannya aktif pada waktu sama sebelum/selepas sesi latihan.
- A-06: Pemilik mempunyai akaun Cloudflare, GitHub dan Google Cloud yang aktif.
- A-07: Sijil menggunakan tajuk lalai "Sijil Penyertaan" kecuali dinyatakan lain.

## 9. Soalan Terbuka
- S-01: Adakah kandungan sulit atau dalaman sahaja? YouTube Unlisted dan pautan Drive tidak mengunci rapat. Jika sulit, perlu pendekatan lain (di luar skop templat ini).
- S-02: Tajuk sebenar siri pertama dan anggaran bilangan kuliah?
- S-03: Perlu logo MBI CoE? Logo memerlukan R2 (kad); tanpa R2, laman guna nama sahaja.
- S-04: Tajuk sijil dan kata-kata di sijil (lalai "Sijil Penyertaan")?
- S-05: Emel hubungan untuk halaman `/privasi` (lalai dicadangkan: `zzulhaimi@gmail.com`; sahkan sama ada emel itu mahu didedahkan).

## 10. Changelog
| Tarikh | Perubahan |
|--------|-----------|
| 06/12/2026 | Versi 1.0 dicipta |
