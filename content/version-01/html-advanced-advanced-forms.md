---
date: 2026-12-27T09:00:00+07:00
title: "HTML Advanced Forms"
group: "HTML"
sorts: 139
terms: "markup"
owner: Pasha Haikal Rabbaani
description: "Making HTML forms easier and faster to use."
---

## General

Halaman ini menunjukkan beberapa cara sederhana untuk membuat formulir lebih mudah dan cepat digunakan.


### Membantu Browser Mengisi Formulir
*Browser* dapat menyimpan informasi seperti nama, email, dan nomor telepon.

Atribut `autocomplete` memberi tahu *browser* untuk apa setiap kolom tersebut.

*Browser* lalu dapat menawarkan untuk mengisi kolom-kolom tersebut secara otomatis bagi pengguna:

**Contoh**
```html
<form action="/action_page.php">
  <label for="name">Name:</label><br>
  <input type="text" id="name" name="name" autocomplete="name"><br><br>
  <label for="email">Email:</label><br>
  <input type="email" id="email" name="email" autocomplete="email"><br><br>
  <label for="phone">Phone:</label><br>
  <input type="tel" id="phone" name="phone" autocomplete="tel"><br><br>
  <input type="submit" value="Submit">
</form>
```

Berikut beberapa nilai umum:

| Nilai | Kegunaan Kolom |
| :--- | :--- |
| `name` | Nama lengkap |
| `email` | Alamat email |
| `tel` | Nomor telepon |
| `street-address` | Alamat jalan |
| `postal-code` | Kode pos |
| `country-name` | Nama negara |
| `current-password` | Kata sandi yang sudah dimiliki pengguna |
| `new-password` | Kata sandi baru, misalnya saat pengguna mendaftar |


### Menampilkan Keyboard yang Tepat di Ponsel

Di ponsel, *keyboard* dapat berubah agar sesuai dengan kolom input.

Atribut `inputmode` memberi tahu ponsel *keyboard* mana yang harus ditampilkan.

Atribut `enterkeyhint` memberi tahu ponsel teks apa yang harus ditulis pada tombol Enter:

**Contoh**
```html
<label for="code">Code from the letter:</label><br>
<input type="text" id="code" name="code" inputmode="numeric"><br><br>

<label for="search">Search:</label><br>
<input type="text" id="search" name="search" enterkeyhint="search">
```

Di ponsel, kolom pertama menampilkan *keyboard* angka, dan kolom kedua menampilkan tombol *Search* (Cari).

Di komputer, kolom-kolom tersebut terlihat dan berfungsi seperti kolom teks biasa.

`inputmode` berguna untuk kode dan angka yang bukan angka perhitungan sebenarnya, seperti kode dari sebuah surat.

**Tip:** Kolom dengan `type="email"` dan `type="tel"` sudah otomatis menampilkan *keyboard* yang sesuai.


### Menampilkan Hasil dengan `<output>`
Elemen `<output>` menampilkan hasil dari suatu perhitungan.

Pada contoh ini, hasilnya berubah setiap kali pengguna mengubah angka:

**Contoh**
```html
<form oninput="result.value = Number(a.value) + Number(b.value)">
  <input type="number" id="a" name="a" value="5"> +
  <input type="number" id="b" name="b" value="3"> =
  <output name="result" for="a b">8</output>
</form>
```

Halaman akan menampilkan `5 + 3 = 8`.

Jika mengubah `5` menjadi `10`, hasilnya berubah menjadi `13`.

`oninput` dijalankan setiap kali sebuah kolom di dalam formulir berubah.

`Number()` mengubah teks di dalam kolom menjadi angka, sehingga keduanya dijumlahkan dan bukan digabungkan sebagai teks.

Atribut `for` mencantumkan daftar `id` dari kolom-kolom yang menjadi sumber hasil tersebut.


### Menonaktifkan Sekelompok Kolom
Elemen `<fieldset>` mengelompokkan beberapa kolom menjadi satu.

Jika kamu menambahkan `disabled` ke sebuah `fieldset`, semua kolom di dalamnya akan dinonaktifkan.

Pada contoh ini, kolom kartu hadiah hanya diaktifkan ketika pengguna mencentang kotak *"This is a gift"*:

**Contoh**
```html
<input type="checkbox" id="gift" onchange="document.getElementById('giftFields').disabled = !this.checked">
<label for="gift">This is a gift</label><br><br>

<fieldset id="giftFields" disabled>
  <legend>Gift card</legend>
  <label for="to">To:</label><br>
  <input type="text" id="to" name="to"><br><br>
  <label for="message">Message:</label><br>
  <input type="text" id="message" name="message">
</fieldset>
```

Saat halaman dimuat, tidak dapat mengetik di kolom *To* dan *Message*.

Saat mencentang *"This is a gift"*, kedua kolom tersebut menjadi aktif.

`!this.checked` berarti "tidak dicentang", sehingga `fieldset` dinonaktifkan saat kotak tidak dicentang.

> **Catatan:** Kolom yang dinonaktifkan (*disabled*) tidak ikut dikirimkan bersama formulir.


### Membaca Data Formulir dengan JavaScript
Terkadang jika ingin menggunakan data formulir di halaman tanpa mengirimkannya ke server.

`new FormData()` mengumpulkan semua kolom di dalam formulir, dan `get()` membaca satu kolom berdasarkan atribut `name`-nya:

