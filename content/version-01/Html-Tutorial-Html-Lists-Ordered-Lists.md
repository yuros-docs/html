---
date: 2026-12-29T09:00:00+07:00
title: "HTML Ordered Lists"
group: "html"
sorts: 69
terms: "programing"
owner:
  - "Andini Aida Ramadhani"
description: "A guide to creating numbered and ordered lists in HTML using <ol> and <li> tags, including customizing numbering types and starting values."
---

## General

**Ordered List** digunakan untuk membuat daftar item yang memiliki urutan atau peringkat. Daftar berurutan di HTML diawali dengan tag **`<ol>`** dan setiap item di dalamnya dibungkus menggunakan tag **`<li>`**. Secara default, item daftar akan ditandai dengan angka (`1, 2, 3`).

Berikut adalah kode asli dari dokumentasi W3Schools untuk membuat daftar berurutan dasar:

```html
<ol>
  <li>Coffee</li>
  <li>Tea</li>
  <li>Milk</li>
</ol>
```

## Attribute

Atribut yang digunakan untuk mengatur penomoran pada elemen `<ol>` meliputi:

1. **Atribut `type`:** Menentukan jenis penanda urutan (`type="1"` untuk angka default, `type="A"` huruf kapital, `type="a"` huruf kecil, `type="I"` Romawi kapital, dan `type="i"` Romawi kecil).
2. **Atribut `start`:** Menentukan angka awal dimulainya hitungan daftar (contoh: `<ol start="50">`).
3. **Nested Lists (Daftar Bersarang):** Sebuah elemen `<li>` dapat memuat daftar `<ol>` atau `<ul>` lain di dalamnya untuk membuat sub-daftar bertingkat.

## Example

Berikut adalah lima contoh penerapan daftar berurutan (`<ol>`) di dalam HTML beserta hasil tampilannya:

### code snipet 1

```html
<ol>
  <li>Kopi</li>
  <li>Teh</li>
  <li>Susu</li>
</ol>
```

**Output:**
```text
1. Kopi
2. Teh
3. Susu
```

### code snipet 2

```html
<ol type="A">
  <li>Perencanaan</li>
  <li>Pengembangan</li>
  <li>Pengujian</li>
</ol>
```

**Output:**
```text
A. Perencanaan
B. Pengembangan
C. Pengujian
```

### code snipet 3

```html
<ol type="I">
  <li>Pendahuluan</li>
  <li>Tinjauan Pustaka</li>
  <li>Metodologi</li>
</ol>
```

**Output:**
```text
I. Pendahuluan
II. Tinjauan Pustaka
III. Metodologi
```

### code snipet 4

```html
<ol start="50">
  <li>Kopi Hitam</li>
  <li>Teh Hijau</li>
  <li>Cokelat Panas</li>
</ol>
```

**Output:**
```text
50. Kopi Hitam
51. Teh Hijau
52. Cokelat Panas
```

### code snipet 5

```html
<ol>
  <li>Frontend
    <ol type="a">
      <li>HTML</li>
      <li>CSS</li>
    </ol>
  </li>
  <li>Backend</li>
</ol>
```

**Output:**
```text
1. Frontend
   a. HTML
   b. CSS
2. Backend
```

## Security and Privacy

Apabila isi item `<li>` dihasilkan secara dinamis dari masukan pengguna atau database, lakukan penyaringan karakter khusus HTML (*HTML escaping*) sebelum dirender guna mencegah serangan **Stored XSS (*Cross-Site Scripting*)**.

## Technical Summary

Pada mesin tata letak peramban, `<ol>` dirender sebagai elemen blok (`display: block`) dengan properti `list-style-type: decimal`, sementara setiap `<li>` memiliki `display: list-item` yang menghasilkan kotak penanda (`::marker`) terpisah serta mendukung navigasi pembaca layar (*screen reader*).

## Spesifications

* **Standar Spesifikasi:** HTML Living Standard (WHATWG) — The `ol` and `li` elements
* **Kategori Konten:** Flow Content dan Palpable Content
* **Antarmuka DOM:** `HTMLOListElement` dan `HTMLLIElement`

## Compability

| Browser / Platform | Dukungan `<ol>`, `type`, & `start` | Dukungan Atribut `reversed` | Keterangan |
| :--- | :--- | :--- | :--- |
| **Google Chrome (18+)** | Didukung Penuh | Didukung Penuh | Seluruh atribut `<ol>` didukung penuh. |
| **Mozilla Firefox (18+)** | Didukung Penuh | Didukung Penuh | Kompatibel penuh dengan standar WHATWG. |
| **Apple Safari (5.1+)** | Didukung Penuh | Didukung Penuh | Didukung penuh pada macOS dan iOS. |
| **Microsoft Edge (12+)** | Didukung Penuh | Didukung Penuh | Mendukung seluruh jenis penomoran dan hitung mundur. |
| **Internet Explorer (11)** | Didukung Penuh | Tidak Didukung | IE 11 hanya mendukung `type` dan `start`. |

## Reference

- Refsnes Data. (2024). *HTML Ordered Lists*. W3Schools. https://w3schools.com
- WHATWG. (2024). *The ol element — HTML Living Standard*. Web Hypertext Application Technology Working Group. https://whatwg.org
