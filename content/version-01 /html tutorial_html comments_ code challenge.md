---
date: 2026-12-28T09:00:00+07:00
title: "HTML Comments Code Challenge"
group: "HTML Comments Code Challenge"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Latihan komentar HTML beserta contohnya."
---

## General

Latihan ini menguji pemahaman komentar HTML. Komentar ditulis di antara `<!--` dan `-->`, dan tidak ditampilkan browser. Tugas latihannya menambahkan komentar This is the navigation di atas paragraf pertama, lalu menjadikan paragraf kedua sebagai komentar.

## Attribute

| Bagian | Keterangan |
| --- | --- |
| `<!--` | awal komentar |
| `-->` | akhir komentar |

## Example

###  code 1

Pengumuman Kelas

```html
<!DOCTYPE html>
<html>
<body>

  <h1>Pengumuman Kelas</h1>

  <!-- Jadwal terbaru -->
  <p>Kuliah hari Senin dimulai pukul 10.00.</p>

  <!-- <p>Kuliah hari Senin dimulai pukul 08.00.</p> -->

  <p>Jangan lupa bawa laptop.</p>

</body>
</html>
```

Output:

```
Pengumuman Kelas
Kuliah hari Senin dimulai pukul 10.00.
Jangan lupa bawa laptop.
```

###  code 2

Penanda Bagian

```html
<!DOCTYPE html>
<html>
<body>

<!-- Bagian judul -->
<h1>Toko Buku</h1>
<!-- Bagian isi -->
<p>Buka setiap hari.</p>

</body>
</html>
```

Output:

```
Toko Buku
Buka setiap hari.
```

###  code 3

Menyembunyikan Menu

```html
<!DOCTYPE html>
<html>
<body>

<p>Nasi uduk</p>
<!-- <p>Soto ayam (habis)</p> -->
<p>Lontong sayur</p>

</body>
</html>
```

Output:

```
Nasi uduk
Lontong sayur
```

###  code 4

Komentar Beberapa Baris

```html
<!DOCTYPE html>
<html>
<body>

<!--
  Halaman info kelas.
  Dibuat untuk latihan.
-->
<h2>Info Kelas</h2>

</body>
</html>
```

Output:

```
Info Kelas
```

###  code 5

Komentar di Tengah Kalimat

```html
<!DOCTYPE html>
<html>
<body>

<p>Ujian hari <!-- Selasa --> Rabu.</p>

</body>
</html>
```

Output:

```
Ujian hari Rabu.
```

## Security and Privacy

- Komentar tetap terlihat lewat view source, jadi jangan menulis password atau data rahasia.

## Technical Summary

Komentar tidak tampil di halaman, tetapi tetap ada di DOM sebagai comment node.

## Spesifications

Komentar diatur dalam HTML Living Standard.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Browser modern | didukung |
| CSS dan JavaScript | memakai cara komentar yang berbeda |

## Reference

- Mozilla. (n.d.). Comment. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/Comment
- W3Schools. (n.d.). HTML comments challenge. https://www.w3schools.com/html/html_challenges_comments.asp
