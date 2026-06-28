# PLN Lisdes Monitoring Dashboard

Dashboard monitoring proyek **Listrik Desa (Lisdes) ABT** — UP2K Papua Barat Daya.
Aplikasi web statis yang membaca data **langsung dari Google Spreadsheet** (CSV terpublikasi) dan menghitung sendiri Progress, Persentase, Ranking, dan Ringkasan.

![PLN](https://img.shields.io/badge/PLN-UP2K%20Papua%20Barat%20Daya-1668b0)
![Status](https://img.shields.io/badge/status-live-1f9d57)

---

## ✨ Fitur

- **7 halaman**: Dashboard, Progress Proyek, Monitoring Harian, Peta Lokasi, Dokumentasi Foto, Laporan, Pengaturan
- **KPI otomatis**: jumlah kontrak, desa, mitra, total target/realisasi/sisa, progress keseluruhan, total rencana biaya, kapasitas & unit gardu
- **Grafik interaktif**: Target vs Realisasi, rincian per uraian pekerjaan (klik untuk filter), komposisi volume (donut), **Kurva-S Rencana vs Realisasi**, diagram batang, **grafik progress harian**
- **Filter saling terhubung**: Kabupaten, Distrik, Desa, No Kontrak, Kategori, Mitra, Uraian
- **Ranking mitra**, tabel detail berwarna (hijau/kuning/merah), riwayat harian dengan pencarian & filter tanggal
- **Export Excel (CSV)** & **Export PDF / Cetak**
- **Dark mode**, **refresh data**, **responsive** (sidebar di desktop, bottom-nav di mobile)

---

## 🚀 Cara Deploy ke GitHub Pages

1. **Buat repository baru** di GitHub (mis. `lisdes-dashboard`).
2. **Upload** seluruh isi folder ini ke repo (cara termudah: tombol *Add file → Upload files* di GitHub).
3. Buka **Settings → Pages**.
4. Pada **Build and deployment → Source**, pilih **Deploy from a branch**.
5. Pilih branch **`main`** dan folder **`/ (root)`**, lalu **Save**.
6. Tunggu 1–2 menit. Situs akan tersedia di:
   `https://<username>.github.io/<nama-repo>/`

> File `index.html` berisi seluruh aplikasi dan hanya membutuhkan `support.js` di folder yang sama. Tidak perlu build, server, atau dependency lain.

### Alternatif (via Git command line)

```bash
git init
git add .
git commit -m "PLN Lisdes Monitoring Dashboard"
git branch -M main
git remote add origin https://github.com/<username>/<nama-repo>.git
git push -u origin main
```

Lalu aktifkan GitHub Pages seperti langkah 3–6 di atas.

---

## 📊 Sumber Data

Data dibaca dari Google Sheets yang **dipublikasikan ke web** (File → Share → Publish to web → CSV):

| Sheet | Kegunaan |
|-------|----------|
| `REKAP_PROGRESS` | Target, Realisasi, Sisa per item pekerjaan |
| `INPUT_HARIAN` | Riwayat input pekerjaan harian |
| `MASTER KONTRAK` | Mitra, Kabupaten, Distrik per kontrak |
| `RENCANA BIAYA` | Rencana biaya, kapasitas & unit gardu per desa |

Progress, persentase, ranking, dan ringkasan **dihitung oleh aplikasi**, bukan disimpan di spreadsheet.

### Mengganti sumber data

URL spreadsheet ada di dalam berkas **`index.html`** (atau `Dashboard Lisdes.dc.html`). Cari `BASE`, `GID`, dan `BUDGET_URL`, ubah sesuai sheet Anda, lalu simpan. Tidak perlu proses build.

---

## 🗂️ Struktur

```
.
├── index.html                 # Aplikasi siap-deploy (entry point untuk GitHub Pages)
├── support.js                 # Runtime aplikasi (WAJIB, harus satu folder dengan index.html)
├── Dashboard Lisdes.dc.html   # Salinan sumber untuk pengembangan (identik dengan index.html)
├── .nojekyll                  # Menonaktifkan Jekyll di GitHub Pages
├── .gitignore
└── README.md
```

> Untuk **menjalankan**: `index.html` + `support.js` (keduanya wajib, dalam satu folder).
> Untuk **mengembangkan**: edit `Dashboard Lisdes.dc.html`, lalu salin menjadi `index.html`.

---

## 🛣️ Pengembangan Lanjutan

- **Peta Lokasi**: menampilkan peta sebaran titik kontrak (proyeksi koordinat Longitude/Latitude dari sheet MASTER KONTRAK), berwarna sesuai status progress dan dapat diklik.
- **Dokumentasi Foto**: siap membaca kolom `Link Foto` dari `INPUT_HARIAN` atau sheet `DOKUMENTASI`.
- **Kurva Rencana**: saat ini kurva-S logistik standar; dapat disambungkan ke bobot rencana per minggu/bulan bila tersedia.

---

## ⚠️ Catatan

- Data bersumber dari aplikasi **AppSheet** yang tersambung ke **Google Sheet**.
- Dashboard ini **read-only** untuk keperluan monitoring.
- Jika spreadsheet di-*unpublish*, akses data perlu disesuaikan kembali.

---

© UP2K Papua Barat Daya — PLN
