---
date: 2026-12-27T09:00:00+07:00
title: "HTML Table Styling"
group: "HTML"
sorts: 100
terms: "markup language"
owner: Ghina Tsawab
description: "A guide to styling HTML tables with CSS, covering zebra stripes, column stripes, combined stripes, row dividers, and hover effects."
---

## General

Tampilan tabel bisa dibuat lebih menarik dan mudah dibaca dengan CSS:

1. **Belang baris (*zebra stripes*):** `tr:nth-child(even)` mewarnai baris genap. Ganti `even` dengan `odd` untuk baris ganjil.
2. **Belang kolom:** `td:nth-child(even), th:nth-child(even)` mewarnai kolom genap, termasuk judul kolomnya.
3. **Gabungan belang baris dan kolom:** memakai warna transparan `rgba()` sehingga pertemuannya tampak lebih gelap.
4. **Garis pemisah:** `border-bottom` memberi garis di bawah tiap baris.
5. **Efek hover:** `tr:hover` menyorot baris yang dilewati kursor.

### Cara Mencoba

Simpan kode ini sebagai `tabel.html`, ganti bagian `/* tempel CSS di sini */` dengan salah satu CSS pada bagian Example, lalu buka di browser.

```html
<!DOCTYPE html>
<html>
<head>
<style>
table { border-collapse: collapse; width: 100%; }
th, td { border: 1px solid #ccc; padding: 8px; text-align: left; }
/* tempel CSS di sini */
</style>
</head>
<body>
<table>
<tr><th>Buah</th><th>Warna</th><th>Harga</th></tr>
<tr><td>Apel</td><td>Merah</td><td>5000</td></tr>
<tr><td>Pisang</td><td>Kuning</td><td>3000</td></tr>
<tr><td>Anggur</td><td>Ungu</td><td>9000</td></tr>
<tr><td>Melon</td><td>Hijau</td><td>12000</td></tr>
</table>
</body>
</html>
```

## Attribute

| Selektor atau properti | Fungsi dalam dokumen |
|---|---|
| `tr:nth-child(even)` / `(odd)` | Mewarnai baris genap atau ganjil |
| `td:nth-child(even), th:nth-child(even)` | Mewarnai kolom genap, termasuk judul kolom |
| `rgba()` | Warna transparan untuk gabungan belang |
| `border-bottom` | Garis di bawah tiap baris |
| `tr:hover` | Menyorot baris yang dilewati kursor |

## Example

### code snipet 1: Belang baris

**1. Biru muda**

```css
tr:nth-child(even) { background-color: #d6eeee; }
```

**2. Kuning lembut**

```css
tr:nth-child(even) { background-color: #fff9c4; }
```

**3. Baris ganjil**

```css
tr:nth-child(odd) { background-color: #ffe0e0; }
```

**4. Tiap baris ketiga**

```css
tr:nth-child(3n) { background-color: #dcedc8; }
```

**5. Dua warna**

```css
tr:nth-child(even) { background-color: #e3f2fd; }
tr:nth-child(odd) { background-color: #fce4ec; }
```

### code snipet 2: Belang kolom

**1. Kolom genap**

```css
th:nth-child(even), td:nth-child(even) { background-color: #d6eeee; }
```

**2. Kolom ganjil**

```css
th:nth-child(odd), td:nth-child(odd) { background-color: #fff9c4; }
```

**3. Kolom pertama**

```css
th:nth-child(1), td:nth-child(1) { background-color: #ffe0b2; }
```

**4. Kolom terakhir**

```css
th:last-child, td:last-child { background-color: #c8e6c9; }
```

**5. Hanya sel data**

```css
td:nth-child(2) { background-color: #e1bee7; }
```

### code snipet 3: Gabungan baris dan kolom

**1. Toska**

```css
tr:nth-child(even) { background-color: rgba(150, 212, 212, 0.3); }
th:nth-child(even), td:nth-child(even) { background-color: rgba(150, 212, 212, 0.3); }
```

**2. Merah muda**

```css
tr:nth-child(even) { background-color: rgba(255, 105, 180, 0.3); }
th:nth-child(even), td:nth-child(even) { background-color: rgba(255, 105, 180, 0.3); }
```

**3. Kuning**

```css
tr:nth-child(even) { background-color: rgba(255, 193, 7, 0.3); }
th:nth-child(even), td:nth-child(even) { background-color: rgba(255, 193, 7, 0.3); }
```

**4. Biru dan kuning**

```css
tr:nth-child(even) { background-color: rgba(33, 150, 243, 0.3); }
th:nth-child(even), td:nth-child(even) { background-color: rgba(255, 235, 59, 0.3); }
```

**5. Abu-abu**

```css
tr:nth-child(even) { background-color: rgba(120, 120, 120, 0.3); }
th:nth-child(even), td:nth-child(even) { background-color: rgba(120, 120, 120, 0.3); }
```

### code snipet 4: Garis pemisah

**1. Tipis abu-abu**

```css
th, td { border: none; }
tr { border-bottom: 1px solid #ddd; }
```

**2. Tebal hitam**

```css
th, td { border: none; }
tr { border-bottom: 3px solid black; }
```

**3. Putus-putus**

```css
th, td { border: none; }
tr { border-bottom: 2px dashed gray; }
```

**4. Titik-titik**

```css
th, td { border: none; }
tr { border-bottom: 2px dotted orange; }
```

**5. Garis ganda**

```css
th, td { border: none; }
tr { border-bottom: 4px double green; }
```

### code snipet 5: Efek hover

**1. Sorot biru muda**

```css
tr:hover { background-color: #d6eeee; }
```

**2. Sorot kuning**

```css
tr:hover { background-color: yellow; }
```

**3. Teks putih**

```css
tr:hover { background-color: #333; color: white; }
```

**4. Teks tebal**

```css
tr:hover { font-weight: bold; }
```

**5. Sorot satu sel**

```css
td:hover { background-color: #ffcc80; cursor: pointer; }
```

## Security and Privacy

Dokumen sumber tidak memuat informasi tentang keamanan dan privasi.

## Technical Summary

- CSS dipasang di dalam elemen `<style>`.
- Tabel dasar memakai `border-collapse: collapse` dan lebar `100%`.
- Sel `th` dan `td` memiliki garis tepi `1px solid #ccc`, `padding` 8px, dan teks rata kiri.
- Belang baris dan kolom memakai `nth-child`, gabungannya memakai `rgba()`, garis pemisah memakai `border-bottom`, dan sorotan memakai `:hover`.

## Spesifications

| Item | Keterangan |
|---|---|
| Teknologi | HTML dan CSS |
| File | `tabel.html` |
| Dijalankan di | Browser |

## Compability

Dokumen sumber tidak memuat data versi browser. Hubungan dengan teknologi lain yang disebutkan:

| Teknologi | Peran |
|---|---|
| HTML | Membentuk struktur tabel |
| CSS | Menghias tampilan tabel |
| Browser | Membuka dan menampilkan `tabel.html` |

## Reference

- *Menghias tabel HTML* [Dokumen teks]. (n.d.). HTML_Table_Styling.txt.0 
