---
date: 2026-12-27T01:38:00+07:00
title: "HTML Colors"
group: "html"
sorts: 1
terms: "programming"
owner: Aylaffaiqa
description: "Terjemahan materi HTML Colors beserta contoh penerapan kode dan output-nya."
---

## General

**HTML Colors** membahas pengaturan warna elemen pada dokumen HTML melalui atribut `style` menggunakan 140 nama warna standar, serta representasi numerik RGB, HEX, HSL, RGBA, dan HSLA untuk latar belakang, teks, dan garis tepi (*border*).

## Attribute

- **Judul Halaman:** HTML Colors
- **Bahasa Pemrograman:** HTML / CSS Inline
- **Topik Utama:** *Named colors*, `background-color`, `color`, `border`, RGB, HEX, HSL, RGBA, HSLA
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Mengatur warna latar belakang elemen heading dan paragraf dengan nama warna standar:

```html
<h1 style="background-color:DodgerBlue;">Halo Dunia</h1>
<p style="background-color:Tomato;">Catatan praktikum HTML.</p>
```

**Output**

```text
Heading "Halo Dunia" berlatar biru DodgerBlue; paragraf "Catatan praktikum HTML." berlatar merah tomat.
```

### code snipet 2

Mengatur warna teks menggunakan nama warna HTML:

```html
<h1 style="color:SlateBlue;">Judul Modul</h1>
<p style="color:MediumSeaGreen;">Status: Selesai</p>
```

**Output**

```text
Teks "Judul Modul" berwarna biru keunguan; teks "Status: Selesai" berwarna hijau laut sedang.
```

### code snipet 3

Mengatur warna garis tepi (*border*) pada elemen paragraf:

```html
<p style="border:2px solid DodgerBlue;">Kotak Info</p>
<p style="border:2px solid Tomato;">Peringatan</p>
```

**Output**

```text
Dua kotak berbingkai garis solid 2px berwarna biru DodgerBlue dan merah tomat.
```

### code snipet 4

Merepresentasikan warna biru baja yang setara dengan RGB, HEX, dan HSL:

```html
<div style="background-color:rgb(70, 130, 180);">RGB</div>
<div style="background-color:#4682b4;">HEX</div>
<div style="background-color:hsl(207, 44%, 49%);">HSL</div>
```

**Output**

```text
Tiga blok RGB, HEX, dan HSL tampil dengan warna biru baja yang sama.
```

### code snipet 5

Menambahkan transparansi *alpha channel* 50% dengan RGBA dan HSLA:

```html
<div style="background-color:rgba(70, 130, 180, 0.5);">RGBA 50%</div>
<div style="background-color:hsla(207, 44%, 49%, 0.5);">HSLA 50%</div>
```

**Output**

```text
Dua blok tampil dengan warna biru baja semi-transparan (opasitas 50%).
```

## Security and Privacy

Nilai warna CSS inline tidak memproses data sensitif secara langsung, tetapi penyisipan atribut `style` dari input pengguna yang tidak disanitasi dapat membuka celah *CSS injection* atau *UI redressing*. Selalu sanitasi dan batasi properti gaya dinamis sebelum dirender.

## Technical Summary

HTML menyerahkan perenderan warna ke mesin CSS melalui properti `background-color`, `color`, dan `border-color`. Format sRGB (nama warna, `#RRGGBB`, `rgb()`, `hsl()`) dapat dilengkapi saluran alfa (`rgba()`, `hsla()`, atau HEX 8-digit) untuk mengontrol transparansi komposit.

## Spesifications

* **Nama Warna Standar:** 140 *named colors* CSS/HTML
* **Format Numerik:** HEX (`#RRGGBB`), `rgb(r, g, b)`, `rgba(r, g, b, a)`, `hsl(h, s%, l%)`, `hsla(h, s%, l%, a)`
* **Properti Terkait:** `background-color`, `color`, `border`

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| Browser Modern (Chrome, Firefox, Safari, Edge) | Penuh | Seluruh format nama warna, HEX, RGB/RGBA, dan HSL/HSLA didukung penuh |
| Email Client HTML | Parsial–Tinggi | Gaya inline lebih aman daripada `<style>` eksternal, namun transparansi alfa bervariasi |
| Pembaca Layar & Aksesibilitas | Penuh | Kontras warna tetap harus memenuhi rasio WCAG agar teks mudah dibaca |

## Reference

* WHATWG. (2025). *HTML Living Standard*. https://html.spec.whatwg.org/
* W3C. (2024). *CSS Color Module Level 4*. https://www.w3.org/TR/css-color-4/
* W3Schools. (2025). *HTML colors*. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_colors.asp
