---
date: 2026-12-28T09:00:00+07:00
title: "HTML SVG Code Challenge"
group: "HTML SVG"
sorts: 116
terms: "markup language"
owner: Leon Razan Armani
description: "Walkthrough and official solution for the HTML SVG code challenge (drawing circle and rectangle shapes) along with 5 SVG code examples and outputs."
---

## General

Halaman *HTML SVG Code Challenge* menguji pemahaman grafis vektor **SVG (*Scalable Vector Graphics*)** yang disematkan langsung di dalam dokumen HTML. Karena berbasis vektor XML, bentuk-bentuk SVG dapat diperbesar atau diperkecil ke ukuran berapa pun tanpa kehilangan ketajaman kualitas.

### Instruksi Tantangan (Challenge: Draw SVG Shapes)

Di dalam editor, selesaikan ketiga langkah berikut:
1. Tambahkan elemen `<svg>` dengan atribut `width="200"` dan `height="200"`.
2. Gambarlah sebuah lingkaran (`<circle>`) dengan `cx="100"`, `cy="80"`, `r="50"`, dan `fill="red"`.
3. Gambarlah sebuah persegi panjang (`<rect>`) dengan `x="50"`, `y="140"`, `width="100"`, `height="40"`, dan `fill="blue"`.

### Kode Awal (Starter Code)

```html
<!DOCTYPE html>
<html>
<body>

<h1>SVG Shapes</h1>

<!-- Add SVG here -->

</body>
</html>
```

### Solusi Resmi (Solution) & Pembahasan

```html
<!DOCTYPE html>
<html>
<body>

<h1>SVG Shapes</h1>

<svg width="200" height="200">
  <circle cx="100" cy="80" r="50" fill="red" />
  <rect x="50" y="140" width="100" height="40" fill="blue" />
</svg>

</body>
</html>
```

Elemen `<svg width="200" height="200">` membuat kanvas vektor `200 × 200` piksel. `<circle>` menggambar lingkaran merah berpusat di `(100, 80)` berjari-jari `50`, sementara `<rect>` menggambar persegi panjang biru mulai dari `(50, 140)` selebar `100` dan setinggi `40` tepat di bawahnya.

## Attribute

Ringkasan elemen bentuk SVG beserta atribut koordinat dan gayanya:

| Elemen / Atribut SVG | Deskripsi |
| :--- | :--- |
| `<svg width="..." height="...">` | Wadah kanvas grafis vektor SVG di dalam HTML |
| `<circle cx="..." cy="..." r="...">` | Lingkaran dengan titik pusat `(cx, cy)` dan jari-jari `r` |
| `<rect x="..." y="..." width="..." height="..." rx="..." ry="...">` | Persegi panjang dengan posisi `(x, y)`, ukuran, dan radius sudut opsional (`rx`, `ry`) |
| `<ellipse cx="..." cy="..." rx="..." ry="...">` | Elips dengan jari-jari horizontal `rx` dan vertikal `ry` |
| `<line x1="..." y1="..." x2="..." y2="...">` | Garis lurus dari titik `(x1, y1)` ke `(x2, y2)` |
| `<polygon points="x1,y1 x2,y2 ...">` | Bangun poligon tertutup dari daftar koordinat titik |
| `<text x="..." y="...">` | Teks vektor di dalam kanvas SVG |
| `<defs>` & `<linearGradient>` | Definisi efek yang dapat digunakan ulang (seperti gradasi warna) |
| `fill`, `stroke`, `stroke-width`, `fill-opacity` | Atribut pewarnaan isi, garis tepi, ketebalan garis, dan transparansi |

## Example

### code snipet 1

**Lingkaran dengan Garis Tepi (`<circle>`, `stroke`, dan `stroke-width`)**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <svg width="160" height="160">
    <circle cx="80" cy="80" r="65" fill="#fef08a" stroke="#16a34a" stroke-width="5" />
    <circle cx="80" cy="80" r="25" fill="#dc2626" />
  </svg>
</body>
</html>
```

Output:
```text
Kanvas SVG 160x160 px menampilkan lingkaran besar kuning muda berjari-jari 65 px dengan garis tepi hijau 5 px, dan lingkaran merah lebih kecil berjari-jari 25 px tepat di pusatnya (80, 80).
```

### code snipet 2

**Persegi Panjang Bersudut Membulat (`<rect>` dengan `rx` dan `ry`)**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <svg width="240" height="120">
    <rect x="20" y="20" width="200" height="80" rx="18" ry="18"
          fill="#2563eb" fill-opacity="0.85" stroke="#1e3a8a" stroke-width="3" />
  </svg>
</body>
</html>
```

