---
date: 2026-12-28T12:00:00+07:00
title: "HTML Web Accessibility Color Contrast"
group: "HTML"
sorts: 127
terms: "programing"
owner: "Davina Shafa Malika"
description: "Choosing text and background colors with enough contrast for readability"
---

## General

Teks dan komponen grafis perlu kontras yang cukup agar terlihat jelas, baik oleh pengguna dengan penglihatan terbatas maupun saat layar terkena cahaya matahari terang.

### Rasio Kontras
Kontras diukur antara warna teks atau grafik dengan latar belakangnya. Rasio terendah adalah 1 (putih di atas putih) dan tertinggi 21 (hitam di atas putih). Menurut pedoman WCAG tingkat AA, teks normal minimal 4,5:1, sedangkan teks besar serta komponen antarmuka minimal 3:1.

### Cara Mengukur
Gunakan alat pemeriksa kontras, misalnya Contrast Ratio, yang menerima format warna seperti heksadesimal, RGB, dan HSL.

### Teks di Atas Gambar
Periksa bagian gambar yang paling terang jika teksnya terang, atau yang paling gelap jika teksnya gelap. Jika kontras kurang, tambahkan lapisan warna (*overlay*) di belakang teks.

### Status Komponen
Kontras harus tetap baik pada setiap status, seperti *hover*, fokus, aktif, dikunjungi, dan nonaktif. Perubahan tampilan saat fokus juga perlu terlihat jelas.

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Color Contrast |
| Bidang | Aksesibilitas Web |
| Tingkat | Pemula |
| Prasyarat | Dasar HTML dan CSS |
| Jalur materi | WEB ACCESSIBILITY → Color Contrast |

## Example

###  code snipet 1: Teks Gelap di Latar Putih
```html
<p style="color:#222222; background:#ffffff;">Kontras sekitar 15,9:1, sangat jelas.</p>
```

###  code snipet 2: Contoh yang Kurang Baik
```html
<p style="color:#999999; background:#ffffff;">Kontras sekitar 2,8:1, sulit dibaca.</p>
```

###  code snipet 3: Tombol
```html
<button style="color:#ffffff; background:#005a9c;">Daftar</button>
<!-- Kontras sekitar 7,1:1 -->
```

###  code snipet 4: Teks di Atas Gambar
```html
<div style="background:url('pantai.jpg');">
  <h2 style="color:#ffffff; background:rgba(0,0,0,0.7);">Liburan Sekolah</h2>
</div>
```

###  code snipet 5: Status Hover dan Fokus
```html
<style>
  a { color: #005a9c; background: #ffffff; }
  a:hover { color: #ffffff; background: #005a9c; }
  a:focus { outline: 3px solid #000000; }
</style>
<a href="#">Lihat jadwal</a>
```

## Security and Privacy

- Tidak ada dampak khusus terhadap keamanan dan privasi.

## Technical Summary

- Rasio kontras dihitung dari luminans relatif kedua warna.
- Jangan menyampaikan informasi hanya lewat warna, tambahkan teks atau ikon.

## Spesifications

- Standar: WCAG 2.2 (W3C)

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| CSS | Ya | Mengatur warna teks dan latar |
| Alat pengembang browser | Ya | Beberapa menampilkan rasio kontras |
| Mode gelap | Perlu dicek | Kontras harus diuji ulang |

## Reference

- W3C. (n.d.). *Understanding success criterion 1.4.3: Contrast (minimum)*. Retrieved December 28, 2026, from https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- W3Schools. (n.d.). *Accessibility color contrast*. Retrieved December 28, 2026, from https://www.w3schools.com/accessibility/accessibility_color_contrast.php
