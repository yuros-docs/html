---
date: 2026-12-26T16:55:00+07:00
title: "HTML Code Challenge: Colors"
group: "HTML"
sorts: 13
terms: "programing"
owner: Rio Surya Saputra
description: "Latihan pewarnaan di HTML"
---

## General
Halaman ini berisi latihan tentang pewarnaan di HTML. Warna diatur lewat atribut `style` dengan properti `color` (teks), `background-color` (latar), dan `border` (garis tepi). Nilai warna bisa berupa nama (`red`), HEX (`#ff0000`), RGB (`rgb(255,0,0)`), atau HSL (`hsl(0,100%,50%)`). Berikut lima latihan buatan sendiri beserta jawabannya.

## Attribute
- `style`
- `color`
- `background-color`
- `border`

## Example
> Output berupa tampilan di browser, sehingga dijelaskan dengan kalimat.

### code snipet 1: Judul berwarna biru

```html
<h1 style="color:blue;">Katalog Perpustakaan</h1>
```

**Output:** Judul "Katalog Perpustakaan" tampil dengan teks biru.

### code snipet 2: Latar memakai HEX

```html
<p style="background-color:#ffff00;">Perhatian: kembalikan buku tepat waktu.</p>
```

**Output:** Paragraf tampil dengan latar kuning.

### code snipet 3: Garis tepi berwarna

```html
<div style="border:3px solid green;">Ruang Baca</div>
```

**Output:** Teks "Ruang Baca" dikelilingi garis hijau setebal 3px.

### code snipet 4: Warna RGB

```html
<p style="color:rgb(255, 0, 0);">Buku sedang dipinjam</p>
```

**Output:** Teks tampil berwarna merah.

### code snipet 5: Warna HSL

```html
<p style="background-color:hsl(240, 100%, 50%); color:white;">Info Anggota</p>
```

**Output:** Teks putih di atas latar biru.

## Security and Privacy
Tidak mengolah data. Jaga kontras warna agar mudah dibaca dan jangan menyampaikan informasi hanya lewat warna.

## Technical Summary
Warna dapat ditulis sebagai nama, HEX, RGB, atau HSL.

## Spesifications
HTML dengan properti CSS.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| CSS eksternal | didukung |
| SVG | memakai fill dan stroke |
| Browser modern | didukung |
| Email HTML | umumnya memakai inline style |

## Reference
- W3Schools. (2026). *HTML Code Challenge: Colors*. https://www.w3schools.com/html/html_challenges_colors.asp
