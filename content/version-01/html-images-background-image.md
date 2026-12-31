---
date: 2026-12-29T09:00:00+07:00
title: "HTML Background Images"
group: "HTML"
sorts: 48
terms: "mrkup"
owner: Insan Muliananda Hafiizh
description: "Guide to adding and styling HTML background images on elements and pages using CSS properties, with five extra examples."
---

# HTML Background Images

## General
Gambar latar belakang (*background image*) dapat ditambahkan ke hampir semua elemen HTML maupun ke seluruh halaman menggunakan atribut HTML `style` dan properti CSS `background-image`.

## Attribute
| Properti / Atribut | Pengertian |
|---|---|
| `style` | Atribut HTML untuk menambahkan gaya CSS secara *inline* pada elemen |
| `<style>` | Elemen HTML untuk menuliskan aturan CSS internal di dalam `<head>` |
| `background-image` | Properti CSS untuk menentukan gambar latar belakang pada elemen atau halaman |
| `background-repeat` | Properti CSS untuk mengatur pengulangan gambar latar belakang (misalnya `no-repeat`) |
| `background-size` | Properti CSS untuk mengatur ukuran gambar latar belakang (misalnya `cover` atau `100% 100%`) |
| `background-attachment` | Properti CSS untuk mengatur apakah gambar latar tetap diam (`fixed`) atau ikut bergulir |

## Example

### 1. Background Image pada Elemen HTML (Atribut `style`)
Untuk menambahkan gambar latar belakang pada elemen HTML seperti `<p>`, gunakan atribut `style` dan properti CSS `background-image`.

#### Contoh asli
```html
<p style="background-image: url('img_girl.jpg');">
```

#### 5 contoh tambahan
**1.**
```html
<p style="background-image: url('pemandangan.jpg');">
```

**2.**
```html
<div style="background-image: url('banner.png');">
```

**3.**
```html
<section style="background-image: url('tekstur.jpg');">
```

**4.**
```html
<header style="background-image: url('langit.jpg');">
```

**5.**
```html
<article style="background-image: url('kertas.png');">
```

### 2. Background Image pada Elemen HTML (Elemen `<style>`)
Gambar latar belakang pada elemen `<p>` juga dapat diatur di dalam elemen `<style>` pada bagian `<head>`.

#### Contoh asli
```html
<style>
p {
  background-image: url('img_girl.jpg');
}
</style>
```

#### 5 contoh tambahan
**1.**
```html
<style>
p {
  background-image: url('awan.jpg');
}
</style>
```

**2.**
```html
<style>
div {
  background-image: url('kayu.jpg');
}
</style>
```

**3.**
```html
<style>
section {
  background-image: url('pantai.png');
}
</style>
```

**4.**
```html
<style>
header {
  background-image: url('kota.jpg');
}
</style>
```

**5.**
```html
<style>
article {
  background-image: url('daun.jpg');
}
</style>
```

### 3. Background Image pada Seluruh Halaman (`<body>`)
Jika ingin seluruh halaman memiliki gambar latar belakang, tentukan properti `background-image` pada elemen `<body>`.

#### Contoh asli
```html
<style>
body {
  background-image: url('img_girl.jpg');
}
</style>
```

#### 5 contoh tambahan
**1.**
```html
<style>
body {
  background-image: url('gunung.jpg');
}
</style>
```

**2.**
```html
<style>
body {
  background-image: url('hutan.png');
}
</style>
```

**3.**
```html
<style>
body {
  background-image: url('kampus.jpg');
}
</style>
```

**4.**
```html
<style>
body {
  background-image: url('abstrak.jpg');
}
</style>
```

**5.**
```html
<style>
body {
  background-image: url('malam.png');
}
</style>
```

### 4. Background Repeat (Pengulangan Gambar Otomatis)
Jika ukuran gambar latar belakang lebih kecil dari elemen, gambar akan mengulang dirinya sendiri secara horizontal dan vertikal hingga memenuhi elemen.

#### Contoh asli
```html
<style>
body {
  background-image: url('example_img_girl.jpg');
}
</style>
```

#### 5 contoh tambahan
**1.**
```html
<style>
body {
  background-image: url('ikon_kecil.png');
}
</style>
```

**2.**
```html
<style>
body {
  background-image: url('pola_batik.jpg');
}
</style>
```

**3.**
```html
<style>
body {
  background-image: url('bintang_kecil.png');
}
</style>
```

**4.**
```html
<style>
body {
  background-image: url('ubin.jpg');
}
</style>
```

**5.**
```html
<style>
body {
  background-image: url('logo_mini.png');
}
</style>
```

### 5. Menghindari Background Repeat (`background-repeat: no-repeat`)
Untuk mencegah gambar latar belakang berulang, atur properti `background-repeat` menjadi `no-repeat`.

