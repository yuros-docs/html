---
date: 2026-12-27T09:00:00+0700
title: HTML Input Types
group: HTML Forms
sorts: 2
terms: Programming, html, forms, input, input types
owner: Shofi Naqiyya Zahida
description: Getting to know the different types of HTML inputs to create forms that can accept all kinds of data from users.
---
## General
HTML Input Types membahas berbagai jenis input yang digunakan dalam elemen `<input>`. Setiap jenis input memiliki fungsi berbeda, seperti memasukkan teks, kata sandi, tanggal, angka, memilih file, dan mengirim data.

Jenis input ditentukan melalui atribut type. Jika atribut type tidak ditulis, jenis input secara default adalah text.
## Attribute
### 1. Input Type Text
`<input type="text">` digunakan untuk membuat kolom teks satu baris, misalnya untuk memasukkan nama.
### 2. Input Type Password
`<input type="password">` digunakan untuk memasukkan kata sandi. Karakter yang diketik akan disamarkan.
### 3. Input Type Submit
`<input type="submit">` digunakan untuk membuat tombol yang mengirimkan data formulir ke halaman pemroses. Tujuan pengiriman ditentukan melalui atribut action pada elemen `<form>`.
### 4. Input Type Reset
`<input type="reset">` digunakan untuk mengembalikan seluruh isian formulir ke nilai awalnya.
### 5. Input Type Radio
`<input type="radio">` digunakan untuk membuat pilihan yang hanya memungkinkan pengguna memilih satu opsi dari beberapa pilihan.
### 6. Input Type Checkbox
`<input type="checkbox">` digunakan untuk membuat kotak pilihan. Pengguna dapat memilih satu atau beberapa opsi.
### 7. Input Type Button
`<input type="button"`> digunakan untuk membuat tombol yang dapat menjalankan fungsi tertentu, misalnya menampilkan pesan ketika diklik.
### 8. Input Type Color
`<input type="color">` digunakan untuk memilih warna melalui alat pemilih warna pada browser.
### 9. Input Type Date
`<input type="date">` digunakan untuk memasukkan atau memilih tanggal. Atribut min dan max dapat digunakan untuk membatasi tanggal.
### 10. Input Type Datetime-local
`<input type="datetime-local"> `digunakan untuk memasukkan tanggal dan waktu tanpa menyertakan zona waktu.
### 11. Input Type Email
`<input type="email">` digunakan untuk memasukkan alamat email. Browser dapat memeriksa format email ketika formulir dikirim.
### 12. Input Type Image
`<input type="image">` digunakan untuk menjadikan gambar sebagai tombol pengiriman formulir. Lokasi gambar ditentukan melalui atribut src.
### 13. Input Type File
`<input type="file">` digunakan untuk memilih file dari perangkat pengguna, biasanya untuk keperluan unggah dokumen atau gambar.
### 14. Input Type Hidden
`<input type="hidden">` digunakan untuk menyimpan data yang tidak ditampilkan langsung pada halaman. Nilainya tetap dapat dilihat atau diubah melalui fitur pengembang browser sehingga tidak boleh digunakan sebagai pengaman data.
### 15. Input Type Month
`<input type="month"> `digunakan untuk memilih bulan dan tahun.
### 16. Input Type Number
`<input type="number">` digunakan untuk memasukkan angka. Atribut min dan max dapat membatasi nilai yang dimasukkan.
### 17. Input Type Range
`<input type="range">` digunakan untuk memasukkan angka melalui slider. Nilai awalnya berkisar dari 0 sampai 100, tetapi dapat diatur menggunakan atribut min, max, dan step.
### 18. Input Type Search
`<input type="search">` digunakan untuk membuat kolom pencarian. Bentuknya mirip dengan kolom teks biasa.
### 19. Input Type Tel
`<input type="tel">` digunakan untuk memasukkan nomor telepon. Atribut pattern dapat digunakan untuk menentukan format nomor.
### 20. Input Type Time
`<input type="time">` digunakan untuk memilih waktu tanpa menyertakan zona waktu.
### 21. Input Type Url
`<input type="url">` digunakan untuk memasukkan alamat URL. Browser dapat memeriksa format URL ketika formulir dikirim.
### 22. Input Type Week
`<input type="week">` digunakan untuk memilih minggu dan tahun.
### 23. Input Restrictions
Beberapa atribut dapat digunakan untuk membatasi atau mengatur nilai yang dimasukkan pengguna.
| Atribut | Fungsi |
|---|---|
| checked | Membuat pilihan radio atau checkbox terpilih secara otomatis. |
| disabled | Menonaktifkan kolom input. |
| max | Menentukan nilai maksimal. |
| maxlength | Membatasi jumlah karakter. |
| min | Menentukan nilai minimal. |
| pattern | Menentukan pola input menggunakan regular expression. |
| readonly | Membuat kolom hanya dapat dibaca dan tidak dapat diubah. |
| required | Menandai kolom yang wajib diisi. |
| size | Mengatur lebar kolom berdasarkan jumlah karakter. |
| step | Mengatur jarak atau kelipatan nilai yang diperbolehkan. |
| value | Menentukan nilai awal input. |
## Example
### 1. Text dan Password
Contoh membuat formulir sederhana untuk memasukkan nama pengguna dan kata sandi.
```
<form>
  <label>Username:</label><br>
  <input type="text" name="username"><br>

  <label>Password:</label><br>
  <input type="password" name="password">
</form>
```
### 2. Radio dan Checkbox
Contoh membuat pilihan bahasa pemrograman dan hobi. Radio hanya memungkinkan satu pilihan, sedangkan checkbox memungkinkan beberapa pilihan.
```
<form>
  <p>Favorite Language:</p>
  <input type="radio" name="language" value="HTML"> HTML
  <input type="radio" name="language" value="CSS"> CSS

  <p>Hobbies:</p>
  <input type="checkbox" name="hobby" value="Reading"> Reading
  <input type="checkbox" name="hobby" value="Music"> Music
</form>
```
### 3. Email dan Number
Contoh formulir untuk memasukkan alamat email dan jumlah barang yang dibeli.
```
<form>
  <label>Email:</label>
  <input type="email" name="email"><br>

  <label>Quantity:</label>
  <input type="number" name="quantity" min="1" max="10">
</form>
```
### 4. Date dan Time
Contoh membuat kolom untuk memilih tanggal lahir dan waktu kegiatan.
```
<form>
  <label>Birthday:</label>
  <input type="date" name="birthday"><br>

  <label>Time:</label>
  <input type="time" name="time">
</form>
```
### 5. File dan Submit
Contoh membuat formulir untuk memilih file dan mengirimkannya.
```
<form>
  <label>Select File:</label>
  <input type="file" name="myfile"><br>

  <input type="submit" value="Upload">
</form>
```
## Security and Privacy
HTML Input Types menyediakan beberapa jenis input yang berkaitan dengan keamanan dan privasi data pengguna.

