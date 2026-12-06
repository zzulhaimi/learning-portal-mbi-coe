# AFD: Learning Portal MBI CoE

## 1. Overview
Pelawat mendarat di laman utama, melihat siri dan boleh menonton kuliah pratonton. Selepas log masuk dengan Google, peserta menonton semua kuliah yang layak, menanda khatam, membuka nota, bertanya soalan dan menerima sijil. Admin dan guru masuk ke `/panel/` untuk mengurus kandungan.

Nama tab panel mengikut templat dan boleh berbeza sedikit; sahkan semasa Fasa 5.

## 2. Senarai Skrin
| ID | Skrin | Role | Feature | Tujuan | Data dipaparkan (rujuk BSD) |
|----|-------|------|---------|--------|-----------------------------|
| S-01 | Laman utama | R-01, R-02 | F-02, F-16 | Hero, penapis kategori, senarai siri | `course` (tajuk, huraian, thumbnail, guru_emel), `kategori`, `tetapan` |
| S-02 | Log masuk Google | R-01 | F-01 | Daftar/log masuk | `pengguna`, `sesi` |
| S-03 | Butiran siri | R-01, R-02 | F-02, F-09, F-12 | Senarai kuliah, kad guru, kemajuan, kotak kod kelas | `course`, `subject`, `guru`, `progress`, `kod_daftar` |
| S-04 | Halaman kuliah | R-01 (pratonton), R-02 | F-03, F-04, F-05, F-06, F-07 | Pemain video, Tandakan selesai, nota, soal jawab, Lapor | `subject`, `nota`, `soalan`, `progress`, `laporan` |
| S-05 | Kemajuan saya | R-02 | F-04, F-08 | Siri sedang dan selesai, butang sijil | `progress`, `sijil` |
| S-06 | Akaun | R-02, R-03, R-04 | F-01, F-09 | Profil, tebus kod, log keluar, pautan Panel admin | `pengguna`, `kod_guna` |
| S-07 | Sijil `/sijil/<kod>` | R-01, R-02 | F-08 | Sijil bercetak dan semakan kod | `sijil`, `tetapan` (penandatangan) |
| S-08 | Dasar privasi `/privasi` | R-01 | F-15 | Notis privasi dan emel hubungan | `tetapan` |
| S-09 | Panel: Siri dan kuliah | R-03, R-04 | F-10 | Cipta/sunting/terbit, thumbnail, nota, urutan, hadkan golongan | `course`, `subject`, `nota` |
| S-10 | Panel: Kategori | R-04 | F-11 | Cipta dan susun kategori | `kategori` |
| S-11 | Panel: Pasukan dan Kelulusan | R-03, R-04 | F-12 | Tambah guru, profil guru, luluskan perubahan | `guru`, `semakan` |
| S-12 | Panel: Soal jawab | R-03, R-04 | F-06 | Jawab dan sembunyi soalan | `soalan` |
| S-13 | Panel: Laporan | R-04 | F-07 | Semak dan tutup laporan | `laporan` |
| S-14 | Panel: Pengguna | R-04 | F-14 | Senarai, CSV, sekat | `pengguna` |
| S-15 | Panel: Kod golongan | R-04 | F-09 | Cipta kod kelas, had guna, tamat tempoh | `kod_daftar`, `kod_guna` |
| S-16 | Panel: Tetapan laman | R-04 | F-13 | Nama, teks, warna, penafian, privasi, suis sijil dan kod | `tetapan` |
| S-17 | Panel: Artikel (tambahan) | R-04 | F-17 | Tulis dan terbit artikel | `artikel` |

## 3. Key User Journeys

### Journey: Peserta pertama kali menonton (R-02)
1. Buka pautan laman (S-01). Lihat siri dan penapis kategori.
2. Tekan siri (S-03). Jika kuliah bukan pratonton, tekan kuliah; sistem minta log masuk (S-02).
3. Tekan butang Google, pilih akaun. Jika berjaya, kembali ke kuliah (S-04). Jika gagal (origin Google belum disahkan, akaun disekat), paparkan mesej jelas.
4. Tonton video. Bila video tamat, khatam ditanda automatik; baris kuliah bertukar status.
5. Buka nota: tekan **Buka** pada nota; dialihkan ke Google Drive.

