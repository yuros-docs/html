---
date: 2026-12-27 23:59:00 +0700
title: HTML Unordered Lists
group: HTML Lists
sorts: 70
terms: programing
owner: Salma Talitha Hidayat
description: How to create and configure an unordered list in HTML
---

## General

### Daftar Tidak Berurutan

Tag `<ul>` mendefinisikan daftar tidak berurutan. Setiap butir ditulis di dalam tag `<li>`. Secara default, butir ditandai dengan lingkaran hitam kecil.

### Menentukan Penanda

Properti CSS `list-style-type` menentukan gaya penanda butir daftar.

### Daftar Bersarang

Daftar dapat dibuat di dalam daftar lain. Sebuah `<li>` juga dapat berisi elemen HTML lain, seperti gambar dan tautan.

### Daftar Horizontal

Daftar dapat ditampilkan horizontal dengan CSS, misalnya untuk membuat menu navigasi.

### Ringkasan

- `<ul>` mendefinisikan daftar tidak berurutan
- `<li>` mendefinisikan butir daftar
- `list-style-type` menentukan penanda
- Daftar dapat dibuat bersarang
- `float: left` menampilkan daftar secara horizontal

## Attribute

| Nilai `list-style-type` | Keterangan |
|---|---|
| `disc` | Bulatan penuh (default) |
| `circle` | Lingkaran kosong |
| `square` | Persegi |
| `none` | Tanpa penanda |

## Example

### code snipet 1

Daftar dasar.

```html
<ul>
  <li>Kopi</li>
  <li>Teh</li>
  <li>Susu</li>
</ul>
```

### code snipet 2

Penanda `disc` dan `circle`.

```html
<ul style="list-style-type:disc;">
  <li>Kopi</li>
  <li>Teh</li>
  <li>Susu</li>
</ul>

<ul style="list-style-type:circle;">
  <li>Kopi</li>
  <li>Teh</li>
  <li>Susu</li>
</ul>
```

### code snipet 3

Penanda `square` dan `none`.

```html
<ul style="list-style-type:square;">
  <li>Kopi</li>
  <li>Teh</li>
  <li>Susu</li>
</ul>

<ul style="list-style-type:none;">
  <li>Kopi</li>
  <li>Teh</li>
  <li>Susu</li>
</ul>
```

### code snipet 4

Daftar bersarang.

```html
<ul>
  <li>Kopi</li>
  <li>Teh
    <ul>
      <li>Teh hitam</li>
      <li>Teh hijau</li>
    </ul>
  </li>
  <li>Susu</li>
</ul>
```

### code snipet 5

Menu navigasi horizontal.

```html
<!DOCTYPE html>
<html>
<head>
<style>
ul {
  list-style-type: none;
  margin: 0;
  padding: 0;
  overflow: hidden;
  background-color: #333333;
}

li {
  float: left;
}

li a {
  display: block;
  color: white;
  text-align: center;
  padding: 16px;
  text-decoration: none;
}

li a:hover {
  background-color: #111111;
}
</style>
</head>
<body>

<ul>
  <li><a href="#home">Beranda</a></li>
  <li><a href="#news">Berita</a></li>
  <li><a href="#contact">Kontak</a></li>
  <li><a href="#about">Tentang</a></li>
</ul>

</body>
</html>
```

## Security and Privacy

Materi ini tidak berdampak langsung pada keamanan dan privasi.

## Technical Summary

Daftar dibuat dengan `<ul>` dan `<li>`. Tampilannya diatur dengan CSS, baik penanda maupun susunan horizontal.

## Spesifications

Materi ini mengikuti elemen daftar pada standar HTML.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Chrome, Edge, Firefox, Safari, Opera | Didukung |
| CSS | Penanda dan tata letak daftar dapat diatur |

## Reference

- W3Schools. (n.d.). *HTML unordered lists*. https://www.w3schools.com/html/html_lists_unordered.asp
