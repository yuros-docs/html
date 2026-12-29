---
date: 2026-12-28T09:10:00+07:00
title: "HTML Table Sizes"
group: "HTML Tables"
sorts: 99
terms: "Markup"
owner: Safarah Nadia Shifa
description: "Techniques for controlling HTML table dimensions, column widths, and row heights using modern CSS properties."
---

## General
Secara bawaan, tabel HTML akan menyesuaikan ukuran lebar dan tingginya mengikuti panjang teks di dalam sel. Namun, untuk tampilan yang lebih rapi dan mudah dibaca, kita sering perlu mengatur ukuran tabel secara manual menggunakan properti CSS `width` dan `height`.

Penulisan ukuran dapat menggunakan satuan persentase (`%`) agar tabel fleksibel mengikuti layar, atau satuan tetap seperti piksel (`px`).

## Attribute
- **`style="width:100%"` pada `<table>`**: Membuat tabel membentang penuh mengikuti lebar kontainer induknya.
- **`style="width:70%"` pada `<th>` atau `<td>`**: Mengatur proporsi lebar satu kolom tertentu.
- **`style="height:80px"` pada `<tr>`**: Menentukan tinggi minimum sebuah baris tabel.
- **`overflow-x: auto`**: Praktik terbaik pada pembungkus tabel agar tabel tetap bisa digeser pada layar ponsel.

## Example

### Code Snippet 1
Tabel dengan lebar penuh 100%.
```html
<table style="width:100%; border-collapse: collapse;">
  <tr>
    <th>Nama</th>
    <th>Kota</th>
  </tr>
  <tr>
    <td>Dina</td>
    <td>Jakarta</td>
  </tr>
</table>
```

### Code Snippet 2
Mengatur lebar kolom pertama sebesar 70%.
```html
<table style="width:100%">
  <tr>
    <th style="width:70%">Judul Buku</th>
    <th>Tahun</th>
  </tr>
  <tr>
    <td>Pemrograman Web Dasar</td>
    <td>2026</td>
  </tr>
</table>
```

### Code Snippet 3
Mengatur tinggi baris tertentu dengan CSS pada elemen `<tr>`.
```html
<table style="width:100%">
  <tr style="height:60px">
    <th>Produk</th>
    <th>Harga</th>
  </tr>
  <tr>
    <td>Buku Tulis</td>
    <td>Rp10.000</td>
  </tr>
</table>
```

### Code Snippet 4
Menggunakan `<colgroup>` untuk mengatur lebar beberapa kolom sekaligus.
```html
<table style="width:100%">
  <colgroup>
    <col style="width:20%">
    <col style="width:50%">
    <col style="width:30%">
  </colgroup>
  <tr><th>No</th><th>Deskripsi</th><th>Status</th></tr>
  <tr><td>1</td><td>Selesai diperiksa</td><td>OK</td></tr>
</table>
```

### Code Snippet 5
Membungkus tabel agar responsif di layar kecil.
```html
<div style="overflow-x:auto;">
  <table style="width:100%; min-width:500px;">
    <tr><th>Kolom 1</th><th>Kolom 2</th><th>Kolom 3</th></tr>
    <tr><td>Data A</td><td>Data B</td><td>Data C</td></tr>
  </table>
</div>
```

## Security and Privacy
Pengaturan ukuran tabel dengan CSS tidak memicu risiko keamanan langsung, namun hindari menyisipkan nilai lebar/tinggi yang berasal dari input pengguna tanpa sanitasi ke dalam atribut `style` untuk mencegah *CSS injection*.

## Technical Summary
Pada HTML5, atribut lama seperti `width="100%"` langsung pada tag `<table>` sudah usang (*deprecated*). Gunakan properti CSS `width`, `height`, serta `table-layout: fixed` apabila ingin browser membagi lebar kolom secara ketat tanpa mempedulikan teks yang sangat panjang.

## Specifications
- **Standar**: HTML5 + CSS3
- **Satuan yang umum dipakai**: `%`, `px`, `rem`, `vw`
- **Properti pendukung**: `table-layout`, `min-width`, `max-width`

## Compatibility

| Browser | Status Dukungan | Keterangan |
| --- | --- | --- |
| Chrome | Didukung penuh | Mendukung CSS width/height & colgroup |
| Firefox | Didukung penuh | Didukung penuh |
| Edge | Didukung penuh | Didukung penuh |
| Safari | Didukung penuh | Didukung penuh |

## Reference
- MDN Web Docs. (n.d.). *<table>: The table element*. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/HTML/Element/table
- W3Schools. (n.d.). *HTML table sizes*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_table_sizes.asp
