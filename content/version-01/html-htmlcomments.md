---
date: 2026-12-29 11:16:00 +0700
title: HTML Comments
group: HTML Comments
sorts: 18
terms: programing
owner: Salma Talitha Hidayat
description: How to write comments and hide content in HTML
---

## General

### Tag Komentar HTML

Komentar HTML tidak ditampilkan di peramban, tetapi membantu mendokumentasikan kode sumber. Tanda seru (`!`) terdapat pada tag pembuka, tetapi tidak pada tag penutup.

### Menambahkan Komentar

Komentar dapat digunakan untuk menyisipkan pemberitahuan dan pengingat di dalam kode HTML.

### Menyembunyikan Konten

Komentar dapat menyembunyikan konten untuk sementara, baik satu baris maupun beberapa baris. Semua konten di antara `<!--` dan `-->` tidak ditampilkan.

Komentar juga berguna untuk *debugging*, yaitu menonaktifkan baris kode satu per satu untuk mencari kesalahan.

### Komentar di Tengah Baris

Komentar dapat menyembunyikan bagian tertentu di tengah kode HTML.

## Attribute

| Atribut | Keterangan |
|---|---|
| `<!--` | Tag pembuka komentar |
| `-->` | Tag penutup komentar |

## Example

### code snipet 1

Sintaks komentar.

```html
<!-- Tulis komentar Anda di sini -->
```

### code snipet 2

Menambahkan pemberitahuan dan pengingat.

```html
<!-- Ini adalah komentar -->

<p>Ini adalah sebuah paragraf.</p>

<!-- Jangan lupa untuk menambahkan informasi lebih lanjut di sini -->
```

### code snipet 3

Menyembunyikan satu baris.

```html
<p>Ini adalah sebuah paragraf.</p>

<!-- <p>Ini adalah paragraf lain </p> -->

<p>Ini juga sebuah paragraf.</p>
```

### code snipet 4

Menyembunyikan beberapa baris.

```html
<p>Ini adalah sebuah paragraf.</p>
<!--
<p>Lihat gambar keren ini:</p>
<img border="0" src="pic_trulli.jpg" alt="Trulli">
-->
<p>Ini juga sebuah paragraf.</p>
```

### code snipet 5

Menyembunyikan sebagian paragraf.

```html
<p>Ini <!-- teks yang menarik --> adalah sebuah paragraf.</p>
```

## Security and Privacy

Komentar tetap bisa dibaca siapa saja lewat fitur *View Page Source*. Jangan menuliskan password, API key, atau data pribadi di dalam komentar.

## Technical Summary

Komentar HTML ditulis di antara `<!--` dan `-->`. Isinya tidak ditampilkan peramban, tetapi tetap ada di kode sumber.

## Spesifications

- Sintaks: `<!-- komentar -->`
- Komentar tidak boleh ditumpuk di dalam komentar lain

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Chrome, Edge, Firefox, Safari, Opera | Didukung |
| HTML5 | Didukung |

## Reference

- W3Schools. (n.d.). *HTML comments*. https://www.w3schools.com/html/html_comments.asp
