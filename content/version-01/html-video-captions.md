---
date: 2026-12-28T09:00:00+07:00
title: "HTML Video Captions"
group: "HTML Video"
sorts: 124
terms: "markup language"
owner: Leon Razan Armani
description: "Guide to adding HTML video captions and subtitles using the track element, WebVTT (.vtt) files, multi-language tracks, and CSS ::cue styling with 5 code examples and outputs."
---

## General

**Video captions** adalah baris teks yang tampil di atas tayangan video saat diputar. Di dalam HTML, *video captions* ditambahkan menggunakan elemen `<track>` yang dihubungkan ke file teks berformat **WebVTT (`.vtt`)**.

*Video captions* sangat membantu penonton yang tuli atau mengalami gangguan pendengaran, penonton yang menonton tanpa suara (misalnya di bus atau perpustakaan), serta penonton yang belum fasih memahami bahasa asli video.

### File WebVTT (The WebVTT File)

**WebVTT (*Web Video Text Tracks*)** adalah file teks biasa berekstensi `.vtt` yang harus disimpan dalam pengodean **UTF-8**. Aturannya: baris pertama wajib diawali kata `WEBVTT`, setiap blok diawali rentang waktu `HH:MM:SS.mmm --> HH:MM:SS.mmm`, baris berikutnya berisi teks *caption*, dan antar blok dipisahkan oleh satu baris kosong:

```vtt
WEBVTT

00:00:00.000 --> 00:00:03.000
This caption shows from 0 to 3 seconds.

00:00:03.000 --> 00:00:06.000
This caption shows from 3 to 6 seconds.

00:00:06.000 --> 00:00:10.000
And this one shows from 6 to 10 seconds.
```

### Elemen `<track>` dan Multi-Bahasa

Letakkan `<track>` di dalam elemen `<video>`, setelah elemen `<source>`. Tambahkan satu elemen `<track>` untuk setiap bahasa (hanya **satu** trek yang boleh memakai atribut `default`), dan pastikan atribut `controls` ada agar pengguna bisa menyalakan/mematikan teks:

```html
<video width="400" controls>
  <source src="mov_bbb.mp4" type="video/mp4">
  <track src="mov_bbb_en.vtt" kind="subtitles" srclang="en" label="English" default>
  <track src="mov_bbb_es.vtt" kind="subtitles" srclang="es" label="Spanish">
</video>
```

### Menata Tampilan Captions dengan `::cue` & Hal Penting

Gunakan *CSS pseudo-element* `::cue` untuk menata tampilan *captions* dengan kontras kuat agar mudah dibaca di segala adegan video:

```css
video::cue {
  background-color: rgba(0, 0, 0, 0.8);
  color: yellow;
  font-size: 18px;
}
```

Pastikan pula *web server* mengirimkan file `.vtt` dengan tipe MIME **`text/vtt`** dan berada pada *origin* yang sama (kecuali diizinkan oleh CORS).

## Attribute

### Atribut Elemen `<track>` dan Referensi Tag

| Tag / Atribut | Fungsi |
| :--- | :--- |
| `<video>` | Mendefinisikan elemen pemutar video atau film |
| `<track>` | Mendefinisikan trek teks (*text tracks*) pada pemutar media |
| `src` | Alamat/URL file `.vtt` |
| `kind` | Jenis trek teks (`captions`, `subtitles`, `descriptions`, `chapters`) |
| `srclang` | Kode bahasa trek teks (misalnya `en`, `es`, `id`) |
| `label` | Nama pilihan bahasa yang ditampilkan di menu *captions* pemutar video |
| `default` | Mengaktifkan trek tersebut secara otomatis sejak video dimulai |

### Nilai Atribut `kind` (`Captions or Subtitles?`)

| Nilai `kind` | Makna / Peruntukan |
| :--- | :--- |
| `captions` | Dialog yang diucapkan beserta keterangan bunyi penting seperti `[door closes]` untuk penonton yang tidak dapat mendengar audio |
| `subtitles` | Terjemahan dialog yang diucapkan untuk penonton yang tidak memahami bahasa asli video |
| `descriptions` | Deskripsi teks tentang adegan visual di layar untuk penonton yang tidak dapat melihat video |
| `chapters` | Judul bab/bagian agar penonton bisa langsung melompat ke segmen video tertentu |

## Example

### code snipet 1

**Membuat File WebVTT Lengkap dengan Keterangan Suara (*Captions*)**

```vtt
WEBVTT

00:00:00.000 --> 00:00:03.500
[musik pembuka lembut]
Selamat datang di kelas Pemrograman Web.

00:00:03.500 --> 00:00:07.000
Hari ini kita membahas cara menambahkan teks keterangan pada video HTML.

00:00:07.000 --> 00:00:10.500
[suara klik mouse]
Perhatikan elemen track di dalam tag video.
```

Output:
```text
Detik 00:00.0 - 00:03.5 : [musik pembuka lembut] / Selamat datang di kelas Pemrograman Web.
Detik 00:03.5 - 00:07.0 : Hari ini kita membahas cara menambahkan teks keterangan pada video HTML.
Detik 00:07.0 - 00:10.5 : [suara klik mouse] / Perhatikan elemen track di dalam tag video.
```

