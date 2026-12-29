---
date: 2026-12-29T13:07:00+07:00
title: "HTML Styles Code Challenge"
group: "HTML"
sorts: 89
terms: "programing"
owner: Sarah Nabila Rmadhanti
description: "Documentation for the HTML Styles Code Challenge covering inline CSS styling with the style attribute across body, heading, and paragraph elements."
---

## General
HTML Styles Code Challenge menguji pemahaman penerapan gaya visual langsung pada elemen HTML menggunakan atribut `style`[cite: 28]. Tantangan ini meminta pengaturan warna latar belakang `<body>`, warna serta jenis huruf `<h1>`, dan perataan serta ukuran teks `<p>`[cite: 28].

## Attribute
Berikut adalah atribut dan properti CSS *inline* utama yang menjadi fokus pada tantangan ini:
* **`style`**: Atribut global HTML untuk menyisipkan deklarasi CSS langsung pada elemen
* **`background-color`**: Properti CSS untuk mengatur warna latar belakang (contoh: `powderblue`)
* **`color`**: Properti CSS untuk mengatur warna teks (contoh: `blue`)
* **`font-family`**: Properti CSS untuk mengatur jenis huruf (contoh: `verdana`)
* **`text-align`**: Properti CSS untuk mengatur perataan teks (contoh: `center`)
* **`font-size`**: Properti CSS untuk mengatur ukuran teks (contoh: `20px`)[cite: 28]

## Example
Berikut adalah 5 variasi implementasi kode untuk memenuhi instruksi tantangan HTML Styles:

### code snipet 1
Penerapan *inline style* langsung pada `<body>`, `<h1>`, dan `<p>` sesuai seluruh langkah tantangan.

<body style="background-color:powderblue;">
  <h1 style="color:blue;font-family:verdana;">Heading</h1>
  <p style="text-align:center;font-size:20px;">Paragraph</p>
</body>

### code snipet 2
Memisahkan deklarasi properti pada `<h1>` ke beberapa baris agar lebih mudah dibaca.

<h1 style="
  color: blue;
  font-family: verdana;
">Judul Utama</h1>

### code snipet 3
Pengaturan perataan tengah dan ukuran font `20px` pada elemen `<p>` menggunakan *inline style*.

<p style="text-align:center;font-size:20px;">Teks paragraf di tengah.</p>

### code snipet 4
Alternatif nilai warna heksadesimal untuk `powderblue` dan `blue` pada konteks *style attribute*.

<body style="background-color:#b0e0e6;">
  <h1 style="color:#0000ff;font-family:verdana;">Heading</h1>
</body>

### code snipet 5
Penerapan gaya *inline* pada elemen `<p>` yang memuat penekanan teks di dalamnya.

<p style="text-align:center;font-size:20px;"><strong>Catatan:</strong> Gaya diterapkan via atribut style.</p>

## Security and Privacy
Atribut `style` *inline* tidak mengeksekusi skrip secara langsung seperti *event handler* (`onclick`), sehingga risikonya lebih rendah dibanding injeksi JavaScript[cite: 28]. Namun, pada aplikasi yang menerima input CSS dari pengguna, nilai *inline style* tetap perlu disanitasi untuk mencegah kebocoran informasi melalui teknik *CSS exfiltration* atau pembajakan tata letak (*UI redressing*).

## Technical Summary
Instruksi tantangan mengaitkan lima aturan presentasi spesifik ke tiga elemen dasar dokumen: `background-color: powderblue` pada `<body>`, `color: blue` dan `font-family: verdana` pada `<h1>`, serta `text-align: center` dan `font-size: 20px` pada `<p>`[cite: 28]. Penggunaan *inline style* memiliki spesifisitas tinggi dan langsung memengaruhi *render tree* elemen terkait.

## Spesifications
* **Bahasa Markup**: HTML5
* **Mekanisme Styling**: Inline CSS melalui atribut `style`
* **Target Elemen**: `<body>`, `<h1>`, `<p>`
* **Nilai Referensi**: `powderblue`, `blue`, `verdana`, `center`, `20px`[cite: 28]

## Compability
Berikut adalah kompatibilitas penggunaan atribut `style` dan properti terkait dengan teknologi web:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| HTML5 / Browser Modern | Kompatibel | Atribut global `style` didukung penuh di seluruh *browser* |
| CSS Cascade / Specificity | Kompatibel | *Inline style* menimpa aturan *internal* dan *external* yang tidak memakai `!important` |
| Content Security Policy (CSP) | Bergantung Kebijakan | `style-src` yang ketat tanpa `'unsafe-inline'` dapat memblokir *inline style* |
| Email Clients | Kompatibel Sebagian | Umumnya didukung, meski beberapa klien email memfilter properti tertentu |

## Reference
- W3Schools. (n.d.). HTML Styles Code Challenge. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_challenges_styles.asp
- MDN Web Docs. (n.d.). HTML style global attribute. Mozilla. https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/style
  
