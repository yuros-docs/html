---
date: 2026-12-24T09:00:00+07:00
title: "Headings"
group: "HTML"
sorts: 42
terms: "markup"
owner: 
- "Bella Safana Azzahra"
description: "An explanation of HTML headings, including heading levels, document structure, accessibility, search engine optimization, and heading styling."
---

## General

HTML Headings merupakan elemen HTML yang digunakan untuk membuat judul dan subjudul pada halaman web. Heading berfungsi untuk menunjukkan susunan serta tingkatan informasi dalam sebuah dokumen HTML agar konten lebih terstruktur dan mudah dipahami oleh pengunjung.

HTML menyediakan enam tingkatan heading, mulai dari `<h1>` hingga `<h6>`. Tag `<h1>` digunakan untuk judul dengan tingkat kepentingan paling tinggi, sedangkan `<h6>` digunakan untuk judul dengan tingkat kepentingan paling rendah.

Setiap heading memiliki ukuran teks bawaan yang berbeda. Umumnya, `<h1>` ditampilkan dengan ukuran paling besar, kemudian ukurannya semakin kecil hingga `<h6>`. Browser juga memberikan jarak atau margin secara otomatis pada bagian sebelum dan sesudah heading.

Penggunaan heading tidak hanya bertujuan memperindah tampilan halaman web, tetapi juga membantu mesin pencari memahami struktur dan isi halaman. Selain itu, heading memudahkan pengguna menemukan informasi tertentu dengan membaca judul dan subjudul yang tersedia.

Dalam penggunaannya, heading sebaiknya disusun berdasarkan tingkat kepentingan. Judul utama menggunakan `<h1>`, bagian utama menggunakan `<h2>`, dan subbagian dapat menggunakan `<h3>` serta tingkatan berikutnya sesuai kebutuhan.

## Attribute

HTML Headings memiliki beberapa karakteristik dan atribut penting, antara lain:

1. **`<h1>`:** Digunakan untuk membuat judul utama yang memiliki tingkat kepentingan paling tinggi dalam halaman HTML.
2. **`<h2>`:** Digunakan untuk membuat judul bagian utama atau subjudul yang berada di bawah `<h1>`.
3. **`<h3>`:** Digunakan untuk membuat subjudul dari bagian yang menggunakan `<h2>`.
4. **`<h4>`:** Digunakan untuk membuat subjudul dengan tingkat kepentingan di bawah `<h3>`.
5. **`<h5>`:** Digunakan untuk membuat heading tingkat kelima.
6. **`<h6>`:** Digunakan untuk membuat heading tingkat keenam yang memiliki tingkat kepentingan paling rendah.
7. **`style`:** Atribut yang digunakan untuk memberikan pengaturan CSS secara langsung pada elemen heading, misalnya mengubah ukuran dan warna teks.
8. **`id`:** Atribut untuk memberikan identitas unik pada elemen heading sehingga dapat dipilih melalui CSS atau JavaScript.
9. **`class`:** Atribut untuk mengelompokkan elemen heading agar dapat diberikan gaya CSS yang sama.
10. **`title`:** Atribut yang dapat memberikan informasi tambahan mengenai elemen heading.

Heading juga memiliki beberapa karakteristik utama:

- Memiliki enam tingkatan berdasarkan tingkat kepentingannya.
- Setiap tingkatan mempunyai ukuran teks bawaan yang berbeda.
- Browser secara otomatis memberikan jarak atau margin pada heading.
- Digunakan untuk menyusun struktur informasi halaman web.
- Membantu mesin pencari memahami susunan konten.
- Membantu teknologi pembaca layar mengenali bagian-bagian dokumen.

## Example

### code snipet 1 – Menggunakan Enam Tingkatan Heading

Contoh pertama memperlihatkan penggunaan enam jenis heading HTML. Setiap tag memiliki tingkat kepentingan dan ukuran teks yang berbeda.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>

