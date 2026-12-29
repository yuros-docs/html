---
date: 2026-12-29T09:00:00+07:00
title: "HTML Page Title"
group: "html"
sorts: 71
terms: "programing"
owner:
  - "Andini Aida Ramadhani"
description: "An explanation of the <title> element in HTML documents for browser tab identification, automatic bookmark naming, and search engine optimization (SEO)."
---

## General

Setiap halaman web wajib memiliki judul yang menggambarkan isi halaman tersebut. Dalam HTML, judul halaman didefinisikan menggunakan elemen **`<title>`** yang ditempatkan di dalam elemen **`<head>`**.

Berikut adalah kode asli dari dokumentasi W3Schools untuk menambahkan judul halaman web:

```html
<!DOCTYPE html>
<html>
<head>
  <title>HTML Tutorial</title>
</head>
<body>

The content of the document......

</body>
</html>
```

## Attribute

Peran dan aturan utama elemen `<title>` dalam dokumen HTML meliputi:

1. **Identitas Tab Browser:** Menampilkan judul halaman pada bilah judul atau tab peramban.
2. **Label Otomatis Bookmark:** Menjadi nama default ketika halaman ditambahkan ke daftar favorit (*bookmark*).
3. **Optimasi Mesin Pencari (SEO):** Ditampilkan sebagai judul utama yang dapat diklik pada halaman hasil pencarian mesin pencari.
4. **Hanya Berisi Teks:** Elemen `<title>` hanya boleh berisi teks biasa dan tidak boleh memuat elemen HTML lain di dalamnya.

## Example

Berikut adalah lima contoh penerapan elemen `<title>` pada dokumen HTML beserta hasil tampilannya:

### code snipet 1

```html
<!DOCTYPE html>
<html>
<head>
  <title>Tutorial HTML Dasar</title>
</head>
<body>
  <p>Konten halaman web tampil di sini.</p>
</body>
</html>
```

**Output:**
```text
Tab Browser menampilkan: "Tutorial HTML Dasar"
Isi Halaman menampilkan: Konten halaman web tampil di sini.
```

### code snipet 2

```html
<!DOCTYPE html>
<html>
<head>
  <title>Portofolio Andini - Pengembang Web</title>
</head>
<body>
  <h1>Selamat Datang</h1>
</body>
</html>
```

**Output:**
```text
Tab Browser menampilkan: "Portofolio Andini - Pengembang Web"
Isi Halaman menampilkan: Selamat Datang
```

### code snipet 3

```html
<!DOCTYPE html>
<html>
<head>
  <title>Panduan Lengkap Tag Title HTML | BelajarCoding</title>
</head>
<body>
  <article>Artikel tentang struktur head HTML.</article>
</body>
</html>
```

**Output:**
```text
Tab Browser & Hasil Pencarian menampilkan: "Panduan Lengkap Tag Title HTML | BelajarCoding"
```

### code snipet 4

```html
<!DOCTYPE html>
<html>
<head>
  <title>Buku Algoritma &amp; Pemrograman - Toko Buku Digital</title>
</head>
<body>
  <h2>Detail Produk</h2>
</body>
</html>
```

**Output:**
```text
Tab Browser menampilkan: "Buku Algoritma & Pemrograman - Toko Buku Digital"
```

### code snipet 5

```html
<!DOCTYPE html>
<html>
<head>
  <title>Pesan Masuk (0)</title>
</head>
<body>
  <script>
    document.title = "Pesan Masuk (3)";
  </script>
</body>
</html>
```

**Output:**
```text
Tab Browser berubah dari "Pesan Masuk (0)" menjadi: "Pesan Masuk (3)"
```

## Security and Privacy

Hindari menyertakan informasi pribadi pengguna (seperti email, nomor identitas, atau token) di dalam `<title>` karena judul halaman tersimpan di riwayat penjelajahan (*browser history*), daftar bookmark, dan dapat dibaca oleh skrip analitik pihak ketiga.

## Technical Summary

Parser HTML memperlakukan `<title>` sebagai elemen **RCDATA (*Raw Character Data*)**, yang membaca seluruh isinya sebagai teks murni sambil menerjemahkan entitas karakter HTML (seperti `&amp;`). Di dalam DOM, elemen ini diwakili oleh antarmuka **`HTMLTitleElement`** dan dapat diubah secara dinamis lewat `document.title`.

## Spesifications

* **Standar Spesifikasi:** HTML Living Standard (WHATWG) — Section 4.2.2 (`The title element`)
* **Kategori Konten:** Metadata Content
* **Antarmuka DOM:** `HTMLTitleElement` (`document.title`)

## Compability

| Browser / Platform | Dukungan Elemen `<title>` | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome (1+)** | Didukung Penuh | Ditampilkan pada tab browser dan riwayat kunjungan. |
| **Mozilla Firefox (1+)** | Didukung Penuh | Mendukung pembaruan judul dinamis via `document.title`. |
| **Apple Safari (1+)** | Didukung Penuh | Ditampilkan pada tab Safari desktop maupun seluler. |
| **Microsoft Edge (12+)** | Didukung Penuh | Kompatibel penuh dengan standar WHATWG. |
| **Mesin Pencari (Googlebot, Bingbot)** | Didukung Penuh | Digunakan sebagai judul utama hasil pencarian web. |

## Reference

- Refsnes Data. (2024). *HTML Page Title*. W3Schools. https://w3schools.com
- WHATWG. (2024). *The title element — HTML Living Standard*. Web Hypertext Application Technology Working Group. https://whatwg.org
