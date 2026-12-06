# IPD: Learning Portal MBI CoE

## 1. Overview
Pasang templat `lms-percuma` yang sudah diuji, ubah suai sedikit (nama, warna biru, penandatangan), pasang di Cloudflare, sahkan bersama pemilik, kemudian isi kandungan awal dan buka kepada peserta. Kerja kod dilakukan Claude; pemilik membuat akaun, menekan butang di dashboard dan menampal tiga nilai (Database ID, Client ID, emel admin). Satu langkah setiap mesej.

## 2. Goals
Siap bila: laman hidup di alamat `workers.dev`, admin boleh menambah kuliah, peserta dari akaun Google lain boleh log masuk dan menonton di telefon, sijil dan kod kelas berfungsi, Google dalam mod Production, dan pemilik menerima ringkasan serahan.

## 3. Prasyarat
| Item | Pemilik | Status |
|------|---------|--------|
| Akaun Cloudflare, GitHub, Google Cloud | Zulhaimi | Sudah ada (A-06) |
| Repo GitHub Private kosong (cth `learning-portal-mbi-coe`) disambung ke sesi Claude Code | Zulhaimi | Perlu dibuat |
| Video diupload ke YouTube sebagai Unlisted | Zulhaimi | Sekurang-kurangnya 1 untuk ujian Fasa 5 |
| Fail PDF dikongsi "Anyone with the link" | Zulhaimi | Sekurang-kurangnya 1 untuk ujian |
| Maklum balas Soalan Terbuka PRD (S-01 hingga S-05) | Zulhaimi | Sebelum Fasa 6 |

## 4. Fasa Pelaksanaan
| Fasa | Kerja | Feature | Hasil yang boleh diuji | Anggaran |
|------|-------|---------|------------------------|----------|
| 0 | Sediakan repo kosong; sahkan prasyarat | - | Repo wujud, Claude boleh push | 10 min |
| 1 | Salin templat, `tukar-nama`, tetapkan warna biru, `npm install`, `npm test` | F-13, F-16 | Semua ujian unit lulus | 20 min |
| 2 | Cipta D1, isi `database_id` | semua data | Database ID dalam `wrangler.toml` | 10 min |
| 3 | Google OAuth Client ID; isi `GOOGLE_CLIENT_ID`, `ADMIN_EMELS` | F-01 | `semak-konfig` lulus | 20 min |
| 4 | Commit, push, sambung Cloudflare ke repo, deploy, tambah origin Google | F-01 | Alamat `workers.dev` hidup, log masuk berfungsi | 20 min |
| 5 | Sahkan bersama: log masuk admin, cipta siri dan kuliah, tonton | F-02, F-03, F-04, F-10 | Video dimainkan; khatam ditanda | 20 min |
| 6 | Konfigurasi: kategori, nama dan teks, warna, Sijil = Papar dengan penandatangan, Kod kelas = Papar, emel hubungan, penafian, profil guru; nota PDF Drive | F-05, F-08, F-09, F-11, F-12, F-13, F-15 | Sijil dan kod kelas diuji; `/privasi` betul | 30 min |
| 7 | UAT: akaun Google lain di telefon; soal jawab, Lapor, sekat, CSV | F-06, F-07, F-14 | Semua kriteria penerimaan PRD seksyen 7 lulus | 30 min |
| 8 | Google ke Production, pengesahan jenama, serah ringkasan | F-01, F-15 | Peserta luar test-user boleh log masuk | 15 min + masa Google |

Jumlah kasar 3 hingga 4 jam kerja, dalam satu sesi atau dua. Pengesahan jenama Google boleh mengambil beberapa hari.

## 5. Senarai Task Terperinci
**Fasa 0**
- [ ] 0.1 Buat repo GitHub Private kosong dengan README; sambung ke sesi Claude Code.
- [ ] 0.2 Sahkan Zulhaimi login Cloudflare dan Google Cloud dengan akaun yang akan jadi pemilik.

