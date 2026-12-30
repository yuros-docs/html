---
date: 2026-12-29 11:37:00 +0700
title: HTML Layout - Using CSS Float
group: HTML Layout
sorts: 59
terms: programming
owner: Salma Talitha Hidayat
description: Advantages and disadvantages of CSS float for web page layout
---

## General

### CSS Float

Properti CSS `float` pada awalnya dibuat agar teks dapat mengelilingi gambar. Selama bertahun-tahun, pengembang web juga memakainya untuk menempatkan kotak berdampingan dan menyusun tata letak halaman.

### Kelebihan

1. Didukung semua peramban, termasuk versi yang sangat lama.
2. Mudah dipelajari.
3. Sangat baik untuk membungkus teks di sekeliling gambar.
4. Banyak contoh tersedia, berguna saat mengerjakan kode lama.

### Kekurangan

1. Tidak dirancang untuk tata letak, sehingga sering terasa rumit.
2. Perlu *clear float* agar elemen berikutnya tidak naik ke samping.
3. Kotak induk bisa runtuh (*collapse*).
4. Tidak mendukung kolom dengan tinggi yang sama.
5. Sulit memosisikan elemen di tengah secara vertikal.
6. Lebar mudah berantakan karena *padding*, *border*, atau margin.
7. Lebih sulit untuk desain responsif.

### Apakah Sebaiknya Digunakan?

Untuk tata letak halaman saat ini, Flexbox dan Grid lebih sederhana dan canggih. Gunakan `float` terutama untuk membungkus teks di sekeliling gambar, dan pelajari untuk memelihara situs lama.

## Attribute

| Atribut | Keterangan |
|---|---|
| `float: left` | Elemen mengapung ke kiri |
| `float: right` | Elemen mengapung ke kanan |
| `clear: both` | Elemen tidak berada di samping elemen *float* |
| `box-sizing: border-box` | *Padding* dan *border* dihitung dalam lebar |

## Example

### code snippet 1

Teks mengelilingi gambar.

```html
<img src="pic_trulli.jpg" alt="Trulli" style="float:left; width:150px; margin-right:10px;">
<p>Teks ini akan mengalir di sekeliling gambar.</p>
```

### code snippet 2

Dua kotak berdampingan.

```html
<div style="float:left; width:50%;">Kiri</div>
<div style="float:left; width:50%;">Kanan</div>
```

### code snippet 3

Menghentikan efek `float`.

```html
<div style="float:left;">Kotak float</div>
<p style="clear:both;">Paragraf ini berada di bawahnya.</p>
```

### code snippet 4

Teknik *clearfix*.

```html
<style>
.clearfix::after {
  content: "";
  display: table;
  clear: both;
}
</style>

<div class="clearfix">
  <div style="float:left;">Isi kotak</div>
</div>
```

### code snippet 5

Tata letak *sidebar* dan konten.

```html
<style>
* { box-sizing: border-box; }
nav { float: left; width: 30%; padding: 10px; }
article { float: left; width: 70%; padding: 10px; }
footer { clear: both; }
</style>

<nav>Menu</nav>
<article>Konten utama</article>
<footer>Footer</footer>
```

## Security and Privacy

Materi ini tidak berdampak langsung pada keamanan dan privasi.

## Technical Summary

`float` menggeser elemen ke kiri atau kanan. Efeknya perlu dihentikan dengan `clear` atau *clearfix*. Untuk tata letak baru, Flexbox atau Grid lebih disarankan.

## Specifications

Materi ini memakai properti CSS `float` dan `clear`.

## Compatibility

| Teknologi | Kompatibilitas |
|---|---|
| Semua peramban | Didukung, termasuk versi lama |
| HTML dan CSS | Digunakan bersama untuk tata letak |

## Reference

- W3Schools. (n.d.). *HTML layout - using CSS float*. https://www.w3schools.com/html/html_layout_float.asp
