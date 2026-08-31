# Project 02 — Folding Birthday Card

Kartu ulang tahun bergaya lipat 3D yang terbuka ketika pointer diarahkan ke kartu.

## Yang Dipelajari

- CSS positioning
- Perspektif dan `transform-style: preserve-3d`
- Transisi serta rotasi `rotateY`
- Penyusunan lapisan menggunakan `z-index`

## Cara Menjalankan

```bash
python -m http.server 8000
```

Buka `http://localhost:8000/web-projects/02-folding-card/`.

## Cara Menggunakan

Arahkan pointer ke kartu. Sisi depan akan berputar dan menampilkan pesan di bagian dalam.

## Kustomisasi

- Ubah nama penerima pada elemen `.happy` dan `.back`.
- Ganti isi pesan pada `.cardInside`.
- Isi `src` pada gambar `.taaImg` dengan foto yang sesuai.
- Ubah warna kartu pada `.cardFront` dan `.cardInside`.
- Simpan gambar secara lokal jika tidak ingin bergantung pada URL eksternal.

## Alur Tampilan

Efek utama bekerja tanpa JavaScript. Selector `:hover` mengubah transformasi kartu dan sisi depan dengan transisi CSS.

## Catatan

Efek hover paling nyaman pada desktop. Untuk pengalaman mobile yang penuh, event tap perlu ditambahkan menggunakan JavaScript.

## Tantangan

- Tambahkan dukungan tap untuk membuka/menutup kartu.
- Tambahkan bayangan yang berubah mengikuti sudut kartu.
- Buat foto penerima tampil responsif.

## Checklist

- [ ] Kartu terbuka saat hover
- [ ] Pesan bagian dalam terbaca
- [ ] Gambar tidak rusak
- [ ] Tampilan diuji pada desktop dan mobile
