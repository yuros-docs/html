---
date: 2026-12-27T01:43:00+07:00
title: "HTML Id Code Challenge"
group: "html"
sorts: 27
terms: "Markup"
owner: Aylaffaiqa
description: "Terjemahan materi HTML Id Code Challenge beserta contoh penerapan kode dan output-nya."
---

## General

**HTML Id Code Challenge** menguji penggunaan atribut global `id` pada HTML sebagai penanda unik elemen—baik untuk menargetkan gaya CSS melalui selektor `#id` maupun membuat tautan *bookmark* internal (`href="#id"`) di dalam dokumen.

## Attribute

- **Judul Halaman:** HTML Id Code Challenge
- **Bahasa Pemrograman:** HTML / CSS
- **Topik Utama:** Atribut `id`, selektor `#myHeader`, `<style>`, tautan *bookmark* (`href="#myHeader"`), `scroll-behavior`
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snippet 1

Penyelesaian dasar sesuai langkah tantangan dengan gaya `#myHeader` dan *bookmark* `Back to top`:

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    #myHeader {
      background-color: lightblue;
      padding: 40px;
    }
  </style>
</head>
<body>
  <h1 id="myHeader">Judul Utama</h1>
  <p style="margin-top: 800px;">Bagian bawah halaman.</p>
  <a href="#myHeader">Back to top</a>
</body>
</html>
```

**Output**

```text
Heading "Judul Utama" tampil dengan latar biru muda dan padding 40px; tautan "Back to top" mengarah ke #myHeader.
```

### code snippet 2

Menambahkan properti CSS lanjutan pada selektor `#myHeader`:

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    #myHeader {
      background-color: lightblue;
      padding: 40px;
      text-align: center;
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <h1 id="myHeader">Portal Arsip</h1>
  <a href="#myHeader">Back to top</a>
</body>
</html>
```

**Output**

```text
Heading "Portal Arsip" tampil di tengah dengan latar biru muda, sudut membulat, dan tautan kembali ke atas.
```

### code snippet 3

Menggunakan *bookmark* antarbagian di dalam satu halaman HTML:

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    #myHeader {
      background-color: lightblue;
      padding: 40px;
    }
  </style>
</head>
<body>
  <h1 id="myHeader">Panduan HTML</h1>
  <a href="#bagian-catatan">Ke Catatan</a>
  <section id="bagian-catatan" style="margin-top: 600px;">
    <h2>Catatan</h2>
    <a href="#myHeader">Back to top</a>
  </section>
</body>
</html>
```

**Output**

```text
Klik "Ke Catatan" melompat ke bagian catatan; klik "Back to top" kembali ke #myHeader.
```

### code snippet 4

Mengombinasikan beberapa ID (`#myHeader` dan `#babSatu`) untuk struktur dan navigasi:

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    #myHeader {
      background-color: lightblue;
      padding: 40px;
    }
    #babSatu {
      padding: 20px;
    }
  </style>
</head>
<body>
  <h1 id="myHeader">Dokumentasi</h1>
  <div id="babSatu">Bab 1: Atribut ID</div>
  <a href="#myHeader">Back to top</a>
</body>
</html>
```

**Output**

```text
Menampilkan header biru muda, blok "Bab 1: Atribut ID", dan tautan "Back to top" ke #myHeader.
```

### code snippet 5

Mengaktifkan guliran halus (*smooth scroll*) saat *bookmark* `#myHeader` diklik:

```html
<!DOCTYPE html>
<html style="scroll-behavior: smooth;">
<head>
  <style>
    #myHeader {
      background-color: lightblue;
      padding: 40px;
    }
  </style>
</head>
<body>
  <h1 id="myHeader">Halaman Utama</h1>
  <div style="height: 900px;">Konten panjang</div>
  <a href="#myHeader">Back to top</a>
</body>
</html>
```

**Output**

```text
Menggulir halus ke elemen #myHeader saat tautan "Back to top" diklik.
```

## Security and Privacy

Nilai `id` pada dokumen HTML tidak memproses kredensial, tetapi penggunaan *fragment identifier* (`#id`) yang dipicu oleh skrip sisi klien dapat memengaruhi navigasi DOM atau *open redirect* jika tidak divalidasi. Pastikan setiap nilai `id` unik dan tidak mengandung karakter kontrol yang tidak aman.

## Technical Summary

Atribut `id` harus unik dalam satu dokumen HTML dan berfungsi sebagai *anchor* fragmen URI (`#id`) serta selektor CSS ber-spesifisitas tinggi (`(0, 1, 0, 0)`). Tautan `<a href="#myHeader">` mengarahkan fokus *viewport* ke elemen yang cocok tanpa memuat ulang halaman.

## Specifications

* **Atribut Global:** `id="<nama-unik>"`
* **Selektor CSS:** `#myHeader`
* **Tautan Bookmark:** `<a href="#myHeader">Back to top</a>`
* **Perilaku Gulir:** `scroll-behavior: smooth`

## Compatibility

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| Browser Modern (Chrome, Firefox, Safari, Edge) | Penuh | Atribut `id`, selektor `#id`, dan *anchor* fragmen didukung penuh |
| `scroll-behavior: smooth` | Tinggi | Didukung luas; hormati preferensi `prefers-reduced-motion` |
| Pembaca Layar & Aksesibilitas | Penuh | Memudahkan lompatan ke bagian utama jika dikombinasikan dengan landmark semantik |

## Reference

* WHATWG. (2025). *HTML Living Standard: The id attribute*. https://html.spec.whatwg.org/
* MDN Web Docs. (2025). *id*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/id
* W3Schools. (2025). *HTML id attribute*. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_id.asp
