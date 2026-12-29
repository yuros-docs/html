---
date: 2026-12-29T02:35:00+07:00
title: "HTML Head"
group: "HTML"
sorts: 40
terms: "markup"
owner: "Lulu Nafisha Lauda"
description: "A complete guide on the HTML <head> element, explaining metadata tags like <title>, <meta>, <link>, <style>, <script>, and <base>."
---

## General
**HTML `<head>` Element** adalah elemen wadah (*container*) untuk menyimpan **metadata**—yaitu data yang menjelaskan informasi tentang dokumen HTML itu sendiri. Elemen `<head>` diletakkan di antara tag `<html>` dan `<body>`, serta isinya tidak ditampilkan secara langsung di area utama halaman web, melainkan digunakan oleh browser, mesin pencari (SEO), dan layanan web lainnya.

## Attribute
Berikut adalah elemen-elemen utama yang biasanya diletakkan di dalam tag `<head>`:
1. **`<title>`**  
   Digunakan untuk menentukan judul dokumen HTML. Judul ini biasanya terlihat pada tab browser, *bookmark*, dan hasil pencarian mesin pencari.

2. **`<meta>`**  
   Berfungsi untuk menyimpan berbagai informasi dokumen, seperti *character set* (`UTF-8`), deskripsi halaman, kata kunci, nama penulis, serta pengaturan *viewport* agar tampilan web dapat menyesuaikan ukuran layar.

3. **`<link>` dan `<style>`**  
   Elemen `<link>` digunakan untuk menghubungkan dokumen HTML dengan file atau sumber eksternal, misalnya CSS (*stylesheet*) dan *favicon*. Sementara itu, `<style>` digunakan untuk menuliskan kode CSS langsung di dalam dokumen HTML.

4. **`<base>`**
   Menentukan URL dasar (*base URL*) dan/atau target default untuk semua tautan relatif di dalam sebuah dokumen HTML. Dalam satu halaman hanya boleh ada satu elemen `<base>`.

## Example
Berikut adalah 5 contoh kode HTML yang mendemonstrasikan penggunaan elemen di dalam `<head>` beserta penjelasan hasilnya:

### code snippet 1
Menentukan judul halaman web menggunakan `<title>` untuk portal Daydream Inc.:

```html
<head>
  <title>Portal Resmi Daydream Inc.</title>
</head>
```

**Output:**
```text
(Teks "Portal Resmi Daydream Inc." tampil pada judul tab browser.)
```

### code snippet 2
Menetapkan pengodean karakter `UTF-8` dan pengaturan *viewport* responsif menggunakan `<meta>`:

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
```

**Output:**
```text
(Halaman mendukung karakter internasional dan tampil proporsional di layar ponsel maupun desktop.)
```

### code snippet 3
Menambahkan informasi deskripsi halaman dan penulis menggunakan `<meta>` untuk keperluan SEO:

```html
<head>
  <meta name="description" content="Arsip Misi Hyunmoo Team 1">
  <meta name="author" content="Agent Grapes">
</head>
```

**Output:**
```text
(Metadata terbaca oleh mesin pencari untuk menampilkan cuplikan deskripsi di hasil pencarian.)
```

### code snippet 4
Menghubungkan file CSS eksternal dan menambahkan ikon tab browser (*favicon*) dengan `<link>`:

```html
<head>
  <link rel="stylesheet" href="daydream-style.css">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
```

**Output:**
```text
(Gaya CSS dari daydream-style.css diterapkan dan ikon tab browser berubah sesuai favicon.ico.)
```

### code snippet 5
Menyisipkan CSS internal dengan `<style>` dan JavaScript eksternal dengan `<script>`:

```html
<head>
  <style>
    body { background-color: #111; color: white; }
  </style>
  <script src="anomaly-alert.js" defer></script>
</head>
```

**Output:**
```text
(Latar halaman menjadi gelap dan skrip anomaly-alert.js dimuat setelah dokumen HTML selesai di-parse.)
```

### Code Snippet 6
Menentukan URL dasar dan target default untuk tautan relatif menggunakan `<base>`:
```html
<!DOCTYPE html>
<html>
<head>
  <title>Contoh Tag Base</title>
  <base href="[https://www.w3schools.com/](https://www.w3schools.com/)" target="_blank">
</head>
<body>
  <p><a href="html/">Belajar HTML</a></p>
</body>
</html>
```

## Security and Privacy
Saat memuat skrip atau *stylesheet* eksternal di dalam `<head>` menggunakan `<script>` atau `<link>`, selalu gunakan protokol **HTTPS** dan pertimbangkan penggunaan atribut *Subresource Integrity* (`integrity`) untuk mencegah modifikasi skrip berbahaya. Selain itu, hindari menyertakan informasi sensitif atau rahasia di dalam tag `<meta>` karena seluruh isi `<head>` dapat dilihat dengan mudah melalui fitur *View Page Source*.

## Technical Summary
Browser membaca dan memproses elemen `<head>` terlebih dahulu sebelum merender konten visual di dalam `<body>`. Informasi seperti `<meta charset="UTF-8">` memastikan browser mendekode teks dengan benar sejak awal, sementara `<link rel="stylesheet">` bersifat *render-blocking* agar halaman tidak tampil tanpa gaya visual (*Flash of Unstyled Content*).

## Specifications
| Elemen | Fungsi Utama |
| :--- | :--- |
| `<head>` | Wadah utama untuk metadata dokumen HTML |
| `<title>` | Menentukan judul dokumen pada tab browser |
| `<meta>` | Menyimpan metadata seperti `charset`, `viewport`, `description`, `author` |
| `<link>` | Menghubungkan dokumen ke file eksternal (CSS, favicon) |
| `<style>` | Menulis kode CSS secara internal di dalam dokumen HTML |
| `<script>` | Menyisipkan atau menghubungkan skrip JavaScript |
| `<base>` | Menentukan URL dasar untuk semua URL relatif dalam dokumen |

## Compatibility
| Fitur | Chrome | Edge | Firefox | Safari | Node.js |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<head>`, `<title>`, `<meta>`, `<link>`, `<style>`, `<script>` | Didukung | Didukung | Didukung | Didukung | Tidak (khusus Browser) |

## Reference
- W3Schools. (n.d.). *HTML - The Head Element*. Retrieved December 29, 2026, from https://www.w3schools.com/html/html_head.asp
- MDN Web Docs. (n.d.). *<head>: The Document Metadata (Header) element*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/HTML/Element/head