</body>
</html>
```

**Output:**

```text
Heading 1  (paling besar)
Heading 2
Heading 3
Heading 4
Heading 5
Heading 6  (paling kecil)
```

**Penjelasan:**

Kode tersebut menggunakan tag `<h1>` sampai `<h6>` untuk menampilkan enam tingkatan heading. Browser akan mengatur ukuran teks secara otomatis sesuai tingkatannya. Semakin besar angka pada tag heading, umumnya ukuran teks akan semakin kecil.

### code snipet 2 – Membuat Struktur Judul dan Subjudul

Heading dapat digunakan untuk menyusun informasi berdasarkan bagian dan subbagian. Penggunaan tingkatan heading yang sesuai membuat isi halaman lebih teratur.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<h1>Panduan Perjalanan</h1>

<h2>Eropa</h2>
<h3>Prancis</h3>
<h3>Italia</h3>

<h2>Asia</h2>
<h3>Indonesia</h3>
<h3>Jepang</h3>

</body>
</html>
```

**Output:**

```text
Panduan Perjalanan
    Eropa
        Prancis
        Italia
    Asia
        Indonesia
        Jepang
```

**Penjelasan:**

Tag `<h1>` digunakan sebagai judul utama halaman, yaitu "Panduan Perjalanan". Tag `<h2>` digunakan untuk menunjukkan bagian utama, yaitu Eropa dan Asia. Sementara itu, `<h3>` digunakan untuk menampilkan subbagian berupa nama negara. Susunan tersebut menunjukkan hubungan antara judul utama, bagian, dan subbagian.

### code snipet 3 – Mengubah Ukuran Heading Menggunakan CSS

Setiap heading memiliki ukuran bawaan dari browser. Namun, ukuran tersebut dapat diubah menggunakan atribut `style` dan properti CSS `font-size`.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<h1 style="font-size:60px;">Judul Utama</h1>
<h2 style="font-size:30px;">Subjudul</h2>

</body>
</html>
```

**Output:**

```text
Judul Utama  (ukuran 60px)
Subjudul     (ukuran 30px)
```

**Penjelasan:**

Atribut `style` digunakan untuk memberikan pengaturan CSS secara langsung pada elemen heading. Properti `font-size` mengatur ukuran teks. Pada contoh tersebut, judul utama menggunakan ukuran 60 piksel, sedangkan subjudul menggunakan ukuran 30 piksel.

### code snipet 4 – Mengubah Warna dan Latar Belakang Heading

Selain ukuran teks, tampilan heading juga dapat diubah menggunakan CSS. Contohnya adalah mengatur warna tulisan dan warna latar belakang.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<h1 style="color: blue;">
    Belajar HTML
</h1>

<h2 style="background-color: yellow; color: red;">
    Materi Heading
</h2>

</body>
</html>
```

**Output:**

```text
Belajar HTML
```

Judul pertama ditampilkan dengan tulisan berwarna biru. Judul kedua ditampilkan dengan tulisan merah dan latar belakang kuning.

**Penjelasan:**

Properti `color` digunakan untuk mengubah warna teks heading, sedangkan `background-color` digunakan untuk mengatur warna latar belakang. Kedua properti tersebut dapat diterapkan langsung melalui atribut `style`.

### code snipet 5 – Mengatur Posisi Teks Heading

Heading dapat diatur posisi teksnya menggunakan properti CSS `text-align`. Properti ini digunakan untuk menentukan apakah teks berada di sebelah kiri, tengah, atau kanan.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<h1 style="text-align:center;">
    Judul Tengah
</h1>

<h2 style="text-align:left;">
    Judul Kiri
</h2>

<h3 style="text-align:right;">
    Judul Kanan
</h3>

</body>
</html>
```

**Output:**

```text
                 Judul Tengah

Judul Kiri

                                      Judul Kanan
