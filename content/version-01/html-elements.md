---
date: 2026-12-28T12:00:00+07:00
title: "HTML Elements"
group: "HTML"
sorts: 29
terms: "programing"
owner: "Davina Shafa Malika"
description: "Understanding the structure, nesting, and types of HTML elements"
---

## General

**Elemen HTML** terdiri dari tag pembuka, isi, dan tag penutup. Semuanya, dari tag pembuka sampai penutup, disebut satu elemen.

```html
<p>Ini sebuah paragraf.</p>
```

### Elemen Bersarang
Elemen bisa berisi elemen lain. Dokumen HTML tersusun dari elemen bersarang: `<html>` sebagai akar, `<body>` di dalamnya, lalu isi halaman seperti `<h1>` dan `<p>`.

### Elemen Kosong
Elemen tanpa isi, seperti `<br>`, disebut *empty element* dan tidak punya tag penutup.

### Tag Penutup
Browser kadang tetap menampilkan halaman dengan benar walaupun tag penutup terlupa, tetapi jangan diandalkan karena bisa menimbulkan hasil yang tidak diharapkan.

### Huruf Besar dan Kecil
Nama tag HTML tidak membedakan huruf besar-kecil, tetapi huruf kecil lebih disarankan.

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | HTML Elements |
| Bahasa | HTML |
| Tingkat | Pemula |
| Prasyarat | Tidak ada |
| Jalur materi | HTML TUTORIAL → HTML Elements → Elements |

## Example

###  code snipet 1: Judul dan Paragraf
```html
<h1>Kelasku</h1>
<p>Selamat datang di halaman kelas kami.</p>
```

###  code snipet 2: Struktur Dokumen
```html
<!DOCTYPE html>
<html>
  <body>
    <h2>Profil</h2>
    <p>Saya sedang belajar HTML.</p>
  </body>
</html>
```

###  code snipet 3: Daftar Bersarang
```html
<ul>
  <li>Bahasa
    <ul>
      <li>HTML</li>
      <li>PHP</li>
    </ul>
  </li>
</ul>
```

###  code snipet 4: Elemen Kosong
```html
<p>Jalan Melati No. 5<br>Bandung</p>
<hr>
```

###  code snipet 5: Teks Tebal dan Miring
```html
<p>Tugas dikumpulkan <strong>hari Jumat</strong>, <em>jangan terlambat</em>.</p>
```

## Security and Privacy

- Elemen HTML biasa tidak berdampak khusus. Namun, jangan memasukkan input pengguna sebagai HTML tanpa disaring karena berisiko XSS.

## Technical Summary

- Urutan penutupan tag harus berkebalikan dengan urutan pembukaannya.

## Spesifications

- Standar: HTML Living Standard (WHATWG)

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | Chrome, Firefox, Edge, Safari |
| CSS | Ya | Mengatur tampilan elemen |
| JavaScript | Ya | Mengubah elemen lewat DOM |

## Reference

- Mozilla. (n.d.). *HTML elements reference*. MDN Web Docs. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements
- W3Schools. (n.d.). *HTML elements*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_elements.asp
