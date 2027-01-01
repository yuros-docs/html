---
date: 2026-12-26T04:33:00+07:00
title: "HTML Colors - HSL"
group: "html"
sorts: 15
terms: "Markup / Web Technology"
owner: Noya Shafana Meshia Ave
description: "Documentation on using HTML and CSS colors with HSL and HSLA formats to control hue, saturation, lightness, and transparency."
---

## General

Dokumentasi ini menjelaskan penggunaan model warna HSL (Hue, Saturation, Lightness) dan HSLA (Hue, Saturation, Lightness, Alpha) pada HTML dan CSS. Model warna ini digunakan untuk mengatur warna teks, latar belakang, tingkat kecerahan, saturasi, serta transparansi elemen pada halaman web.

## Attribute

- **Judul:** HTML Colors - HSL
- **Bahasa:** HTML dan CSS
- **Standar:** HTML5 dan CSS Color Module
- **Topik:** Pengaturan warna menggunakan HSL dan HSLA
- **Properti CSS:** color dan background-color
- **Format warna:** hsl(h, s%, l%) dan hsla(h, s%, l%, a)
- **Output:** Tampilan warna pada elemen HTML.
- **Penulis:** Noya Shafana Meshia Ave
- **Tanggal:** 26 Desember 2026

## Example

Latihan 1–5 berikut menunjukkan penerapan HSL dan HSLA untuk mengatur warna pada elemen HTML.

### Code Snippet 1: Basic HSL Colors

```html
<h2 style="color: hsl(350, 80%, 60%);">
    Belajar HTML HSL
</h2>

<p style="background-color: hsl(120, 50%, 50%);">
    Contoh warna hijau
</p>
```

**Output:**

```text
Judul: teks berwarna merah muda.
Paragraf: latar belakang berwarna hijau.
```

### Code Snippet 2: Hue

```html
<p style="color: hsl(0, 100%, 50%);">
    Warna merah
</p>

<p style="color: hsl(120, 100%, 25%);">
    Warna hijau
</p>

<p style="color: hsl(240, 100%, 50%);">
    Warna biru
</p>
```

**Output:**

```text
Warna merah: teks merah.
Warna hijau: teks hijau tua.
Warna biru: teks biru.
```

### Code Snippet 3: Saturation

```html
<p style="background-color: hsl(240, 100%, 70%);">
    Saturation 100%
</p>

<p style="background-color: hsl(240, 50%, 70%);">
    Saturation 50%
</p>

<p style="background-color: hsl(240, 0%, 70%);">
    Saturation 0%
</p>
```

**Output:**

```text
Saturation 100%: biru lebih kuat.
Saturation 50%: biru lebih kusam.
Saturation 0%: abu-abu.
```

### Code Snippet 4: Lightness

```html
<p style="background-color: hsl(120, 60%, 30%); color: white;">
    Lightness 30%
</p>

<p style="background-color: hsl(120, 60%, 60%);">
    Lightness 60%
</p>

<p style="background-color: hsl(120, 60%, 90%);">
    Lightness 90%
</p>
```

**Output:**

```text
Lightness 30%: hijau gelap.
Lightness 60%: hijau lebih terang.
Lightness 90%: hijau sangat terang.
```

### Code Snippet 5: HSLA Transparency

```html
<p style="background-color: hsla(30, 100%, 50%, 1);">
    Alpha 1
</p>

<p style="background-color: hsla(30, 100%, 50%, 0.5);">
    Alpha 0.5
</p>

<p style="background-color: hsla(30, 100%, 50%, 0.2);">
    Alpha 0.2
</p>
```

**Output:**

```text
Alpha 1: oranye tanpa transparansi.
Alpha 0.5: oranye dengan transparansi 50%.
Alpha 0.2: oranye dengan transparansi 80%.
```

## Security and Privacy

- Penggunaan HSL dan HSLA tidak menimbulkan risiko privasi secara langsung.
- Pastikan kombinasi warna teks dan latar belakang memiliki kontras yang cukup agar mudah dibaca.
- Hindari penggunaan warna yang terlalu mirip untuk membedakan informasi penting.
- Jangan menjadikan warna sebagai satu-satunya penanda informasi karena pengguna dengan gangguan penglihatan warna mungkin kesulitan membedakannya.

## Technical Summary

- **HSL**: Model warna yang terdiri dari Hue, Saturation, dan Lightness.
- **Hue**: Menentukan jenis warna berdasarkan sudut 0–360 derajat.
- **Saturation**: Menentukan tingkat intensitas warna dalam persentase 0–100%.
- **Lightness**: Menentukan tingkat kecerahan warna dalam persentase 0–100%.
- **HSLA**: Format warna HSL yang ditambahkan komponen Alpha untuk mengatur transparansi.
- **Alpha**: Menentukan tingkat opasitas dengan rentang 0–1. Nilai 1 berarti tidak transparan, sedangkan nilai 0 berarti sepenuhnya transparan.
- **color**: Properti CSS untuk mengatur warna teks.
- **background-color**: Properti CSS untuk mengatur warna latar belakang elemen.

## Specifications

- **Standar:** HTML5 dan CSS Color Module
- **Bahasa:** HTML dan CSS
- **Format warna:** HSL dan HSLA
- **Properti utama:** color dan background-color
- **Rentang Hue:** 0–360 derajat.
- **Rentang Saturation:** 0–100%.
- **Rentang Lightness:** 0–100%.
- **Rentang Alpha:** 0–1.
- **Lingkungan:** Browser yang mendukung CSS modern.

## Compatibility

| Teknologi/Versi | Status | Catatan |
|---|---|---|
| HTML5 | Kompatibel | Menggunakan CSS untuk pengaturan warna elemen. |
| CSS3 | Kompatibel | Mendukung format HSL dan HSLA. |
| Google Chrome | Kompatibel | Mendukung HSL dan HSLA. |
| Mozilla Firefox | Kompatibel | Mendukung HSL dan HSLA. |
| Safari | Kompatibel | Mendukung HSL dan HSLA. |
| Microsoft Edge | Kompatibel | Mendukung HSL dan HSLA. |

## Reference

- MDN Web Docs. (n.d.). *hsl()*. https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/hsl
- W3Schools. (n.d.). *HTML colors HSL*. https://www.w3schools.com/html/html_colors_hsl.asp
