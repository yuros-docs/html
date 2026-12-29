---
date: 2026-12-29 11:24:00 +0700
title: HTML Tables
group: HTML Tables
sorts: 94
terms: programing
owner: Salma Talitha Hidayat
description: How to organize data into rows and columns with HTML tables
---

## General

### Tabel HTML

Tabel HTML memungkinkan pengembang web menyusun data ke dalam baris dan kolom.

### Sel Tabel

Setiap sel data standar didefinisikan oleh `<td>` dan `</td>`. Semua yang ada di antaranya menjadi konten sel. Sel dapat berisi teks, gambar, daftar, tautan, tabel lain, dan elemen lainnya.

### Baris Tabel

Setiap baris dimulai dengan `<tr>` dan diakhiri dengan `</tr>`. Jumlah baris bisa dibuat sebanyak yang diinginkan. Pastikan jumlah sel di setiap baris sama.

### Sel Header

Sel header didefinisikan dengan `<th>`. Secara default, teksnya tebal dan rata tengah, tetapi dapat diubah dengan CSS.

## Attribute

| Tag | Keterangan |
|---|---|
| `<table>` | Wadah tabel |
| `<tr>` | Baris tabel |
| `<th>` | Sel header |
| `<td>` | Sel data standar |

## Example

### code snipet 1

Tabel HTML sederhana.

```html
<table>
  <tr>
    <th>Perusahaan</th>
    <th>Kontak</th>
    <th>Negara</th>
  </tr>
  <tr>
    <td>Alfreds Futterkiste</td>
    <td>Maria Anders</td>
    <td>Jerman</td>
  </tr>
  <tr>
    <td>Centro comercial Moctezuma</td>
    <td>Francisco Chang</td>
    <td>Meksiko</td>
  </tr>
</table>
```

### code snipet 2

Sel tabel.

```html
<table>
  <tr>
    <td>Emil</td>
    <td>Tobias</td>
    <td>Linus</td>
  </tr>
</table>
```

### code snipet 3

Baris tabel.

```html
<table>
  <tr>
    <td>Emil</td>
    <td>Tobias</td>
    <td>Linus</td>
  </tr>
  <tr>
    <td>16</td>
    <td>14</td>
    <td>10</td>
  </tr>
</table>
```

### code snipet 4

Baris pertama sebagai header.

```html
<table>
  <tr>
    <th>Orang 1</th>
    <th>Orang 2</th>
    <th>Orang 3</th>
  </tr>
  <tr>
    <td>Emil</td>
    <td>Tobias</td>
    <td>Linus</td>
  </tr>
  <tr>
    <td>16</td>
    <td>14</td>
    <td>10</td>
  </tr>
</table>
```

### code snipet 5

Menambahkan garis tabel dengan CSS.

```html
<style>
table, th, td {
  border: 1px solid black;
  border-collapse: collapse;
}
</style>

<table>
  <tr>
    <th>Nama</th>
    <th>Umur</th>
  </tr>
  <tr>
    <td>Emil</td>
    <td>16</td>
  </tr>
</table>
```

## Security and Privacy

Tag tabel tidak berdampak langsung pada keamanan. Jangan menampilkan data pribadi di tabel halaman publik tanpa izin.

## Technical Summary

Tabel dibuat dengan `<table>`, disusun per baris dengan `<tr>`, lalu diisi sel header `<th>` atau sel data `<td>`.

## Spesifications

Materi ini mengikuti elemen tabel pada standar HTML.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Chrome, Edge, Firefox, Safari, Opera | Didukung |
| CSS | Tampilan tabel dapat diatur dengan CSS |

## Reference

- W3Schools. (n.d.). *HTML tables*. https://www.w3schools.com/html/html_tables.asp
