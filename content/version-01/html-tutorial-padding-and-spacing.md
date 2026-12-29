---
date: 2026-12-27T09:00:00+07:00
title: "HTML Table Padding and Spacing"
group: "HTML"
sorts: 95
terms: "markup"
owner: Pasha Haikal Rabbaani
description: "Adjusting table cell padding and border-spacing with CSS."
---

## General

Tabel HTML dapat mengatur ruang di dalam sel (**padding**) serta jarak antar sel (**spacing**).


### Cell Padding (Ruang di Dalam Sel)

*Cell padding* adalah ruang antara tepi sel dan isi di dalam sel tersebut. 

Secara *default*, nilai *padding* pada sel tabel adalah `0`.

Untuk menambahkan *padding* pada sel tabel, gunakan properti CSS `padding` pada elemen `th` dan `td`:

**Contoh**
```css
th, td {
  padding: 15px;
}
```

Untuk menambahkan *padding* hanya pada sisi tertentu, gunakan properti berikut:
- `padding-top` (atas)
- `padding-bottom` (bawah)
- `padding-left` (kiri)
- `padding-right` (kanan)

**Contoh**
```css
th, td {
  padding-top: 10px;
  padding-bottom: 20px;
  padding-left: 30px;
  padding-right: 40px;
}
```


### Cell Spacing (Jarak Antar Sel)

*Cell spacing* adalah jarak antar setiap sel di dalam tabel. 

Secara *default*, jaraknya adalah `2px`.

Untuk mengubah jarak antar sel, gunakan properti CSS `border-spacing` pada elemen `table`:

**Contoh**
```css
table {
  border-spacing: 30px;
}
```

> **Catatan:** Properti `border-spacing` hanya berlaku jika `border-collapse` bernilai `separate` (nilai *default*), bukan `collapse`.

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | HTML, CSS |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | HTML Table Headers |
| Materi lanjutan | HTML Table Colspan & Rowspan |
| Tags | -- |

## Example

### Code Snippet 1: Padding Seragam pada Sel Tabel
```html
<style>
  table, th, td {
    border: 1px solid black;
  }
  th, td {
    padding: 15px;
  }
</style>

<table>
  <tr>
    <th>Judul</th>
    <th>Penulis</th>
  </tr>
  <tr>
    <td>Naruto Shippuden</td>
    <td>Masashi Kishimoto</td>
  </tr>
</table>
```
**Output:**
```text
(Tabel tampil dengan garis batas hitam dan ruang kosong 15px di sekeliling teks di dalam setiap sel)
```

### Code Snippet 2: Padding Berbeda di Setiap Sisi
```html
<style>
  table, th, td {
    border: 1px solid black;
  }
  th, td {
    padding-top: 10px;
    padding-bottom: 20px;
    padding-left: 30px;
    padding-right: 40px;
  }
</style>

<table>
  <tr>
    <td>Contoh dengan padding asimetris</td>
  </tr>
</table>
```
**Output:**
```text
(Teks berada di dalam sel dengan jarak atas 10px, bawah 20px, kiri 30px, dan kanan 40px)
```

### Code Snippet 3: Menambahkan Jarak Antar Sel (`border-spacing`)
```html
<style>
  table, th, td {
    border: 1px solid black;
  }
  table {
    border-spacing: 20px;
  }
</style>

<table>
  <tr>
    <td>A</td>
    <td>B</td>
  </tr>
  <tr>
    <td>C</td>
    <td>D</td>
  </tr>
</table>
```
**Output:**
```text
(Setiap sel A, B, C, dan D memiliki jarak pisah 20px satu sama lain secara horizontal dan vertikal)
```

### Code Snippet 4: Jarak Horizontal dan Vertikal Berbeda pada `border-spacing`
```html
<style>
  table, th, td {
    border: 1px solid black;
  }
  table {
    border-spacing: 10px 25px; /* horizontal 10px, vertikal 25px */
  }
</style>

<table>
  <tr>
    <td>Kolom 1</td>
    <td>Kolom 2</td>
  </tr>
  <tr>
    <td>Baris 2</td>
    <td>Baris 2</td>
  </tr>
</table>
```
**Output:**
```text
(Sel memiliki jarak horizontal 10px antar kolom dan jarak vertikal 25px antar baris)
```

### Code Snippet 5: Kombinasi `padding` dan `border-spacing`
```html
<style>
  table, th, td {
    border: 1px solid #333;
  }
  table {
    border-spacing: 12px;
  }
  th, td {
    padding: 8px 16px;
  }
</style>

<table>
  <tr>
    <th>Nomor Panggil</th>
    <th>Judul</th>
  </tr>
  <tr>
    <td>005.133 SAR m</td>
    <td>Master HTML, PHP, dan MySQL untuk pemula</td>
  </tr>
</table>
```
**Output:**
```text
(Setiap sel terpisah sejauh 12px, sementara teks di dalam sel memiliki ruang 8px atas-bawah dan 16px kiri-kanan)
```
## Security and Privacy

Tidak ditemukan pada page HTML Tutorial Padding & Spacing

## Technical Summary

Tidak ditemukan pada page HTML Tutorial Padding & Spacing

## Spesifications

Tidak ditemukan pada page HTML Tutorial Padding & Spacing

## Compability

Versi minimum browser untuk elemen HTML yang dipakai:

| Elemen | Chrome | Edge | Firefox | Safari | Opera |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<table>` | 4 | 6 | 2 | 3.1 | 10 |
| `<tr>` | 4 | 6 | 2 | 3.1 | 10 |
| `<th>` | 4 | 6 | 2 | 3.1 | 10 |
| `<td>` | 4 | 6 | 2 | 3.1 | 10 |
| `<style>` | 4 | 6 | 2 | 3.1 | 10 |

Dukungan browser untuk properti CSS `padding` dan `border-spacing`: --

## Reference

- W3Schools. (n.d.). *HTML reference - browser support*. Retrieved December 27, 2026, from https://www.w3schools.com/tags/ref_html_browsersupport.asp
- W3Schools. (n.d.). *HTML table padding and spacing*. Retrieved December 27, 2026, from https://www.w3schools.com/html/html_table_padding_spacing.asp
