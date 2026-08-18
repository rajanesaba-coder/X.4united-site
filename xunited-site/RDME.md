# X.4 UNITED — Archives of Observation

Website statis (HTML/CSS/JS murni, tanpa backend, tanpa database) untuk
menampilkan LHO tiap kelompok dalam bentuk gambar hasil desain Canva.

## Struktur

```
index.html          → halaman utama (daftar 8 kelompok)
kelompok.html        → halaman detail satu kelompok (?id=1 .. ?id=8)
css/style.css        → semua styling
js/config.js          ← FILE YANG PALING SERING DIEDIT
js/main.js            (jangan diedit, logika halaman utama)
js/kelompok.js         (jangan diedit, logika halaman detail + lightbox)
images/vintage-bg.jpg  → gambar latar hero (taruh sendiri di sini)
images/kelompok1..8/   → taruh gambar LHO tiap kelompok di sini
```

## Cara menambah/menghapus halaman LHO

Edit **hanya** `js/config.js`. Tambah atau hapus nama file di dalam
array kelompok yang sesuai. Lihat `PANDUAN-PENGGUNA-MAC.md` untuk
langkah lengkap dengan screenshot alur di Mac.

## Testing lokal

Cukup buka `index.html` langsung di browser (double-click). Tidak perlu
server atau instalasi apa pun.

## Deploy ke GitHub Pages

1. Push seluruh folder ini ke repository GitHub.
2. Settings → Pages → pilih branch `main`, folder `/ (root)`.
3. Selesai — situs langsung online.
