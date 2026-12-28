---
date: 2026-12-29T02:55:00+07:00
title: "Introduction to HTML"
group: "HTML"
sorts: 53
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Introduction to HTML fundamentals, document structure, HTML elements, how web browsers render pages, and a brief history of HTML versions."
---

## General
HTML (*Hyper Text Markup Language*) adalah bahasa markup standar untuk membangun halaman web. HTML menggambarkan struktur halaman melalui serangkaian elemen yang memberi tahu browser cara menampilkan konten, misalnya mana judul, paragraf, atau tautan.

Bagian utama dokumen HTML sederhana:
- `<!DOCTYPE html>` menandakan dokumen menggunakan HTML5.
- `<html>` adalah elemen akar dari halaman.
- `<head>` menyimpan informasi meta halaman.
- `<title>` menentukan judul pada tab browser.
- `<body>` membungkus seluruh konten yang terlihat di layar.

Satu elemen HTML biasanya terdiri dari tag pembuka, isi, dan tag penutup. Ada juga elemen kosong (*empty element*) seperti `<br>` yang tidak punya isi maupun tag penutup.

Browser seperti Chrome, Edge, Firefox, dan Safari tidak menampilkan tag HTML ke pengguna, melainkan membacanya untuk menentukan cara menampilkan dokumen.

## Attributes
| Tahun | Versi / Tonggak Sejarah |
|---|---|
| 1989 | Tim Berners-Lee menciptakan WWW |
| 1991 | Tim Berners-Lee menciptakan HTML |
| 1995 | HTML 2.0 didefinisikan |
| 1997 | Rekomendasi W3C: HTML 3.2 |
| 1999 | Rekomendasi W3C: HTML 4.01 |
| 2000 | Rekomendasi W3C: XHTML 1.0 |
| 2008 | Draf pertama WHATWG HTML5 |
| 2014 | Rekomendasi W3C: HTML5 |
| 2017 | HTML 5.1 2nd Edition & HTML 5.2 |

## Example
**1. Dokumen HTML sederhana**
```html
<!DOCTYPE html>
<html>
<head>
  <title>Page Title</title>
</head>
<body>
  <h1>My First Heading</h1>
  <p>My first paragraph.</p>
</body>
</html>
```
**2. Elemen heading**
```html
<h1>This is a heading</h1>
```
**3. Elemen paragraf**
```html
<p>This is a paragraph.</p>
```
**4. Elemen kosong (tanpa tag penutup)**
```html
<p>Baris pertama<br>Baris kedua</p>
```
**5. Struktur dasar beberapa paragraf**
```html
<body>
  <h1>Judul Halaman</h1>
  <p>Paragraf pertama.</p>
  <p>Paragraf kedua.</p>
</body>
```

## Security dan Privacy
HTML murni hanya menampilkan struktur konten. Meski begitu, pastikan input pengguna tidak disisipkan mentah sebagai HTML agar terhindar dari serangan XSS.

## Technical Summary
HTML membentuk kerangka dasar setiap halaman web menggunakan tag dan elemen yang dirender oleh browser.

## Specification
Mengikuti standar HTML5 (WHATWG Living Standard).

## Compatibility
Didukung oleh seluruh web browser di berbagai platform dan perangkat.

## Referensi
W3Schools, *Introduction to HTML*: https://www.w3schools.com/html/html_intro.asp