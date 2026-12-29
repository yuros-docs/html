---
date: 2026-12-29T09:15:00+07:00
title: "HTML Form Elements Code Challenge"
group: "HTML Forms"
sorts: 103
terms: "programming"
owner: Safarah Nadia Shifa
description: "Practical code challenges covering essential HTML form elements including input, label, select, textarea, fieldset, and button."
---

## General
Formulir adalah jembatan utama interaksi antara pengguna dan aplikasi web. Pada tantangan kode elemen form HTML, kita berlatih memasangkan tag `<label>` dengan `<input>`, membuat pilihan dropdown dengan `<select>`, menyediakan kolom teks panjang dengan `<textarea>`, serta menambahkan tombol kirim (`<button>`).

Menggunakan atribut `for` pada `<label>` yang cocok dengan `id` pada kontrol form bukan hanya rapi, tetapi juga membuat teks label bisa diklik untuk langsung memfokuskan kursor.

## Attribute
- **`<input>`**: Elemen serbaguna untuk teks, email, kata sandi, dan lainnya.
- **`<label>`**: Memberikan nama jelas bagi setiap kolom form.
- **`<select>` & `<option>`**: Membuat daftar pilihan dropdown.
- **`<textarea>`**: Area teks multi-baris untuk pesan atau komentar panjang.
- **`<button>`**: Tombol untuk mengirim atau mereset isi form.

## Example

### code snipet 1
Tantangan 1: Input nama lengkap yang terhubung dengan label.
```html
<form>
  <label for="fname">Nama Lengkap:</label><br>
  <input type="text" id="fname" name="fname" required>
</form>
```

### code snipet 2
Tantangan 2: Membuat dropdown pilihan kota dengan `<select>`.
```html
<label for="kota">Pilih Kota:</label>
<select id="kota" name="kota">
  <option value="jakarta">Jakarta</option>
  <option value="depok" selected>Depok</option>
  <option value="bandung">Bandung</option>
</select>
```

### code snipet 3
Tantangan 3: Kolom komentar menggunakan `<textarea>`.
```html
<label for="pesan">Pesan Anda:</label><br>
<textarea id="pesan" name="pesan" rows="4" cols="40" placeholder="Tulis pesan di sini..."></textarea>
```

### code snipet 4
Tantangan 4: Mengelompokkan elemen dengan `<fieldset>` dan `<legend>`.
```html
<fieldset>
  <legend>Data Kontak</legend>
  <label for="email">Email:</label>
  <input type="email" id="email" name="email">
</fieldset>
```

### code snipet 5
Tantangan 5: Form lengkap dengan tombol submit dan reset.
```html
<form action="/submit">
  <label for="user">Username:</label>
  <input type="text" id="user" name="user" required>
  <button type="submit">Kirim</button>
  <button type="reset">Ulangi</button>
</form>
```

## Security and Privacy
Validasi HTML di sisi klien (seperti atribut `required`, `type="email"`, atau `maxlength`) sangat membantu kenyamanan pengguna, namun **tidak cukup** untuk keamanan. Semua data form yang diterima server tetap wajib divalidasi ulang dan di-sanitasi untuk mencegah SQL Injection atau XSS.

## Technical Summary
Atribut `name` wajib ada pada setiap elemen kontrol agar nilainya ikut terkirim ke server saat form di-submit. Tanpa atribut `name`, browser akan mengabaikan nilai input tersebut dalam payload permintaan HTTP.

## Spesifications
- **Standar**: HTML5 Forms
- **Elemen utama**: `<form>`, `<input>`, `<label>`, `<select>`, `<textarea>`, `<button>`, `<fieldset>`
- **Metode pengiriman**: `GET` atau `POST`

## Compability

| Browser | Status Dukungan | Keterangan |
| --- | --- | --- |
| Chrome | Didukung penuh | Mendukung penuh HTML5 Forms |
| Firefox | Didukung penuh | Mendukung penuh |
| Edge | Didukung penuh | Mendukung penuh |
| Safari | Didukung penuh | Mendukung penuh |

## Reference
- MDN Web Docs. (n.d.). *HTML forms guide*. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms
- W3Schools. (n.d.). *HTML form elements*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_form_elements.asp
