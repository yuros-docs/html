---
date: 2026-12-28T09:00:00+07:00
title: "HTML Block & Inline Code Challenge"
group: "HTML Block & Inline"
sorts: 6
terms: "markup language"
owner: Leon Razan Armani
description: "Walkthrough and official solution for the HTML Block and Inline code challenge using div and span elements, plus 5 HTML code examples and outputs."
---

## General

Halaman *HTML Block & Inline Code Challenge* menguji pemahaman perbedaan antara elemen **block-level** (seperti `<div>` yang selalu memulai baris baru dan membentang selebar wadahnya) dan elemen **inline** (seperti `<span>` yang hanya memakan lebar sesuai kontennya dan mengalir di baris yang sama).

### Instruksi Tantangan (Challenge: Div and Span)

Di dalam editor, selesaikan keempat langkah berikut:
1. Bungkus judul dan paragraf **London** di dalam sebuah elemen `<div>` (*block-level container*).
2. Bungkus judul dan paragraf **Oslo** di dalam elemen `<div>` lainnya.
3. Di dalam paragraf London, bungkus kata **capital** menggunakan elemen `<span>` (*inline container*).
4. Di dalam paragraf Oslo, bungkus kata **capital** menggunakan elemen `<span>`.

### Kode Awal (Starter Code)

```html
<!DOCTYPE html>
<html>
<body>

<h2>London</h2>
<p>London is the capital of England.</p>

<h2>Oslo</h2>
<p>Oslo is the capital of Norway.</p>

</body>
</html>
```

### Solusi Resmi (Solution) & Pembahasan

```html
<!DOCTYPE html>
<html>
<body>

<div>
<h2>London</h2>
<p>London is the <span>capital</span> of England.</p>
</div>

<div>
<h2>Oslo</h2>
<p>Oslo is the <span>capital</span> of Norway.</p>
</div>

</body>
</html>
```

Elemen `<div>` mengelompokkan satu kesatuan blok konten (`<h2>` dan `<p>`), sedangkan elemen `<span>` membungkus bagian teks kecil (`capital`) di dalam paragraf tanpa memutus alur kalimat ke baris baru.

## Attribute

Perbandingan elemen *block-level* dan *inline* beserta properti tampilan utamanya:

