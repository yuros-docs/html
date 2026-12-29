---
date: 2026-12-29T09:13:00+07:00
title: "HTML Project V"
group: "HTML Tutorial"
sorts: 79
terms: "programming"
owner: Safarah Nadia Shifa
description: "A structured practice project combining semantic HTML5 elements, internal navigation, tables, forms, and accessible media."
---

## General
Proyek latihan HTML dirancang untuk menggabungkan berbagai konsep dasar yang sudah dipelajari—mulai dari struktur dokumen, elemen semantik (`header`, `nav`, `main`, `footer`), tabel informasi, hingga formulir kontak.

Dengan menyusun satu halaman utuh, kita terbiasa menjaga hierarki tag agar tetap rapi, mudah dibaca oleh mesin pencari (SEO), dan ramah bagi pembaca layar (aksesibilitas).

## Attribute
- **Elemen Semantik**: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, dan `<footer>`.
- **Metadata**: `<meta charset="UTF-8">` dan `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.
- **Interaksi dasar**: Tautan navigasi internal menggunakan atribut `href="#bagian"`.
- **Tabel & Form**: Kombinasi penyajian data dan pengumpulan masukan pengguna.

## Example

### code snipet 1
Kerangka dasar halaman proyek HTML5 semantik.
```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Proyek HTML V</title>
</head>
<body>
  <header>
    <h1>Portal Informasi</h1>
  </header>
  <main>
    <section id="tentang">
      <h2>Tentang</h2>
      <p>Halaman latihan struktur HTML modern.</p>
    </section>
  </main>
  <footer>
    <p>&copy; 2026 Proyek Latihan</p>
  </footer>
</body>
</html>
```

### code snipet 2
Menu navigasi internal menuju bagian halaman.
```html
<nav>
  <a href="#tentang">Tentang</a> |
  <a href="#jadwal">Jadwal</a> |
  <a href="#kontak">Kontak</a>
</nav>
```

### code snipet 3
Bagian tabel jadwal kegiatan di dalam `<section>`.
```html
<section id="jadwal">
  <h2>Jadwal Kegiatan</h2>
  <table border="1" style="width:100%">
    <tr><th>Hari</th><th>Kegiatan</th></tr>
    <tr><td>Senin</td><td>Belajar HTML & CSS</td></tr>
    <tr><td>Rabu</td><td>Latihan JavaScript</td></tr>
  </table>
</section>
```

### code snipet 4
Formulir kontak sederhana.
```html
<section id="kontak">
  <h2>Hubungi Kami</h2>
  <form action="/kirim" method="post">
    <label for="nama">Nama:</label><br>
    <input type="text" id="nama" name="nama" required><br>
    <button type="submit">Kirim</button>
  </form>
</section>
```

### code snipet 5
Menambahkan gambar dengan teks alternatif yang jelas.
```html
<figure>
  <img src="banner.jpg" alt="Ilustrasi proyek web" width="400">
  <figcaption>Tampilan proyek halaman web sederhana.</figcaption>
</figure>
```

## Security and Privacy
Pastikan setiap tautan eksternal yang menggunakan `target="_blank"` disertai atribut `rel="noopener noreferrer"` agar halaman baru tidak bisa memanipulasi tab asal (*reverse tabnabbing*). Untuk form, gunakan metode `POST` dan protokol HTTPS saat mengirim data sensitif.

## Technical Summary
Struktur semantik membantu browser membentuk *accessibility tree* secara akurat. Validasi struktur dokumen dapat dilakukan secara rutin menggunakan validator W3C untuk memastikan tidak ada tag yang tertinggal atau bersarang dengan keliru.

## Spesifications
- **Standar**: HTML Living Standard (HTML5)
- **Encoding**: UTF-8
- **Aksesibilitas**: Rekomendasi WCAG 2.1 (label form, atribut `alt`)

## Compability

| Browser | Status Dukungan | Keterangan |
| --- | --- | --- |
| Chrome | Didukung penuh | Mendukung seluruh elemen semantik |
| Firefox | Didukung penuh | Didukung penuh |
| Edge | Didukung penuh | Didukung penuh |
| Safari | Didukung penuh | Didukung penuh |

## Reference
- MDN Web Docs. (n.d.). *HTML elements reference*. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/HTML/Element
- W3Schools. (n.d.). *HTML tutorial*. Retrieved December 28, 2026, from https://www.w3schools.com/html/default.asp
