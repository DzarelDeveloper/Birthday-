# Script Project 02 — C++ Console Birthday

Program terminal C++ yang meminta nama dan umur, menampilkan banner ASCII serta pesan dengan efek mengetik, lalu mengulang ucapan berdasarkan umur.

## Yang Dipelajari

- Input dengan `std::getline`
- Konversi string ke integer
- Fungsi dan loop
- Output bertahap
- Pembersihan terminal lintas kondisi platform

## Persyaratan

- Compiler C++ dengan dukungan C++17
- Lingkungan POSIX untuk implementasi `unistd.h` saat ini

## Compile dan Jalankan

```bash
g++ main.cpp -std=c++17 -o birthday
./birthday
```

## Cara Menggunakan

1. Masukkan nama.
2. Masukkan umur berupa angka valid.
3. Program menampilkan banner dan pesan.
4. Tekan Enter untuk melanjutkan ucapan berulang.

## Kustomisasi

- Ubah isi `happyBirthdayText`.
- Sesuaikan jeda pada `usleep()`.
- Ganti banner ASCII.
- Tambahkan validasi untuk input umur.

## Catatan Kompatibilitas

Walaupun `clearScreen()` memiliki cabang Windows, file masih mengimpor `unistd.h` dan memakai `usleep()`. Untuk Windows native, gunakan `<thread>` serta `std::this_thread::sleep_for`.

## Tantangan

- Tangani input umur yang bukan angka.
- Ganti `system()` dengan pendekatan yang lebih aman.
- Buat delay menggunakan standard library C++.

## Checklist

- [ ] Program berhasil dikompilasi
- [ ] Nama dan umur terbaca
- [ ] Efek mengetik berjalan
- [ ] Input tidak valid ditangani
