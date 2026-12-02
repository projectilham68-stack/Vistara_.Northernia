# Vistara Northernia — Interactive Property Catalog (Mandala Bumantara)

Website katalog properti interaktif (Single Page Application) bergaya **American Classic** untuk proyek hunian **Vistara Northernia** oleh **Mandala Bumantara**.

## Struktur Proyek
- `index.html` — Halaman katalog 9 section lengkap (Cover, Architectural Concept Design, Site Plan, Denah, Contoh Kavling Unit 6, Value & Lokasi Strategis, Spesifikasi Bangunan, Galeri Interior, Penutup & Kontak)
- `vercel.json` — Konfigurasi resmi Vercel (`outputDirectory: "."`) agar folder `public/images/` tidak memicu error 404 saat deploy
- `css/style.css` — Tema warna Deep Charcoal (`#1A1D24`), Warm Cream (`#F5F3EE`), Champagne Gold (`#C5A880`), navbar adaptif gelap/terang, font angka sans-serif, dan Lightbox
- `js/app.js` — Interaktivitas: scroll-spy, transisi tema header gelap/terang, Side Dot Navigation, Tab Switcher Denah (1st Floor / 2nd Floor / Berdampingan), Filter Galeri Interior, dan Lightbox Zoom
- `public/images/` — Seluruh aset gambar dari Google Drive yang sudah dipetakan & dioptimasi ke WebP/PNG (`logo/`, `exterior/`, `plans/`, `interior/`)
- `scripts/map_drive_assets.py` — Script Python untuk memetakan ulang & mengoptimasi aset dari folder Google Drive

## Deploy ke Vercel (Otomatis / Zero-Config)
1. Push seluruh isi folder ini (pastikan `index.html` dan `vercel.json` berada tepat di root repositori GitHub Anda, bukan di dalam subfolder ekstra).
2. Di dashboard Vercel, klik **Add New → Project** dan pilih repositori GitHub Anda.
3. Biarkan **Framework Preset: Other** lalu klik **Deploy** — file `vercel.json` otomatis mengarahkan Output Directory ke root (`.`) sehingga `index.html`, `css/`, `js/`, dan `public/images/` langsung terbaca tanpa error 404.

## Deploy ke GitHub Pages
1. Unggah seluruh isi folder ini ke repositori GitHub.
2. Buka **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `/root`)**.