### Journey: Peserta mendapat sijil (R-02)
1. Selesaikan semua kuliah dalam satu siri.
2. Butang **Dapatkan sijil** muncul (hanya jika Sijil = Papar dalam S-16).
3. Buka sijil (S-07), tekan cetak atau Simpan sebagai PDF.

### Journey: Peserta menebus kod kelas (R-02)
1. Buka S-06 atau S-03, taip kod di kotak **Guna kod** (hanya jika Kod kelas = Papar).
2. Kod sah: siri terhad muncul pada S-01. Kod salah atau tamat: mesej ralat; terlalu banyak cubaan: tunggu.

### Journey: Admin menambah kuliah (R-04)
1. Log masuk, buka S-06, tekan **Panel admin**.
2. S-09: pilih siri (atau tambah siri), tekan **Tambah kuliah**.
3. Isi tajuk, tampal pautan YouTube Unlisted, (pilihan) thumbnail Drive, pilih **Terbit**, **Simpan**.
4. Tambah nota: **Tambah pautan Google Drive** (PDF dikongsi "Anyone with the link").
5. Buka laman utama di tab lain dan sahkan kuliah muncul.

### Journey: Guru menghantar kandungan (R-03)
1. Admin menambah guru di S-11.
2. Guru menyunting siri sendiri di S-09; perubahan ditanda menunggu.
3. Admin meluluskan di S-11; kandungan diterbitkan.

### Journey: Admin menyelia laporan (R-04)
1. Peserta menekan **Lapor** pada kuliah atau soalan (S-04).
2. Admin membuka S-13, membaca laporan, menyembunyikan soalan (S-12) atau menutup laporan.

## 4. App Flow Diagram
```mermaid
flowchart TD
  S01[S-01 Laman utama] --> S03[S-03 Butiran siri]
  S03 --> S04[S-04 Kuliah]
  S04 -->|belum log masuk dan bukan pratonton| S02[S-02 Log masuk Google]
  S02 -->|berjaya| S04
  S02 -->|gagal| ERR[Mesej ralat]
  S04 -->|video tamat| K[Khatam ditanda]
  K --> S05[S-05 Kemajuan saya]
  S05 -->|siri selesai dan Sijil=Papar| S07[S-07 Sijil]
  S04 -->|Buka nota| DR[Google Drive]
  S04 -->|Lapor| S13[S-13 Laporan admin]
  S06[S-06 Akaun] -->|admin atau guru| P[S-09 Panel]
  P --> S10[S-10] & S11[S-11] & S12[S-12] & S13 & S14[S-14] & S15[S-15] & S16[S-16]
  S08[S-08 /privasi] 
```

## 5. Navigasi
| Skrin | R-01 | R-02 | R-03 | R-04 |
|-------|------|------|------|------|
| S-01, S-03, S-08 | ya | ya | ya | ya |
| S-04 | pratonton sahaja | ya | ya | ya |
| S-05, S-06, S-07 | tidak (S-07 melalui kod) | ya | ya | ya |
| S-09, S-11, S-12 | tidak | tidak | kandungan sendiri | ya |
| S-10, S-13 hingga S-17 | tidak | tidak | tidak | ya |

## 6. Keadaan Khas
- **Empty state:** tiada siri (mesej "Belum ada kuliah"), tiada soalan, tiada kemajuan, tiada laporan.
- **Loading:** penunjuk memuat pada senarai dan pemain; video tidak dimuat sehingga peserta layak.
- **Ralat:** rangkaian terputus (cuba semula), sesi tamat (log masuk semula), tiada kebenaran (mesej, bukan skrin kosong), video tidak tersedia (pautan YouTube dipadam).
- **Mobile:** lebar 390px tanpa skrol mendatar; butang minimum 44px; Panel boleh digunakan di telefon tetapi dioptimumkan untuk desktop.
- **Ciri dimatikan:** sijil dan kod kelas sembunyi dari UI dan API memulangkan 404.

## 7. Notifikasi & Automasi
Tiada emel atau WhatsApp automatik. Khatam ditanda automatik bila video YouTube tamat. Laporan dan soalan hanya muncul dalam panel.
