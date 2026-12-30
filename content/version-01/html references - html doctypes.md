---
date: 2026-12-28T13:44:00+07:00
title: "HTML Doctypes"
group: "HTML"
sorts: 4
terms: "markup"
owner: "Firsya Faridah"
description: "Understanding the DOCTYPE declaration and how it differs across HTML versions."
---

## General

Setiap dokumen HTML sebaiknya diawali deklarasi `<!DOCTYPE>`, yang ditulis sebelum tag `<html>`. Deklarasi ini bukan tag HTML, melainkan pemberitahuan kepada browser tentang jenis dokumen yang akan dibaca. Penulisannya tidak membedakan huruf besar dan kecil.

Versi lama seperti HTML 4 dan XHTML memakai deklarasi lebih panjang yang merujuk ke DTD (*Document Type Definition*).

### Contoh dari W3Schools (Diadaptasi)

#### HTML5

```html
<!DOCTYPE html>
```

Bentuk paling singkat dan dipakai saat ini.

#### HTML 4.01 Transitional

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
```

Merujuk ke DTD HTML 4.01.

#### XHTML 1.1

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN" "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
```

Merujuk ke DTD XHTML 1.1.

### Perbedaan elemen antarversi

- **Hanya HTML5:** `<article>`, `<aside>`, `<audio>`, `<canvas>`, `<nav>`, `<section>`, `<video>`
- **Ada di HTML 4, tidak di HTML5:** `<center>`, `<frame>`, `<frameset>`, `<strike>`, `<big>`, `<tt>`
- **Ada di semua versi:** `<a>`, `<p>`, `<div>`, `<span>`, `<img>`, `<table>`, `<ul>`

## Attribute

- Posisi: baris pertama dokumen
- Penutup tag: tidak ada
- Bentuk yang disarankan: `<!DOCTYPE html>`
- Tingkat materi: pemula

## Example

### Code snippet 1: Kerangka dasar

```html
<!DOCTYPE html>
<html>
<head>
  <title>Halaman Pertama</title>
</head>
<body>
  <p>Halo</p>
</body>
</html>
```

Hasil: halaman menampilkan "Halo".

### Code snippet 2: Huruf kecil

```html
<!doctype html>
<title>Contoh</title>
<p>Tetap dikenali browser.</p>
```

Hasil: sama sahnya dengan penulisan huruf besar.

### Code snippet 3: Bahasa dan karakter

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Bahasa Indonesia</title>
</head>
<body>
  <p>Selamat belajar.</p>
</body>
</html>
```

Hasil: halaman berbahasa Indonesia dengan pengodean UTF-8.

### Code snippet 4: Elemen semantik HTML5

```html
<!DOCTYPE html>
<title>Semantik</title>
<nav>Menu</nav>
<section>Isi materi</section>
<footer>Kaki halaman</footer>
```

Hasil: tiga bagian halaman tampil berurutan.

### Code snippet 5: Mengecek mode browser

```html
<!DOCTYPE html>
<title>Cek Mode</title>
<p id="hasil"></p>
<script>
  document.getElementById("hasil").textContent = document.compatMode;
</script>
```

Hasil: menampilkan `CSS1Compat`, yang berarti halaman dibaca dalam mode standar.

## Security and Privacy

Deklarasi DOCTYPE tidak berdampak khusus terhadap keamanan dan privasi.

## Technical Summary

- Tanpa DOCTYPE, browser dapat masuk ke *quirks mode* sehingga tampilan bisa berbeda.
- HTML5 tidak memerlukan rujukan DTD.

## Spesifications

Penulisan DOCTYPE diatur dalam HTML Standard.

## Compability

| Browser | `<!DOCTYPE html>` |
|---|---|
| Chrome | Didukung |
| Edge | Didukung |
| Firefox | Didukung |
| Safari | Didukung |

## Reference

- W3Schools. (n.d.). *HTML doctypes*. https://www.w3schools.com/tags/ref_html_dtd.asp
