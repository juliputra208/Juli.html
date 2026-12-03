# Nusa Atelier – Website Galeri Fashion

Website galeri gambar (lookbook) statis: HTML + CSS, tanpa toko online, tanpa framework, tanpa build.
Sudah dioptimalkan untuk SEO Google, termasuk **Google Images**.

## Struktur
- `index.html` – halaman galeri (meta SEO, Open Graph, JSON-LD ImageGallery, lightbox)
- `robots.txt` – izin crawling + lokasi sitemap
- `sitemap.xml` – daftar URL dan gambar untuk Google
- `images/look-01.jpg … look-12.jpg` – foto contoh (placeholder)

## Ganti foto
1. Timpa file `images/look-01.jpg` sampai `look-12.jpg` dengan foto Anda (nama file sama).
2. Ukuran ideal: lebar 800–1200 px, format JPG/WebP, maks 300 KB per foto (kompres di squoosh.app).
3. Ubah teks `alt` tiap foto di `index.html` agar menjelaskan isi foto, mis. `Sage green linen wrap dress`. Alt text adalah faktor SEO gambar paling penting.
4. Ubah juga `width` dan `height` jika ukuran foto berbeda.
5. Untuk menambah foto: salin satu baris `<li>…</li>` di `index.html`, dan tambahkan juga di `sitemap.xml`.

## Yang WAJIB diganti
Find & Replace di semua file:
- `https://www.contoh-domain.com` → domain asli Anda
- `Nusa Atelier` → nama brand Anda
- `akun-anda` → username Instagram/Pinterest Anda

## Upload ke GitHub + online gratis
1. Buat repository baru di github.com
2. Upload semua file dan folder (Add file → Upload files) lalu Commit
3. Settings → Pages → Source: `Deploy from a branch` → `main` / `/ (root)` → Save
4. Domain sendiri: isi Custom domain di halaman yang sama dan arahkan DNS ke GitHub Pages

## Masuk Google
1. Daftar di https://search.google.com/search-console dan verifikasi domain
2. Menu Sitemaps → kirim `https://domainanda.com/sitemap.xml`
3. URL Inspection → tempel URL beranda → Request indexing
4. Tambahkan konten rutin (foto baru, halaman koleksi) agar peringkat naik