**Fasa 1**
- [ ] 1.1 Salin seluruh `assets/templat/` (termasuk `.gitignore`) ke akar repo.
- [ ] 1.2 `node tools/tukar-nama.mjs "Learning Portal MBI CoE" "MBI CoE" "learning-portal-mbi-coe"` (F-13, F-16).
- [ ] 1.3 Dalam `src/lib/tetapan.js`: lalai `warna` ke `biru`; semak `nama` lalai (F-13).
- [ ] 1.4 Naikkan `VERSI` dalam `public/sw.js`.
- [ ] 1.5 `npm install`, `npm test` mesti lulus; `npm run test:d1` dan `npm run test:e2e` jika persekitaran membenarkan. Semak tangkapan skrin pada lebar 390px.

**Fasa 2**
- [ ] 2.1 Pandu: Cloudflare, Storage & databases, D1, Create database `lms-mbi-coe`. Pemilik tampal Database ID.
- [ ] 2.2 Isi `database_id` dan `database_name` dalam `wrangler.toml`.

**Fasa 3**
- [ ] 3.1 Pandu: Google Cloud, projek baharu, OAuth consent screen (External), nama aplikasi "Learning Portal MBI CoE".
- [ ] 3.2 Cipta OAuth client (Web application). Pemilik tampal **Client ID sahaja** (jangan hantar Client secret).
- [ ] 3.3 Isi `GOOGLE_CLIENT_ID` dan `ADMIN_EMELS = "zzulhaimi@gmail.com"` dalam `wrangler.toml`.
- [ ] 3.4 `node tools/semak-konfig.mjs` mesti berkata "wrangler.toml sedia".

**Fasa 4**
- [ ] 4.1 Commit dan push ke `main`.
- [ ] 4.2 Cloudflare: Workers & Pages, Create, Import a repository; Project name sama dengan `name` dalam `wrangler.toml`; Production branch `main`; Build command kosong; Deploy command `npx wrangler deploy`.
- [ ] 4.3 Pemilik tampal alamat `workers.dev`.
- [ ] 4.4 Google: tambah alamat itu (tanpa `/` hujung) sebagai Authorized JavaScript origin; tunggu beberapa minit.

**Fasa 5**
- [ ] 5.1 Pemilik buka laman, log masuk, buka `/panel/` (F-01, F-10).
- [ ] 5.2 Cipta satu siri dan satu kuliah dengan pautan YouTube Unlisted; Terbit.
- [ ] 5.3 Buka laman utama di tab lain dan tonton sebagai peserta; sahkan khatam automatik (F-03, F-04).

**Fasa 6**
- [ ] 6.1 Tetapan laman: nama, tagline, teks hero, warna Biru, Sijil = Papar, Kod kelas = Papar (F-13).
- [ ] 6.2 Isi sijil_tajuk, `sijil_penandatangan` = Zulhaimi Zulkifli, `sijil_jawatan` = Senior L&D Manager, MBI Center of Excellence (F-08).
- [ ] 6.3 Cipta kategori (F-11); isi profil guru (F-12).
- [ ] 6.4 Tambah nota PDF sebagai pautan Drive pada satu kuliah (F-05).
- [ ] 6.5 Cipta siri terhad + kod kelas, uji tebus kod (F-09).
- [ ] 6.6 Isi Emel hubungan dan penafian; semak `/privasi` (F-15).

**Fasa 7**
- [ ] 7.1 Uji dengan akaun Google lain di telefon: daftar, tonton, nota, soalan, Lapor (F-01, F-06, F-07).
- [ ] 7.2 Khatamkan satu siri dan cetak sijil ke PDF (F-08).
- [ ] 7.3 Uji sekat pengguna dan eksport CSV (F-14).
- [ ] 7.4 Pasang di telefon sebagai PWA (F-16).

**Fasa 8**
- [ ] 8.1 Google Cloud, Audience: Publish app. Branding: alamat laman dan `/privasi`.
- [ ] 8.2 Serah ringkasan satu muka (alamat, panel, cara tambah kuliah dan nota, tukar tetapan).

