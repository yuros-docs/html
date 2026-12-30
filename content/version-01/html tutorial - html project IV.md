---
date: 2026-12-28T13:44:00+07:00
title: "HTML Card Project"
group: "HTML"
sorts: 3
terms: "markup"
owner: "Firsya Faridah"
description: "Building a simple card-based web page with HTML and CSS."
---

## General

Proyek ini bertujuan mengubah halaman biasa menjadi website yang lebih modern dengan file gaya (*style sheet*), font baru, bagian *hero*, kartu, dan label (*tag*). Menurut halaman sumber, tingkatnya mudah, terdiri dari 7 langkah, dan memakai file `index.html` serta `style.css`.

### Contoh kode (buatan sendiri, bukan kode asli proyek)

`index.html`

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Kartu Profil</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="hero">
    <h1>Halo, saya Budi</h1>
  </header>
  <div class="card">
    <h2>Belajar Web</h2>
    <p>Sedang mempelajari HTML dan CSS.</p>
    <span class="tag">HTML</span>
  </div>
</body>
</html>
```

`style.css`

```css
body { font-family: Arial, sans-serif; background: #f2f2f2; }
.hero { background: #04aa6d; color: white; padding: 24px; text-align: center; }
.card { background: white; max-width: 300px; margin: 16px auto; padding: 16px; border-radius: 8px; }
.tag { background: #eee; padding: 4px 8px; border-radius: 4px; }
```

Hasil: judul berlatar hijau dengan satu kartu putih di bawahnya.

## Attribute

- File: `index.html` dan `style.css`
- Atribut HTML: `class`, `href`, `rel`, `lang`
- Tingkat materi: mudah

## Example

### Code snippet 1: Kartu dasar

```html
<div class="card">
  <h2>Judul Kartu</h2>
  <p>Isi kartu.</p>
</div>
```

Hasil: judul dan teks dalam satu kotak kartu.

### Code snippet 2: Kartu dengan bayangan

```css
.card { box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2); }
```

Hasil: kartu tampak sedikit terangkat.

### Code snippet 3: Kartu dengan gambar

```html
<div class="card">
  <img src="foto.jpg" alt="Foto produk" width="100%">
  <h2>Nama Produk</h2>
</div>
```

Hasil: gambar tampil di atas nama produk. File `foto.jpg` harus tersedia.

### Code snippet 4: Beberapa label

```html
<p>
  <span class="tag">HTML</span>
  <span class="tag">CSS</span>
</p>
```

Hasil: dua label kecil berjajar.

### Code snippet 5: Kartu berjajar

```html
<div style="display: flex; gap: 16px;">
  <div class="card">Kartu 1</div>
  <div class="card">Kartu 2</div>
</div>
```

Hasil: dua kartu tampil bersebelahan.

## Security and Privacy

Jangan menampilkan data pribadi yang tidak perlu pada kartu profil, seperti alamat rumah atau nomor telepon.

## Technical Summary

- `<link>` menghubungkan HTML dengan file CSS.
- `class` membuat satu gaya bisa dipakai berulang.

## Spesifications

HTML diatur dalam HTML Standard.

## Compability

| Chrome | Didukung |
| Edge | Didukung |
| Firefox | Didukung |
| Safari | Didukung |


## Reference

- W3Schools. (n.d.). *HTML card project*. https://www.w3schools.com/html/html_project_card.php
