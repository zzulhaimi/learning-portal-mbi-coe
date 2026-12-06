# BSD: Learning Portal MBI CoE

## 1. Overview
Database ialah Cloudflare D1 (SQLite terurus), dipilih kerana percuma, ada SQL sebenar dan sesuai untuk 300 hingga 1,000 peserta. Tiada SQL dijalankan oleh pemilik: `src/skema.js` memasang jadual sendiri pada permintaan pertama dan menaikkan versi skema (kunci `skema_versi` dalam `tetapan`).

## 2. Data Model
```mermaid
erDiagram
  pengguna ||--o{ sesi : mempunyai
  pengguna ||--o{ progress : menanda
  pengguna ||--o{ soalan : bertanya
  pengguna ||--o{ laporan : melapor
  pengguna ||--o{ sijil : menerima
  pengguna ||--o{ kod_guna : menebus
  kategori ||--o{ course : mengelaskan
  course ||--o{ subject : mengandungi
  subject ||--o{ nota : mempunyai
  subject ||--o{ soalan : menerima
  subject ||--o{ progress : direkod
  subject ||--o{ laporan : dilapor
  kod_daftar ||--o{ kod_guna : ditebus
  guru }o--o{ course : mengajar
```
Hubungan guru-course melalui `course.guru_emel`; kelulusan melalui `semakan`.

## 3. Jadual / Sheet
Versi skema 1 hingga 4 (empat langkah dalam `LANGKAH`). Jenis SQLite: INTEGER/TEXT. Masa dalam UTC (ISO); hari mengikut tarikh Malaysia.

### `tetapan` (Feature: F-13)
| Field | Jenis | Wajib | Unik | Default | Penerangan |
|-------|-------|-------|------|---------|-----------|
| kunci | TEXT | ya | ya (PK) | - | Cth nama, warna, sijil_aktif, kod_aktif, sijil_penandatangan, sijil_jawatan, emel_hubungan, privasi_teks, penafian_teks, hari_sesi, skema_versi |
| nilai | TEXT | ya | tidak | - | Nilai; kosong = lalai kod (`src/lib/tetapan.js`) |

Nilai khusus projek: `warna = biru`, `sijil_penandatangan = Zulhaimi Zulkifli`, `sijil_jawatan = Senior L&D Manager, MBI Center of Excellence`, `sijil_aktif = ya`, `kod_aktif = ya`, `nama = Learning Portal MBI CoE`. `papar_peserta`: ya/tidak.

### `pengguna` (F-01, F-14)
| Field | Jenis | Wajib | Unik | Default | Penerangan |
|-------|-------|-------|------|---------|-----------|
| id | INTEGER | ya | ya (PK) | auto | |
| emel | TEXT | ya | ya | - | Huruf kecil |
| google_sub | TEXT | tidak | ya | - | ID Google |
| nama | TEXT | tidak | tidak | - | Daripada Google |
| peranan | TEXT | ya | tidak | pelajar | pelajar / admin |
| dicipta_pada | TEXT | ya | tidak | - | |
| golongan, golongan_tamat | TEXT | tidak | tidak | - | Golongan daripada kod kelas dan tarikh tamat |
| kod_id | INTEGER | tidak | tidak | - | Kod terakhir ditebus |
| disekat | INTEGER | ya | tidak | 0 | 1 = tidak boleh log masuk |
| hari_sesi | INTEGER | tidak | tidak | - | Tempoh sesi khas |
| log_masuk_terakhir | TEXT | tidak | tidak | - | |

### `sesi` (F-01)
`token_hash` TEXT PK (SHA-256), `pengguna_id` INTEGER FK, `tamat_pada` TEXT. Indeks `sesi_pengguna`.

### `course` (siri; F-02, F-09, F-10, F-11)
`id` PK, `tajuk`, `slug` UNIQUE, `huraian`, `status` (draf / menunggu / terbit), `urutan`, `dicipta_pada`, `dikemas_kini_pada`, `guru_emel`, `catatan_semakan`, `golongan` (lalai awam; golongan minimum yang boleh melihat), `kategori_id` FK, `thumbnail` (rujukan `drive:<ID>`). Indeks `course_guru`, `course_kategori`.

### `subject` (kuliah; F-03, F-10)
`id` PK, `course_id` FK, `tajuk`, `huraian`, `urutan`, `pratonton` (1 = tonton tanpa log masuk), `status`, `video_sumber` (youtube / drive), `video_id` (ID YouTube 11 aksara), `tempoh_saat`, `rujukan` (tidak digunakan), `thumbnail`, `catatan_semakan`, masa. Indeks `subject_course (course_id, urutan)`.

### `progress` (F-03, F-04)
PK `(pengguna_id, subject_id)`, `selesai_pada`. Indeks `progress_subject`.

### `nota` (F-05)
`id` PK, `subject_id` FK, `nama`, `kunci` UNIQUE (`drive/<subject>/<ID>` untuk pautan Drive), `saiz` (0 untuk Drive), `sumber` (lalai r2; projek ini hanya `drive`), `drive_id`, `status` (terbit), `dicipta_pada`. Indeks `nota_subject`.

### `soalan` (F-06)
`id` PK, `subject_id` FK, `pengguna_id` FK, `teks`, `dicipta_pada`, `jawapan`, `penjawab_nama`, `dijawab_pada`, `tersembunyi` (0/1). Indeks `soalan_subject`, `soalan_pengguna`.

### `laporan` (F-07)
`id` PK, `subject_id` FK, `soalan_id`, `pengguna_id` FK, `sebab`, `catatan`, `status` (baru dst), `catatan_admin`, `dicipta_pada`, `dikemas_kini_pada`. Indeks `laporan_status`, `laporan_pengguna`.