Output:
```text
Kanvas SVG 240x120 px menampilkan persegi panjang 200x80 px di (20, 20) bersudut membulat (radius 18 px), berwarna biru semi-transparan (85%) dengan garis tepi biru tua setebal 3 px.
```

### code snipet 3

**Menggambar Segitiga (`<polygon>`) dan Garis (`<line>`)**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <svg width="220" height="160">
    <polygon points="110,15 40,125 180,125" fill="#22c55e" stroke="#14532d" stroke-width="3" />
    <line x1="20" y1="140" x2="200" y2="140" stroke="#334155" stroke-width="4" />
  </svg>
</body>
</html>
```

Output:
```text
Kanvas SVG 220x160 px menampilkan segitiga sama kaki hijau (puncak di 110,15) bergaris tepi hijau tua, diikuti garis lurus horizontal abu-abu gelap di bawah alasnya pada y=140.
```

### code snipet 4

**Logo Sederhana Memadukan `<ellipse>` dan `<text>`**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <svg width="260" height="120">
    <ellipse cx="130" cy="60" rx="110" ry="45" fill="#7c3aed" />
    <text x="130" y="68" fill="#ffffff" font-size="26" font-family="Verdana" text-anchor="middle">
      W3SVG
    </text>
  </svg>
</body>
</html>
```

Output:
```text
Kanvas SVG 260x120 px menampilkan elips ungu (lebar 220 px, tinggi 90 px) di tengah kanvas dengan teks putih "W3SVG" (Verdana 26 px) rata tengah.
```

### code snipet 5

**Efek Gradasi Warna Linier (`<defs>` dan `<linearGradient>`)**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <svg width="300" height="100">
    <defs>
      <linearGradient id="gradBiruUngu" x1="0%" y1="0%" x2="100%" y2="0%">
        <stop offset="0%" stop-color="#06b6d4" />
        <stop offset="100%" stop-color="#6366f1" />
      </linearGradient>
    </defs>
    <rect x="10" y="10" width="280" height="80" rx="12" fill="url(#gradBiruUngu)" />
    <text x="150" y="57" fill="#ffffff" font-size="20" font-family="Arial" text-anchor="middle">
      Banner Gradasi SVG
    </text>
  </svg>
</body>
</html>
```

Output:
```text
Kanvas SVG 300x100 px menampilkan banner persegi panjang sudut melengkung (280x80 px) bergradasi cyan (#06b6d4) ke indigo (#6366f1) dengan teks putih "Banner Gradasi SVG" tepat di tengah.
```

## Security and Privacy

- **Risiko XSS pada file SVG unggahan pengguna:** Karena SVG merupakan dokumen XML yang secara teknis dapat memuat tag `<script>` maupun *event handler* seperti `onload`, **jangan merender SVG mentah dari unggahan pengguna langsung secara inline** tanpa sanitasi ketat (misalnya DOMPurify) atau tampilkan melalui tag `<img>` (yang menonaktifkan skrip).
- **Batasi referensi eksternal:** File SVG dapat memuat referensi eksternal (`<image href="...">` atau `xlink:href`) yang berpotensi melacak IP pengguna jika dirender langsung; terapkan *Content Security Policy (CSP)* yang ketat.

## Technical Summary

SVG mendeskripsikan grafis dua dimensi dalam bentuk pohon DOM vektor XML yang dapat di-style dengan CSS dan dimanipulasi dengan JavaScript. Berbeda dengan `<canvas>` yang berbasis piksel (*bitmap*), setiap elemen SVG mempertahankan struktur objeknya sehingga tetap tajam pada layar beresolusi tinggi (Retina/4K) dan ramah aksesibilitas.

## Spesifications

- **Standar:** W3C Scalable Vector Graphics (SVG) 1.1 (Second Edition) dan W3C SVG 2 Candidate Recommendation.
- **Integrasi HTML:** WHATWG HTML Living Standard — *Inline SVG in HTML5*.

## Compability

| Browser | Dukungan Inline `<svg>` | Keterangan |
| :--- | :--- | :--- |
| Chrome | 4+ | Didukung penuh termasuk gradasi & animasi |
| Edge | 12+ | Didukung penuh |
| Firefox | 3+ | Didukung penuh |
| Safari | 3.2+ | Didukung penuh |
| Opera | 9+ | Didukung penuh |

## Reference

- W3Schools. (n.d.). *HTML SVG Code Challenge*. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_challenges_svg.asp
