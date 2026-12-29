---
date: 2026-12-28T00:08:00+07:00
title: Elemen Block dan Inline pada HTML (HTML Block and Inline Elements)
group: HTML
sorts: 5
terms: programming, html, block, inline, div, span, layout
owner: Muhammad Syafiq Misy'al
description: A complete guide to the differences between block-level and inline elements in HTML, as well as the use of <div> and <span> containers.
---

## General

Setiap elemen tampilan pada dokumen HTML memiliki nilai tampilan bawaan (*default display value*) yang bergantung pada jenis tag-nya. Secara garis besar, elemen HTML terbagi menjadi dua kategori utama: **Block-level Elements** dan **Inline Elements**.

Elemen **Block-level** selalu memulai tampilannya pada baris baru dan secara otomatis membentang memenuhi seluruh lebar (*full width*) yang tersedia dari wadah (*container*) induknya, serta menambahkan sedikit ruang kosong (margin) sebelum dan sesudah elemen. Sebaliknya, elemen **Inline** tidak memulai pada baris baru dan hanya mengambil lebar ruang secukupnya sesuai ukuran konten di dalamnya.

## Attribute

Berikut adalah rincian karakteristik, contoh tag bawaan, serta kontainer utama dalam materi **HTML Block and Inline Elements**:

* **Block-level Elements**: Selalu dimulai di baris baru dan membentang dari kiri ke kanan selebar mungkin.
  * *Contoh Tag Block-level*: `<address>`, `<article>`, `<aside>`, `<blockquote>`, `<canvas>`, `<dd>`, `<div>`, `<dl>`, `<dt>`, `<fieldset>`, `<figcaption>`, `<figure>`, `<footer>`, `<form>`, `<h1>`-`<h6>`, `<header>`, `<hr>`, `<li>`, `<main>`, `<nav>`, `<noscript>`, `<ol>`, `<p>`, `<pre>`, `<section>`, `<table>`, `<tfoot>`, `<ul>`, `<video>`.
* **Inline Elements**: Tidak memulai baris baru dan lebarnya hanya mengikuti konten. **Catatan penting:** Elemen *inline* tidak boleh menampung elemen *block-level* di dalamnya.
  * *Contoh Tag Inline*: `<a>`, `<abbr>`, `<acronym>`, `<b>`, `<bdo>`, `<big>`, `<br>`, `<button>`, `<cite>`, `<code>`, `<dfn>`, `<em>`, `<i>`, `<img>`, `<input>`, `<kbd>`, `<label>`, `<map>`, `<object>`, `<output>`, `<q>`, `<samp>`, `<script>`, `<select>`, `<small>`, `<span>`, `<strong>`, `<sub>`, `<sup>`, `<textarea>`, `<time>`, `<tt>`, `<var>`.
* **Elemen `<div>` (Kontainer Block)**: Wadah tingkat blok yang sering dipakai untuk mengelompokkan elemen-elemen HTML lain guna diberi gaya (*styling*) atau tata letak bersama CSS. Tidak memiliki atribut wajib, namun sering memakai `style`, `class`, dan `id`.
* **Elemen `<span>` (Kontainer Inline)**: Wadah sebaris yang digunakan untuk menandai atau memberi gaya pada sebagian kecil teks di dalam paragraf tanpa memutus aliran baris. Tidak memiliki atribut wajib, namun umum menggunakan `style`, `class`, dan `id`.

## Example

Berikut adalah 5 contoh implementasi elemen *Block-level* dan *Inline* di HTML beserta output tampilannya di browser.

### Code Snippet 1: Perilaku Dasar Elemen Block (`<p>` dan `<div>`)

Mendemonstrasikan bagaimana `<p>` dan `<div>` masing-masing dimulai pada baris baru dan menempati lebar penuh wadahnya.

```html
<!DOCTYPE html>
<html>
<body>

<p style="border: 1px solid green;">The &lt;p&gt; element is a block-level element.</p>
<div style="border: 1px solid green;">The &lt;div&gt; element is a block-level element.</div>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
+-------------------------------------------------------------------+
| The <p> element is a block-level element.                         |
+-------------------------------------------------------------------+

+-------------------------------------------------------------------+
| The <div> element is a block-level element.                       |
+-------------------------------------------------------------------+
```

### Code Snippet 2: Perilaku Dasar Elemen Inline (`<span>`) di Dalam Paragraf

Menunjukkan bahwa elemen `<span>` menyatu di dalam aliran baris teks dan hanya memakan lebar sesuai panjang teks di dalamnya.

```html
<!DOCTYPE html>
<html>
<body>

<p>This is <span style="border: 1px solid green;">a &lt;span&gt; element inside</span> a paragraph.</p>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
This is [ a <span> element inside ] a paragraph.
```

### Code Snippet 3: Menggunakan `<div>` sebagai Kontainer Blok Konten

Mengelompokkan satu judul `<h2>` dan dua paragraf `<p>` di dalam satu wadah `<div>` untuk memberikan warna latar belakang hitam, teks putih, dan *padding*.