**Contoh**
```html
<form id="myForm" onsubmit="showData(event)">
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname" value="Maria"><br><br>
  <label for="city">City:</label><br>
  <input type="text" id="city" name="city" value="Oslo"><br><br>
  <input type="submit" value="Submit">
</form>

<p id="result"></p>

<script>
function showData(event) {
  event.preventDefault();
  const data = new FormData(document.getElementById("myForm"));
  document.getElementById("result").textContent =
    "Hello " + data.get("fname") + " from " + data.get("city") + "!";
}
</script>
```

Ketika mengklik *Submit*, halaman akan menampilkan:

```text
Hello Maria from Oslo!
```

`event.preventDefault()` menghentikan pengiriman formulir, sehingga halaman tidak dimuat ulang (*reload*).

`get()` menggunakan atribut `name` dari kolom tersebut, bukan `id`.

Contoh ini menggunakan `textContent`, karena teksnya berasal dari pengguna (lihat HTML Security).

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | HTML, JavaScript |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | HTML Security |
| Materi lanjutan | HTML Certificate |
| Tags | -- |

## Example

### Code Snippet 1: Form Pendaftaran Anggota dengan `autocomplete`
```html
<form action="/daftar.php" method="post">
  <label for="nama">Nama</label>
  <input type="text" id="nama" name="nama" autocomplete="name">
  <label for="kodepos">Kode Pos</label>
  <input type="text" id="kodepos" name="kodepos" autocomplete="postal-code">
</form>
```
**Output:**
```text
(Menampilkan kolom Nama dan Kode Pos; browser menawarkan saran isian otomatis sesuai profil tersimpan)
```

### Code Snippet 2: Input Kode Rak & Pencarian dengan `inputmode` dan `enterkeyhint`
```html
<input type="text" name="rak" inputmode="numeric" placeholder="Nomor rak">
<input type="search" name="q" enterkeyhint="search" placeholder="Cari judul">
```
**Output:**
```text
(Di ponsel: input pertama membuka keypad angka, input kedua menampilkan tombol Enter berlabel Search)
```

### Code Snippet 3: Kalkulator Subtotal Buku dengan `<output>`
```html
<form oninput="subtotal.value = Number(harga.value) * Number(jumlah.value)">
  <input type="number" id="harga" name="harga" value="45000">
  <input type="number" id="jumlah" name="jumlah" value="2">
  <output name="subtotal" for="harga jumlah">90000</output>
</form>
```
**Output:**
```text
90000
(Jika jumlah diubah menjadi 3, nilai output otomatis berubah menjadi 135000)
```

### Code Snippet 4: Toggle `<fieldset disabled>` untuk Opsi Pengiriman
```html
<input type="checkbox" id="kirim" onchange="document.getElementById('alamatBox').disabled = !this.checked">
<fieldset id="alamatBox" disabled>
  <legend>Alamat Kirim</legend>
  <input type="text" name="alamat" value="Jl. Lenteng Agung">
</fieldset>
```
**Output:**
```text
(Awalnya input alamat terkunci dan tidak terkirim; setelah checkbox dicentang, input dapat diedit)
```

### Code Snippet 5: Pratinjau Data Form Tanpa Reload dengan `FormData`
```html
<form id="formKatalog" onsubmit="event.preventDefault(); const d = new FormData(this); document.getElementById('out').textContent = `${d.get('ddc')} - ${d.get('judul')}`;">
  <input type="text" name="ddc" value="025.431">
  <input type="text" name="judul" value="Klasifikasi DDC">
  <button type="submit">Pratinjau</button>
</form>
<p id="out"></p>
```
**Output:**
```text
025.431 - Klasifikasi DDC
```

## Security and Privacy

- **Privasi:** browser dapat menyimpan data pribadi seperti nama, email, dan nomor telepon, lalu menawarkannya kembali lewat `autocomplete`.
- **Keamanan:** tampilkan teks dari pengguna dengan `textContent`, seperti pada contoh `FormData`.
- **Pengiriman data:** kolom di dalam `<fieldset disabled>` tidak ikut dikirim bersama formulir.

## Technical Summary

* `autocomplete` membantu *browser* mengisi formulir untuk pengguna
* `inputmode` dan `enterkeyhint` menampilkan *keyboard* yang tepat di ponsel
* `<output>` menampilkan hasil dari suatu perhitungan
* `<fieldset disabled>` menonaktifkan semua kolom di dalamnya
* `FormData` membaca data formulir dengan JavaScript

## Spesifications

Tidak ditemukan pada page HTML Tutorial Padding & Spacing

## Compability

Versi minimum browser untuk elemen HTML yang dipakai:

| Elemen | Chrome | Edge | Firefox | Safari | Opera |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<form>` | 4 | 6 | 2 | 3.1 | 15 |
| `<input>` | 15 | 10 | 4 | 5.1 | 12.1 |
| `<label>` | 4 | 6 | 2 | 4 | 15 |
| `<output>` | 10 | 13 | 4 | 7 | 11.5 |
| `<fieldset>` | 4 | 6 | 2 | 4 | 15 |
| `<legend>` | 4 | 6 | 2 | 3.1 | 10 |
| `<script>` | 4 | 6 | 2 | 3.1 | 12.1 |

Dukungan browser untuk atribut `autocomplete`, `inputmode`, `enterkeyhint`, dan API `FormData`: --

## Reference

- W3Schools. (n.d.). *HTML advanced forms*. Retrieved December 27, 2026, from https://www.w3schools.com/html/html_advanced_forms.asp
- W3Schools. (n.d.). *HTML reference - browser support*. Retrieved December 27, 2026, from https://www.w3schools.com/tags/ref_html_browsersupport.asp
