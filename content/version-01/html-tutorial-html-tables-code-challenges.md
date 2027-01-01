---
date: 2026-12-29T02:55:00+07:00
title: "HTML Tables Code Challenge"
group: "HTML"
sorts: 92
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Coding challenge for building an HTML table structure with tr, th, and td elements."
---

## General
Tantangan ini melatih pembuatan struktur tabel dasar di HTML menggunakan baris (`<tr>`), sel header (`<th>`), dan sel data (`<td>`).

Langkah yang diminta:
1. Tambahkan baris pertama (`<tr>`) dengan dua sel `<th>`: **Name** dan **Country**.
2. Tambahkan baris kedua dengan dua sel `<td>`: **Maria Anders** dan **Germany**.
3. Tambahkan baris ketiga dengan dua sel `<td>`: **Francisco Chang** dan **Mexico**.

## Attributes
| Tag | Fungsi |
|---|---|
| `<table>` | Pembungkus utama tabel |
| `<tr>` | Mendefinisikan baris tabel |
| `<th>` | Sel judul (header) tabel |
| `<td>` | Sel data biasa |

## Example
**1. Baris header**
```html
<tr>
  <th>Name</th>
  <th>Country</th>
</tr>
```
**2. Baris data pertama**
```html
<tr>
  <td>Maria Anders</td>
  <td>Germany</td>
</tr>
```
**3. Baris data kedua**
```html
<tr>
  <td>Francisco Chang</td>
  <td>Mexico</td>
</tr>
```
**4. Styling border sederhana**
```html
<style>
  table, th, td {
    border: 1px solid black;
  }
</style>
```
**5. Struktur tabel lengkap**
```html
<table>
  <tr>
    <th>Name</th>
    <th>Country</th>
  </tr>
  <tr>
    <td>Maria Anders</td>
    <td>Germany</td>
  </tr>
  <tr>
    <td>Francisco Chang</td>
    <td>Mexico</td>
  </tr>
</table>
```

## Security dan Privacy
Tidak ada dampak keamanan langsung pada tabel HTML statis.

## Technical Summary
Penyusunan tabel data dua kolom dengan elemen semantik `table`, `tr`, `th`, dan `td`.

## Specification
Standar HTML5.

## Compatibility
Didukung semua browser modern maupun lama.

## Referensi
W3Schools, *HTML Tables Code Challenge*: https://www.w3schools.com/html/html_challenges_tables.asp