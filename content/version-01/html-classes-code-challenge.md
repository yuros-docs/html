---
date: 2026-12-29T00:16:00+07:00
title: "HTML Classes Code Challenge"
group: "HTML"
sorts: 11
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Code challenge practice and explanation for using the HTML class attribute to group elements and apply CSS styles."
---

## General

Pada tantangan kode (*code challenge*) ini, pengguna diminta untuk mempraktikkan penggunaan atribut `class` pada elemen HTML. *Soal* umumnya mencakup cara memberikan nama *class* yang sama pada beberapa elemen HTML, menerapkan gaya CSS menggunakan selektor titik (`.nama-class`), serta menggunakan lebih dari satu nama *class* pada satu elemen HTML dengan pemisah spasi.

Latihan ini membantu pengguna memahami bagaimana atribut `class` digunakan untuk mengelompokkan elemen agar penataan gaya CSS menjadi lebih rapi, konsisten, dan mudah dikelola.

## Attribute

* **Atribut `class`**: Digunakan untuk menentukan satu atau lebih nama kelas pada elemen HTML.
* **Selektor CSS (`.`)**: Penulisan gaya CSS untuk *class* selalu diawali dengan tanda titik diikuti nama kelasnya.
* **Multi-class**: Satu elemen dapat memiliki beberapa *class* sekaligus dengan memisahkannya menggunakan spasi (contoh: `class="card highlight"`).
* **Case-sensitive**: Nama *class* bersifat peka huruf besar dan kecil.

## Example

### code snipet 1

Menerapkan atribut `class="notice"` pada elemen paragraf dan memberikan warna teks serta ketebalan melalui CSS.

```html
<!DOCTYPE html>
<html>
<head>
<style>
.notice {
  color: darkred;
  font-weight: bold;
}
</style>
</head>
<body>

<p class="notice">Batas pengumpulan tugas adalah hari Jumat.</p>

</body>
</html>
```

**Output:**
Teks paragraf tampil berwarna merah tua dan bercetak tebal.

### code snipet 2

Menggunakan satu *class* yang sama pada beberapa elemen `<div>` untuk membuat kotak kartu informasi yang seragam.

```html
<!DOCTYPE html>
<html>
<head>
<style>
.card {
  background-color: #f0f4f8;
  padding: 12px;
  margin-bottom: 8px;
}
</style>
</head>
<body>

<div class="card">Modul 1: HTML Dasar</div>
<div class="card">Modul 2: CSS Styling</div>

</body>
</html>
```

**Output:**
Dua kotak teks dengan latar belakang abu-abu muda dan jarak *padding* yang sama.

### code snipet 3

Menggabungkan dua *class* (`btn` dan `primary`) pada satu elemen tombol.

```html
<!DOCTYPE html>
<html>
<head>
<style>
.btn {
  padding: 8px 16px;
  border: none;
}
.primary {
  background-color: blue;
  color: white;
}
</style>
</head>
<body>

<button class="btn primary">Simpan Data</button>

</body>
</html>
```

**Output:**
Tombol `Simpan Data` tampil dengan warna latar biru, teks putih, tanpa garis tepi.

### code snipet 4

Menggunakan atribut `class` pada elemen `<span>` untuk menyoroti kata tertentu di dalam kalimat.

```html
<!DOCTYPE html>
<html>
<head>
<style>
.highlight {
  background-color: yellow;
}
</style>
</head>
<body>

<p>Status pembayaran: <span class="highlight">Lunas</span>.</p>

</body>
</html>
```

**Output:**
Kata `Lunas` memiliki latar belakang berwarna kuning di dalam kalimat.

### code snipet 5

Menerapkan satu *class* yang sama pada elemen HTML yang berbeda jenis (`<h2>` dan `<p>`).

```html
<!DOCTYPE html>
<html>
<head>
<style>
.center-text {
  text-align: center;
  color: teal;
}
</style>
</head>
<body>

<h2 class="center-text">Selamat Datang</h2>
<p class="center-text">Silakan pilih menu yang tersedia.</p>

</body>
</html>
```

**Output:**
Judul dan paragraf tampil rata tengah dengan warna teks hijau kebiruan (*teal*).

## Security and Privacy

Tidak ada dampak langsung terhadap keamanan dan privasi pada penggunaan atribut `class` HTML.

## Reference

* W3Schools. (n.d.). *HTML Classes Code Challenge*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/html/html_challenges_classes.asp