| Kategori / Elemen | Perilaku Tata Letak | Contoh Elemen HTML |
| :--- | :--- | :--- |
| **Block-level** (`<div>`, `<p>`, `<h2>`) | Selalu memulai di baris baru dan mengambil lebar penuh (100%) wadah induk | `<div>`, `<p>`, `<h1>`–`<h6>`, `<section>`, `<article>`, `<ul>`, `<li>`, `<table>` |
| **Inline** (`<span>`, `<a>`, `<strong>`) | Tidak memulai baris baru; hanya memakan lebar sesuai isi konten | `<span>`, `<a>`, `<strong>`, `<em>`, `<code>`, `<img>`, `<input>` |
| `display: inline-block` (CSS) | Mengalir sebaris seperti *inline*, namun mendukung `width`, `height`, dan *padding/margin* vertikal | Umumnya diterapkan pada `<span>` atau `<a>` (misalnya lencana/*badge*) |

## Example

### code snipet 1

**Perbedaan Alur Tata Letak Elemen *Block-Level* vs *Inline***

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <div style="border: 1px solid #2563eb; margin-bottom: 6px;">Ini elemen div (block-level)</div>
  <p style="border: 1px solid #16a34a;">Ini elemen p (block-level)</p>

  <span style="border: 1px solid #dc2626;">Span pertama (inline)</span>
  <span style="border: 1px solid #d97706;">Span kedua (inline)</span>
  <a href="#" style="border: 1px solid #7c3aed;">Tautan (inline)</a>
</body>
</html>
```

Output:
```text
+-------------------------------------------------------------------+
| Ini elemen div (block-level)                                      |
+-------------------------------------------------------------------+
+-------------------------------------------------------------------+
| Ini elemen p (block-level)                                        |
+-------------------------------------------------------------------+
[Span pertama (inline)] [Span kedua (inline)] [Tautan (inline)]
```

### code snipet 2

**Mengelompokkan Bagian Konten Menjadi Kartu dengan `<div>`**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <div style="background-color: #eff6ff; padding: 12px; margin-bottom: 10px;">
    <h2>Jakarta</h2>
    <p>Jakarta terletak di pesisir barat laut Pulau Jawa.</p>
  </div>

  <div style="background-color: #f0fdf4; padding: 12px;">
    <h2>Bandung</h2>
    <p>Bandung dikenal sebagai ibu kota Provinsi Jawa Barat.</p>
  </div>
</body>
</html>
```

Output:
```text
+-------------------------------------------------------+
| (Latar biru muda)                                     |
| Jakarta                                               |
| Jakarta terletak di pesisir barat laut Pulau Jawa.    |
+-------------------------------------------------------+

+-------------------------------------------------------+
| (Latar hijau muda)                                    |
| Bandung                                               |
| Bandung dikenal sebagai ibu kota Provinsi Jawa Barat. |
+-------------------------------------------------------+
```

### code snipet 3

**Menyorot Kata Tertentu di Dalam Paragraf dengan `<span>`**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <p>
    Tugas W3Schools Kelas A mencakup bahasa
    <span style="color: #7c3aed; font-weight: bold;">Kotlin</span>,
    <span style="color: #ea580c; font-weight: bold;">Rust</span>, dan
    <span style="color: #ca8a04; font-weight: bold;">JavaScript</span>.
  </p>
</body>
</html>
```

Output:
```text
Tugas W3Schools Kelas A mencakup bahasa Kotlin, Rust, dan JavaScript.
(Seluruh kalimat tampil dalam satu baris yang mengalir mulus, dengan warna berbeda & cetak tebal pada setiap nama bahasa.)
```

### code snipet 4

**Kombinasi Elemen *Block* (`<section>`, `<ul>`, `<li>`) dan *Inline* (`<strong>`, `<em>`, `<code>`, `<span>`)**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <section style="border: 1px solid #cbd5e1; padding: 10px;">
    <h3>Ringkasan Elemen</h3>
    <ul>
      <li><strong>Block:</strong> contohnya <code>&lt;div&gt;</code> dan <code>&lt;p&gt;</code> (mulai di <em>baris baru</em>).</li>
      <li><strong>Inline:</strong> contohnya <code>&lt;span&gt;</code> (tetap di <span style="text-decoration: underline;">baris yang sama</span>).</li>
    </ul>
  </section>
</body>
</html>
```

Output:
```text
+----------------------------------------------------------------------+
| Ringkasan Elemen                                                     |
| • Block: contohnya <div> dan <p> (mulai di baris baru).              |
| • Inline: contohnya <span> (tetap di baris yang sama).               |
+----------------------------------------------------------------------+
```

### code snipet 5

**Membuat Lencana Status Sejajar dengan `<span>` dan `display: inline-block`**

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <style>
    .kartu { border: 1px solid #94a3b8; padding: 12px; width: 320px; }
    .badge {
      display: inline-block;
      padding: 4px 10px;
      margin-right: 6px;
      background-color: #dcfce7;
      color: #166534;
      border-radius: 4px;
    }
  </style>
</head>
<body>
  <div class="kartu">
    <h4>Progres Materi</h4>
    <span class="badge">Kotlin: 1/1</span>
    <span class="badge">Rust: 1/1</span>
    <span class="badge">JS: 8/8</span>
  </div>
</body>
</html>
```

Output:
```text
+-------------------------------------------+
| Progres Materi                            |
| [Kotlin: 1/1]  [Rust: 1/1]  [JS: 8/8]     |
+-------------------------------------------+
```

## Security and Privacy

- **Pencegahan injeksi HTML/XSS saat mengisi `<div>`/`<span>` secara dinamis:** Ketika menyisipkan teks dari input pengguna ke dalam `<div>` atau `<span>` lewat JavaScript, gunakan `textContent` alih-alih `innerHTML` agar tag berbahaya tidak dirender sebagai HTML aktif.
- **Hindari menaruh elemen *block* di dalam elemen *inline* non-interaktif:** Penyarangan tidak valid (seperti `<div>` di dalam `<p>` atau `<span>`) dapat memicu perbaikan DOM tak terduga (*DOM clobbering* / *parser mutation*) yang mempersulit sanitasi HTML.

## Technical Summary

Dalam spesifikasi HTML modern, pembedaan *block* dan *inline* dipetakan ke kategori konten (*flow content* dan *phrasing content*) serta nilai CSS bawaan `display: block` vs `display: inline`. `<div>` merupakan wadah generik tanpa makna semantik untuk blok konten, sedangkan `<span>` adalah wadah generik untuk frasa sebaris.

## Spesifications

- **Standar:** WHATWG HTML Living Standard — *The `div` element* (`flow content`) dan *The `span` element* (`phrasing content`).
- **CSS:** W3C CSS Display Module Level 3 (`block`, `inline`, `inline-block`).

## Compability

| Browser | Dukungan `<div>` & `<span>` | Dukungan `display: inline-block` |
| :--- | :--- | :--- |
| Chrome | 1+ | 1+ |
| Edge | 12+ | 12+ |
| Firefox | 1+ | 3+ |
| Safari | 1+ | 1+ |
| Opera | 1+ | 7+ |

## Reference

- W3Schools. (n.d.). *HTML Block & Inline Code Challenge*. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_challenges_blocks.asp
