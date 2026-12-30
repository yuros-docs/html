---
date: 2026-12-29T09:00:00+07:00
title: "HTML Accessibility Skip Links"
group: "HTML"
sorts: 130
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi skip link untuk aksesibilitas navigasi keyboard"
---

## General

*Skip link* adalah tautan di bagian paling awal halaman yang membawa pengguna langsung ke konten utama. Fitur ini membantu pengguna keyboard agar tidak perlu menekan Tab melewati seluruh menu di setiap halaman.

## Attribute

| Atribut | Penjelasan |
|---|---|
| `href="#main"` | Menunjuk ke elemen tujuan |
| `id="main"` | Penanda elemen tujuan |
| `class="skip-link"` | Nama kelas untuk penataan CSS |
| `:focus` | Gaya saat tautan mendapat fokus |
| `tabindex="-1"` | Membuat elemen bisa difokuskan lewat skrip atau tautan tanpa masuk urutan Tab |

## Example

### code snipet 1

Struktur dasar *skip link*.

```html
<a href="#main">Lewati ke konten utama</a>
<nav><a href="/">Beranda</a></nav>
<main id="main">
  <h1>Katalog</h1>
</main>
```

Output:

```text
1 Lewati ke konten utama -> MAIN
```

### code snipet 2

Menyembunyikan tautan sampai mendapat fokus.

```html
<style>
  .skip-link { position: absolute; top: -50px; }
  .skip-link:focus { top: 10px; }
</style>

<a href="#main" class="skip-link">Lewati</a>
```

Output:

```text
2 sebelum fokus top=-50px
2 saat fokus top=10px true
```

### code snipet 3

Memastikan konten utama dapat menerima fokus.

```html
<main id="main" tabindex="-1">Isi</main>

<script>
  document.getElementById("main").focus();
</script>
```

Output:

```text
3 fokus: main
```

### code snipet 4

Menyediakan lebih dari satu *skip link*.

```html
<a href="#main">Lewati ke konten</a>
<a href="#cari">Lewati ke pencarian</a>
<input id="cari" aria-label="Cari buku">
<main id="main"></main>
```

Output:

```text
4 Lewati ke konten -> MAIN
4 Lewati ke pencarian -> INPUT
```

### code snipet 5

Kesalahan umum: nama tujuan tidak cocok.

```html
<a href="#konten">Lewati</a>
<main id="main"></main>
```

Output:

```text
5 target tidak ditemukan
```

## Security and Privacy

- *Skip link* tidak mengumpulkan data pengguna.
- Arahkan ke bagian di halaman yang sama agar pengguna tidak terbawa ke situs lain.
- Jangan membentuk nilai `href` dari masukan pengguna tanpa validasi.

## Technical Summary

- Letakkan *skip link* sebagai elemen pertama yang bisa difokuskan.
- Nilai `href` harus sama dengan `id` tujuan.
- Jangan gunakan `display: none`, karena tautan tidak akan bisa difokuskan.
- Uji dengan tombol Tab lalu Enter.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | HTML dan CSS |
| Pedoman aksesibilitas | WCAG, kriteria 2.4.1 *Bypass Blocks* |
| Elemen utama | `<a>`, `<main>` |
| Ekstensi file | `.html`, `.css` |

## Compability

| Teknologi | Keterangan |
|---|---|
| Browser modern | Mendukung tautan ke `id` dan `:focus` |
| Pembaca layar | Dapat membacakan dan mengaktifkan tautan |
| Safari (macOS) | Navigasi Tab ke tautan mungkin perlu diaktifkan di pengaturan |
| Framework *single-page app* | Perpindahan fokus perlu diuji karena *routing* dapat memengaruhinya |

## Reference

- W3Schools. (n.d.). *Web accessibility: Skip links*. Retrieved December 29, 2026, from https://www.w3schools.com/html/html_accessibility_skip_links.asp
