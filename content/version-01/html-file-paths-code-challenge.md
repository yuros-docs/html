---
date: 2026-12-28T12:00:00+07:00
title: "HTML File Paths Code Challenge"
group: "HTML"
sorts: 34
terms: "programing"
owner: "Davina Shafa Malika"
description: "A coding challenge for practicing relative, root-relative, and absolute file paths"
---

## General

Tantangan **Fix the Paths** meminta kita mengganti setiap `FIX_THIS_PATH` dengan jalur file yang benar.

### Instruksi
1. Gambar pertama, `picture.jpg`, ada di folder `images` yang selevel dengan halaman. Gunakan jalur relatif.
2. Gambar kedua memakai URL absolut `https://www.w3schools.com/images/picture.jpg`.
3. Stylesheet `mystyle.css` ada di folder `css` pada root situs. Gunakan jalur relatif root.

### Jawaban
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="/css/mystyle.css">
</head>
<body>

<h1>File Paths</h1>

<img src="images/picture.jpg" alt="Local image">
<img src="https://www.w3schools.com/images/picture.jpg" alt="Remote image">

</body>
</html>
```

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Code Challenge File Paths |
| Bahasa | HTML |
| Tingkat | Pemula |
| Prasyarat | Tag `<img>`, `<link>`, dan struktur folder |
| Jalur materi | HTML TUTORIAL → HTML File Paths → Code Challenge |

## Example

###  code snipet 1: File di Folder yang Sama
```html
<img src="logo.png" alt="Logo">
```

###  code snipet 2: File di Dalam Subfolder
```html
<a href="halaman/kontak.html">Kontak</a>
```

###  code snipet 3: Naik Satu Folder
```html
<img src="../foto/kelas.jpg" alt="Foto kelas">
```

###  code snipet 4: Jalur dari Root Situs
```html
<script src="/js/app.js"></script>
```

###  code snipet 5: URL Absolut
```html
<a href="https://www.w3schools.com/html/">Belajar HTML</a>
```

## Security and Privacy

- Memuat file dari situs lain membuat situs itu mengetahui permintaan dari pengunjung.
- Gunakan HTTPS untuk file eksternal, dan hanya muat skrip dari sumber tepercaya.

## Technical Summary

- Tanpa `/` di depan: dihitung dari folder halaman saat ini.
- Diawali `/`: dihitung dari root situs.
- `../`: naik satu tingkat folder.

## Spesifications

- Standar: HTML Living Standard dan URL Standard (WHATWG)

## Compability

| Lingkungan | Dukungan | Keterangan |
|---|---|---|
| Web server | Ya | Semua jenis jalur berfungsi |
| File dibuka langsung di komputer | Sebagian | Jalur diawali `/` mengarah ke root drive, bukan folder proyek |
| Browser modern | Ya | Chrome, Firefox, Edge, Safari |

## Reference

- W3Schools. (n.d.-a). *HTML file paths*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_filepaths.asp
- W3Schools. (n.d.-b). *HTML file paths code challenge*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_challenges_filepaths.asp
