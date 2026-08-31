# Project 01 — Confetti Greeting

Kartu ulang tahun sederhana dengan judul besar dan tombol yang memicu efek confetti.

## Yang Dipelajari

- Struktur dasar HTML
- Styling responsif dengan CSS
- Event klik melalui atribut `onclick`
- Pemakaian library Canvas Confetti dari CDN

## Cara Menjalankan

Dari root repository:

```bash
python -m http.server 8000
```

Buka `http://localhost:8000/web-projects/01-confetti-greeting/`.

## Cara Menggunakan

1. Buka halaman di browser.
2. Tekan tombol 🥳.
3. Browser menjalankan fungsi `confetti()` dari library eksternal.

## Kustomisasi

- Ganti nama dan ucapan di elemen `<h1>` pada `index.html`.
- Atur warna, font, dan ukuran judul pada `style.css`.
- Ubah tampilan tombol melalui selector `button`.
- Dokumentasi opsi confetti tersedia pada library `canvas-confetti`.

## Alur Program

`index.html` memuat stylesheet dan library Canvas Confetti. Ketika tombol diklik, fungsi global `confetti()` dipanggil dan menggambar partikel pada canvas.

## Tantangan

- Tambahkan pilihan warna confetti.
- Buat efek berjalan otomatis setelah hitung mundur.
- Tambahkan input nama penerima tanpa me-refresh halaman.

## Checklist

- [ ] Halaman tampil tanpa layout terpotong
- [ ] Tombol dapat diklik
- [ ] Confetti muncul
- [ ] Nama dan pesan sudah dikustomisasi
