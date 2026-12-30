---
date: 2026-12-29T09:08:00+07:00
title: "HTML Text Formatting"
group: "html"
sorts: 1
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for HTML text formatting elements including b, strong, i, em, mark, small, del, ins, sub, and sup with semantic guidance and examples."
---

## General
HTML menyediakan elemen pemformatan teks untuk menandai makna atau presentasi khusus pada potongan teks, seperti `<b>`, `<strong>`, `<i>`, `<em>`, `<mark>`, `<small>`, `<del>`, `<ins>`, `<sub>`, dan `<sup>`. Elemen seperti `<strong>` dan `<em>` membawa penekanan semantik (dan dapat memengaruhi pembaca layar), sedangkan `<b>` serta `<i>` lebih menekankan gaya visual atau suara/istilah alternatif.

## Attribute

| Elemen | Kategori | Deskripsi |
| :--- | :--- | :--- |
| `<b>` | Formatting Element | Teks tebal tanpa penekanan kepentingan tambahan. |
| `<strong>` | Semantic Element | Teks dengan kepentingan kuat (umumnya tampil tebal). |
| `<i>` | Formatting Element | Teks dalam suara, istilah teknis, frasa asing, atau nuansa berbeda (umumnya miring). |
| `<em>` | Semantic Element | Teks berpenekanan (umumnya miring dan diberi tekanan vokal oleh pembaca layar). |
| `<mark>` | Semantic Element | Teks yang ditandai atau di-*highlight*. |
| `<small>` | Formatting Element | Teks berukuran lebih kecil. |
| `<del>` | Edit Element | Teks yang dihapus dari dokumen (umumnya bergaris coret). |
| `<ins>` | Edit Element | Teks yang disisipkan ke dokumen (umumnya bergaris bawah). |
| `<sub>` | Formatting Element | Teks subskrip (misalnya rumus kimia seperti `H2O`). |
| `<sup>` | Formatting Element | Teks superskrip (misalnya catatan kaki). |

## Example

### 1. Perbandingan `<b>` dan `<strong>`
Membedakan teks tebal biasa dengan penekanan kepentingan.

```html
<p><b>This text is bold</b></p>
<p><strong>This text is important!</strong></p>
```

### 2. Perbandingan `<i>` dan `<em>`
Menampilkan gaya miring untuk istilah alternatif serta penekanan semantik.

```html
<p><i>This text is italic</i></p>
<p><em>This text is emphasized</em></p>
```

### 3. Penandaan `<mark>` dan Ukuran `<small>`
Menyorot kata kunci dan mengecilkan catatan sekunder.

```html
<p>Do not forget to buy <mark>milk</mark> today.</p>
<small>This is some smaller text.</small>
```

### 4. Perubahan Revisi dengan `<del>` dan `<ins>`
Menunjukkan teks yang dihapus dan digantikan dalam dokumen.

```html
<p>My favorite color is <del>blue</del> <ins>red</ins>.</p>
```

### 5. Subskrip `<sub>` dan Superskrip `<sup>`
Menyusun notasi kimia dan catatan kaki.

```html
<p>Chemical formula: H<sub>2</sub>O</p>
<p>Reference note: WWW<sup>[1]</sup></p>
```

## Security and Privacy
Pastikan konten yang dimasukkan ke dalam elemen pemformatan HTML (terutama bila berasal dari input pengguna) sudah disanitasi agar tidak menyisipkan skrip berbahaya atau atribut *event* yang tidak diinginkan.

## Technical Summary
Elemen pemformatan teks HTML dipetakan ke node inline pada DOM dan menggunakan *default user-agent stylesheet* (seperti `font-weight`, `font-style`, `vertical-align`, `text-decoration`) yang dapat disesuaikan lebih lanjut melalui CSS.

## Spesifications
HTML Living Standard (WHATWG) — Text-level semantics (`b`, `strong`, `i`, `em`, `mark`, `small`, `del`, `ins`, `sub`, `sup`).

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Chrome / Edge | Didukung penuh | Seluruh elemen pemformatan teks standar aktif. |
| Firefox / Safari | Didukung penuh | Perilaku visual dan semantik konsisten. |
| Pembaca Layar / Aksesibilitas | Didukung penuh | `<strong>` dan `<em>` membantu menyampaikan penekanan. |

## Reference
- W3Schools. (n.d.). *HTML Text Formatting*. Retrieved December 29, 2026, from https://www.w3schools.com/html/html_formatting.asp
- MDN Web Docs. (n.d.). *HTML elements reference — Inline text semantics*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/HTML/Element
