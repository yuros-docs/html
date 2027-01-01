---
date: 2026-12-29T09:00:00+07:00
title: "HTML Project: Book a Table"
group: "HTML"
sorts: 112
terms: "mrkup"
owner: Insan Muliananda Hafiizh
description: "Overview of the HTML Book a Table project section featuring a booking form, emojis, and styling with five extra examples."
---

# HTML Project: Book a Table

## General
Halaman **HTML Project 7: Book a Table** merupakan bagian ketujuh dari rangkaian proyek pembuatan situs web bertahap (*Kai's Café*), yang berfokus pada pembuatan bagian pemesanan meja (*booking form*), penggunaan emoji, serta tombol aksi pemesanan (`Book`) menggunakan `index.html` dan `style.css`.

## Attribute
| Elemen / Bagian | Pengertian |
|---|---|
| `<form>` | Elemen kontainer untuk menampung input pemesanan meja tamu |
| `<label>` | Memberikan keterangan teks untuk setiap kolom input pemesanan |
| `<input>` | Kolom masukan data seperti nama tamu, tanggal, waktu, dan jumlah orang |
| `<button>` / `<input type="submit">` | Tombol aksi utama untuk mengirimkan formulir pemesanan meja |
| `index.html` & `style.css` | Berkas struktur HTML dan pengaturan tampilan CSS proyek |

## Example

### Struktur Dasar Formulir Pemesanan Meja (*Book a Table*)
Karena materi inti proyek ini berada di dalam latihan interaktif berbayar W3Schools dan tidak menampilkan potongan kode penuh di halaman publik, berikut contoh struktur kode standar proyek formulir pemesanan meja menggunakan HTML dan CSS beserta 5 variasi tambahannya.

#### Contoh asli
```html
<section id="book">
  <h2>Book a Table </h2>
  <form>
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" required>
    <label for="guests">Guests:</label>
    <input type="number" id="guests" name="guests" min="1" max="10" required>
    <button type="submit">Book</button>
  </form>
</section>
```

#### 5 contoh tambahan
**1.**
```html
<section id="reservasi">
  <h2>Pesan Meja Kafe </h2>
  <form>
    <label for="nama">Nama Pemesan:</label>
    <input type="text" id="nama" name="nama" required>
    <button type="submit">Pesan Sekarang</button>
  </form>
</section>
```

**2.**
```html
<form>
  <label for="tanggal">Tanggal Kunjungan:</label>
  <input type="date" id="tanggal" name="tanggal" required>
  <label for="waktu">Jam Kedatangan:</label>
  <input type="time" id="waktu" name="waktu" required>
  <button type="submit">Book</button>
</form>
```

**3.**
```html
<form>
  <label for="jumlah">Jumlah Tamu (1-8 orang):</label>
  <input type="number" id="jumlah" name="jumlah" min="1" max="8" value="2" required>
  <button type="submit">Konfirmasi Meja</button>
</form>
```

**4.**
```html
<form>
  <label for="area">Pilihan Area:</label>
  <select id="area" name="area">
    <option value="indoor">Indoor</option>
    <option value="outdoor">Outdoor</option>
  </select>
  <button type="submit">Book</button>
</form>
```

**5.**
```css
#book button {
  padding: 12px 24px;
  font-size: 16px;
  cursor: pointer;
}
```

## Security and Privacy
Formulir pemesanan mengumpulkan data pribadi pengunjung seperti nama, kontak, dan jadwal kunjungan. Pastikan pengiriman data menggunakan protokol HTTPS dan lakukan validasi input di sisi server sebelum menyimpan data reservasi.

## Technical Summary
Proyek ini menggabungkan elemen formulir HTML (`<form>`, `<label>`, `<input>`, `<button>`), karakter emoji UTF-8, serta penataan gaya melalui `style.css` untuk membangun bagian reservasi pada halaman web.

## Specifications
Mengacu pada standar HTML5 Forms dan CSS untuk tata letak serta tampilan tombol.

## Compability
| Lingkungan / Platform | Status Kompatibilitas |
|---|---|
| Browser Web Modern (Desktop & Seluler) | Kompatibel (input tipe `date` dan `time` menyesuaikan tampilan pemilih bawaan sistem operasi/browser) |

## Reference
W3Schools HTML Project: Book a Table: https://www.w3schools.com/html/html_project_form.php
