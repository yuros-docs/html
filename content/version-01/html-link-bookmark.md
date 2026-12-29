---
date: 2026-12-29T19:45:00+07:00
title: "HTML Link Bookmarks"
group: "HTML"
sorts: 63
terms: "markup"
owner: "Annisa Salsabila"
description: "Steps for creating an HTML Bookmark, including examples"
---  
## General
HTML Bookmarks merupakan fitur yang digunakan untuk membuat tautan menuju bagian tertentu dalam sebuah halaman web. Fitur ini sangat berguna pada halaman yang memiliki banyak konten atau berukuran panjang karena memungkinkan pengguna berpindah langsung ke bagian yang ingin dibaca tanpa harus menggulir halaman secara manual.

## Attribute
1. `id`
Digunakan untuk memberikan identitas atau penanda pada elemen HTML yang akan dijadikan tujuan bookmark. Nilai id harus sesuai dengan nama yang digunakan pada tautan.
2. `href`
Digunakan untuk membuat tautan menuju bookmark. Atribut ini menggunakan tanda # yang diikuti dengan nilai id dari elemen tujuan.

## Example 
### Code Snippet 1
```html
<!DOCTYPE html>
<html>
<body>

<h2>Daftar Isi</h2>
<a href="#pengertian">Pengertian</a>
<br>
<a href="#manfaat">Manfaat</a>

</body>
</html>
```
### Code Snippet 2
```html
<!DOCTYPE html>
<html>
<body>

<h2>Profil Sekolah</h2>
<a href="#biodata">Lihat Biodata</a>
<br>
<a href="#kurikulum">Lihat Kurikulum</a>

</body>
</html>
```
### Code Snippet 3
```html
<!DOCTYPE html>
<html>
<body>

<h2>Resep Nasi Goreng</h2>
<a href="#bahan">Lihat Bahan</a>
<br>
<a href="#cara">Lihat Cara Membuat</a>

</body>
</html>
```
### Code Snippet 4
```html
<!DOCTYPE html>
<html>
<body>

<h2>Jadwal Kegiatan</h2>
<a href="#senin">Senin</a>
<br>
<a href="#kamis">Kamis</a>

</body>
</html>
```
### Code Snippet 5 
```html
<!DOCTYPE html>
<html>
<body>

<h2>Alat Musik</h2>
<a href="#petik">Alat musik petik</a>
<br>
<a href="#tiup">Alat musik tiup</a>

</body>
</html>
```

## Security and Privacy
HTML Bookmarks menggunakan atribut `id` dan `href` untuk menghubungkan bagian-bagian dalam halaman web. Materi ini tidak menjelaskan secara khusus mengenai risiko keamanan maupun perlindungan privasi dalam penggunaan HTML Bookmarks.

## Technical Summary
### Membuat Bookmarks dalam HTML
Bookmarks sangat berguna jika halaman web sangat panjang. Tautan HTML dapat digunakan untuk membuat bookmark, sehingga pengguna dapat langsung berpindah ke bagian tertentu dari halaman web.  
Berikut langkah-langkah membuat bookmark:  
1. Gunakan atribut `id` untuk membuat bookmark.  
html
<h2 id="C4">Chapter4</h2>

2. Kemudian Tambahkan tautan ke bookmark ("Lompat ke Bab 4"), dari halaman web yang sama.  
```html
<a href="#C4">Jump to Chapter 4</a>  
```
Pengguna juga dapat menambahkan tautan ke bookmark di halaman lain.  
```html
<a href="html_demo.html#C4">Jump to Chapter 4</a>
```

### Ringkasan
* Gunakan atribut `id` (id="value") untuk mendefinisikan bookmark di halaman.
* Gunakan atribut `href` (href="#"value") untuk menautkan ke bookmark.

### Tag Tautan HTML
Tag = `<a>`  
Description = Defines a hyperlink

## Spesifications
| Komponen| Keterangan |
| --- | --- |
| Tag HTML | <a> |
| Nama atribut pertama | id |
| Nama atribut kedua | href |
| Fungsi id | Menentukan identitas elemen tujuan bookmark. |
| Fungsi href | Membuat tautan menuju elemen yang ditentukan. |
| Penanda bookmark | # diikuti nilai id. |

## Compatibility
| Fitur | Kompatibilitas |
|---|---|
| HTML Bookmarks | Didukung oleh browser modern yang mendukung HTML. |
| Atribut `id` | Dapat digunakan pada elemen HTML untuk memberikan identitas unik. |
| Atribut `href` | Didukung untuk membuat tautan menuju bagian tertentu dalam halaman web. |
| Tautan bookmark dalam halaman yang sama | Dapat digunakan selama nilai `id` pada elemen tujuan sesuai dengan nilai pada `href`. |
| Tautan bookmark antarhalaman | Dapat digunakan dengan mencantumkan alamat halaman dan nilai `id` tujuan. |
| Browser desktop dan mobile | Dapat digunakan pada browser modern di perangkat desktop maupun mobile. |

## Reference
* W3Schools. (n.d.). HTML links: Bookmarks. https://www.w3schools.com/html/html_links_bookmarks.asp
