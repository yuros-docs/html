---
date: 2026-12-28T09:00:00+07:00
title: "HTML Styles CSS"
group: "HTML"
sorts: 22
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi penggunaan CSS untuk menata halaman HTML"
---

## General

CSS (*Cascading Style Sheets*) dipakai untuk mengatur tampilan halaman web, seperti warna, huruf, jarak, dan tata letak. Satu file CSS bisa mengatur banyak halaman sekaligus, sehingga perubahan tampilan lebih cepat dilakukan.

## Attribute

| Atribut / Properti | Penjelasan |
|---|---|
| `style` | Atribut untuk menulis CSS langsung pada elemen |
| `<style>` | Elemen untuk CSS dalam satu halaman |
| `<link>` | Elemen untuk menghubungkan file `.css` |
| `color` | Warna teks |
| `font-family` | Jenis huruf |
| `font-size` | Ukuran huruf |
| `border` | Garis tepi elemen |
| `padding` | Jarak di dalam garis tepi |
| `margin` | Jarak di luar garis tepi |

## Example

### code snipet 1

*Inline CSS* pada satu elemen.

```html
<h1 style="color: green;">Perpustakaan</h1>
```

Output:

```text
h1 color=rgb(0, 128, 0)
```

### code snipet 2

*Internal CSS* di dalam elemen `<style>`.

```html
<style>
  body { background-color: lightyellow; }
  h1 { color: navy; }
  p { color: maroon; }
</style>

<h1>Katalog</h1>
<p>Daftar buku</p>
```

Output:

```text
body background-color=rgb(255, 255, 224)
h1 color=rgb(0, 0, 128)
p color=rgb(128, 0, 0)
```

### code snipet 3

*External CSS* dari file terpisah.

File `styles.css`:

```css
h1 { color: darkgreen; }
```

File `index.html`:

```html
<link rel="stylesheet" href="styles.css">
<h1>Arsip</h1>
```

Output:

```text
h1 color=rgb(0, 100, 0)
```

### code snipet 4

Mengatur warna, jenis, dan ukuran huruf.

```html
<style>
  h1 {
    color: teal;
    font-family: verdana;
    font-size: 200%;
  }
</style>

<h1>Rak</h1>
```

Output:

```text
h1 color=rgb(0, 128, 128); font-family=verdana; font-size=32px
```

### code snipet 5

Mengatur garis tepi dan jarak.

```html
<style>
  p {
    border: 2px solid gray;
    padding: 20px;
    margin: 30px;
  }
</style>

<p>Kotak</p>
```

Output:

```text
p border-top-width=2px; border-top-style=solid; padding-top=20px; margin-top=30px
```

## Security and Privacy

- Pakai file CSS hanya dari sumber yang tepercaya.
- Stylesheet dari server lain membuat browser pengunjung terhubung ke server tersebut.
- Jangan menyembunyikan data rahasia dengan CSS, karena isinya tetap bisa dilihat di kode halaman.
- Jangan memasukkan masukan pengguna langsung ke CSS tanpa divalidasi.

## Technical Summary

- CSS bisa ditulis secara *inline*, *internal*, atau *external*.
- *External CSS* paling praktis untuk situs dengan banyak halaman.
- Sebagian gaya, misalnya warna dan huruf, diwariskan dari elemen induk ke elemen anak.
- Urutan lapisan dari dalam ke luar: isi, *padding*, *border*, *margin*.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | HTML dan CSS |
| Pengelola standar | W3C untuk CSS, WHATWG untuk HTML |
| Ekstensi file | `.html`, `.css` |
| Lokasi `<style>` dan `<link>` | Umumnya di dalam `<head>` |

## Compability

| Teknologi | Keterangan |
|---|---|
| Browser modern | Mendukung semua properti pada contoh |
| Framework CSS (misalnya Bootstrap) | Dapat dipakai bersama CSS buatan sendiri |
| JavaScript | Dapat membaca dan mengubah gaya elemen |
| Klien email | Dukungan CSS terbatas dan berbeda-beda |

## Reference

- W3Schools. (n.d.). *HTML styles CSS*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_css.asp
