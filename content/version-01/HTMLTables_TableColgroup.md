---
date: 2026-12-28T09:00:00+07:00
title: "HTML Table Colgroup"
group: "HTML"
sorts: 97
terms: "programming"
owner: Syifa Nayla Putri
description: "Dokumentasi pengaturan gaya kolom tabel dengan colgroup dan col"
---

## General

Elemen `<colgroup>` dan `<col>` digunakan untuk memberi gaya pada kolom tertentu dalam tabel. Dengan cara ini, gaya tidak perlu ditulis berulang pada setiap sel.

## Attribute

| Atribut / Elemen | Penjelasan |
|---|---|
| `<colgroup>` | Wadah untuk pengaturan kolom |
| `<col>` | Mewakili satu kolom atau lebih |
| `span` | Jumlah kolom yang terkena pengaturan |
| `style` | Gaya yang diterapkan pada kolom |
| `visibility: collapse` | Menyembunyikan kolom |

Properti CSS yang berlaku pada `<col>` terbatas, yaitu `width`, `visibility`, `background`, dan `border`.

## Example

### code snippet 1

Mewarnai dua kolom pertama.

```html
<table>
  <colgroup>
    <col span="2" style="background-color: #D6EEEE">
  </colgroup>
  <tr><th>Judul</th><th>Penulis</th><th>Tahun</th><th>Rak</th></tr>
</table>
```

Output:

```text
Judul, Penulis -> background-color: rgb(214, 238, 238);
```

### code snippet 2

Memberi warna berbeda pada kelompok kolom.

```html
<table>
  <colgroup>
    <col span="2" style="background-color: lightyellow">
    <col span="2" style="background-color: pink">
  </colgroup>
  <tr><th>Judul</th><th>Penulis</th><th>Tahun</th><th>Rak</th></tr>
</table>
```

Output:

```text
Judul, Penulis -> background-color: lightyellow;
Tahun, Rak -> background-color: pink;
```

### code snippet 3

Mewarnai dua kolom terakhir dengan `<col>` kosong di depannya.

```html
<table>
  <colgroup>
    <col span="2">
    <col span="2" style="background-color: pink">
  </colgroup>
  <tr><th>Judul</th><th>Penulis</th><th>Tahun</th><th>Rak</th></tr>
</table>
```

Output:

```text
Judul, Penulis -> tanpa gaya
Tahun, Rak -> background-color: pink;
```

### code snippet 4

Menyembunyikan kolom terakhir.

```html
<table>
  <colgroup>
    <col span="3">
    <col style="visibility: collapse">
  </colgroup>
  <tr><th>Judul</th><th>Penulis</th><th>Tahun</th><th>Rak</th></tr>
</table>
```

Output:

```text
Judul, Penulis, Tahun -> tanpa gaya
Rak -> visibility: collapse;
```

### code snippet 5

Mengatur lebar kolom, dengan `<colgroup>` diletakkan setelah `<caption>`.

```html
<table>
  <caption>Katalog</caption>
  <colgroup>
    <col style="width: 50%">
  </colgroup>
  <tr><th>Judul</th><th>Penulis</th><th>Tahun</th><th>Rak</th></tr>
</table>
```

Output:

```text
Judul -> width: 50%;
```

## Security and Privacy

- Kolom yang disembunyikan tetap ada di kode HTML, jadi jangan dipakai untuk menutupi data rahasia.
- Saring data sensitif di server sebelum dikirim ke browser.
- Lakukan *escape* pada data dari pengguna sebelum dimasukkan ke tabel.

## Technical Summary

- `<colgroup>` harus berada di dalam `<table>`.
- Posisinya setelah `<caption>` (jika ada) dan sebelum `<thead>`, `<tr>`, atau elemen tabel lainnya.
- Urutan `<col>` mengikuti urutan kolom dari kiri (pada tabel berarah kiri ke kanan).
- `<col>` tanpa gaya berguna untuk melewati kolom.

## Specifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | HTML dan CSS |
| Standar | HTML Living Standard (WHATWG) |
| Elemen utama | `<table>`, `<colgroup>`, `<col>` |
| Ekstensi file | `.html` |

## Compatibility

| Teknologi | Keterangan |
|---|---|
| Browser modern | Mendukung `<colgroup>` dan `<col>` |
| `visibility: collapse` | Hasilnya bisa sedikit berbeda antarbrowser, sehingga perlu diuji |
| CSS `:nth-child()` | Alternatif untuk memberi gaya pada kolom lewat sel |
| Klien email | Dukungan gaya pada `<col>` bisa terbatas |

## Reference

- W3Schools. (n.d.). *HTML table colgroup*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_table_colgroup.asp
