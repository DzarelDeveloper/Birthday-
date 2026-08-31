# Project 05 — Musical Birthday Card

Kartu ucapan panjang dengan gambar, musik lokal, dan perubahan efek visual berdasarkan status audio.

## Yang Dipelajari

- Elemen `<audio>`
- Event `play` dan `pause`
- Manipulasi class pada `document.body`
- Penggunaan aset audio lokal

## Cara Menjalankan

```bash
python -m http.server 8000
```

Buka `http://localhost:8000/web-projects/05-musical-card/`.

## Cara Menggunakan

Tekan kontrol play pada audio jika musik tidak berjalan otomatis. Saat audio diputar, JavaScript menambahkan class `play-music`; class tersebut dihapus ketika audio dijeda.

## Kustomisasi

- Ganti nama, pesan, dan nama pengirim di `index.html`.
- Ganti gambar pada elemen `.birthday`.
- Ganti `hbd.mp3` dengan audio milikmu dan pertahankan nama file, atau perbarui atribut `src`.
- Ubah efek `.play-music` pada `style.css`.

## Catatan Autoplay

Browser modern biasanya memblokir autoplay bersuara sebelum pengguna berinteraksi. Ini perilaku keamanan browser, bukan error pada project.

## Tantangan

- Tambahkan tombol mute dan indikator progress.
- Buat pilihan beberapa lagu.
- Tambahkan animasi yang mengikuti waktu audio.

## Checklist

- [ ] Kartu dan gambar tampil
- [ ] Audio dapat diputar
- [ ] Class berubah saat play/pause
- [ ] Audio yang digunakan memiliki izin
