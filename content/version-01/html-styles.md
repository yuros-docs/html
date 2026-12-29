---
date:  2026-12-29T20:27:00+07:00
title: "Gaya HTML (HTML Styles)"
group: "HTML"
sorts: 1
terms: "programming, HTML, CSS, styles, inline CSS, style attribute"
owner: "Maulana Malik Ibrahim"
description: "An explanation of using the style attribute to apply CSS directly to HTML elements, including colors, font families, font sizes, and text alignment."
---

# Gaya HTML (*HTML Styles*)

## General

Atribut `style` digunakan untuk menyisipkan deklarasi CSS secara langsung pada elemen HTML. Teknik ini disebut *inline CSS* karena aturan CSS ditulis di dalam atribut elemen HTML, bukan pada file CSS terpisah.

Sintaks dasarnya:

```html
<tagname style="property:value;">
    Konten
</tagname>
```

Atribut `style` berisi satu atau beberapa deklarasi CSS. Setiap deklarasi terdiri dari nama properti dan nilai yang dipisahkan oleh tanda titik dua (`:`), sedangkan setiap deklarasi diakhiri dengan titik koma (`;`).

### 1. Warna Latar (*Background Color*)

Properti `background-color` digunakan untuk memberikan warna pada latar belakang elemen HTML.

Contoh:

```html
<p style="background-color:powderblue;">Latar biru muda</p>
```

### 2. Warna Teks (*Text Color*)

Properti `color` digunakan untuk menentukan warna teks pada elemen HTML. Nilainya dapat berupa nama warna, kode HEX, RGB, atau format warna CSS lainnya.

Contoh:

```html
<p style="color:red;">Teks merah</p>
```

### 3. Jenis Huruf (*Font Family*)

Properti `font-family` digunakan untuk menentukan jenis huruf yang ditampilkan pada teks.

Contoh:

```html
<p style="font-family:courier;">Teks monospasi</p>
```

Pengembang dapat menentukan beberapa pilihan jenis huruf sebagai cadangan apabila jenis huruf pertama tidak tersedia.

### 4. Ukuran Huruf (*Font Size*)

Properti `font-size` digunakan untuk mengatur ukuran teks. Nilainya dapat menggunakan satuan seperti `px`, `em`, `rem`, atau persentase (`%`).

Contoh:

```html
<p style="font-size:160%;">Teks besar</p>
```

Nilai `160%` berarti ukuran teks menjadi 1,6 kali ukuran huruf yang diwarisi dari elemen induknya.

### 5. Perataan Teks (*Text Alignment*)

Properti `text-align` digunakan untuk mengatur perataan teks secara horizontal di dalam elemen.

Beberapa nilai yang umum digunakan:

- `left`: meratakan teks ke kiri.
- `right`: meratakan teks ke kanan.
- `center`: menempatkan teks di tengah.
- `justify`: meratakan teks ke kiri dan kanan.

Contoh:

```html
<p style="text-align:center;">Teks di tengah</p>
```

### 6. Menggabungkan Beberapa Properti CSS

Beberapa deklarasi CSS dapat ditulis sekaligus dalam satu atribut `style`. Setiap deklarasi dipisahkan menggunakan tanda titik koma (`;`).

Contoh:

```html
<p style="background-color:powderblue; color:red; text-align:center;">
    Contoh beberapa gaya CSS
</p>
```

Dengan cara ini, satu elemen HTML dapat memiliki beberapa pengaturan tampilan sekaligus.

### 7. Inline CSS dan Pengelolaan Tampilan

Inline CSS cocok digunakan untuk memberikan pengaturan khusus pada elemen tertentu. Namun, untuk halaman web yang memiliki banyak elemen, penggunaan CSS internal atau eksternal lebih disarankan agar pengaturan tampilan lebih mudah dikelola.

---

## Attributes

Atribut `style` merupakan atribut global HTML yang dapat digunakan pada sebagian besar elemen HTML. Atribut ini berisi properti CSS, bukan memiliki daftar atribut khusus tersendiri.

Berikut beberapa properti CSS yang umum digunakan melalui atribut `style`:

| Properti CSS | Fungsi | Contoh Nilai |
|---|---|---|
| `background-color` | Mengatur warna latar belakang | `powderblue` |
| `color` | Mengatur warna teks | `red`, `#000000` |
| `font-family` | Mengatur jenis huruf | `Arial`, `Courier` |
| `font-size` | Mengatur ukuran huruf | `16px`, `160%` |
| `text-align` | Mengatur perataan teks | `left`, `center` |
| `font-weight` | Mengatur ketebalan huruf | `normal`, `bold` |
| `font-style` | Mengatur gaya huruf | `normal`, `italic` |
| `border` | Mengatur garis tepi elemen | `1px solid black` |
| `margin` | Mengatur jarak luar elemen | `10px` |
| `padding` | Mengatur jarak dalam elemen | `15px` |

