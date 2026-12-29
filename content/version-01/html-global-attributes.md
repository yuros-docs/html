---
date: 2026-12-29T02:50:00+07:00
title: "HTML Global Attributes"
group: "HTML"
sorts: 152
terms: ["programming"]
owner: ["lulu-nafisha-lauda"]
description: "A complete guide on HTML Global Attributes that can be used on any HTML element, including id, class, style, title, hidden, and data-* attributes."
---

## General
**HTML Global Attributes** adalah sekumpulan atribut standar yang dapat digunakan pada **hampir seluruh elemen HTML**, baik elemen teks, gambar, tombol, maupun wadah seperti `<div>` dan `<span>`. Atribut ini memberikan informasi tambahan, identitas, gaya visual, hingga pengaturan interaksi dan aksesibilitas secara seragam di seluruh dokumen web.

## Attribute
Berikut adalah kategori utama dari atribut global di HTML:
1. **Identitas & Pengelompokan (`id` dan `class`)**
   `id` memberikan identitas unik pada satu elemen saja, sedangkan `class` digunakan untuk mengelompokkan beberapa elemen agar dapat diberi gaya CSS atau dimanipulasi JavaScript secara bersamaan.
2. **Tampilan & Informasi Tambahan (`style`, `title`, dan `hidden`)**
   `style` menerapkan CSS *inline*, `title` menampilkan *tooltip* saat kursor diarahkan ke elemen, dan `hidden` menyembunyikan elemen dari tampilan halaman.
3. **Data Kustom & Bahasa (`data-*` dan `lang`)**
   `data-*` memungkinkan pengembang menyimpan informasi khusus di dalam elemen HTML untuk dibaca oleh JavaScript, sementara `lang` menentukan bahasa konten guna membantu mesin pencari dan pembaca layar.

## Example
Berikut adalah 5 contoh kode HTML yang mendemonstrasikan penggunaan *HTML Global Attributes* beserta penjelasan hasilnya:

### code snipet 1
Menggunakan atribut `id` dan `class` untuk menandai kartu identitas agen Daydream Inc.:

```html
<div id="agent-01" class="profile-card active">
  Agent Grapes - Hyunmoo Team 1
</div>
```

**Output:**
```text
(Elemen dapat ditargetkan secara unik melalui #agent-01 atau berkelompok melalui .profile-card.)
```

### code snipet 2
Menggunakan atribut `style` untuk memberi warna teks secara langsung dan `title` untuk menampilkan *tooltip*:

```html
<p style="color: crimson; font-weight: bold;" title="Peringatan Tingkat Tinggi">
  Anomali terdeteksi di lantai 3!
</p>
```

**Output:**
```text
(Teks tampil merah tebal; saat kursor diarahkan ke teks, muncul tooltip "Peringatan Tingkat Tinggi".)
```

### code snipet 3
Menggunakan atribut `hidden` untuk menyembunyikan catatan misi rahasia agar tidak tampil di layar:

```html
<p>Laporan publik telah dirilis.</p>
<p hidden>Kode akses darurat: 0407-DAYDREAM</p>
```

**Output:**
```text
Laporan publik telah dirilis.
(Paragraf kedua tidak ditampilkan oleh browser.)
```

### code snipet 4
Menggunakan atribut kustom `data-*` untuk menyimpan metadata misi yang bisa dibaca JavaScript:

```html
<button data-team="Hyunmoo Team 1" data-status="siaga">
  Kirim Laporan ke Agent Choi
</button>
```

**Output:**
```text
(Tombol tampil normal, namun menyimpan data-team dan data-status yang dapat diakses lewat dataset di JS.)
```

### code snipet 5
Menggunakan atribut `contenteditable` agar pengguna dapat mengedit teks catatan langsung di browser:

```html
<div contenteditable="true">
  Ketik catatan investigasi di sini...
</div>
```

**Output:**
```text
(Pengguna dapat langsung mengklik dan mengubah teks di dalam kotak tanpa memerlukan tag <input> atau <textarea>.)
```

## Security and Privacy
Jangan pernah menyimpan data sensitif (seperti kata sandi, token rahasia, atau informasi pribadi) di dalam atribut **`hidden`** atau **`data-*`**, karena siapa pun tetap dapat membacanya dengan mudah melalui *Inspect Element* atau *View Page Source*. Selain itu, validasi kembali data yang diambil dari elemen ber-atribut `contenteditable` di sisi server sebelum menyimpannya untuk mencegah injeksi skrip (*Cross-Site Scripting*/XSS).

## Technical Summary
Atribut global didefinisikan langsung pada antarmuka `HTMLElement` dalam spesifikasi HTML Living Standard (WHATWG). Oleh karena itu, setiap elemen HTML yang mewarisi `HTMLElement` secara otomatis mendukung atribut-atribut ini di pohon DOM, baik untuk diakses melalui properti JavaScript (seperti `element.id`, `element.dataset`, `element.hidden`) maupun selektor CSS.

## Spesifications
| Atribut Global | Fungsi / Perilaku |
| :--- | :--- |
| `id` | Menentukan identitas unik untuk satu elemen HTML |
| `class` | Menentukan satu atau lebih nama kelas untuk CSS / JavaScript |
| `style` | Menambahkan aturan gaya CSS *inline* pada elemen |
| `title` | Menampilkan teks informasi tambahan (*tooltip*) saat kursor diarahkan |
| `hidden` | Menyembunyikan elemen agar tidak dirender di halaman |
| `data-*` | Menyimpan data kustom pribadi khusus untuk halaman atau aplikasi |
| `contenteditable` | Menentukan apakah isi elemen dapat diedit langsung oleh pengguna |
| `lang` | Menentukan bahasa dari isi konten di dalam elemen |

## Compability
| Fitur | Chrome | Edge | Firefox | Safari | Node.js |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id`, `class`, `style`, `title`, `lang` | Didukung | Didukung | Didukung | Didukung | Tidak (khusus Browser) |
| `hidden`, `data-*`, `contenteditable` | Didukung | Didukung | Didukung | Didukung | Tidak (khusus Browser) |

## Reference
- W3Schools. (n.d.). *HTML Global Attributes*. Retrieved December 29, 2026, from https://www.w3schools.com/tags/ref_standardattributes.asp
- MDN Web Docs. (n.d.). *Global attributes*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes
