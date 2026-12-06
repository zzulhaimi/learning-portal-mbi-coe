# TRD: Learning Portal MBI CoE

## 1. Overview
Aplikasi JavaScript biasa (tiada build step) yang dihidang oleh satu Cloudflare Worker. Fail statik (`public/`) dan API (`src/`) berada dalam satu projek. Data disimpan dalam Cloudflare D1 (SQLite terurus). Log masuk menggunakan Google Identity Services; Worker mengesahkan ID token dan mengeluarkan kuki sesi. Video dimainkan daripada YouTube (Unlisted); nota PDF ialah pautan fail Google Drive yang dialihkan oleh Worker selepas semakan kelayakan. Deploy automatik bila kod ditolak ke GitHub.

## 2. Technical Goals
- Kos hosting RM0 (pelan percuma Cloudflare); tiada kad didaftarkan.
- Boleh dipakai di telefon dan desktop; boleh dipasang sebagai PWA.
- Tahan 300 hingga 1,000 peserta (lihat seksyen 7 untuk had yang perlu dipantau).
- Tiada rahsia (secret) dalam sistem; hanya tiga nilai konfigurasi bukan rahsia.
- Semua keputusan akses dibuat di server.

## 3. Technology Stack
| Layer | Teknologi | Fungsi | Sebab dipilih |
|-------|-----------|--------|---------------|
| Frontend | HTML/CSS/JS biasa, PWA | Halaman peserta (`public/index.html`, `app.js`) dan panel (`public/panel/`) | Templat sedia ada, tiada build, laju di telefon |
| Backend | Cloudflare Workers | API, semakan role, halaman server (`/privasi`, `/sijil/<kod>`, artikel) | Percuma, tiada pelayan untuk dijaga |
| Database | Cloudflare D1 | Pengguna, siri, kuliah, kemajuan, soalan, sijil | Percuma, SQL sebenar, skema memasang diri |
| Auth | Google Identity Services (OAuth Client ID) | Log masuk tanpa kata laluan | Semua peserta ada akaun Google |
| Hosting | Cloudflare Workers (`workers.dev`) | Hidang laman dan API | Percuma; disambung ke GitHub untuk deploy automatik |
| Storan fail | Tiada (YouTube dan Google Drive) | Video dan nota PDF melalui pautan | Mengelak pendaftaran kad (R2) |
| Notifikasi/Integrasi | Tiada | - | Di luar skop |

Mengapa bukan stack lalai (Apps Script + Sheets): templat LMS ini sudah diuji penuh pada Cloudflare Workers + D1, pemilik sudah ada akaun Cloudflare, dan D1 lebih sesuai untuk 1,000 peserta berbanding Sheets.

## 4. Seni Bina
```mermaid
flowchart LR
  B[Browser peserta / admin] -->|HTTPS| W[Cloudflare Worker]
  W -->|statik| P[public/ index, panel, sw.js]
  W -->|SQL| D[(D1)]
  B -->|ID token| G[Google Identity]
  W -->|semak token| G
  B -->|iframe| Y[YouTube Unlisted]
  W -->|302 selepas semak| R[Google Drive PDF]
  GH[GitHub repo] -->|push main| CF[Cloudflare build]
  CF --> W
```

## 5. Authentication & Authorization
- Log masuk: butang Google menghantar ID token ke `/auth/google`. Worker mengesahkan token (audience = `GOOGLE_CLIENT_ID`) dan mencipta sesi. Token kuki disimpan sebagai hash SHA-256 dalam jadual `sesi`; token sebenar tidak disimpan.
- Role: admin ditentukan oleh `ADMIN_EMELS` dalam `wrangler.toml` (`zzulhaimi@gmail.com`) serta jadual `admin_tambahan`; guru oleh jadual `guru`; selebihnya peserta.
- Semakan role dan kelayakan sentiasa di server (`src/lib/pelajar.js`, `src/admin-api.js`). `video_id` dan pautan nota hanya diserahkan kepada yang layak.
- Tempoh sesi lalai 30 hari (`hari_sesi`, boleh ubah di Tetapan laman, 1 hingga 365).
- Sekat akaun: `pengguna.disekat = 1` menolak log masuk.
- Ciri yang dimatikan (sijil, kod kelas) memulangkan 404 daripada API.

