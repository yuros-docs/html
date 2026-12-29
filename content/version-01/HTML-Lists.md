---
date: 2026-12-28T21:46:16+07:00
title: "HTML Other Lists"
group: "HTML"
sorts: 67
terms: "programing"
owner: hasan sabiq
description: "Regarding description lists and other list elements in HTML."
---

## General

Selain daftar tak beruruutan (`<ul>`) dan daftar berurutan (`<ol>`), HTML juga menyediakan **daftar deskripsi** (*description list*) yang berfungsi untuk menampilkan pasangan istilah dan penjelasannya. Format ini sering dipakai untuk glosarium, kamus mini, daftar FAQ, atau spesifikasi produk.

Dalam praktiknya, daftar deskripsi dibungkus oleh elemen `<dl>`, lalu didalamnya terdapat `<dt>` untuk menuliskan istilah/topik dan `<dd>` untuk menuliskan uraian atau definisinya. Satu istilah dapat memiliki lebih dari satu deskripsi, dan satu deskripsi juga dapat mendampingi lebih dari satu istilah.

Selain `<dl>`, dalam konteks daftar dan pilihan data di HTML, pengembang juga kerap behadapan dengan elemen pendukung seperti `<datalist>` (daftar saran input) atau `<menu>` (daftar perintah/aksi), meskipun `<dl>` adalah fokus utama dari materi daftar lain nya di HTML.

## Attribute

Berikut adalah elemen dan atribut utama yang berkaitan dengan daftar deskripsi dan daftar pendukung di HTML:

* `<dl>`: Elemen pembungkus utama untuk *description list* (daftar istilah beserta penjelasannya).

* `<dt>`: Elemen untuk mengdefinisikan istilah atau nama (*description term*) di dalam `<dl>`.

* `<dd>`: Elemen untuk mendefinisikan penjelasan, nilai, atau arti (*description details*) dari istilah terkait.

* `<datalist>`: Elemen yang memuat kumpulan opsi `<option>` sebagai rekomendasi isian pada `<input>`.

* `<menu>`: Elemen semantik untuk merepresentasikan daftar perintah atau item menu .

* `class` / `id` / `lang`: Atribut global HTML untuk styling CSS, manipulasi DOM, dan penandaan bahasa.

## Example

Berikut adalah 5 contoh kode HTML swderhana yang berbeda untuk mengilustrasikan penggunaan daftar deskripsi dan daftar lainnya:

### code snipet 1

Daftar istilah pemrograman dasar menggunakan `<dl>`, `<dt>`, dan `<dd>`:

```html
<dl>
  <dt>HTML</dt>
  <dd>Bahasa markup untuk menyusun struktur halaman web.</dd>
  <dt>CSS</dt>
  <dd>Bahasa untuk mengatur tampilan dan tata letak halaman web.</dd>
</dl>
```

### code snipet 2

Satu istilah dengan beberapa penjelasan (misalnya jadewal kelas praktikum):

```html
<dl>
  <dt>Basis Data</dt>
  <dd>Kelas A: Senin, 08.00 WIB</dd>
  <dd>Kelas B: Rabu, 10.00 WIB</dd>
</dl>
```

### code snipet 3

Daftar FAQ singkat untuk halaman bantuan aplikasi:

```html
<dl>
  <dt>Bagaimana cara reset kata sandi?</dt>
  <dd>Klik tautan Lupa Kata Sandi pada halaman masuk lalu ikuti instruksi email.</dd>
  <dt>Apakah akun gratis memiliki batas penyimpanan?</dt>
  <dd>Ya, batas penyimpanan awal adalah 5 GB.</dd>
</dl>
```

### code snipet 4

Menggunakan `<datalist>` untuk memmberikan saran kota pada kolom input:

```html
<label for="kota">Pilih Kota:</label>
<input list="daftar-kota" id="kota" name="kota">
<datalist id="daftar-kota">
  <option value="Bogor">
  <option value="Bandung">
  <option value="Jakarta">
</datalist>
```

### code snipet 5

Membuat daftar aksi sederhana menggunakan elemen `<menu>`:

```html
<menu>
  <li><button type="button">Simpan Draf</button></li>
  <li><button type="button">Pratinjau</button></li>
  <li><button type="button">Publikasikan</button></li>
</menu>
```

## Security and Privacy

Dalam penggunaan elemen daftar HTML, perhatikan aspek keamanan dan privasi berikut:

* **Sanitasi Konten Dinamis:** Jika isi `<dd>` atau `<option>` berasal dari input pengguna atau API eksternal, hindari penyisipan langsung ke `innerHTML` tanpa sanitasi guna mencegah serangan XSS.

* **Pembatasan Data Sensitif pda Autocomplete:** Hindari menempatkan informasi rahasia atau data pribadi pengguna ke dalam `<datalist>` yang dapat terlihat di sumber halaman atau riwayat saran browser.

## Technical Summary

Secara teknis, `<dl>` adalah elemen blok pada HTML Living Standard yang merepresentasikan asosiasi *key-value* secarasemantik, bukan tabel data dua dimensi. Elemen `<dd>` secara bawaan memiliki indentasi kiri pada *user-agent stylesheet* browser, sedangkan `<datalist>` berasosiasi dengan `<input>` melalui pencocokan nilai atribut `list` dan `id`.

## Spesifications

* **Bahasa Markup:** HTML5 (WHATWG Living Standard)

* **Topik:** Description Lists & Elemen Daftar Lainnya (`<dl>`, `<dt>`, `<dd>`, `<datalist>`, `<menu>`)

* **Jenis Elemen Utama:** Block-level / semantic grouping elements

* **Atribut Pendukung:** Global attributes (`class`, `id`, `lang`, `title`)

## Compability

Berikut adalah tabel kompatibilitas elemen daftar HTML pada berbagai browser dan teknologi:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge** | Kompatibel Penuh | Mendukung `<dl>`, `<dt>`, `<dd>`, `<menu>`, dan `<datalist>`. |
| **Mozilla Firefox** | Kompatibel Penuh | Render semantik sesuai standar HTML5. |
| **Apple Safari** | Kompatibel Penuh | Didukung penuh pada macOS, iPadOS, dan iOS. |
| **Screen Reader / Assistive Tech** | Kompatibel Penuh | Membantu menyimpaikan pasangan istilah dan definisi bila struktur `<dl>` rapi. |

## Reference

- W3Schools. (n.d.). *HTML other lists*. W3Schools. https://www.w3schools.com/html/html_lists_other.asp
