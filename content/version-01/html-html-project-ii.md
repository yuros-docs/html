---
date: 2026-12-26T04:33:00+07:00
title: "HTML Project II"
group: "html"
sorts: 76
terms: "Markup / Web Technology"
owner: Noya Shafana Meshia Ave
description: "Documentation for a mini HTML project covering student profile creation, a class schedule table, a book list, a registration form, and an image gallery."
---

## General
p
Penerapan elemen dasar HTML untuk membuat halaman profil mahasiswa, tabel jadwal kuliah, daftar buku bernomor, formulir pendaftaran, dan galeri gambar beserta keterangannya.

## Attribute

- `<h1>`–`<h3>`: Membuat judul dan subjudul.
- `<p>`: Membuat paragraf.
- `<ul>` dan `<li>`: Membuat daftar tidak berurutan.
- `<ol>` dan `<li>`: Membuat daftar berurutan.
- `<table>`, `<tr>`, `<th>`, dan `<td>`: Membuat tabel.
- `<form>`, `<label>`, `<input>`, dan `<button>`: Membuat formulir.
- `required`: Menentukan input yang wajib diisi.
- `<a>` dan `href`: Membuat tautan menuju halaman lain.
- `<figure>`, `<img>`, dan `<figcaption>`: Menampilkan gambar beserta keterangannya.
- `src`, `alt`, dan `width`: Menentukan sumber, teks alternatif, dan lebar gambar.

## Example

Latihan 1–5 pada bagian HTML Project II.

### Code Snippet 1 — Profil Mahasiswa

```html
<h1>Profil Mahasiswa</h1>
<h2>Noya Shafana</h2>
<p>Program Studi: Ilmu Perpustakaan</p>

<ul>
  <li>Membaca</li>
  <li>Menulis</li>
  <li>Petualang</li>
</ul>
```

**Output:**

```text
Profil Mahasiswa

Noya Shafana
Program Studi: Ilmu Perpustakaan

• Membaca
• Menulis
• Petualang
```

### Code Snippet 2 — Jadwal Kuliah

```html
<table border="1">
  <tr>
    <th>Hari</th>
    <th>Mata Kuliah</th>
    <th>Jam</th>
  </tr>
  <tr>
    <td>Senin</td>
    <td>Katalogisasi</td>
    <td>08.00</td>
  </tr>
</table>
```

**Output:**

```text
+---------+---------------+-------+
| Hari    | Mata Kuliah   | Jam   |
+---------+---------------+-------+
| Senin   | Katalogisasi  | 08.00 |
+---------+---------------+-------+
```

### Code Snippet 3 — Daftar Buku

```html
<ol>
  <li>Laskar Pelangi</li>
  <li>Bumi Manusia</li>
  <li>Negeri 5 Menara</li>
</ol>

<a href="https://www.perpusnas.go.id/">
  Kunjungi Perpusnas
</a>
```

**Output:**

```text
1. Laskar Pelangi
2. Bumi Manusia
3. Negeri 5 Menara

Kunjungi Perpusnas
```

### Code Snippet 4 — Formulir Pendaftaran

```html
<form>
  <label for="nama">Nama:</label>
  <input type="text" id="nama" name="nama" required>

  <button type="submit">Daftar</button>
</form>
```

**Output:**

```text
Nama: [________________]

[Daftar]
```

Kolom nama wajib diisi sebelum formulir dapat dikirimkan.

### Code Snippet 5 — Galeri Gambar

```html
<figure>
  <img
    src="perpustakaan.jpg"
    alt="Ruang baca perpustakaan"
    width="300"
  >
  <figcaption>Ruang baca yang nyaman</figcaption>
</figure>
```

**Output:**

```text
[Gambar ruang baca perpustakaan]

Ruang baca yang nyaman
```

Gambar ditampilkan dengan lebar 300 piksel dan dilengkapi keterangan di bawahnya.

## Security and Privacy

- Formulir pada contoh ini hanya menggunakan HTML dan belum terhubung dengan backend untuk menyimpan data.
- Pada implementasi nyata, gunakan HTTPS untuk melindungi komunikasi data.
- Terapkan validasi input di sisi server karena atribut `required` hanya menyediakan validasi dasar pada browser.
- Gunakan perlindungan CSRF apabila formulir terhubung dengan server dan memproses data pengguna.
- Pastikan gambar dan sumber file yang digunakan berasal dari sumber yang aman dan tepercaya.

## Technical Summary

- HTML digunakan untuk membangun struktur halaman web.
- Elemen heading dan paragraf digunakan untuk menyusun informasi.
- Elemen daftar digunakan untuk menyajikan informasi secara berurutan maupun tidak berurutan.
- Elemen tabel digunakan untuk menyusun data dalam baris dan kolom.
- Elemen formulir digunakan untuk menerima masukan dari pengguna.
- Elemen figure dan figcaption digunakan untuk mengelompokkan gambar dengan keterangannya.
- Elemen semantik membantu meningkatkan keterbacaan struktur halaman dan mendukung aksesibilitas.

## Specifications

- Standar: HTML5
- Format dokumen: HTML
- Elemen utama: Heading, Paragraph, List, Table, Form, Link, dan Figure.
- Penggunaan: Pembuatan halaman web sederhana dan latihan struktur HTML.

## Compatibility

| Teknologi/Versi | Status | Catatan |
|---|---|---|
| HTML5 | Kompatibel | Menggunakan elemen HTML standar. |
| Google Chrome | Kompatibel | Mendukung elemen HTML yang digunakan. |
| Mozilla Firefox | Kompatibel | Mendukung elemen HTML yang digunakan. |
| Microsoft Edge | Kompatibel | Mendukung elemen HTML yang digunakan. |
| Safari | Kompatibel | Mendukung elemen HTML yang digunakan. |

**Catatan:** File `perpustakaan.jpg` harus tersedia pada lokasi yang sesuai dengan nilai atribut `src` agar gambar dapat ditampilkan.

## Reference

- WHATWG. (n.d.). *HTML Living Standard*. https://html.spec.whatwg.org/

- W3Schools. (n.d.). *HTML Project 2: Specials and Reviews*. https://www.w3schools.com/html/html_project_quote.php