## 6. Keselamatan
- Tiada kata laluan, API key atau service credential dalam frontend atau repo. Client ID Google bukan rahsia. Jangan sekali-kali tampal Client secret dalam chat atau kod.
- Semua SQL dalam `src/repo.js` menggunakan parameter bound; input disahkan di server (`src/lib/tetapan.js`, `kandungan.js`, `media.js`).
- Gambar (thumbnail, gambar guru) hanya daripada Google Drive; URL luar ditolak oleh `media.js`.
- Had cubaan tebus kod kelas (jadual `kod_cubaan`).
- Data peribadi (PDPA): nama dan emel daripada akaun Google, kemajuan tontonan, soalan dan laporan. Hanya admin boleh melihat emel peserta. Notis privasi dipaparkan di `/privasi`. Tujuan simpan: log masuk, simpan kemajuan, keluarkan sijil, selia kandungan. Tempoh simpanan belum ditetapkan (Soalan Terbuka).
- Had yang diterima: sesiapa yang ada pautan YouTube/Drive boleh membukanya di luar laman. Tidak sesuai untuk bahan sulit.
- Backup: lihat BSD seksyen 8.

## 7. Had & Kuota Platform
Semua angka berikut ikut ingatan dan **perlu disahkan** di dashboard Cloudflare sebelum go-live:
- Workers percuma: kira-kira 100,000 permintaan sehari. Satu peserta aktif boleh menjana puluhan permintaan (fail statik + API). Pada 1,000 peserta aktif dalam sehari, had boleh didekati. Pantau Analytics; pelan berbayar bermula sekitar USD5 sebulan jika perlu.
- D1 percuma: had baris dibaca/ditulis sehari dan saiz storan (perlu disahkan).
- YouTube: tiada had praktikal untuk penonton; video Unlisted.
- Google Drive: pautan PDF boleh kena had trafik Google jika terlalu ramai membuka serentak.
- Google OAuth: mod *Testing* menghadkan kepada test user; mesti **Publish app** (Production) sebelum dibuka kepada pelajar. Pengesahan jenama boleh mengambil beberapa hari.

## 8. Integrasi
Google Identity Services (log masuk), YouTube (pemain terbenam), Google Drive (pautan PDF dan gambar). Tiada integrasi lain.

## 9. Deployment & Environment
- Repo GitHub peribadi (Private); pemilik akaun: Zulhaimi (disahkan pada langkah serah).
- Cloudflare Workers disambung ke repo (Workers & Pages, Import a repository). Production branch `main`; build command kosong; deploy command `npx wrangler deploy`; nama projek sama tepat dengan `name` dalam `wrangler.toml`.
- Konfigurasi dalam `wrangler.toml`: `database_id` (D1), `GOOGLE_CLIENT_ID`, `ADMIN_EMELS`. Semak dengan `node tools/semak-konfig.mjs`.
- Alamat: `https://learning-portal-mbi-coe.<subdomain>.workers.dev` (andaian nama Worker). Tambah alamat itu sebagai *Authorized JavaScript origin* di Google.
- Setiap perubahan fail dalam `public/` mesti menaikkan `VERSI` dalam `public/sw.js`.

## 10. Andaian & Soalan Terbuka
- Andaian: pemilik boleh menerima had percuma Cloudflare; tiada keperluan SLA.
- Soalan: tempoh simpanan data peserta selepas tamat latihan? Perlu sekatan akses kepada kakitangan sahaja (domain emel korporat)? Templat tidak menyekat domain secara lalai; kod kelas ialah cara sedia ada.
