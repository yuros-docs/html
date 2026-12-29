---
date: 2026-12-28T21:46:16+07:00
title: "HTML Buttons"
group: "HTML"
sorts: 7
terms: "programing"
owner: hasan sabiq
description: "Regarding the creation, types, attributes, and usage of the button element in HTML."
---

## General

Dalam HTML, elemen **button** (`<button>`) digunakan untuk membuat tombol interaktif di halaman web yang dapat di klik oleh pengguna. Tombol ini biasanya dipakai untuk mengirimkan formulir, mereset isian, membuka dialog, atau memicu aksi tertentu menggunakan JavaScript.

Selain `<button>`, pengembang juga sering melihat tombol yang dibuat dari `<input type="button">`, `<input type="submit">`, atau `<input type="reset">`. Namun, `<button>` lebih fleksibel karena di dalamnya dapat memuat teks, ikon, maupun elemen HTML lain seperti `<span>` atau `<img>`.

Agar perilaku tombolmudah diprediksi—terutama di dalam `<form>`—sangat di sarankan untuk selalu menentukan atribut `type` secara jelas, seperti `button`, `submit`, atau `reset`.

## Attribute

Berikut adalah atribut utama yang swring digunakan pada elemen `<button>` di HTML:

* `type`: Menentukan perilaku tombol (`submit` untuk mengirim form, `reset` untuk mengembalikan nilai form ke awal, dan `button` untuk aksi biasa/JavaScript).

* `disabled`: Menonaktifkan tombol sehingga tidak dapat diklik maupun difokuskan oleh pengguna.

* `name`: Menentukan nama tombol yang dapat dikirimkan bersama dataformulir saat tombol `submit` ditekan.

* `value`: Menentukan nilai awal yang diasosiasikan dengan tombol saat formulir dikirim.

* `form`: Menghubungkan tombol ke elemen `<form>` tertentu berdasarkan nilai `id` formulir tersebut (meski tombol berada di luar tag `<form>`).

* `autofocus`: Memberikan fokuss otomatis pada tombol saat halaman selesai dimuat.

## Example

Berikut adalah 5 contoh kode HTML sederhana yang berbeda untuk mengillustrasikan penggunaan tombol:

### code snipet 1

Tombol dasar dengan `type="button"` untuk memicu pesan sederhana:

```html
<button type="button" onclick="alert('Halo! Tombol aktif.')">
  Klik Saya
</button>
```

### code snipet 2

Tombol kirim dan reset didalam formulir sederhana:

```html
<form action="/kirim" method="post">
  <label for="nama">Nama:</label>
  <input type="text" id="nama" name="nama">
  <button type="submit">Kirim</button>
  <button type="reset">Bersihkan</button>
</form>
```

### code snipet 3

Tombol yang dinonaktifkan sementara menggunakan atribut `disabled`:

```html
<button type="button" disabled>
  Sedang Diproses...
</button>
```

### code snipet 4

Tombol dengan isi kombinasi ikon teks dan label di dalamnya:

```html
<button type="button">
  <span>&#10003;</span>
  <span>Simpan Perubahan</span>
</button>
```

### code snipet 5

Tombol yang dihubungkan ke formulir dari luar tag `<form>` mwmakai atribut `form`:

```html
<form id="form-profil">
  <input type="text" name="username" placeholder="Username">
</form>
<button type="submit" form="form-profil">
  Simpan Profil
</button>
```

## Security and Privacy

Dalam penggunaan tombol HTML, perhatikan aspek keamanan dan privasi berikut:

* **Hindari Inline Script Berlebihan:** Menuliskan logika JavaScript langsung di `onclick` dapat menyulitkan audit keamanan dan berbenturan dengan kebijakan *Content Security Policy* (CSP); lebih baik gunakan `addEventListener`.

* **Cegah Pengiriman Ganda (*Double Submit*):** Untuk tombol `submit` pada transaksi atau pendaftaran, nonaktifkan tombol sementara saat proses berjalan agar data tidak terkirim berulang.

* **Validasi di Sisi Server:** Atribut `disabled` atau pembatasan tampilan tombol hanya bersifat antarmuka; otorisasi dan validasi tetap wajib dilakukan di server.

## Technical Summary

Secara teknis, `<button>` adalah elemen interaktif pada HTML Living Standard yangsecara bawaan berperilaku sebagai `type="submit"` apabila berada di dalam `<form>` tanpa deklarasi `type`. Elemen ini mendukung fokus keyboard (`Tab`, `Enter`, `Space`) secara otomatis sehingga lebih ramah aksesibilitas dibandingkan `<div>` yang diberih gaya menyerupai tombol.

## Spesifications

* **Bahasa Markup:** HTML5 (WHATWG Living Standard)

* **Topik:** Elemen Tombol Interaktif (`<button>`)

* **Tipe Tombol Utama:** `button`, `submit`, `reset`

* **Atribut Pendukung:** `disabled`, `name`, `value`, `form`, `autofocus`, serta atribut global HTML

## Compability

Berikut adalah tabel kompatibilitas elemen `<button>` pada berbagai browser dan teknologi:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge** | Kompatibel Penuh | Mendukung penuh `<button>`, atribut `form`, dan `disabled`. |
| **Mozilla Firefox** | Kompatibel Penuh | Perilaku fokus dan pengiriman form sesuai standar HTML5. |
| **Apple Safari** | Kompatibel Penuh | Didukung penuh di mac OS, iPad OS, dan iOS. |
| **Screen Reader / Assistive Tech** | Kompatibel Penuh | Dikenali otomatis sebagai kontrol interaktif tanpa perlu peran tambahan. |

## Reference

- W3Schools. (n.d.). *HTML buttons*. W3Schools. https://www.w3schools.com/html/html_buttons.asp
