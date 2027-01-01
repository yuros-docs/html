---
date: 2026-12-26 16:00:00+07:00
title: "HTML Code Challenge"
group: "HTML"
sorts: 25
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to using the HTML div element as a layout container, setting fixed width, and centering it horizontally with margin auto."
---

## General
Tantangan ini menguji pemahaman penggunaan elemen `<div>` sebagai wadah (*container*) untuk mengelompokkan elemen HTML lain (seperti heading dan paragraf) agar dapat diberi gaya CSS secara terpusat.

Untuk menyelesaikan tantangan:
1. Bungkus elemen `<h2>` dan `<p>` di dalam elemen `<div>`.
2. Atur properti `width` menjadi `300px`.
3. Pusatkan `<div>` secara horizontal menggunakan `margin: auto`.

Elemen `<div>` adalah elemen *block-level* yang secara default mengambil lebar penuh induknya. Ketika lebarnya dibatasi (`width: 300px`) dan margin kiri-kanan diatur `auto`, browser akan membagi sisa ruang secara merata sehingga kotak berada di tengah halaman.

## Attribute
Atribut dan properti CSS yang terlibat dalam penggunaan `<div>` sebagai container:

- **`<div>`**: Elemen block-level netral untuk mengelompokkan konten.
- **`style`**: Atribut HTML untuk menuliskan CSS *inline*.
- **`width: 300px`**: Menetapkan lebar tetap elemen container.
- **`margin: auto`**: Mengatur margin kiri dan kanan secara otomatis untuk memusatkan elemen block.
- **`padding`**: Memberi jarak antara konten dan batas dalam container.
- **`border`**: Memberi garis tepi agar batas container terlihat jelas.
- **`border-radius`**: Membuat sudut container melengkung.
- **`text-align: center`**: Memusatkan teks di dalam container (berbeda dari memusatkan container itu sendiri).

## Example

###  code snipet 1

```html
<!DOCTYPE html>
<html>
<body>
  <div style="width: 300px; margin: auto; border: 1px solid #333; padding: 12px;">
    <h2>Profil Pengguna</h2>
    <p>Nama: Rina Kusuma</p>
    <p>Kota: Bandung</p>
  </div>
</body>
</html>
```

Output:

```text
+----------------------------------+
|  Profil Pengguna                 |
|                                  |
|  Nama: Rina Kusuma               |
|  Kota: Bandung                   |
+----------------------------------+
```

###  code snipet 2

```html
<!DOCTYPE html>
<html>
<body>
  <div style="width: 300px; margin: auto; background: #e8f4f8; padding: 10px; margin-bottom: 10px;">
    <h2>Kartu 1</h2>
    <p>Ini adalah konten kartu pertama.</p>
  </div>

  <div style="width: 300px; margin: auto; background: #fef3c7; padding: 10px;">
    <h2>Kartu 2</h2>
    <p>Ini adalah konten kartu kedua.</p>
  </div>
</body>
</html>
```

Output:

```text
+----------------------------------+
|  Kartu 1                         |
|  Ini adalah konten kartu pertama.|
+----------------------------------+

+----------------------------------+
|  Kartu 2                         |
|  Ini adalah konten kartu kedua.  |
+----------------------------------+
```

###  code snipet 3

```html
<!DOCTYPE html>
<html>
<body>
  <div style="width: 300px; margin: auto; text-align: center; border: 2px dashed #666;">
    <h2>Artikel Singkat</h2>
    <p>HTML memungkinkan kita menyusun konten dengan rapi menggunakan container.</p>
  </div>
</body>
</html>
```

Output:

```text
+----------------------------------+
|         Artikel Singkat          |
|                                  |
|  HTML memungkinkan kita menyusun |
|  konten dengan rapi menggunakan  |
|  container.                      |
+----------------------------------+
```

###  code snipet 4

```html
<!DOCTYPE html>
<html>
<body>
  <div style="width: 300px; margin: auto;">
    <h2>Resep Sederhana</h2>
    <p>Bahan: tepung, telur, gula.</p>
    <p>Langkah: campur semua bahan, lalu panggang.</p>
  </div>
</body>
</html>
```

Output:

```text
+----------------------------------+
|  Resep Sederhana                 |
|                                  |
|  Bahan: tepung, telur, gula.     |
|  Langkah: campur semua bahan,    |
|  lalu panggang.                  |
+----------------------------------+
```

###  code snipet 5

```html
<!DOCTYPE html>
<html>
<body>
  <div style="width: 300px; margin: auto; border: 1px solid #999; padding: 15px; border-radius: 8px;">
    <h2>Info Cuaca</h2>
    <p>Suhu hari ini: 28°C</p>
    <p>Kelembapan: 70%</p>
  </div>
</body>
</html>
```

Output:

```text
   +----------------------------------+
   |  Info Cuaca                      |
   |                                  |
   |  Suhu hari ini: 28°C             |
   |  Kelembapan: 70%                 |
   +----------------------------------+
```

## Security and Privacy
- **Penyalahgunaan `div` berlebihan (*divitis*)**: Terlalu banyak `<div>` bersarang menyulitkan pemeliharaan dan aksesibilitas; gunakan elemen semantik seperti `<section>`, `<article>`, atau `<main>` bila sesuai.
- **Isolasi Konten**: Saat memuat konten pihak ketiga di dalam `<div>`, pertimbangkan penggunaan `<iframe>` dengan atribut `sandbox` agar tidak mengeksekusi skrip berbahaya di halaman utama.

## Technical Summary
- `<div>` adalah elemen *block-level* tanpa makna semantik khusus.
- `margin: auto` hanya memusatkan elemen block jika elemen tersebut memiliki `width` yang ditentukan (bukan `width: 100%` atau `auto`).
- Properti `padding` menambah ukuran total kotak jika `box-sizing` default (`content-box`) digunakan; gunakan `box-sizing: border-box` agar lebar tetap 300px termasuk padding dan border.
- `text-align: center` memusatkan teks di dalam, bukan memusatkan elemen `<div>` itu sendiri.

## Spesifications
- **Standar**: HTML Living Standard (WHATWG), CSS Box Model (W3C).
- **Kategori Konten**: *Flow content*, *Palpable content*.
- **Default Display**: `block`.
- **Properti Tata Letak**: `width`, `margin`, `padding`, `border`, `box-sizing`.
- **Unit Umum**: `px`, `%`, `rem`, `em`, `auto`.

## Compability

| Fitur | Browser Modern | Browser Lama (IE) | Catatan |
|---|---|---|---|
| Elemen `<div>` | Didukung penuh | Didukung penuh | Elemen dasar HTML4+. |
| `margin: auto` untuk block | Didukung penuh | Didukung (IE6+ dengan DOCTYPE) | Tidak memusatkan elemen `inline`/`inline-block`. |
| `border-radius` | Didukung penuh | IE9+ | Butuh prefix `-webkit-` di browser sangat lama. |
| `box-sizing: border-box` | Didukung penuh | IE8+ | Direkomendasikan untuk tata letak responsif. |
| CSS Flexbox / Grid alternatif | Didukung penuh | Tidak didukung di IE lama | Pengganti modern untuk memusatkan container. |

## Reference

- W3Schools. (n.d.). *HTML div code challenge*. W3Schools. https://www.w3schools.com/html/html_challenges_div.asp
