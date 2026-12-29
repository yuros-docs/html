---
date: 2026-12-24T09:00:00+07:00
title: "HTML Images"
group: "HTML"
sorts: 51
terms: "programing"
owner: Sarah Nabila Ramadhanti
description: "Documentation for HTML images covering the img tag, required src and alt attributes, sizing, formats, linking, floating, and common image tags."
---

## General
Elemen `<img>` pada HTML digunakan untuk menautkan dan menampilkan gambar pada halaman web melalui ruang penampung (*holding space*)[cite: 29]. Tag `<img>` merupakan elemen kosong (*empty tag*) tanpa tag penutup, dan umumnya dipasangkan dengan atribut `src` serta `alt`[cite: 29].

## Attribute
Berikut adalah atribut dan properti utama yang terdokumentasi pada halaman HTML Images:
* **`src`**: Atribut wajib untuk menentukan path atau URL file gambar (lokal, subfolder, maupun URL absolut)
* **`alt`**: Atribut wajib untuk teks alternatif saat gambar gagal dimuat atau dibaca *screen reader*
* **`width` / `height`**: Atribut HTML untuk menentukan dimensi lebar dan tinggi gambar
* **`style`**: Atribut CSS *inline* untuk mengatur ukuran (misalnya `width:500px;height:600px;`) atau posisi *float* (`float:right`, `float:left`)
* **`href`** (pada `<a>`): Menentukan tujuan tautan ketika gambar digunakan sebagai *link*[cite: 29]

## Example
Berikut adalah 5 contoh kode berbeda yang diambil dari dokumentasi HTML Images di W3Schools:

### code snipet 1
Menampilkan gambar dasar menggunakan atribut wajib `src` dan `alt`.

<img width="460" height="345" alt="image" src="https://github.com/user-attachments/assets/dad548ef-0ef0-4629-8d09-4d6e6a0bce28" />

### code snipet 2
Mengatur ukuran gambar menggunakan atribut `style` (disarankan agar tidak tertimpa *stylesheet* tertentu).

<img width="500" height="600" alt="image" src="https://github.com/user-attachments/assets/78816336-2c06-4d3b-bb3a-53f8979c0c53" />

### code snipet 3
Memuat gambar dari subfolder serta URL eksternal absolut.

<img width="128" height="128" alt="image" src="https://github.com/user-attachments/assets/ccb4a594-1412-42c5-9017-20c9dafdcfbe" />
<img width="104" height="142" alt="image" src="https://github.com/user-attachments/assets/1ea652c9-429b-4857-88d8-e33491f78c87" />

### code snipet 4
Menjadikan gambar sebagai tautan dengan membungkus `<img>` di dalam elemen `<a>`.

<img width="42" height="42" alt="image" src="https://github.com/user-attachments/assets/23a36536-aa58-4b84-84f9-90ad5f7bc338" />

### code snipet 5
Mengatur posisi gambar mengambang (*float*) ke kanan atau ke kiri teks menggunakan CSS *inline*.

<img width="42" height="42" alt="image" src="https://github.com/user-attachments/assets/a87fe527-27d6-4be9-8565-27218d7dedb8" />

<img width="42" height="42" alt="image" src="https://github.com/user-attachments/assets/8d7254d2-f911-497e-b8c6-dc0cc32fc88d" />

## Security and Privacy
Menautkan gambar dari server atau situs eksternal dapat memicu pelacakan akses (*hotlinking* / *request logging*), perubahan konten mendadak, serta potensi pelanggaran hak cipta bila tidak memiliki izin[cite: 29]. Pastikan atribut `alt` tidak memuat informasi sensitif karena teks tersebut tetap ditampilkan ketika gambar gagal dimuat[cite: 29], dan gunakan URL tepercaya (sebaiknya HTTPS) untuk meminimalkan risiko konten campuran.

## Technical Summary
Browser mengambil gambar dari *web server* saat halaman dimuat dan menampilkan ikon *broken link* beserta teks `alt` jika file tidak ditemukan[cite: 29]. Atribut `width`, `height`, dan `style` valid di HTML, namun aturan CSS seperti `img { width: 100%; }` dapat memengaruhi ukuran gambar sesuai prioritas kaskade[cite: 29]. Selain `<img>`, ekosistem gambar HTML juga mencakup `<map>`, `<area>`, dan `<picture>`[cite: 29].

## Spesifications
* **Bahasa Markup**: HTML5
* **Elemen Utama**: `<img>` (kosong/tanpa tag penutup); terkait dengan `<map>`, `<area>`, `<picture>`
* **Format Umum Terdukung**: APNG (`.apng`), GIF (`.gif`), ICO (`.ico`, `.cur`), JPEG (`.jpg`, `.jpeg`, `.jfif`, `.pjpeg`, `.pjp`), PNG (`.png`), SVG (`.svg`)[cite: 29]

## Compability
Berikut adalah kompatibilitas format dan penggunaan gambar HTML dengan lingkungan web terkait:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Browser Modern (Chrome, Edge, Firefox, Safari, Opera) | Kompatibel | Mendukung format APNG, GIF, ICO, JPEG, PNG, dan SVG |
| HTML5 `<img>` & Atribut `src`/`alt` | Kompatibel | Didukung penuh sebagai elemen standar halaman web |
| CSS `float` & `width`/`height` | Kompatibel | Dapat dikontrol via *inline style* maupun *stylesheet* |
| Aset Gambar Eksternal (Cross-Origin) | Bergantung Kebijakan | Tunduk pada ketersediaan server, izin hak cipta, dan kebijakan jaringan[cite: 29] |

## Reference
- W3Schools. (n.d.). HTML images. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_images.asp
- MDN Web Docs. (n.d.). The image embed element. Mozilla. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img
  
