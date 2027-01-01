---
date: 2026-12-28T12:00:00+07:00
title: "HTML SEO"
group: "HTML"
sorts: 87
terms: "programing"
owner: "Davina Shafa Malika"
description: "Using HTML SEO to help search engines and social media understand a page"
---

## General

**SEO** (*Search Engine Optimization*) adalah upaya agar halaman mudah ditemukan, dipahami, dan ditampilkan oleh mesin pencari. Meta tag di dalam `<head>` memberi informasi tentang halaman. Isinya tidak tampil di badan halaman, tetapi dibaca oleh mesin pencari, browser, dan media sosial.

### Judul dan Deskripsi
- `<title>` tampil di tab browser dan sebagai judul hasil pencarian. Buat unik, taruh kata penting di depan, sekitar 50 sampai 60 karakter.
- Meta `description` sering muncul sebagai ringkasan di bawah judul. Tulis satu atau dua kalimat, sekitar 150 sampai 160 karakter. Tag ini tidak langsung menaikkan peringkat, dan mesin pencari bisa memakai cuplikan lain.

### Tag Penting Lainnya
- `charset` agar karakter tampil benar.
- `viewport` agar halaman pas di layar ponsel.
- `lang` pada `<html>` menyatakan bahasa halaman.
- `canonical` menunjuk alamat utama jika halaman punya beberapa URL.
- `robots` mengatur apakah halaman ditampilkan dan tautannya diikuti.

### Open Graph
Tag Open Graph (`og:title`, `og:description`, `og:image`, `og:url`, `og:type`, `og:site_name`) mengatur kartu pratinjau saat tautan dibagikan. Tag ini memakai atribut `property`. Gambar disarankan berukuran 1200×630 piksel dengan URL lengkap. Untuk gambar besar di X, tambahkan `twitter:card`.

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | SEO dan Meta Tag |
| Bahasa | HTML |
| Tingkat | Pemula |
| Prasyarat | Struktur dasar HTML |
| Jalur materi | HTML TUTORIAL → HTML SEO |

## Example

###  code snipet 1: Judul dan Deskripsi
```html
<title>Resep Nasi Goreng Sederhana</title>
<meta name="description" content="Cara membuat nasi goreng rumahan dengan bahan mudah dan langkah singkat.">
```

###  code snipet 2: Tag Dasar
```html
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
</html>
```

###  code snipet 3: Alamat Utama
```html
<link rel="canonical" href="https://example.com/produk/sepatu">
```

###  code snipet 4: Menyembunyikan Halaman Terima Kasih
```html
<meta name="robots" content="noindex">
```

###  code snipet 5: Pratinjau Media Sosial
```html
<meta property="og:title" content="Pentas Seni Sekolah">
<meta property="og:description" content="Jadwal dan informasi acara pentas seni.">
<meta property="og:image" content="https://example.com/poster.png">
<meta property="og:url" content="https://example.com/pensi">
<meta name="twitter:card" content="summary_large_image">
```

## Security and Privacy

- `noindex` bukan pengamanan. Halaman tetap bisa dibuka siapa saja yang tahu alamatnya.
- Jangan menaruh data pribadi di judul, deskripsi, atau tag pratinjau.

## Technical Summary

- Media sosial sering menyimpan salinan pratinjau, jadi perlu diperbarui lewat alat debug setelah tag diubah.

## Spesifications

- Standar: HTML Living Standard dan Open Graph protocol

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Google dan Bing | Ya | Membaca judul, deskripsi, dan robots |
| Facebook dan LinkedIn | Ya | Memakai Open Graph |
| X (Twitter) | Ya | Open Graph ditambah `twitter:card` |

## Reference

- Google. (n.d.). *Meta tags and attributes that Google supports*. Google Search Central. Retrieved December 28, 2026, from https://developers.google.com/search/docs/crawling-indexing/special-tags
- Open Graph. (n.d.). *The Open Graph protocol*. Retrieved December 28, 2026, from https://ogp.me/
- W3Schools. (n.d.). *HTML SEO and meta tags*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_seo_meta.asp
