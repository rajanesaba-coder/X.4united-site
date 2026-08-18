# Panduan Singkat — Memasukkan LHO Canva ke Website (Mac)

Ikuti 5 langkah ini setiap kali sebuah kelompok selesai membuat LHO di Canva.

## 1. Download dari Canva
Di Canva, klik **Share → Download**. Pilih tipe file **PNG** (atau JPG),
lalu pastikan **"All pages"** dicentang kalau LHO-nya lebih dari satu halaman.
Klik **Download**. File akan masuk ke folder **Downloads** di Mac kamu.

## 2. Beri nama file secara urut
Buka folder **Downloads** lewat Finder. Ganti nama file hasil download
menjadi angka urut sesuai urutan halaman:

```
1.png
2.png
3.png
```

Cara ganti nama di Mac: klik file sekali (jangan double-click), lalu tekan
**Return/Enter**, ketik nama baru, tekan **Return/Enter** lagi.

## 3. Pindahkan ke folder kelompok yang benar
Buka folder website (folder `xunited-site`), lalu masuk ke:

```
images/kelompok1/   ← untuk Kelompok 1
images/kelompok2/   ← untuk Kelompok 2
...dst sampai kelompok8
```

Drag file `1.png`, `2.png`, dst ke folder kelompok yang sesuai.

## 4. Buka file `js/config.js`
Buka file ini pakai **TextEdit** (klik kanan file → Open With → TextEdit)
atau editor teks apa saja. Cari baris kelompok yang sesuai, misalnya:

```javascript
kelompok1: [],
```

Ubah menjadi:

```javascript
kelompok1: ["1.png", "2.png", "3.png"],
```

Simpan file (**⌘S**). Kalau pakai TextEdit, pastikan formatnya
**Plain Text** (Format → Make Plain Text) sebelum menyimpan.

## 5. Cek hasilnya
Buka file `index.html` dengan cara double-click — akan terbuka di browser
(Safari/Chrome). Kelompok yang sudah diisi akan otomatis muncul.

---

### Kalau mau upload ke GitHub Pages
Upload seluruh isi folder `xunited-site` (bukan cuma sebagian) ke repository
GitHub kamu, lalu aktifkan GitHub Pages di Settings → Pages. Setiap kali
kamu menambah gambar baru dan mengedit `js/config.js`, cukup upload ulang
(commit & push) — tidak perlu ubah kode lain.

### Catatan tentang gambar latar (background)
Website ini butuh satu gambar bertekstur vintage bernama persis:

```
images/vintage-bg.jpg
```

Taruh gambar itu di folder `images/`. Kalau file ini belum ada,
website tetap tampil rapi (ada motif kertas tua bawaan), background
foto vintage-nya saja yang belum muncul.
