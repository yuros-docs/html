---
date: 2026-12-29T19:45:00+07:00
title: "HTML Link Bookmarks"
group: "HTML"
sorts: 63
terms: "programing"
owner: "Annisa Salsabila"
description: "Steps for creating an HTML Bookmark, including examples"
---  

## Technical Summary
### Membuat Bookmarks dalam HTML
Bookmarks sangat berguna jika halaman web sangat panjang. Tautan HTML dapat digunakan untuk membuat bookmark, sehingga pengguna dapat langsung berpindah ke bagian tertentu dari halaman web.  
Berikut langkah-langkah membuat bookmark:  
1. Gunakan atribut `id` untuk membuat bookmark.  
html
<h2 id="C4">Chapter4</h2>

2. Kemudian Tambahkan tautan ke bookmark ("Lompat ke Bab 4"), dari halaman web yang sama.  
<a href="#C4">Jump to Chapter 4</a>  
Pengguna juga dapat menambahkan tautan ke bookmark di halaman lain.  
<a href="html_demo.html#C4">Jump to Chapter 4</a>

### Ringkasan
* Gunakan atribut `id` (id="value") untuk mendefinisikan bookmark di halaman.
* Gunakan atribut `href` (href="#"value") untuk menautkan ke bookmark.

### Tag Tautan HTML
Tag = `<a>`  
Description = Defines a hyperlink

## Example 
### Contoh 1
<!DOCTYPE html>
<html>
<body>

<h2>Daftar Isi</h2>
<a href="#pengertian">Pengertian</a>
<br>
<a href="#manfaat">Manfaat</a>

</body>
</html>

### Contoh 2
<!DOCTYPE html>
<html>
<body>

<h2>Profil Sekolah</h2>
<a href="#biodata">Lihat Biodata</a>
<br>
<a href="#kurikulum">Lihat Kurikulum</a>

</body>
</html>

### Contoh 3
<!DOCTYPE html>
<html>
<body>

<h2>Resep Nasi Goreng</h2>
<a href="#bahan">Lihat Bahan</a>
<br>
<a href="#cara">Lihat Cara Membuat</a>

</body>
</html>

### COntoh 4
<!DOCTYPE html>
<html>
<body>

<h2>Jadwal Kegiatan</h2>
<a href="#senin">Senin</a>
<br>
<a href="#kamis">Kamis</a>

</body>
</html>

### Contoh 5 
<!DOCTYPE html>
<html>
<body>

<h2>Alat Musik</h2>
<a href="#petik">Alat musik petik</a>
<br>
<a href="#tiup">Alat musik tiup</a>

</body>
</html>

## Referensi
* W3Schools. (n.d.). HTML links: Bookmarks. https://www.w3schools.com/html/html_links_bookmarks.asp
