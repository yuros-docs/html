---
date: 2026-12-29T13:07:00+07:00
title: "HTML Images"
group: "HTML"
sorts: 51
terms: "markup"
owner: Sarah Nabila Ramadhanti
description: "Documentation for HTML images covering the img tag, required src and alt attributes, sizing, formats, linking, floating, and common image tags."
---

## General
Elemen `<img>` pada HTML digunakan untuk menautkan dan menampilkan gambar pada halaman web melalui ruang penampung (*holding space*). Tag `<img>` merupakan elemen kosong (*empty tag*) tanpa tag penutup, dan umumnya dipasangkan dengan atribut `src` serta `alt`.

## Attribute
Berikut adalah atribut dan properti utama yang terdokumentasi pada halaman HTML Images:
- **`src`**: Atribut wajib untuk menentukan path atau URL file gambar (lokal, subfolder, maupun URL absolut)
- **`alt`**: Atribut wajib untuk teks alternatif saat gambar gagal dimuat atau dibaca *screen reader*
- **`width` / `height`**: Atribut HTML untuk menentukan dimensi lebar dan tinggi gambar
- **`style`**: Atribut CSS *inline* untuk mengatur ukuran (misalnya `width:500px;height:600px;`) atau posisi *float* (`float:right`, `float:left`)
- **`href`** (pada `<a>`): Menentukan tujuan tautan ketika gambar digunakan sebagai *link*

## Example
Berikut adalah 5 contoh kode berbeda yang diambil dari dokumentasi HTML Images di W3Schools:

### Code snippet 1
Menampilkan gambar dasar menggunakan atribut wajib `src` dan `alt`.

```html
<img src="pic_trulli.jpg" alt="Italian Trulli">
```

### Code snippet 2
Mengatur ukuran gambar menggunakan atribut `style` (disarankan agar tidak tertimpa *stylesheet* tertentu).

```html
<img src="img_girl.jpg" alt="Girl in a jacket" style="width:500px;height:600px;">
```

### Code snippet 3
Memuat gambar dari subfolder serta URL eksternal absolut.

```html
<img src="/images/html5.gif" alt="HTML5 Icon" style="width:128px;height:128px;">
<img src="[https://www.w3schools.com/images/w3schools_green.jpg](https://www.w3schools.com/images/w3schools_green.jpg)" alt="W3Schools.com" style="width:104px;height:142px;">
```

### Code snippet 4
Menjadikan gambar sebagai tautan dengan membungkus `<img>` di dalam elemen `<a>`.

```html
<a href="default.asp">
  <img src="smiley.gif" alt="HTML tutorial" style="width:42px;height:42px;">
</a>
```

### Code snippet 5
Mengatur posisi gambar mengambang (*float*) ke kanan atau ke kiri teks menggunakan CSS *inline*.

```html
<p>
  <img src="smiley.gif" alt="Smiley face" style="float:right;width:42px;height:42px;">
  The image will float to the right of the text.
</p>

<p>
  <img src="smiley.gif" alt="Smiley face" style="float:left;width:42px;height:42px;">
  The image will float to the left of the text.
</p>
```

## Security and Privacy
Menautkan gambar dari server atau situs eksternal dapat memicu pelacakan akses (*hotlinking* / *request logging*), perubahan konten mendadak, serta potensi pelanggaran hak cipta bila tidak memiliki izin. Pastikan atribut `alt` tidak memuat informasi sensitif karena teks tersebut tetap ditampilkan ketika gambar gagal dimuat, dan gunakan URL tepercaya (sebaiknya HTTPS) untuk meminimalkan risiko konten campuran.

## Technical Summary
Browser mengambil gambar dari *web server* saat halaman dimuat dan menampilkan ikon *broken link* beserta teks `alt` jika file tidak ditemukan. Atribut `width`, `height`, dan `style` valid di HTML, namun aturan CSS seperti `img { width: 100%; }` dapat memengaruhi ukuran gambar sesuai prioritas kaskade. Selain `<img>`, ekosistem gambar HTML juga mencakup `<map>`, `<area>`, dan `<picture>`.

## Spesifications
- **Bahasa Markup**: HTML5
- **Elemen Utama**: `<img>` (kosong/tanpa tag penutup); terkait dengan `<map>`, `<area>`, `<picture>`
- **Format Umum Terdukung**: APNG (`.apng`), GIF (`.gif`), ICO (`.ico`, `.cur`), JPEG (`.jpg`, `.jpeg`, `.jfif`, `.pjpeg`, `.pjp`), PNG (`.png`), SVG (`.svg`)

## Compability
Berikut adalah kompatibilitas format dan penggunaan gambar HTML dengan lingkungan web terkait:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Browser Modern (Chrome, Edge, Firefox, Safari, Opera) | Kompatibel | Mendukung format APNG, GIF, ICO, JPEG, PNG, dan SVG |
| HTML5 `<img>` & Atribut `src`/`alt` | Kompatibel | Didukung penuh sebagai elemen standar halaman web |
| CSS `float` & `width`/`height` | Kompatibel | Dapat dikontrol via *inline style* maupun *stylesheet* |
| Aset Gambar Eksternal (Cross-Origin) | Bergantung Kebijakan | Tunduk pada ketersediaan server, izin hak cipta, dan kebijakan jaringan |

## Reference
- W3Schools. (n.d.). HTML images. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_images.asp
- MDN Web Docs. (n.d.). The image embed element. Mozilla. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img