```html
<!DOCTYPE html>
<html>
<body>

<div style="background-color:black; color:white; padding:20px;">
  <h2>London</h2>
  <p>London is the capital city of England. It is the most populous city in the United Kingdom.</p>
  <p>Standing on the River Thames, London has been a major settlement for two millennia, its history going back to its founding by the Romans, who named it Londinium.</p>
</div>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
=====================================================================
  London

  London is the capital city of England. It is the most populous
  city in the United Kingdom.

  Standing on the River Thames, London has been a major settlement
  for two millennia, its history going back to its founding by the
  Romans, who named it Londinium.
=====================================================================
(Kotak Berlatar Hitam dengan Teks Putih dan Padding 20px)
```

### Code Snippet 4: Menggunakan `<span>` untuk Mewarnai Sebagian Teks

Menandai kata spesifik di tengah kalimat menggunakan `<span>` agar warnanya berbeda tanpa membuat baris baru.

```html
<!DOCTYPE html>
<html>
<body>

<p>My mother has <span style="color:blue; font-weight:bold;">blue</span> eyes and my father has <span style="color:darkolivegreen; font-weight:bold;">dark green</span> eyes.</p>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
My mother has blue (biru tebal) eyes and my father has dark green (hijau tua tebal) eyes.
```

### Code Snippet 5: Kombinasi Elemen Block (`<ul>`, `<div>`) dan Inline (`<a>`, `<strong>`, `<code>`)

Memadukan kontainer blok dan berbagai elemen *inline* dalam satu kartu informasi tanpa merusak struktur semantik HTML.

```html
<!DOCTYPE html>
<html>
<body>

<div style="border: 1px solid #ccc; padding: 15px; max-width: 450px;">
  <h3>Ringkasan Tag</h3>
  <p>Gunakan tag <code>&lt;div&gt;</code> untuk <strong>tata letak blok</strong> dan <a href="#span">tag span</a> untuk teks sebaris.</p>
</div>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
+----------------------------------------------------+
| Ringkasan Tag                                      |
| Gunakan tag <div> untuk tata letak blok (tebal)    |
| dan tag span (tautan) untuk teks sebaris.          |
+----------------------------------------------------+
```

## Security and Privacy

* **Validasi Struktur Nesting (Mencegah DOM Corruption)**: Mematuhi aturan spesifikasi HTML bahwa elemen *inline* tidak boleh membungkus elemen *block-level* (misalnya meletakkan `<div>` di dalam `<span>` atau `<p>`) sangat penting untuk mencegah perilaku *auto-closing tag* yang tidak terduga oleh *parser* browser. Struktur DOM yang rusak dapat mengacaukan skrip sanitasi HTML (*HTML sanitizer*) dan membuka celah injeksi markup (*Mutation XSS*).
* **Penggunaan Semantik yang Tepat**: Hindari menggunakan `<div>` atau `<span>` untuk segala hal (penyakit *"div soup"*), terutama untuk elemen interaktif seperti tombol atau tautan. Gunakan `<button>` atau `<a>` agar teknologi bantu (*screen reader*) dan navigasi keyboard dapat mengenali elemen dengan aman dan akurat.

## Technical Summary

* **CSS Display Property**: Perilaku bawaan elemen *block-level* dan *inline* dikendalikan oleh properti CSS `display: block;` dan `display: inline;`. Pengembang dapat mengubah perilaku visual elemen menggunakan CSS (misalnya mengubah `<span>` menjadi `display: block` atau `display: inline-block`), namun aturan validasi *nesting* HTML tetap mengacu pada kategori konten aslinya.
* **Model Kotak (*Box Model*)**:
  * Elemen *block* menghormati seluruh properti `width`, `height`, `margin`, dan `padding` di keempat sisinya.
  * Elemen *inline* murni mengabaikan pengaturan `width` dan `height`, serta `margin-top` / `margin-bottom` tidak akan mendorong baris teks di atas atau di bawahnya.

## Specifications

| Kategori Elemen | Nilai CSS Default | Memulai Baris Baru? | Lebar Default | Boleh Menampung Elemen Block? |
| :--- | :--- | :--- | :--- | :--- |
| **Block-level** (`<div>`, `<p>`, dll.) | `display: block` | Ya | 100% lebar wadah induk | Ya |
| **Inline** (`<span>`, `<a>`, dll.) | `display: inline` | Tidak | Sesuai lebar konten | **Tidak** |

## Compatibility

Tabel berikut merangkum kompatibilitas elemen *Block-level* dan *Inline* HTML terhadap peramban web dan teknologi terkait:

| Peramban / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge / Firefox / Safari / Opera** | Kompatibel Penuh | Standar inti spesifikasi HTML sejak HTML 4.01 hingga HTML Living Standard (HTML5). |
| **Internet Explorer (Semua Versi)** | Kompatibel Penuh | Elemen `<div>`, `<p>`, `<span>`, dan aturan *block/inline* didukung secara universal. |
| **Email Clients (HTML Email)** | Kompatibel Penuh | Elemen `<div>`, `<p>`, dan `<span>` merupakan fondasi utama penyusunan tata letak email HTML. |
| **Screen Readers & Web Crawlers** | Kompatibel Penuh | Membedakan batas paragraf/blok dan penekanan teks sebaris secara akurat. |

## Reference

* Refsnes Data. (2026). *HTML Block and Inline Elements*. W3Schools. https://www.w3schools.com/html/html_blocks.asp