<div align="center">

# 🎂 Birthday Project Collection

**Sembilan project ulang tahun dalam satu repository: tujuh pengalaman web interaktif serta dua program berbasis Python dan C++.**

[![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![C++](https://img.shields.io/badge/C++-17-00599C?logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Projects](https://img.shields.io/badge/Projects-9-8B5CF6)](#web-projects)
[![License](https://img.shields.io/badge/License-MIT-22C55E.svg)](./LICENSE)

[Web Projects](#web-projects) · [Script Projects](#script-projects) · [Cara Menjalankan](#cara-menjalankan) · [Struktur](#struktur-repository)

</div>

---

## Tentang Koleksi

**Birthday Project Collection** menggabungkan project bertema ulang tahun yang sebelumnya tersebar menjadi jalur belajar yang lebih teratur. Project web dipisahkan dari program desktop/terminal agar teknologi, cara menjalankan, dan tujuan belajarnya tidak tercampur.

Setiap folder berdiri sendiri dan memiliki README tutorial, bagian kustomisasi, tantangan, serta checklist. Repository sumber yang menjadi asal project tetap tersedia dan tidak diubah oleh proses konsolidasi ini.

## Web Projects

| No. | Project | Level | Interaksi | Teknologi | Demo |
|---:|---|---|---|---|:---:|
| 01 | [Confetti Greeting](./web-projects/01-confetti-greeting/) | Pemula | Tombol confetti | HTML, CSS, Canvas Confetti | [Live Demo](https://dzareldeveloper.github.io/Birthday-Project-Collection/web-projects/01-confetti-greeting/) |
| 02 | [Folding Birthday Card](./web-projects/02-folding-card/) | Pemula | Hover kartu 3D | HTML, CSS Transform | [Live Demo](https://dzareldeveloper.github.io/Birthday-Project-Collection/web-projects/02-folding-card/) |
| 03 | [Envelope & Cake](./web-projects/03-envelope-cake/) | Pemula–Menengah | Buka amplop | HTML, CSS, jQuery | [Live Demo](https://dzareldeveloper.github.io/Birthday-Project-Collection/web-projects/03-envelope-cake/) |
| 04 | [Surprise Gift](./web-projects/04-surprise-gift/) | Menengah | Buka hadiah | HTML, CSS, jQuery, Animate.css | [Live Demo](https://dzareldeveloper.github.io/Birthday-Project-Collection/web-projects/04-surprise-gift/) |
| 05 | [Musical Birthday Card](./web-projects/05-musical-card/) | Menengah | Kartu dan musik | HTML Audio, CSS, JavaScript | [Live Demo](https://dzareldeveloper.github.io/Birthday-Project-Collection/web-projects/05-musical-card/) |
| 06 | [Dynamic Birthday Letter](./web-projects/06-dynamic-letter/) | Menengah | Variasi melalui URL | HTML, CSS, JavaScript, jQuery | [Live Demo](https://dzareldeveloper.github.io/Birthday-Project-Collection/web-projects/06-dynamic-letter/) |
| 07 | [Multi-Page Celebration](./web-projects/07-multi-page-celebration/) | Menengah–Lanjut | Countdown, fireworks, pesan, bunga, musik | HTML, CSS, JavaScript, GSAP | [Live Demo](https://dzareldeveloper.github.io/Birthday-Project-Collection/web-projects/07-multi-page-celebration/) |

## Script Projects

| No. | Project | Level | Interface | Teknologi | Menjalankan |
|---:|---|---|---|---|---|
| 01 | [Python Turtle Birthday](./script-projects/01-python-turtle-birthday/) | Pemula | Graphics Window | Python, Turtle | `python main.py` |
| 02 | [C++ Console Birthday](./script-projects/02-cpp-console-birthday/) | Pemula–Menengah | CLI | C++ | `g++ main.cpp -o birthday` |

## Jalur Belajar

1. Pelajari **Web 01–02** untuk fondasi HTML, CSS, event sederhana, dan transformasi.
2. Lanjutkan ke **Web 03–06** untuk manipulasi DOM, animasi, audio, dan parameter URL.
3. Gunakan **Web 07** untuk memahami alur beberapa halaman dan timeline animasi.
4. Coba **Script 01** untuk grafis Turtle dan koordinat.
5. Akhiri dengan **Script 02** untuk input, output, fungsi, loop, dan kompilasi C++.

## Cara Menjalankan

### Seluruh web project

```bash
git clone https://github.com/DzarelDeveloper/Birthday-Project-Collection.git
cd Birthday-Project-Collection
python -m http.server 8000
```

Buka `http://localhost:8000/web-projects/01-confetti-greeting/`. Jika `python` tidak tersedia, gunakan `python3`. Live Server di Visual Studio Code juga dapat digunakan.

### Python Turtle

```bash
cd script-projects/01-python-turtle-birthday
python main.py
```

### C++ Console

```bash
cd script-projects/02-cpp-console-birthday
g++ main.cpp -std=c++17 -o birthday
./birthday
```

Pada Windows, hasil kompilasi biasanya dijalankan dengan `birthday.exe`. Implementasi C++ menggunakan `unistd.h`, sehingga paling langsung dijalankan pada Linux/macOS atau lingkungan kompatibel POSIX.

## Panduan Kustomisasi

- Ganti nama penerima, isi pesan, dan nama pengirim.
- Gunakan aset gambar dan audio yang memiliki izin.
- Hindari mencantumkan nomor telepon, alamat, email pribadi, atau data sensitif.
- Periksa seluruh URL eksternal sebelum memublikasikan halaman.
- Uji web project pada desktop dan mobile.
- Baca README di setiap folder sebelum mengubah program.

## Dependensi Eksternal

Sebagian web project memuat Canvas Confetti, jQuery, Animate.css, GSAP, Google Fonts, dan gambar melalui CDN. Koneksi internet mungkin dibutuhkan. Browser juga dapat memblokir autoplay audio sampai pengguna berinteraksi dengan halaman.

## Struktur Repository

```text
Birthday-Project-Collection/
├── web-projects/
│   ├── 01-confetti-greeting/
│   ├── 02-folding-card/
│   ├── 03-envelope-cake/
│   ├── 04-surprise-gift/
│   ├── 05-musical-card/
│   ├── 06-dynamic-letter/
│   └── 07-multi-page-celebration/
├── script-projects/
│   ├── 01-python-turtle-birthday/
│   └── 02-cpp-console-birthday/
├── LICENSE
└── README.md
```

## Privasi dan Keamanan

Versi konsolidasi menghapus tujuan nomor WhatsApp pribadi dari project multi-page dan menggunakan tautan balasan generik. Jika parameter URL akan ditampilkan ke halaman, gunakan `textContent`, bukan menyisipkan input pengguna langsung melalui `innerHTML`.

## Kontribusi

Issue dan pull request dipersilakan. Pertahankan project agar mudah dipelajari, dokumentasikan dependensi, dan jangan menyertakan data pribadi atau aset tanpa izin.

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
