---
date: 2026-12-29T02:55:00+07:00
title: "HTML Performance"
group: "HTML"
sorts: 74
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Simple HTML attributes to speed up page loading: lazy loading, defer and async scripts, preload, and preconnect."
---

## General
Kecepatan halaman sangat memengaruhi kenyamanan pengunjung dan penilaian mesin pencari. Tanpa alat rumit, beberapa atribut HTML sudah bisa mempercepat waktu muat halaman:

- **`loading="lazy"`:** menunda pemuatan gambar atau `<iframe>` yang posisinya masih jauh di bawah layar sampai pengguna menggulir mendekatinya. Jangan dipakai untuk gambar utama di bagian atas (logo atau banner). Selalu atur `width` dan `height` agar layout tidak melompat.
- **`defer` dan `async`:** mencegah tag `<script>` memblokir pembangunan halaman. Pakai `defer` untuk sebagian besar skrip sendiri (berjalan berurutan setelah halaman selesai dibangun). Pakai `async` untuk skrip mandiri seperti analitik atau iklan (berjalan segera setelah selesai diunduh tanpa menjamin urutan).
- **`<link rel="preload">`:** meminta browser mengunduh file penting (seperti font utama atau gambar *hero*) lebih awal. Gunakan secukupnya agar tidak saling berebut bandwidth.
- **`<link rel="preconnect">`:** membuka koneksi lebih awal ke domain pihak ketiga (seperti Google Fonts) tanpa langsung mengunduh filenya.

## Attributes
| Atribut / Nilai | Fungsi |
|---|---|
| `loading="lazy"` | Tunda unduh gambar/iframe di bawah layar |
| `loading="eager"` | Unduh langsung (bawaan) |
| `defer` | Unduh paralel, eksekusi berurutan setelah HTML selesai |
| `async` | Unduh paralel, eksekusi langsung saat selesai |
| `as` (pada preload) | Menentukan tipe resource (`image`, `font`, `style`, `script`) |

## Example
**1. Lazy loading pada gambar**
```html
<img src="photo.jpg" alt="Mountain lake" width="600" height="400" loading="lazy">
```
**2. Lazy loading pada iframe**
```html
<iframe src="[https://www.youtube.com/embed/video_id](https://www.youtube.com/embed/video_id)" title="Intro video" loading="lazy"></iframe>
```
**3. Script dengan `defer`**
```html
<script src="app.js" defer></script>
```
**4. Script dengan `async`**
```html
<script src="analytics.js" async></script>
```
**5. Preload dan preconnect**
```html
<head>
  <link rel="preconnect" href="[https://fonts.gstatic.com](https://fonts.gstatic.com)" crossorigin>
  <link rel="preload" href="hero.jpg" as="image">
  <link rel="preload" href="myfont.woff2" as="font" type="font/woff2" crossorigin>
</head>
```

## Security dan Privacy
Menggunakan `preconnect` atau memuat skrip pihak ketiga (`async`) berarti membuka koneksi ke server eksternal; pastikan sumbernya tepercaya dan gunakan atribut `crossorigin` yang sesuai.

## Technical Summary
Optimasi kecepatan muat halaman langsung dari HTML menggunakan `loading="lazy"`, `defer`, `async`, `preload`, dan `preconnect`.

## Specification
Standar HTML Living Standard dan W3C Resource Hints.

## Compatibility
Didukung oleh mayoritas browser modern (Chrome, Edge, Firefox, Safari).

## Referensi
W3Schools, *HTML Performance*: https://www.w3schools.com/html/html_performance.asp