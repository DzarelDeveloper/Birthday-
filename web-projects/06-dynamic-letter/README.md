# Project 06 — Dynamic Birthday Letter

Surat ulang tahun animatif yang membaca parameter dari URL dan memilih variasi isi pesan.

## Yang Dipelajari

- Membaca parameter URL
- `decodeURIComponent`
- Conditional rendering
- Mengganti isi elemen dengan JavaScript
- Animasi berbasis CSS dan jQuery

## Cara Menjalankan

```bash
python -m http.server 8000
```

Buka salah satu URL berikut:

```text
http://localhost:8000/web-projects/06-dynamic-letter/
http://localhost:8000/web-projects/06-dynamic-letter/?seg=fundraisers
```

## Cara Kerja

`script.js` membaca parameter `seg`. Nilai `fundraisers` menampilkan variasi pesan khusus; nilai lainnya memakai pesan umum.

Parameter `name` juga dibaca oleh script, tetapi template saat ini belum memasukkan nilainya ke tampilan. Jika ingin nama tampil dinamis, hubungkan variabel `birthdayName` ke elemen judul atau pesan.

## Kustomisasi

- Ubah pesan umum dan pesan `fundraisers` pada `script.js`.
- Ganti tautan `placeholderlink` dengan URL yang benar atau hapus tombolnya.
- Gunakan HTTPS untuk Google Fonts agar tidak terkena mixed-content blocking.
- Tambahkan validasi dan output aman jika nilai URL akan ditampilkan.

## Catatan Keamanan

Hindari memasukkan parameter URL langsung melalui `innerHTML`. Jika menampilkan nama pengguna, gunakan `textContent` agar karakter HTML tidak dieksekusi.

## Tantangan

- Gunakan `URLSearchParams` sebagai pengganti regex.
- Tampilkan parameter `name` dengan `textContent`.
- Tambahkan beberapa template pesan tanpa menduplikasi markup.
- Ganti jQuery dengan JavaScript modern.

## Checklist

- [ ] Pesan umum tampil
- [ ] Variasi `seg=fundraisers` bekerja
- [ ] Tautan placeholder sudah diperbaiki atau dihapus
- [ ] Input URL ditampilkan secara aman
