---
date: 2026-12-26T20:20:00+07:00
title: "HTML SVG"
group: "HTML"
sorts: 14
terms: "programing"
owner: Rio Surya Saputra
description: "Grafik vektor dengan SVG"
---

## General
SVG (*Scalable Vector Graphics*) adalah format grafik vektor berbasis XML yang dapat ditulis langsung di HTML dengan elemen `<svg>`. Karena berbasis vektor, gambarnya tetap tajam saat diperbesar.

- `width` dan `height` mengatur ukuran area gambar.
- Bentuk dasar: `<circle>`, `<rect>`, `<line>`, `<polygon>`, `<ellipse>`, `<path>`, dan `<text>`.
- `fill` mengisi warna, `stroke` mewarnai garis tepi.

## Attribute
- `width`, `height`
- `fill`, `stroke`
- `<circle>`, `<rect>`, `<line>`, `<polygon>`, `<text>`

## Example
> Output berupa tampilan di browser, sehingga dijelaskan dengan kalimat.

### code snipet 1: Lingkaran

```html
<svg width="100" height="100">
  <circle cx="50" cy="50" r="40" stroke="green" stroke-width="4" fill="yellow" />
</svg>
```

**Output:** Lingkaran kuning bergaris tepi hijau.

### code snipet 2: Persegi panjang bersudut tumpul

```html
<svg width="220" height="110">
  <rect x="10" y="10" rx="15" ry="15" width="200" height="90" fill="skyblue" />
</svg>
```

**Output:** Persegi panjang biru muda dengan sudut membulat.

### code snipet 3: Segitiga

```html
<svg width="120" height="110">
  <polygon points="60,10 110,100 10,100" fill="orange" />
</svg>
```

**Output:** Segitiga berwarna oranye.

### code snipet 4: Garis

```html
<svg width="200" height="100">
  <line x1="10" y1="10" x2="190" y2="90" stroke="red" stroke-width="3" />
</svg>
```

**Output:** Garis merah miring dari kiri atas ke kanan bawah.

### code snipet 5: Teks

```html
<svg width="220" height="50">
  <text x="10" y="35" font-size="24" fill="purple">Halo SVG</text>
</svg>
```

**Output:** Tulisan "Halo SVG" berwarna ungu.

## Security and Privacy
File SVG dapat memuat skrip; bersihkan SVG unggahan pengguna sebelum ditampilkan.

## Technical Summary
Grafik tetap tajam di berbagai ukuran dan tiap elemennya menjadi bagian DOM.

## Spesifications
Standar SVG dari W3C.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| CSS | dapat mengatur tampilan |
| JavaScript | dapat memanipulasi elemen |
| Browser modern | didukung |
| Canvas | alternatif berbasis piksel |

## Reference
- W3Schools. (2026). *HTML SVG*. https://www.w3schools.com/html/html5_svg.asp