#### Contoh asli
```html
<style>
body {
  background-image: url('example_img_girl.jpg');
  background-repeat: no-repeat;
}
</style>
```

#### 5 contoh tambahan
**1.**
```html
<style>
body {
  background-image: url('logo.png');
  background-repeat: no-repeat;
}
</style>
```

**2.**
```html
<style>
body {
  background-image: url('foto_profil.jpg');
  background-repeat: no-repeat;
}
</style>
```

**3.**
```html
<style>
body {
  background-image: url('ilustrasi.png');
  background-repeat: no-repeat;
}
</style>
```

**4.**
```html
<style>
body {
  background-image: url('stempel.png');
  background-repeat: no-repeat;
}
</style>
```

**5.**
```html
<style>
body {
  background-image: url('poster.jpg');
  background-repeat: no-repeat;
}
</style>
```

### 6. Background Cover (`background-size: cover` dan `background-attachment: fixed`)
Untuk membuat gambar latar belakang menutupi seluruh elemen tanpa terdistorsi/tertarik (proporsi asli tetap terjaga), atur `background-size: cover` dan `background-attachment: fixed`.

#### Contoh asli
```html
<style>
body {
  background-image: url('img_girl.jpg');
  background-repeat: no-repeat;
  background-attachment: fixed;
  background-size: cover;
}
</style>
```

#### 5 contoh tambahan
**1.**
```html
<style>
body {
  background-image: url('pemandangan_alam.jpg');
  background-repeat: no-repeat;
  background-attachment: fixed;
  background-size: cover;
}
</style>
```

**2.**
```html
<style>
body {
  background-image: url('gedung.jpg');
  background-repeat: no-repeat;
  background-attachment: fixed;
  background-size: cover;
}
</style>
```

**3.**
```html
<style>
body {
  background-image: url('danau.jpg');
  background-repeat: no-repeat;
  background-attachment: fixed;
  background-size: cover;
}
</style>
```

**4.**
```html
<style>
body {
  background-image: url('langit_biru.png');
  background-repeat: no-repeat;
  background-attachment: fixed;
  background-size: cover;
}
</style>
```

**5.**
```html
<style>
body {
  background-image: url('perpustakaan.jpg');
  background-repeat: no-repeat;
  background-attachment: fixed;
  background-size: cover;
}
</style>
```

### 7. Background Stretch (`background-size: 100% 100%`)
Jika ingin gambar latar belakang merenggang (*stretch*) menyesuaikan seluruh ukuran elemen saat ukuran jendela browser diubah, atur `background-size` menjadi `100% 100%`.

#### Contoh asli
```html
<style>
body {
  background-image: url('img_girl.jpg');
  background-repeat: no-repeat;
  background-attachment: fixed;
  background-size: 100% 100%;
}
</style>
```

#### 5 contoh tambahan
**1.**
```html
<style>
body {
  background-image: url('gradasi.jpg');
  background-repeat: no-repeat;
  background-attachment: fixed;
  background-size: 100% 100%;
}
</style>
```

**2.**
```html
<style>
body {
  background-image: url('bingkai.png');
  background-repeat: no-repeat;
  background-attachment: fixed;
  background-size: 100% 100%;
}
</style>
```

**3.**
```html
<style>
body {
  background-image: url('latar_biru.jpg');
  background-repeat: no-repeat;
  background-attachment: fixed;
  background-size: 100% 100%;
}
</style>
```

**4.**
```html
<style>
body {
  background-image: url('tekstur_kertas.jpg');
  background-repeat: no-repeat;
  background-attachment: fixed;
  background-size: 100% 100%;
}
</style>
```

**5.**
```html
<style>
body {
  background-image: url('spanduk.png');
  background-repeat: no-repeat;
  background-attachment: fixed;
  background-size: 100% 100%;
}
</style>
```

## Security and Privacy
Pastikan sumber URL gambar berasal dari server tepercaya dan menggunakan HTTPS agar tidak memicu peringatan konten campuran (*mixed content*). Jangan menyimpan informasi sensitif di dalam gambar publik.

## Technical Summary
Secara bawaan, `background-image` mengulang gambar secara horizontal dan vertikal jika gambar lebih kecil dari elemen. Kombinasi `background-repeat: no-repeat`, `background-attachment: fixed`, dan `background-size` (`cover` atau `100% 100%`) mengatur cara gambar menyesuaikan ukuran layar atau elemen.

## Specifications
Mengacu pada standar HTML dan CSS Backgrounds and Borders Module (W3C).

## Compability
| Lingkungan / Platform | Status Kompatibilitas |
|---|---|
| Browser Web Modern (Desktop & Seluler) | Didukung penuh (`background-image`, `background-repeat`, `background-attachment`, `background-size`) |

## Reference
W3Schools HTML Background Images: https://www.w3schools.com/html/html_images_background.asp
