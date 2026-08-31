# Project 03 — Envelope & Cake

Ucapan ulang tahun dalam amplop animasi dengan ilustrasi kue dan lilin.

## Yang Dipelajari

- Struktur komponen amplop menggunakan HTML
- Animasi dan bentuk dekoratif melalui CSS
- Event DOM dengan jQuery
- Perubahan class untuk mengontrol state

## Cara Menjalankan

```bash
python -m http.server 8000
```

Buka `http://localhost:8000/web-projects/03-envelope-cake/`.

## Cara Menggunakan

Klik amplop bertuliskan **Happy Birthday**. Script menghapus class `new` dan menambahkan class `open`, lalu CSS menjalankan animasinya.

## Kustomisasi

- Ganti pesan di dalam elemen `.letter`.
- Ubah nama pengirim pada teks **From**.
- Sesuaikan warna amplop, kue, lilin, dan api pada `style.css`.
- Atur durasi animasi melalui properti `transition`.

## Dependensi

Project memuat jQuery dan jQuery Spritely dari CDN. Koneksi internet dibutuhkan kecuali library dipindahkan menjadi aset lokal.

## Tantangan

- Tambahkan tombol untuk menutup amplop kembali.
- Hilangkan dependensi jQuery menggunakan `addEventListener`.
- Tambahkan animasi confetti setelah amplop terbuka.

## Checklist

- [ ] Amplop merespons klik
- [ ] Surat dan ilustrasi tampil
- [ ] Pesan sudah disesuaikan
- [ ] Tidak ada error pada console
