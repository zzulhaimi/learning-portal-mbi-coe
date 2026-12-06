# DBD: Learning Portal MBI CoE

## 1. Overview
Rasa: bersih, profesional dan korporat, mesra telefon, fokus pada video dan senarai kuliah. Biru lembut sebagai warna utama, banyak ruang putih, kad bersudut bulat.

## 2. Brand Identity
- Nama: Learning Portal MBI CoE (pendek: MBI CoE).
- Logo: tiada (logo memerlukan R2; tanpa logo, laman memaparkan nama). Sahkan sama ada logo diperlukan (PRD S-03).
- Nada: formal-mesra, Bahasa Malaysia dengan istilah Inggeris yang lazim.
- Pengguna sasaran: kakitangan atau peserta latihan, kebanyakannya membuka di telefon.

## 3. Color Palette
Warna tema dipilih: **Biru** (`warna = biru` dalam Tetapan laman dan lalai kod). Nilai diambil daripada `:root[data-warna=biru]` dalam `public/gaya.css`; warna status (success/warning/danger) daripada `tema.css`.
| Peranan | Nama | Hex | Guna untuk |
|---------|------|-----|-----------|
| Primary (brand) | Biru laut | #1D4ED8 | Butang utama, header, sijil |
| Accent | Biru aksen | #1E4FD0 | Pautan, fokus |
| Accent strong | Biru pekat | #173EA6 | Hover/aktif |
| Accent soft | Biru muda | #E6EDFC | Lencana, latar terpilih |
| Background | Putih | #FFFFFF | Latar halaman |
| Surface | Kelabu terang | #F5F8FE | Kad, jadual |
| Text | Dakwat | #0F1A2E | Teks utama |
| Text sekunder | Dakwat 2 | #4E5B74 | Teks sokongan |
| Text halus | Dakwat 3 | #8591A8 | Hiasan sahaja |
| Success | Hijau | #12784A / lembut #E6F4EC | Khatam |
| Warning | Ambar | #8A5A12 / lembut #FBF0DE | Menunggu kelulusan |
| Danger | Merah | #C21327 / lembut #FCE9EC | Ralat, Lapor |

Kontras (dikira): brand pada putih 6.7:1, aksen 6.81:1, teks 17.39:1, teks sekunder 6.83:1 (semua lulus 4.5:1). Warna status daripada `tema.css`: success 4.86:1, warning 5.24:1, danger 5.27:1 pada latar lembut masing-masing (lulus). **#8591A8 pada putih hanya 3.18:1 dan gagal**: jangan guna untuk teks bermakna (termasuk label `kicker` 11px); guna #4E5B74.

## 4. Typography
- Font utama: Inter, fallback system-ui (`-apple-system`, Segoe UI, Roboto, Arial). Jika Inter tidak dimuat, fallback sistem diterima.
- Saiz: body 15px/1.6; H1 mengikut hero (responsif); kicker 11px berat 700 huruf besar (guna warna #4E5B74, bukan #8591A8).
- Teks Arab: tidak digunakan.

## 5. Spacing & Layout
- Skala jarak 4/8/12/16/24/32/48/72px (`--s1` hingga `--s8`).
- Lebar kandungan maksimum 1200px; padding sisi 24px.
- Jejari: 20px (kad besar), 14px, 10px, pil 999px.
- Breakpoint utama: telefon 390px (wajib diuji), tablet, desktop.

## 6. UI Components
- **Butang:** primary (latar brand, teks putih), secondary (garis), danger (merah); disabled kelabu; fokus `outline: 2px solid accent`.
- **Input/borang:** label di atas, mesej ralat merah di bawah medan; medan panel dengan had aksara.
- **Jadual (panel):** header kelabu terang, baris dengan garis `--line`, carian dan penapis; eksport CSV pada Pengguna.
- **Kad siri:** thumbnail, kategori (lencana biru muda), tajuk, nama guru, peratus kemajuan.
- **Pemain kuliah:** nisbah 16:9, butang **Tandakan selesai** (untuk Drive; tidak perlu untuk YouTube), blok Nota, Soal jawab, **Lapor**.
- **Lencana status:** Draf (kelabu), Menunggu (ambar), Terbit (hijau).
- **Toast/modal:** pengesahan simpan, ralat; modal log masuk Google.
- **Sijil:** latar putih, bingkai biru brand, nama peserta besar, tajuk siri, tarikh, kod semakan, penandatangan: Zulhaimi Zulkifli, Senior L&D Manager, MBI Center of Excellence. Muat satu muka A4 landskap semasa cetak.

## 7. Ikon & Imej
Ikon PWA 192/512 dan maskable dijana oleh `tools/jana-ikon.mjs` daripada nama pendek dan warna. Thumbnail 16:9 daripada Google Drive; jika kosong, gambar automatik daripada video.

## 8. Rujukan
Tiada rujukan daripada pemilik. Gaya mengikut templat `lms-percuma`; ubah hanya warna (biru).