---

## Example

### 1. Warna Latar (*Background Color*)

Properti `background-color` digunakan untuk memberikan warna pada latar belakang elemen HTML.

**Code Snippet:**

```html
<p style="background-color:powderblue;">Latar biru muda</p>
```

**Output:**

```text
[Latar powderblue] Latar biru muda
```

### 2. Warna Teks (*Text Color*)

Properti `color` digunakan untuk mengubah warna teks menjadi warna yang ditentukan.

**Code Snippet:**

```html
<p style="color:red;">Teks merah</p>
```

**Output:**

```text
Teks merah (berwarna merah)
```

### 3. Jenis Huruf (*Font Family*)

Properti `font-family` digunakan untuk menentukan jenis huruf yang digunakan pada teks.

**Code Snippet:**

```html
<p style="font-family:courier;">Teks monospasi</p>
```

**Output:**

```text
Teks monospasi (font Courier)
```

### 4. Ukuran Huruf (*Font Size*)

Properti `font-size` digunakan untuk menentukan ukuran teks. Persentase dihitung berdasarkan ukuran huruf yang diwarisi dari elemen induknya.

**Code Snippet:**

```html
<p style="font-size:160%;">Teks besar</p>
```

**Output:**

```text
Teks besar (ukuran 160% dari ukuran huruf induk)
```

### 5. Perataan Teks (*Text Alignment*)

Properti `text-align` digunakan untuk mengatur posisi teks secara horizontal di dalam elemen.

**Code Snippet:**

```html
<p style="text-align:center;">Teks di tengah</p>
```

**Output:**

```text
          Teks di tengah
```

---

## Security and Privacy

Penggunaan atribut `style` secara umum tidak menimbulkan risiko keamanan apabila hanya berisi deklarasi CSS yang aman. Namun, terdapat beberapa hal yang perlu diperhatikan:

1. **Hindari CSS dari sumber tidak tepercaya:** Jangan memasukkan nilai CSS secara langsung dari input pengguna tanpa validasi.
2. **Gunakan Content Security Policy (CSP):** Kebijakan CSP dapat membantu membatasi penggunaan CSS inline sesuai konfigurasi keamanan situs.
3. **Perhatikan URL dalam CSS:** Properti tertentu dapat menggunakan URL untuk mengambil sumber daya eksternal. Pastikan sumber tersebut tepercaya.
4. **Jangan menganggap CSS sebagai pengganti keamanan:** Pengaturan tampilan tidak dapat menggantikan validasi data dan perlindungan keamanan aplikasi.
5. **Perhatikan keterbacaan:** Kontras warna teks dan latar belakang perlu diperhatikan agar konten tetap mudah dibaca.

---

## Technical Summary

| Aspek | Keterangan |
|---|---|
| Teknologi | HTML dan CSS |
| Atribut utama | `style` |
| Jenis CSS | Inline CSS |
| Sintaks | `style="property:value;"` |
| Pemisah properti dan nilai | Titik dua (`:`) |
| Pemisah deklarasi | Titik koma (`;`) |
| Fungsi | Mengatur tampilan elemen HTML secara langsung |
| Cakupan | Elemen HTML yang memiliki atribut `style` |
| Alternatif | Internal CSS dan External CSS |

---

## Specifications

Penggunaan atribut `style` mengikuti standar HTML, sedangkan deklarasi yang ditulis di dalamnya mengikuti sintaks CSS.

Spesifikasi yang berkaitan:

1. **HTML Living Standard:** Menjelaskan atribut global HTML, termasuk atribut `style`.
2. **CSS Style Attributes:** Menjelaskan penggunaan deklarasi CSS di dalam atribut `style`.
3. **CSS Cascading and Inheritance:** Menjelaskan bagaimana aturan CSS diterapkan, diwariskan, dan menentukan gaya akhir suatu elemen.

---

## Compatibility

Atribut `style` didukung oleh browser modern. Properti CSS yang digunakan di dalamnya juga memiliki tingkat dukungan masing-masing.

| Browser | Dukungan |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |

Catatan: Tampilan akhir dapat berbeda apabila browser tidak mendukung properti CSS tertentu atau menggunakan pengaturan tampilan yang berbeda.

---

## Reference

W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com
