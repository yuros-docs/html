---
date: 2026-12-29T19:42:00+07:00
title: "HTML Table Borders"
group: "HTML"
sorts: 96
terms: "programing"
owner: "Annisa Salsabila"
description: "How to create table borders and styles in HTML"
---  

## Technical Summary
### Tambahkan Batas Tabel 
Tabel HTML dapat memiliki garis batas dengan berbagai gaya dan bentuk. Untuk menambahkan batas tabel, gunakan `border` properti CSS pada elemen table, th, dan : td.  
Contoh:  
<style>
table, th, td {
    border: 1px solid black;
}
</style>

### Garis Batas Tabel yang Disatukan
Untuk menghindari munculnya garis batas, atur `border-collapse` properti CSS menjadi `collapse`.  
Contoh:  
<style>
    table, th, td {
        border: 1px solid black;
        border-collapse: collapse;
    }
</style>

### Gaya Batas Tabel
Pengguna dapat mengatur warna latar belakang setiap sel, dan memberik warna putih pada batasnya.  
Contoh:  
<style>
    table, th, td {
        border: 1px solid white;
        border-collapse: collapse;
    }
    th, td {
        background-color: #96D4D4
    }
</style>

### Batas Tabel Berbentuk Bulat
Dengan `border-radius` properti, batas tabel akan memiliki sudut yang membulat.  
Contoh:  
<style>
    table, th, td {
        border: 1px solid black;
        border-radius: 10px;
    }
</style>
Untuk melewati garis tepi di sekeliling tabel dengan menghapus `table` dari pemilih CSS.  
Contoh:  
<style>
    th, td {
        border: 1px solid black;
        border-radius: 10px;
    }
</style>

### Garus Batas Tabel Putus-Putus
Properti `border-style` digunakan untuk mengatur bentuk atau jenis garis pada batas tabel.

Berikut beberapa nilai yang dapat digunakan pada properti border-style:
* `dotted` untuk garis titik-titik.
* `dashed` untuk garis putus-putus.
* `solid` untuk garis lurus tanpa putus.
* `double` untuk garis ganda.
* `groove` Garis dengan efek cekungan.
* `ridge` garis dengan efek tonjolan.
* `inset` garis dengan efek bagian dalam.
* `outset` garis dengan efek bagian luar.
* `none` tidak menampilkan garis batas.
* `hidden` untuk menyembunyikan garis batas.  
Contoh:
<style>
    th, td {
        border-style: dotted;
    }
</style>

### Warna Batas
Pengaturan warna batas dengan menggunakan properti `border-color`.  
Contoh:  
<style>
    th, td {
        border-color: #96D4D4;
    }
</style>

## Example
### Contoh garis batas tabel yang disatukan
<style>
table, th, td {
  border: 2px dashed blue;
  border-collapse: collapse;
}
</style>

### Contoh gaya batas tabel
<style>
table, th, td {
  border: 1px solid white;
  border-collapse: collapse;
}
th, td {
  background-color: #ff90f6;
}
</style>

### Contoh batas tabel berbentuk bulat
<style>
    th, td {
        border: 1px solid purple;
        border-radius: 10px;
    }
</style>

### Contoh garis tabel dengan efek bagian luar
<style>
table, th, td {
  border: 2px maroon;
  border-style: outset;
}
</style>

### Contoh warna batas tabel
<style>
 th, td {
    border-style:solid;
    border-color: #96D4D4;
    background-color: #590c54
}
</style>

## Referensi
* W3Schools. (n.d.). HTML table borders. https://www.w3schools.com/html/html_table_borders.asp
