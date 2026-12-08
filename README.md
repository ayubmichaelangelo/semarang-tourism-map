# Semarang Tourism Map — Prototype

## Menjalankan prototype
1. Ekstrak folder/ZIP.
2. Buka `index.html` melalui browser modern (Chrome/Edge/Firefox).
3. Pastikan koneksi internet aktif karena MapLibre GL JS dan tile peta OpenStreetMap dimuat dari CDN/layanan eksternal.

## Interaksi yang tersedia
- Homepage dan navigasi anchor.
- Peta Semarang interaktif.
- Marker POI contoh dan kartu detail.
- Pencarian nama destinasi.
- Filter kategori.
- Toggle perspektif kamera 2D / 3D (tilt).
- Zoom, reset, dan tautan petunjuk arah Google Maps.

## Batasan prototype
- Data destinasi dan koordinat merupakan data contoh/pendekatan untuk demonstrasi, bukan inventaris resmi atau koordinat tervalidasi.
- Mode 3D saat ini mengubah pitch/bearing kamera pada peta dasar; belum memuat bangunan 3D atau model landmark custom.
- Kartu destinasi memakai ilustrasi emoji, bukan foto berlisensi.
- Belum terhubung ke database, autentikasi, CMS, maupun API produksi.
- Untuk produksi, gunakan penyedia vector tiles yang sesuai skala penggunaan dan patuhi kebijakan atribusi serta penggunaan tile.

## Stack tahap pertama
- Next.js + TypeScript
- Tailwind CSS
- MapLibre GL JS
- Supabase PostgreSQL + PostGIS
- Supabase Auth + Storage