### `kategori` (F-11)
`id` PK, `nama`, `slug` UNIQUE, `urutan`, `dicipta_pada`. Tiada data seed (admin cipta di panel).

### `guru`, `semakan` (F-12)
`guru`: `emel` PK, `nama`, `dicipta_pada`, `kelayakan`, `institusi`, `bio`, `gambar` (`drive:<ID>`). `semakan`: `id`, `jenis`, `sasaran_id`, `course_id`, `guru_emel`, `perubahan`, `dicipta_pada`; UNIQUE `(jenis, sasaran_id)`.

### `kod_daftar`, `kod_guna`, `kod_cubaan`, `admin_tambahan` (F-09)
`kod_daftar`: `kod` UNIQUE, `golongan`, `label`, `bulan_akses` (NULL = kekal), `had_guna` (NULL = kongsi, 1 = peribadi), `bil_guna`, `tamat_pada`, `aktif`. `kod_guna`: `kod_id`, `pengguna_id`, `golongan_tamat`, `digunakan_pada`. `kod_cubaan`: `pengguna_id`, `masa`. `admin_tambahan`: `emel` PK, `ditambah_oleh`, `dicipta_pada`.

### `sijil` (F-08)
`id` PK, `kod` UNIQUE, `pengguna_id` FK, `course_id` (tanpa FK supaya sijil kekal bila course dipadam), `nama`, `tajuk_course`, `guru`, `dikeluarkan_pada`; UNIQUE `(pengguna_id, course_id)`.

### `artikel` (F-17)
`id`, `slug` UNIQUE, `tajuk`, `ringkasan`, `isi`, `bil_perkataan`, `status`, `dicipta_pada`, `dikemas_kini_pada`, `diterbit_pada`, `meta_description`, `gambar`, `gambar_alt`.

Enum: `course.status`/`subject.status` = draf | menunggu | terbit; `pengguna.peranan` = pelajar | admin.

## 4. Access Control
Dilaksana dalam server (`src/lib/pelajar.js`, `src/admin-api.js`), bukan RLS.
| Table | R-01 Pelawat | R-02 Peserta | R-03 Guru | R-04 Admin |
|-------|-------------|--------------|-----------|-----------|
| tetapan | R (nilai awam: nama, warna, privasi) | R (awam) | R (awam) | CRUD |
| pengguna | - | R/U diri sendiri | R/U diri sendiri | CRUD, sekat |
| sesi | - | cipta sendiri | cipta sendiri | - |
| course, subject | R (terbit; `video_id` hanya pratonton) | R (terbit dan layak golongan) | CRUD kandungan sendiri (terbit perlu kelulusan) | CRUD |
| progress | - | CR sendiri | CR sendiri | R semua |
| nota | - | R (layak, log masuk, 302 ke Drive) | CRUD sendiri | CRUD |
| soalan | - | C sendiri, R terbit | R/jawab course sendiri | CRUD, sembunyi |
| laporan | - | C sendiri | - | R/U semua |
| kategori | R | R | R | CRUD |
| guru, semakan | R (profil) | R (profil) | U profil sendiri, C semakan | CRUD, lulus |
| kod_daftar, kod_guna, kod_cubaan | - | tebus kod (C kod_guna sendiri) | - | CRUD |
| sijil | R melalui kod | CR sendiri | - | R semua |
| artikel | R (terbit) | R (terbit) | - | CRUD |
| admin_tambahan | - | - | - | CRUD |

Emel peserta hanya boleh dilihat oleh R-04. Ciri sijil dan kod kelas yang dimatikan memulangkan 404.

## 5. Storan Fail
Tiada storan sendiri. Video: YouTube Unlisted. Nota PDF dan gambar: fail Google Drive dikongsi "Anyone with the link" (Viewer). Rujukan disimpan sebagai ID Drive. Gambar hanya daripada Drive (`media.js` menolak URL luar). Konvensyen nota: nama fail PDF yang jelas, contoh `Modul 1 - Pengenalan.pdf`.

## 6. Setup Function
Tiada `setupSystem()`. Skema dipasang sendiri oleh `pastikanSkema()` (`src/skema.js`) pada permintaan pertama selepas deploy dan selamat dijalankan semula (idempotent; langkah sedia ada tidak diulang). **Seed awal dibuat melalui Panel (bukan SQL):**
1. Log masuk sebagai admin (`zzulhaimi@gmail.com` dalam `ADMIN_EMELS`).
2. Tetapan laman: nama, warna Biru, Sijil = Papar, Kod kelas = Papar, penandatangan dan jawatan, emel hubungan.
3. Kategori cadangan: Kepimpinan, Kemahiran Insaniah, Teknikal (boleh ubah).
Untuk jadual/lajur baharu pada masa depan, tambah satu tatasusunan di hujung `LANGKAH`; jangan sunting langkah lama.

## 7. Migrasi Data Sedia Ada
Tiada data lama untuk diimport (projek baharu). Jika ada senarai peserta atau kuliah dalam Excel, tambah kuliah melalui panel; peserta mendaftar sendiri.

## 8. Backup & Retention
- Tanpa R2, sandaran harian automatik tidak tersedia.
- Pilihan: Cloudflare D1 Time Travel untuk pemulihan titik masa (perlu disahkan di dashboard bagi pelan percuma). Alternatif: eksport CSV pengguna dari panel secara berkala, dan simpan senarai kuliah/pautan dalam satu Google Sheet.
- Tempoh simpanan data peserta belum ditetapkan (TRD Soalan Terbuka). Sijil dikekalkan walaupun siri dipadam.
