<div align="center">

# 🎂 Birthday Web Collection

**Koleksi enam kartu ucapan ulang tahun interaktif berbasis HTML, CSS, dan JavaScript—disusun dari pengalaman paling sederhana hingga interaksi yang lebih lengkap.**

[![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Projects](https://img.shields.io/badge/Projects-6-8B5CF6)](#koleksi-project)
[![License](https://img.shields.io/badge/License-MIT-22C55E.svg)](./LICENSE)

[Koleksi](#koleksi-project) · [Mulai](#cara-menjalankan) · [Kustomisasi](#panduan-kustomisasi) · [Struktur](#struktur-repository)

</div>

---

## Tentang Project

**Birthday Web Collection** adalah kumpulan mini-project web statis untuk membuat ucapan ulang tahun digital yang lebih menarik daripada pesan teks biasa. Setiap project menawarkan gaya dan interaksi berbeda: confetti, kartu lipat 3D, amplop animasi, hadiah kejutan, musik, dan surat dinamis.

Seluruh project dapat dipelajari secara terpisah. Tidak ada backend, database, proses build, atau instalasi package. Cukup buka file `index.html` atau jalankan melalui local server.

## Koleksi Project

| No. | Project | Level | Interaksi | Teknologi Utama | Demo |
|---:|---|---|---|---|:---:|
| 01 | [Confetti Greeting](./projects/01-confetti-greeting/) | Pemula | Klik tombol untuk confetti | HTML, CSS, Canvas Confetti | [Live Demo](https://dzareldeveloper.github.io/Birthday-/projects/01-confetti-greeting/) |
| 02 | [Folding Birthday Card](./projects/02-folding-card/) | Pemula | Hover untuk membuka kartu | HTML, CSS 3D Transform | [Live Demo](https://dzareldeveloper.github.io/Birthday-/projects/02-folding-card/) |
| 03 | [Envelope & Cake](./projects/03-envelope-cake/) | Pemula–Menengah | Klik amplop untuk membuka surat | HTML, CSS, jQuery | [Live Demo](https://dzareldeveloper.github.io/Birthday-/projects/03-envelope-cake/) |
| 04 | [Surprise Gift](./projects/04-surprise-gift/) | Menengah | Klik hadiah untuk animasi kejutan | HTML, CSS, jQuery, Animate.css | [Live Demo](https://dzareldeveloper.github.io/Birthday-/projects/04-surprise-gift/) |
| 05 | [Musical Birthday Card](./projects/05-musical-card/) | Menengah | Putar musik dan baca kartu | HTML Audio, CSS, JavaScript | [Live Demo](https://dzareldeveloper.github.io/Birthday-/projects/05-musical-card/) |
| 06 | [Dynamic Birthday Letter](./projects/06-dynamic-letter/) | Menengah | Konten berubah melalui parameter URL | HTML, CSS, JavaScript, jQuery | [Live Demo](https://dzareldeveloper.github.io/Birthday-/projects/06-dynamic-letter/) |

> Buka README di dalam setiap folder untuk mengikuti tutorial, memahami alur program, dan menemukan bagian yang dapat dikustomisasi.

## Jalur Belajar

1. Mulai dari **Project 01** untuk memahami struktur halaman, styling, dan event klik.
2. Pelajari **Project 02** untuk melihat transformasi dan perspektif 3D menggunakan CSS.
3. Lanjutkan ke **Project 03–04** untuk event DOM dan animasi berbasis jQuery.
4. Gunakan **Project 05** untuk mempelajari HTML Audio dan event play/pause.
5. Akhiri dengan **Project 06** untuk memahami parameter URL serta konten dinamis.

## Cara Menjalankan

### Opsi 1 — Buka langsung

Masuk ke salah satu folder project lalu buka `index.html` menggunakan browser.

### Opsi 2 — Local server (direkomendasikan)

```bash
git clone https://github.com/DzarelDeveloper/Birthday-.git
cd Birthday-
python -m http.server 8000
```

Kemudian buka:

```text
http://localhost:8000/projects/01-confetti-greeting/
```

Jika perintah `python` tidak tersedia, gunakan `python3`. Kamu juga dapat memakai ekstensi **Live Server** di Visual Studio Code.

## Panduan Kustomisasi

Pada setiap project, kamu dapat mengganti:

- Nama penerima pada `index.html`.
- Isi pesan dan nama pengirim.
- Warna, ukuran, font, serta tata letak pada `style.css`.
- Foto atau ilustrasi melalui atribut `src` pada elemen `<img>`.
- Musik pada Project 05 dengan mengganti `hbd.mp3`.
- Perilaku animasi dan interaksi pada `script.js`.

Setelah mengubah isi, periksa kembali tampilannya pada desktop dan perangkat mobile.

## Dependensi Eksternal

Beberapa animasi membutuhkan koneksi internet karena dimuat melalui CDN:

| Library / Asset | Digunakan oleh |
|---|---|
| Canvas Confetti | Project 01 |
| jQuery | Project 03, 04, dan 06 |
| Animate.css | Project 04 |
| Google Fonts / Normalize.css | Beberapa project |
| Gambar eksternal | Project 02, 04, dan 05 |

Jika CDN atau gambar eksternal tidak tersedia, sebagian tampilan atau animasi mungkin tidak bekerja. Untuk penggunaan jangka panjang, simpan aset yang memiliki izin penggunaan secara lokal dan perbarui referensinya.

## Struktur Repository

```text
Birthday-/
├── projects/
│   ├── 01-confetti-greeting/
│   ├── 02-folding-card/
│   ├── 03-envelope-cake/
│   ├── 04-surprise-gift/
│   ├── 05-musical-card/
│   └── 06-dynamic-letter/
├── LICENSE
└── README.md
```

Setiap folder project memiliki entry point `index.html`, stylesheet, file JavaScript jika diperlukan, aset lokal, dan README tutorial.

## Catatan Browser

- Gunakan browser modern seperti Chrome, Firefox, Edge, atau Safari.
- Browser biasanya memblokir autoplay audio sampai pengguna berinteraksi dengan halaman.
- Efek hover pada kartu lipat lebih nyaman digunakan dengan mouse; pengalaman layar sentuh dapat berbeda.
- Dukungan responsif berbeda pada setiap project karena koleksi ini berfokus pada eksplorasi animasi web.

## Privasi dan Penggunaan Aset

Jangan memasukkan nomor telepon, alamat, email pribadi, atau foto sensitif jika halaman akan dipublikasikan. Pastikan gambar, musik, font, dan aset eksternal yang digunakan memiliki izin yang sesuai.

## Kontribusi

Issue dan pull request dipersilakan. Pertahankan setiap project agar mudah dipelajari, hindari memasukkan data pribadi, dan sertakan dokumentasi jika menambah dependensi atau variasi baru.

## Author

Dibuat dan dikelola oleh **Muhamad Dzarel Alghifari**.

- GitHub: [@DzarelDeveloper](https://github.com/DzarelDeveloper)
- Website: [dzarel.com](https://dzarel.com)

## License

Repository ini menggunakan [MIT License](./LICENSE).

---

<div align="center">

**Make every birthday message feel a little more special. 🎉**

</div>
