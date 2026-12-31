---
date: 2026-12-29T09:00:00+07:00
title: "HTML Form Validation"
group: "HTML"
sorts: 105
terms: "mrkup"
owner: Insan Muliananda Hafiizh
description: "Guide to built-in HTML form validation attributes, CSS pseudo-classes, and server-side checks with five extra examples."
---

# HTML Form Validation

## General
Validasi formulir (*form validation*) adalah proses memeriksa apakah pengguna telah mengisi formulir dengan benar sebelum data dikirim. HTML menyediakan validasi bawaan langsung di browser menggunakan atribut pada elemen `<input>` tanpa memerlukan JavaScript, namun validasi di sisi server tetap wajib dilakukan.

## Attribute
| Atribut / Selector | Pengertian |
|---|---|
| `required` | Mewajibkan kolom input diisi sebelum formulir dapat dikirim |
| `type="email"` | Memvalidasi agar nilai input memiliki format alamat email (mengandung tanda `@`) |
| `min` dan `max` | Menentukan nilai angka (atau tanggal/waktu) terkecil dan terbesar yang diperbolehkan |
| `minlength` dan `maxlength` | Menentukan jumlah karakter minimum dan maksimum yang dapat dimasukkan |
| `pattern` | Memeriksa nilai input menggunakan pola ekspresi reguler (*regular expression*) |
| `title` | Memberikan teks petunjuk format input yang diharapkan pengguna saat validasi gagal |
| `novalidate` | Atribut pada `<form>` untuk mematikan seluruh pemeriksaan validasi bawaan browser |
| `:user-invalid` & `:user-valid` | Pseudo-class CSS untuk memberi gaya visual pada kolom yang salah atau benar setelah diisi pengguna |

## Example

### Kolom Wajib Diisi (`required`) dan Tipe Input (`type="email"`)
Atribut `required` mencegah pengiriman formulir jika kolom kosong, sedangkan `type="email"` memeriksa format alamat email secara otomatis.

#### Contoh asli
```html
<form>
  <label for="fname">First name:</label>
  <input type="text" id="fname" name="fname" required>
  <input type="submit" value="Submit">
</form>
```

#### 5 contoh tambahan
**1.**
```html
<form>
  <label for="nama">Nama lengkap:</label>
  <input type="text" id="nama" name="nama" required>
  <input type="submit" value="Kirim">
</form>
```

**2.**
```html
<form>
  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>
  <input type="submit" value="Daftar">
</form>
```

**3.**
```html
<form>
  <label for="umur">Umur (18 sampai 99):</label>
  <input type="number" id="umur" name="umur" min="18" max="99">
  <input type="submit" value="Simpan">
</form>
```

**4.**
```html
<form>
  <label for="username">Username (4 sampai 12 karakter):</label>
  <input type="text" id="username" name="username" minlength="4" maxlength="12" required>
  <input type="submit" value="Lanjut">
</form>
```

**5.**
```html
<form>
  <label for="kode">Kode produk:</label>
  <input type="text" id="kode" name="kode" pattern="[A-Z]{3}[0-9]{3}" title="Tiga huruf kapital dan tiga angka, contoh ABC123">
  <input type="submit" value="Cek">
</form>
```

### Gaya Validasi CSS (`:user-invalid`, `:user-valid`) dan Menonaktifkan Validasi (`novalidate`)
CSS dapat digunakan untuk menandai input yang valid dan tidak valid, sedangkan atribut `novalidate` menonaktifkan validasi bawaan browser.

#### Contoh asli
```css
input:user-invalid {
  border: 2px solid red;
}

input:user-valid {
  border: 2px solid green;
}
```

#### 5 contoh tambahan
**1.**
```css
input:user-invalid {
  border: 2px solid crimson;
  background-color: #fff0f0;
}
```

**2.**
```css
input:user-valid {
  border: 2px solid seagreen;
  background-color: #f0fff4;
}
```

**3.**
```html
<form novalidate>
  <label for="mail">Email:</label>
  <input type="email" id="mail" name="mail" required>
  <input type="submit" value="Kirim">
</form>
```

**4.**
```html
<form>
  <label for="sandi">Kata sandi minimal 8 karakter:</label>
  <input type="password" id="sandi" name="sandi" minlength="8" required>
  <input type="submit" value="Masuk">
</form>
```

**5.**
```html
<form>
  <label for="telepon">Nomor HP (10-13 digit):</label>
  <input type="text" id="telepon" name="telepon" pattern="[0-9]{10,13}" title="Masukkan 10 sampai 13 digit angka" required>
  <input type="submit" value="Verifikasi">
</form>
```

## Security and Privacy
Validasi HTML di browser hanya membantu pengguna memperbaiki kesalahan input dengan cepat dan **tidak melindungi keamanan situs web**. Pengguna dapat melewati pemeriksaan HTML dengan mudah, sehingga server wajib memvalidasi dan membersihkan semua data yang masuk sebelum diproses atau disimpan.

## Technical Summary
Validasi HTML5 berjalan secara otomatis saat tombol submit ditekan menggunakan aturan constraint bawaan pada elemen input (`required`, `type`, `min`, `max`, `minlength`, `maxlength`, dan `pattern`).

## Specifications
Bagian dari standar HTML Constraint Validation API (WHATWG HTML Living Standard) dan CSS Selectors Level 4 (`:user-valid` / `:user-invalid`).

## Compability
| Fitur / Lingkungan | Status Kompatibilitas |
|---|---|
| Atribut Validasi Dasar HTML5 (`required`, `type="email"`, `min`, `max`, `minlength`, `maxlength`, `pattern`, `novalidate`) | Didukung penuh di seluruh browser modern |
| Pseudo-class CSS `:user-valid` dan `:user-invalid` | Didukung di seluruh browser modern terkini (Chrome, Edge, Firefox, Safari) |

## Reference
W3Schools HTML Form Validation: https://www.w3schools.com/html/html_form_validation.asp
