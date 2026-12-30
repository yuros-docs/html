---
date: 2026-12-28T09:00:00+07:00
title: "HTML id Attribute"
group: "HTML id Attribute"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Penjelasan atribut id di HTML beserta contohnya."
---

## General

Atribut `id` memberi identitas unik pada elemen, dan nilainya tidak boleh sama dalam satu dokumen. CSS memakainya dengan tanda `#`, dan JavaScript memakai `getElementById()`.

Nama id membedakan huruf besar dan kecil, minimal satu karakter, dan tidak boleh mengandung spasi. Materi W3Schools juga menyarankan tidak diawali angka. Satu class bisa dipakai banyak elemen, sedangkan id hanya untuk satu elemen. id juga bisa dipakai sebagai bookmark, misalnya `halaman.html#namaId`.

## Attribute

| Bagian | Keterangan |
| --- | --- |
| `id` | identitas unik elemen |
| `#namaId` | selector CSS atau tujuan link |
| `getElementById()` | mengambil elemen lewat id |

## Example

###  code 1

Halaman Jadwal

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    #judul {
      background-color: lightyellow;
      padding: 10px;
    }
  </style>
</head>
<body>

  <h1 id="judul">Jadwal Kuliah</h1>
  <a href="#jumat">Lihat jadwal Jumat</a>

  <h2>Senin</h2>
  <p>Algoritma, 08.00</p>

  <h2 id="jumat">Jumat</h2>
  <p>Bahasa Inggris, 09.00</p>

</body>
</html>
```

Output:

```
Jadwal Kuliah
Lihat jadwal Jumat
Senin
Algoritma, 08.00
Jumat
Bahasa Inggris, 09.00
```

###  code 2

Mewarnai Satu Judul

```html
<!DOCTYPE html>
<html>
<head>
<style>
  #utama { color: green; }
</style>
</head>
<body>

<h1 id="utama">Perpustakaan</h1>

</body>
</html>
```

Output:

```
Perpustakaan (teks hijau)
```

###  code 3

Lompat ke Kontak

```html
<!DOCTYPE html>
<html>
<body>

<a href="#kontak">Ke bagian kontak</a>
<p>Isi halaman...</p>
<h2 id="kontak">Kontak</h2>

</body>
</html>
```

Output:

```
Ke bagian kontak (link)
Isi halaman...
Kontak
```

###  code 4

Mengubah Teks

```html
<!DOCTYPE html>
<html>
<body>

<p id="status">Belum dicek</p>
<script>
  document.getElementById("status").textContent = "Sudah dicek";
</script>

</body>
</html>
```

Output:

```
Sudah dicek
```

###  code 5

id dan class

```html
<!DOCTYPE html>
<html>
<head>
<style>
  .info { color: blue; }
  #penting { font-weight: bold; }
</style>
</head>
<body>

<p class="info" id="penting">Ujian besok</p>
<p class="info">Bawa pensil</p>

</body>
</html>
```

Output:

```
Ujian besok (biru, tebal)
Bawa pensil (biru)
```

## Security and Privacy

- Jangan memakai data pribadi sebagai nilai id karena terlihat di kode halaman.

## Technical Summary

Id yang ganda membuat CSS, link, dan JavaScript bisa berperilaku tidak sesuai harapan.

## Spesifications

Atribut `id` adalah global attribute dalam HTML Living Standard.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Browser modern | didukung |
| CSS dan JavaScript | bisa memakai id sebagai selector |

## Reference

- Mozilla. (n.d.). id. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/id
- W3Schools. (n.d.). HTML id attribute. https://www.w3schools.com/html/html_id.asp