## 6. Pelan Testing
| Ujian | Cara | Lulus bila |
|-------|------|-----------|
| Log masuk peserta | Akaun Google bukan admin, telefon | Masuk, nama dipaparkan, boleh log keluar |
| Akses admin | Peserta cuba buka `/panel/` | Ditolak oleh server |
| Pratonton vs log masuk | Pelawat buka kuliah bukan pratonton | Diminta log masuk; `video_id` tidak didedahkan |
| Nota PDF | Pelawat vs peserta | Hanya peserta layak dialih ke Drive |
| Kod kelas | Peserta tanpa kod dan dengan kod | Siri terhad hanya muncul selepas kod sah |
| Sijil | Khatam siri | Butang sijil muncul; sijil betul nama dan penandatangan; cetak 1 muka |
| Ciri dimatikan | Sijil = Sembunyi | API sijil memulangkan 404 |
| Mobile | Telefon 390px | Tiada skrol mendatar, butang boleh ditekan |
| Prestasi | Buka laman 5 peranti serentak | Pantas, tiada ralat; pantau permintaan di Cloudflare |
| Privasi | Buka `/privasi` | Emel hubungan dipaparkan |

## 7. Deployment
Lihat Fasa 4. Setiap kemas kini kod: ubah, `npm test`, commit, push ke `main`; Cloudflare deploy automatik. Perubahan kandungan dan tetapan melalui panel tidak perlukan deploy.

## 8. Milestone
| Milestone | Tarikh sasaran (DD/MM/YYYY) | Pemilik | Status |
|-----------|-----------------------------|---------|--------|
| Kod dan ujian lulus (Fasa 1) | Perlu ditetapkan | Claude | Belum |
| Laman hidup (Fasa 4) | Perlu ditetapkan | Zulhaimi + Claude | Belum |
| Disahkan pemilik (Fasa 5 hingga 7) | Perlu ditetapkan | Zulhaimi | Belum |
| Buka kepada peserta (Fasa 8) | Perlu ditetapkan | Zulhaimi | Belum |

## 9. Serahan & Revisi
Diserahkan: alamat laman dan panel, akaun GitHub/Cloudflare/Google milik Zulhaimi, ringkasan satu muka. Pelajar dan kandungan dikawal sepenuhnya oleh pemilik. Revisi: perubahan teks, warna dan tetapan dibuat sendiri di panel. Add-on di luar skop: logo dan sandaran (R2, perlu kad), domain sendiri, artikel (F-17), kuiz, SSO korporat.

## 10. Risiko
| Risiko | Kesan | Cara kurangkan |
|--------|-------|----------------|
| Origin Google belum dikemas kini | Log masuk gagal | Tunggu beberapa minit; semak tiada `/` di hujung |
| Google masih mod Testing | Hanya test user boleh masuk | Publish app (Fasa 8) |
| Pengesahan jenama lambat | Tertunda beberapa hari | Mulakan awal; sediakan `/privasi` dan emel hubungan |
| Had Workers percuma pada 1,000 peserta aktif | Laman perlahan atau ditolak | Pantau Analytics; sedia pelan berbayar |
| Trafik tinggi pada pautan Drive | "Terlalu ramai pengguna" | Guna YouTube untuk video; kurangkan saiz PDF |
| Kandungan sulit terdedah melalui pautan | Kebocoran | Elak bahan sulit; rujuk Soalan Terbuka S-01 |
| Data hilang tanpa sandaran R2 | Kehilangan kemajuan peserta | Eksport CSV berkala; semak D1 Time Travel |
| Pemilik tertampal Client secret | Risiko keselamatan | Padam client dan cipta baharu |

## Arahan penutup untuk AI coding tool
> Baca 01-PRD.md hingga 06-IPD.md. Bina sistem mengikut IPD, mulakan dengan Fasa 0. Selepas setiap fasa, berhenti, ringkaskan apa yang siap dan cara untuk test, dan tunggu saya sahkan sebelum sambung fasa seterusnya. Jangan ubah skop atau skema tanpa tanya.