### code snipet 2

**Menyematkan Video dengan Satu Trek *Captions* Aktif Otomatis**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <h3>Video Tutorial HTML</h3>
  <video width="480" controls>
    <source src="kuliah.mp4" type="video/mp4">
    <track src="kuliah_id.vtt" kind="captions" srclang="id" label="Bahasa Indonesia" default>
    Browser Anda tidak mendukung pemutaran video HTML5.
  </video>
</body>
</html>
```

Output:
```text
- Pemutar video lebar 480 px tampil dengan bilah kontrol lengkap (termasuk tombol CC).
- Saat video diputar, teks dari "kuliah_id.vtt" langsung tampil otomatis karena atribut default.
```

### code snipet 3

**Menyediakan *Subtitles* Multi-Bahasa dalam Satu Video**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <video width="500" controls>
    <source src="dokumenter.mp4" type="video/mp4">
    <track src="sub_id.vtt" kind="subtitles" srclang="id" label="Bahasa Indonesia" default>
    <track src="sub_en.vtt" kind="subtitles" srclang="en" label="English">
    <track src="sub_ja.vtt" kind="subtitles" srclang="ja" label="日本語">
  </video>
</body>
</html>
```

Output:
```text
Menu CC / Subtitles menampilkan daftar pilihan:
  [ ] Off
  [✓] Bahasa Indonesia   (aktif otomatis)
  [ ] English
  [ ] 日本語
```

### code snipet 4

**Memadukan Beragam Nilai `kind` (`captions`, `descriptions`, dan `chapters`)**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <video width="520" controls>
    <source src="materi_media.mp4" type="video/mp4">
    <track src="dialog_id.vtt" kind="captions" srclang="id" label="Captions (ID)" default>
    <track src="deskripsi_id.vtt" kind="descriptions" srclang="id" label="Deskripsi Visual">
    <track src="bab.vtt" kind="chapters" srclang="id" label="Daftar Bab">
  </video>
</body>
</html>
```

Output:
```text
- Captions (ID)   : Menampilkan dialog & bunyi langsung di atas video.
- Deskripsi Visual: Dapat dibacakan oleh screen reader bagi pengguna tunanetra.
- Daftar Bab      : Memungkinkan navigasi cepat antar segmen bab di video.
```

### code snipet 5

**Menata Gaya *Captions* Berkontras Tinggi Menggunakan CSS `video::cue`**

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <style>
    video::cue {
      background-color: rgba(0, 0, 0, 0.85);
      color: #fde047;
      font-family: Arial, sans-serif;
      font-size: 20px;
      line-height: 1.4;
    }

    video::cue(b) {
      color: #ffffff;
      text-decoration: underline;
    }
  </style>
</head>
<body>
  <video width="480" controls>
    <source src="demo.mp4" type="video/mp4">
    <track src="demo_id.vtt" kind="captions" srclang="id" label="Indonesia" default>
  </video>
</body>
</html>
```

Output:
```text
Di bagian bawah video muncul kotak captions berlatar hitam semi-transparan (85%) dengan teks kuning cerah 20 px (Arial), serta teks dalam tag <b> tampil putih bergaris bawah.
```

## Security and Privacy

- **Kebijakan *Same-Origin* & CORS:** Browser memblokir pemuatan file `.vtt` dari domain berbeda kecuali elemen `<video>` diberi atribut `crossorigin="anonymous"` dan server penyedia `.vtt` mengirimkan header `Access-Control-Allow-Origin` yang sah.
- **Validasi tipe MIME (`text/vtt`) & sanitasi konten:** Pastikan server mengirim `Content-Type: text/vtt; charset=utf-8` (dengan header `X-Content-Type-Options: nosniff`) serta sanitasi teks `.vtt` yang berasal dari kontribusi pengguna agar tidak menyisipkan tautan/teks berbahaya.

## Technical Summary

*Video captions* HTML5 mengandalkan pasangan elemen `<track>` dan format teks berbasis waktu WebVTT (`.vtt`). Browser memuat file `.vtt` secara sinkron dengan *timeline* pemutar `<video>`, memungkinkan peralihan bahasa secara dinamis, dukungan aksesibilitas (WCAG), dan kustomisasi tampilan menggunakan *pseudo-element* CSS `::cue`.

## Spesifications

- **HTML:** WHATWG HTML Living Standard — *The `track` element* & *Text tracks*.
- **Format Trek Teks:** W3C WebVTT: The Web Video Text Tracks Format (`text/vtt`).
- **Aksesibilitas:** W3C WCAG 2.1 / 2.2 (Kriteria Keberhasilan 1.2.2 Captions).

## Compability

| Browser | Dukungan `<track>` & WebVTT | Dukungan CSS `::cue` |
| :--- | :--- | :--- |
| Chrome | 23+ | 26+ |
| Edge | 12+ | 79+ |
| Firefox | 31+ | 55+ |
| Safari | 6+ | 6+ |
| Opera | 15+ | 15+ |

## Reference

- W3Schools. (n.d.). *HTML Video Captions*. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html5_video_captions.asp
