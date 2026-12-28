---
date: 2026-12-28T00:42:00+07:00
title: "HTML Favicon"
group: "HTML"
sorts: 33
terms: "programming"
owner: "Awan Oktakirana Sasi"
description: "A complete guide on how to add a favicon to an HTML webpage using the <link> element, along with supported file formats in different browsers."
---

## General

**Favicon** adalah gambar kecil yang ditampilkan di sebelah kiri judul halaman pada tab *browser*. Anda dapat menggunakan gambar apa pun sebagai favicon, atau membuatnya sendiri melalui situs seperti `https://www.favicon.cc`. Karena ukurannya yang kecil, sebaiknya gunakan gambar yang sederhana dengan kontras warna yang tinggi agar tetap terlihat jelas.

## Attribute

Berikut adalah langkah dan atribut utama untuk menambahkan favicon di HTML:

1. **Menyimpan File Gambar Favicon**
   Simpan gambar favicon Anda di direktori *root* *webserver*, atau buat sebuah folder bernama `images` di dalam direktori *root* lalu simpan gambar favicon di dalamnya. Nama file yang paling umum digunakan untuk favicon adalah `favicon.ico`.

2. **Menggunakan Elemen `<link>`**
   Tag `<link>` mendefinisikan hubungan antara dokumen HTML dengan sumber daya eksternal. Untuk memasang favicon, tambahkan elemen `<link>` di dalam file `index.html`, tepatnya di dalam `<head>` setelah elemen `<title>`.

3. **Atribut Penting pada `<link>` untuk Favicon**
   - `rel="icon"`: Menunjukkan bahwa sumber daya yang ditautkan adalah ikon halaman.
   - `type="image/x-icon"`: Menentukan tipe MIME dari gambar (berbeda sesuai format, misalnya `image/png` untuk PNG atau `image/svg+xml` untuk SVG).
   - `href="..."`: Menentukan lokasi/path file gambar favicon (contoh: `href="/images/favicon.ico"`).

## Example

Berikut adalah 5 contoh kode HTML yang mendemonstrasikan cara menambahkan favicon beserta output/hasil tampilannya di tab *browser*:

### code snipet 1

Menambahkan favicon dengan format standar `.ico` dari folder `/images/`:

```html
<!DOCTYPE html>
<html>
<head>
  <title>My Page Title</title>
  <link rel="icon" type="image/x-icon" href="/images/favicon.ico">
</head>
<body>

<h1>This is a Heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
```

**Output:**
```text
[Tab Browser]: [ikon favicon.ico] My Page Title
[Isi Halaman]:
This is a Heading
This is a paragraph.
```

### code snipet 2

Menambahkan favicon dengan format `.png`:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Halaman dengan PNG Favicon</title>
  <link rel="icon" type="image/png" href="/images/favicon.png">
</head>
<body>

<h1>Selamat Datang</h1>
<p>Tab browser menggunakan ikon berformat PNG.</p>

</body>
</html>
```

**Output:**
```text
[Tab Browser]: [ikon favicon.png] Halaman dengan PNG Favicon
[Isi Halaman]:
Selamat Datang
Tab browser menggunakan ikon berformat PNG.
```

### code snipet 3

Menambahkan favicon dengan format `.svg` (grafik vektor):

```html
<!DOCTYPE html>
<html>
<head>
  <title>Ikon SVG</title>
  <link rel="icon" type="image/svg+xml" href="/images/favicon.svg">
</head>
<body>

<h1>Favicon Vektor</h1>
<p>Ikon tetap tajam di berbagai ukuran layar.</p>

</body>
</html>
```

**Output:**
```text
[Tab Browser]: [ikon favicon.svg] Ikon SVG
[Isi Halaman]:
Favicon Vektor
Ikon tetap tajam di berbagai ukuran layar.
```

### code snipet 4

Menambahkan favicon dengan format `.gif` yang berada langsung di direktori *root*:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Favicon GIF</title>
  <link rel="icon" type="image/gif" href="/favicon.gif">
</head>
<body>

<h1>Favicon dari Root</h1>
<p>File gambar berada sejajar dengan index.html.</p>

</body>
</html>
```

**Output:**
```text
[Tab Browser]: [ikon favicon.gif] Favicon GIF
[Isi Halaman]:
Favicon dari Root
File gambar berada sejajar dengan index.html.
```

### code snipet 5

Menambahkan favicon dengan format `.jpeg` dan beberapa atribut standar pada `<head>`:

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Profil Website</title>
  <link rel="icon" type="image/jpeg" href="/images/logo.jpg">
</head>
<body>

<h1>Profil Website Saya</h1>
<p>Menampilkan gambar JPEG sebagai favicon di tab browser.</p>

</body>
</html>
```

**Output:**
```text
[Tab Browser]: [ikon logo.jpg] Profil Website
[Isi Halaman]:
Profil Website Saya
Menampilkan gambar JPEG sebagai favicon di tab browser.
```

## Security and Privacy

Pastikan file favicon berasal dari sumber yang tepercaya atau di-host sendiri (*self-hosted*) di direktori *root* *webserver* Anda. Menautkan favicon dari URL eksternal pihak ketiga secara sembarangan dapat memungkinkan server eksternal melacak kunjungan pengguna melalui permintaan file ikon tersebut.

## Technical Summary

Penambahan favicon di HTML dilakukan dengan menyisipkan elemen `<link>` di dalam bagian `<head>` setelah `<title>`. Setelah file `index.html` disimpan dan dimuat ulang di *browser*, gambar favicon akan langsung muncul di sebelah kiri judul halaman pada tab *browser*.

## Spesifications

| Tag | Deskripsi |
| :--- | :--- |
| `<link>` | Mendefinisikan hubungan antara dokumen dengan sumber daya eksternal |

## Compability

Berikut adalah tabel dukungan format file gambar untuk favicon di berbagai *browser*:

| Browser | ICO | PNG | GIF | JPEG | SVG |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Edge | Yes | Yes | Yes | Yes | Yes |
| Chrome | Yes | Yes | Yes | Yes | Yes |
| Firefox | Yes | Yes | Yes | Yes | Yes |
| Opera | Yes | Yes | Yes | Yes | Yes |
| Safari | Yes | Yes | Yes | Yes | Yes |

## Reference

- W3Schools. (n.d.). *HTML Favicon*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_favicon.asp
