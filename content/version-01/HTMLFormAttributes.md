---
date: 2026-12-28T09:00:00+07:00
title: "HTML Form Attributes"
group: "HTML"
sorts: "102"
terms: "markup"
owner: "Divania Choirunnisa"
description: "discusses various attributes of the <form> element for controlling form submission, submission methods, result destinations, and data validation."
---

## General
### Action Attribute
Menentukan tujuan pengiriman data formulir ketika submit ditekan.
```
<form action="/action_page.php">
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname" value="John"><br>
  <label for="lname">Last name:</label><br>
  <input type="text" id="lname" name="lname" value="Doe"><br><br>
  <input type="submit" value="Submit">
</form>
```
- Catatan: Jika tidak dicantumkan, data dikirim ke halaman saat ini. 

### Target Attribute
Menentukan tempat menampilkan respon setelah form dikirim.   
**Value:**
- `_blank`: Tab atau jendela baru.
- `_self`: Halaman saat ini (default).
- `_parent`: Frame induk.
- `_top`: Seluruh area jendela.
- `framename`: Iframe dengan nama tertentu.

```
<form action="/action_page.php" target="_blank">
```
### Method Attribute
Menentukan metode HTTP untuk mengirim data formulir. GET merupakan metode default. POST disarankan untuk data pribadi atau sensitif.
**Contoh GET**
```
<form action="/action_page.php" method="get">`
```
**Contoh POST**
```
<form action="/action_page.php" method="post">`
```
### Autocomplete Attribute
Mengatur apakah browser dapat mengisi formulir secara otomatis berdasarkan data sebelumnya.
```
<form action="/action_page.php" autocomplete="on">`
```
### Novalidate Attribute
Menonaktifkan validasi data formulir ketika dikirim.
```
<form action="/action_page.php" novalidate>`
```
## Attribute
- `accept-charset`: Menentukan karakter yang digunakan dalam mengirim data formulir.
- `action`: Menentukan alamat tujuan pengiriman data formulir.
- `autocomplete`: Mengatur fitur pengisian formulir secara otomatis.
- `enctype`: Menentukan format pengodean data saat dikirim menggunakan POST.
- `method`: Menentukan metode HTTP untuk mengirim data formulir.
- `name`: Memberikan nama pada formulir.
- `novalidate`: Menonaktifkan validasi data saat formulir dikirim.
- `rel`: Menentukan hubungan antara sumber daya yang ditautkan dan dokumen saat ini.
- `target`: Menentukan tempat menampilkan respons setelah formulir dikirim.

## Example
###  code snipet 1 - Action Attribute
```
<form action="/action_page.php">
  <label for="nama">Nama:</label><br>
  <input type="text" id="nama" name="nama" value="Diva"><br>
  <label for="email">Email:</label><br>
  <input type="email" id="email" name="email" value="diva@email.com"><br><br>
  <input type="submit" value="Kirim">
</form>
```
###  code snipet 2 - Target Attribute
```
<form action="/divas_page.php" target="_blank">`
```
###  code snipet 3 - Method Attribute
GET: 
```
<form action="/divas_page.php" method="get">
```
POST: 
```
<form action="/divas_page.php" method="post">
```

###  code snipet 4 - Autocomplete Attribute
```
<form action="/divas_page.php" autocomplete="on">
```

###  code snipet 5 - Novalidate Attribute
```
<form action="/divas_page.php" novalidate>
```

## Security and Privacy
- GET: Tidak disarankan untuk mengirim data sensitif karena data formulir terlihat pada URL.
- POST: Data dikirim melalui isi permintaan HTTP sehingga tidak ditampilkan pada URL.
- Gunakan metode pengiriman yang sesuai dengan jenis data yang dikirim.
## Technical Summary
HTML Form Attributes merupakan atribut pada elemen <form> yang mengatur proses pengiriman data formulir. Atribut utamanya meliputi:
- `action`: Tujuan pengiriman data.
- `target`: Lokasi tampilan respons.
- `method`: Metode pengiriman HTTP.
- `autocomplete`: Pengisian data otomatis.
- `novalidate`: Pengaturan validasi formulir.

## Spesifications
- Elemen utama: `<form>`.
- Metode pengiriman: GET dan POST.
- Format pengodean: `application/x-www-form-urlencoded`, `multipart/form-data`, dan `text/plain` melalui atribut `enctype`.
- Pengodean karakter: Diatur melalui `accept-charset`.
- Jenis atribut: Atribut pengiriman, pengaturan tampilan respons, dan validasi formulir

## Compability
| Atribut | Chrome | Edge | Firefox | Safari | Opera |
|--------|--------|-------|---------|--------|-------|
| accept-charset | ya | ya | ya | ya | ya |
| enctype | ya | ya | ya | ya | ya |

## Reference
W3Schools. (n.d.). *HTML form attributes*. https://www.w3schools.com/html/html_forms_attributes.asp