```

**Penjelasan:**

Properti `text-align` digunakan untuk mengatur posisi teks. Nilai `center` membuat teks berada di tengah, `left` membuat teks berada di sebelah kiri, dan `right` membuat teks berada di sebelah kanan. Pengaturan ini membantu menyesuaikan tampilan heading dengan desain halaman web.

## Security and Privacy

Penggunaan HTML Headings berkaitan dengan keamanan, aksesibilitas, dan kenyamanan pengguna dalam mengakses informasi pada halaman web. Heading sendiri tidak digunakan untuk menyimpan atau mengolah data pribadi, tetapi penyusunannya dapat memengaruhi cara pengguna memahami dan menavigasi halaman.

Beberapa hal yang perlu diperhatikan adalah:

1. **Aksesibilitas:** Gunakan heading sesuai tingkatannya agar pengguna teknologi pembaca layar dapat memahami struktur halaman dengan lebih mudah.
2. **Struktur Informasi:** Susun judul dan subjudul secara berurutan agar hubungan antarbagian dapat dikenali dengan jelas.
3. **Penggunaan Semantic HTML:** Gunakan tag heading sesuai fungsinya, bukan hanya untuk memperbesar atau mempertebal teks.
4. **Keterbacaan:** Pilih judul yang singkat dan menggambarkan isi bagian agar pengguna mudah menemukan informasi.
5. **Penggunaan Atribut:** Hindari penggunaan atribut yang tidak diperlukan agar kode HTML tetap sederhana dan mudah dikelola.

Penggunaan heading yang benar dapat membantu meningkatkan aksesibilitas halaman web dan memberikan pengalaman yang lebih baik bagi pengunjung.

## Technical Summary

Secara teknis, HTML Headings merupakan elemen HTML yang digunakan untuk membentuk hierarki judul dalam dokumen web.

Beberapa hal teknis yang perlu diketahui:

- HTML menyediakan enam elemen heading, yaitu `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<h5>`, dan `<h6>`.
- `<h1>` merupakan heading dengan tingkat kepentingan paling tinggi.
- `<h6>` merupakan heading dengan tingkat kepentingan paling rendah.
- Setiap heading memiliki ukuran teks bawaan yang ditentukan oleh browser.
- Browser memberikan margin secara otomatis sebelum dan sesudah elemen heading.
- Ukuran dan tampilan heading dapat diubah menggunakan CSS.
- Atribut `style` dapat digunakan untuk mengatur tampilan secara langsung.
- Heading membantu menyusun struktur dan hierarki konten halaman.
- Mesin pencari dapat menggunakan heading untuk memahami struktur halaman.
- Teknologi pembaca layar dapat memanfaatkan heading sebagai alat navigasi.

Heading sebaiknya digunakan berdasarkan struktur informasi, bukan hanya untuk mengatur ukuran tulisan. Jika ingin mengubah ukuran teks tanpa mengubah tingkat kepentingan judul, gunakan properti CSS seperti `font-size`.

## Spesifications

Spesifikasi teknis HTML Headings meliputi:

1. **Nama Teknologi:** HTML Headings.
2. **Bahasa:** HyperText Markup Language (HTML).
3. **Elemen:** `<h1>` sampai `<h6>`.
4. **Fungsi Utama:** Membuat judul dan subjudul pada halaman web.
5. **Jumlah Tingkatan:** Enam tingkatan heading.
6. **Tingkatan Tertinggi:** `<h1>`.
7. **Tingkatan Terendah:** `<h6>`.
8. **Pengaturan Tampilan:** Dapat menggunakan CSS.
9. **Atribut Pendukung:** Mendukung atribut global HTML, seperti `id`, `class`, `style`, dan `title`.
10. **Standar:** Termasuk elemen standar HTML yang digunakan untuk menyusun struktur dokumen.

## Compability

Elemen HTML Headings didukung oleh berbagai browser modern. Tag `<h1>` hingga `<h6>` dapat digunakan untuk menampilkan judul dan subjudul pada halaman web tanpa memerlukan tambahan library atau plugin.

| Browser | Dukungan HTML Headings |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |
| Internet Explorer | Didukung |

HTML Headings juga dapat digunakan bersama teknologi lain, seperti:

| Teknologi | Hubungan dengan HTML Headings |
|---|---|
| CSS | Mengatur ukuran, warna, jenis huruf, dan posisi heading. |
| JavaScript | Mengakses serta mengubah elemen heading secara dinamis. |
| Search Engine | Membantu memahami struktur dan isi halaman web. |
| Screen Reader | Membantu pengguna menavigasi bagian-bagian halaman melalui heading. |

Dengan dukungan tersebut, HTML Headings dapat digunakan pada berbagai lingkungan pengembangan web. Penggunaan heading yang terstruktur juga membantu meningkatkan aksesibilitas dan kemudahan navigasi halaman.

## Reference

World Wide Web Consortium. (n.d.). *Headings*. Web Accessibility Initiative. https://www.w3.org/WAI/tutorials/page-structure/headings/
