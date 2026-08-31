# Project 04 — Surprise Gift

Kotak hadiah interaktif yang terbuka ketika diklik, menampilkan kejutan dan ucapan melalui animasi berurutan.

## Yang Dipelajari

- Event `hover` dan `click`
- Manipulasi class dengan jQuery
- Animasi berurutan menggunakan `setTimeout`
- Integrasi Animate.css

## Cara Menjalankan

```bash
python -m http.server 8000
```

Buka `http://localhost:8000/web-projects/04-surprise-gift/`.

## Cara Menggunakan

1. Arahkan pointer ke hadiah untuk melihat animasi awal.
2. Klik kotak hadiah.
3. Tutup kotak bergerak, kejutan muncul, lalu huruf ucapan tampil satu per satu.

## Kustomisasi

- Ganti huruf nama penerima di dalam elemen `#wish`.
- Ganti GIF pada elemen `#cat`.
- Ubah gambar pita dan warna kotak pada HTML/CSS.
- Sesuaikan interval animasi pada `2500 + index * 100` di `script.js`.

## Dependensi

Project menggunakan jQuery dan Animate.css melalui CDN serta gambar eksternal. Tautan aset HTTP dapat diblokir pada halaman HTTPS; gunakan HTTPS atau simpan aset secara lokal.

## Tantangan

- Buat input nama dan generate huruf secara otomatis.
- Tambahkan tombol replay.
- Ganti jQuery dengan JavaScript modern.

## Checklist

- [ ] Hadiah tampil saat halaman dimuat
- [ ] Klik hanya diproses satu kali
- [ ] Kejutan dan huruf muncul berurutan
- [ ] Aset eksternal berhasil dimuat
