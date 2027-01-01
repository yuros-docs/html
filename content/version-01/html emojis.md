---
date: 2026-12-29T18:12:00+07:00
title: "HTML Emojis"
group: "HTML"
sorts: 30
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of HTML Emojis using UTF-8 character set, entity numbers, and CSS sizing with 5 custom code examples."
---

## General

Di HTML, **emoji** terlihat seperti gambar, namun sebenarnya **bukan gambar**. Emoji adalah huruf atau karakter dari set karakter **UTF-8 (Unicode)** yang mencakup hampir seluruh karakter dan simbol di dunia.

Karena merupakan karakter teks biasa, emoji dapat disalin (*copy*), ditempel (*paste*), ditampilkan, dan diubah ukurannya menggunakan properti CSS (seperti `font-size`) layaknya teks biasa. Agar browser menampilkan halaman dan emoji dengan benar, set karakter halaman ditetapkan menggunakan tag `<meta charset="UTF-8">` (meskipun jika tidak ditulis, UTF-8 sudah menjadi standar default di HTML5).

## Attribute

- `<meta charset="UTF-8">` : Menentukan set karakter dokumen HTML agar karakter Unicode dan emoji dapat dirender dengan tepat.
- `&#nomor;` : Format *entity number* (desimal) untuk menampilkan karakter UTF-8 atau emoji yang sulit diketik langsung dari papan ketik. Wajib diawali dengan `&#` dan diakhiri titik koma (`;`).
- `style="font-size: ...;"` : Properti CSS untuk mengatur ukuran tampilan emoji seperti teks.

| Contoh Emoji | Entity Number (Desimal) | Keterangan |
| :--- | :--- | :--- |
| &#128507; | `&#128507;` | Gunung Fuji |
| &#128508; | `&#128508;` | Menara Tokyo |
| &#128509; | `&#128509;` | Patung Liberty |
| &#128512; | `&#128512;` | Wajah menyeringai |
| &#128514; | `&#128514;` | Wajah tertawa berair mata |
| &#128516; | `&#128516;` | Wajah tersenyum mata tertutup |
| &#128525; | `&#128525;` | Wajah bermata hati |
| &#128151; | `&#128151;` | Hati tumbuh |

## Example

Berikut adalah 5 contoh kode orisinal implementasi **HTML Emojis** di luar contoh bawaan W3Schools (*A B C / &#65; &#66; &#67;*, *My First Emoji*, dan *Sized Emojis*).

#### code snipet 1 — Struktur Dasar HTML dengan Emoji Selamat Datang
Menampilkan sapaan dengan karakter emoji menggunakan *entity number*:
```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Sapaan Emoji</title>
</head>
<body>
  <p>Halo, selamat belajar HTML! &#128516;</p>
</body>
</html>
```

#### code snipet 2 — Mengatur Ukuran Emoji dengan CSS
Mengubah ukuran emoji menjadi besar menggunakan properti `font-size`:
```html
<p style="font-size: 40px;">
  Target hari ini: &#128640; &#128187; &#127942;
</p>
```

#### code snipet 3 — Daftar Status Tugas Menggunakan Emoji
Memanfaatkan emoji sebagai penanda visual status progres:
```html
<ul>
  <li>&#9989; Membuat struktur HTML</li>
  <li>&#9203; Menambahkan styling CSS</li>
  <li>&#128221; Menulis dokumentasi</li>
</ul>
```

#### code snipet 4 — Menampilkan Karakter UTF-8 dan Emoji Bersamaan
Menggabungkan karakter huruf Unicode dan emoji tempat dalam satu paragraf:
```html
<p>Destinasi impian: &#128507; Jepang atau &#128509; Amerika Serikat.</p>
```

#### code snipet 5 — Tombol Reaksi Interaktif Sederhana dengan Emoji
Menyematkan emoji di dalam elemen tombol HTML:
```html
<button type="button" style="font-size: 18px;">&#128151; Suka</button>
<button type="button" style="font-size: 18px;">&#128079; Apresiasi</button>
```

## Security and Privacy

Emoji merupakan karakter UTF-8 yang aman dan tidak memuat skrip eksekusi maupun melacak pengguna seperti gambar eksternal. Namun, untuk aksesibilitas (*screen reader*), gunakan emoji secara proporsional dan jangan mengganti informasi teks penting sepenuhnya hanya dengan emoji.

## Technical Summary

- Emoji di HTML adalah karakter **UTF-8 (Unicode)**, bukan file gambar.
- Gunakan `<meta charset="UTF-8">` pada bagian `<head>` untuk memastikan kompatibilitas *rendering*.
- Tampilkan emoji menggunakan format *entity number* (`&#kode;`) atau karakter langsung, dan atur ukurannya dengan CSS `font-size`.

## Spesifications

- **Bahasa / Standar:** HTML5 & Unicode (UTF-8)
- **Konsep:** Character Sets, Entity Numbers, Emoji Rendering

## Compability

| Fitur | Chrome / Edge / Firefox / Safari / Opera | Catatan |
| :--- | :--- | :--- |
| `<meta charset="UTF-8">` | Didukung penuh | Standar default HTML5 |
| Emoji Unicode (UTF-8) | Didukung penuh | Tampilan visual mengikuti *font* sistem operasi masing-masing |

## Reference

- W3Schools. (n.d.). *Emojis in HTML*. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_emojis.asp
- MDN Web Docs. (n.d.). *UTF-8*. Mozilla. https://developer.mozilla.org/en-US/docs/Glossary/UTF-8