Beberapa hal yang perlu diperhatikan:

- Password: Menggunakan `type="password"` untuk menyamarkan karakter yang dimasukkan pengguna. Namun, penyamaran ini tidak mengenkripsi data.
- Hidden: Input tersembunyi tidak boleh digunakan untuk menyimpan informasi rahasia karena nilainya masih dapat diperiksa dan diubah melalui browser.
- File: File yang diunggah perlu diperiksa dan divalidasi oleh server sebelum diproses.
- Validation: Atribut seperti `required` dan `pattern` membantu memeriksa masukan pengguna, tetapi validasi di sisi server tetap diperlukan.
## Technical Summary
HTML Input Types menyediakan berbagai jenis kolom input untuk membuat formulir sesuai kebutuhan. Dengan atribut type, pengembang dapat menentukan jenis data yang diterima, seperti teks, angka, tanggal, email, file, dan pilihan tertentu.

Atribut tambahan seperti min, max, required, dan pattern juga dapat digunakan untuk mengatur batasan input dari pengguna.
## Spesifications
Spesifikasi teknologi yang digunakan meliputi:

- Markup Language: HTML.
- Element: `<input>`.
- Input Types: Text, password, submit, reset, radio, checkbox, button, color, date, datetime-local, email, image, file, hidden, month, number, range, search, tel, time, url, dan week.
- Input Restrictions: Menggunakan atribut seperti `min`, `max`, `maxlength`, `pattern`, `required`, dan `step`.
- Form Element: Menggunakan `<form>` untuk mengelompokkan dan mengirimkan data input.
- Form Submission: Menggunakan metode GET atau POST melalui atribut `method` pada elemen `<form>`.
## Compability
| Component | Compatibility |
|:---|:---|
| HTML5 | Mendukung berbagai jenis input HTML yang dibahas dalam dokumentasi. |
| Google Chrome | Mendukung berbagai jenis input HTML5. |
| Mozilla Firefox | Mendukung berbagai jenis input HTML5. |
| Microsoft Edge | Mendukung berbagai jenis input HTML5. |
| Safari | Mendukung berbagai jenis input HTML5, dengan beberapa perbedaan tampilan pada input tertentu. |
| Mobile Browser | Mendukung input HTML5, termasuk pemilih tanggal, waktu, dan angka sesuai kemampuan browser. |
| Web Forms | Dapat digunakan bersama elemen `<form>`, `<label>`, dan atribut formulir lainnya. |
## Reference
W3Schools. (n.d.). _HTML input types_. [W3schools.](https://www.w3schools.com/html/html_form_input_types.asp)
