# Web Project 07 — Multi-Page Celebration

Pengalaman ulang tahun multi-halaman dengan intro, countdown, fireworks, halaman pesan bertipe animasi, musik latar, dan kejutan bunga.

## Isi Project

- `index.html` — intro, countdown, fireworks, dan navigasi.
- `Halaman1.html` — gambar, pesan mengetik, musik, dan tombol balasan.
- `Flowers.html` — animasi bunga serta musik.
- `style.css` dan `script.js` — animasi bunga.
- Gambar dan audio dipanggil melalui URL raw dari repository sumber agar aset biner tidak diduplikasi.

## Cara Menjalankan

```bash
python -m http.server 8000
```

Buka `http://localhost:8000/web-projects/07-multi-page-celebration/`.

## Cara Menggunakan

1. Tunggu intro dan countdown selesai.
2. Pilih **Next** untuk membuka pesan atau **Suprise** untuk animasi bunga.
3. Jika musik tidak berjalan otomatis, berinteraksilah dengan halaman atau gunakan kontrol browser.

## Yang Dipelajari

- Timeline animasi dengan GSAP
- Navigasi multi-halaman
- Animasi mengetik menggunakan `setTimeout`
- Animasi kompleks berbasis CSS
- HTML Audio dan keterbatasan autoplay

## Penyesuaian pada Koleksi

- Pemilihan posisi fireworks dibuat dinamis berdasarkan jumlah elemen yang tersedia.
- Nomor WhatsApp pribadi diganti dengan tautan balasan generik.
- Repository asal tetap tidak berubah.

## Kustomisasi

- Ganti URL gambar pada `Halaman1.html`.
- Ganti URL audio dengan aset yang memiliki izin.
- Ubah daftar teks pada `Halaman1.html`.
- Ubah background intro dan warna tema pada `index.html`.
- Sesuaikan delay GSAP jika intro terasa terlalu panjang.

## Dependensi

Demo membutuhkan internet untuk GSAP, Google Fonts, background eksternal, gambar, dan audio yang dimuat dari repository sumber.

## Tantangan

- Gabungkan style inline ke stylesheet terpisah.
- Buat tombol skip intro.
- Tambahkan kontrol audio yang terlihat.
- Ubah nama file halaman agar konsisten dan perbarui navigasinya.

## Checklist

- [ ] Countdown selesai tanpa error console
- [ ] Kedua tombol membuka halaman yang tepat
- [ ] Pesan mengetik tampil
- [ ] Bunga animasi berjalan
- [ ] Tidak ada data pribadi pada tautan publik
