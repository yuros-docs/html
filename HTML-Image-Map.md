---
date: 2026-12-27T01:41:00+07:00
title: "HTML Image Maps"
group: "html"
sorts: 1
terms: "programming"
owner: Aylaffaiqa
description: "Terjemahan materi HTML Image Maps beserta contoh penerapan kode dan output-nya."
---

## General

**HTML Image Maps** membahas pembuatan zona interaktif yang dapat diklik pada sebuah gambar menggunakan elemen `<map>` dan satu atau lebih elemen `<area>` yang ditautkan melalui atribut `usemap` pada `<img>`. Bentuk area dapat diatur memakai `rect`, `circle`, `poly`, maupun `default`, serta mendukung navigasi tautan atau pemicu JavaScript.

## Attribute

- **Judul Halaman:** HTML Image Maps
- **Bahasa Pemrograman:** HTML
- **Topik Utama:** `<img>` (`usemap`), `<map>` (`name`), `<area>` (`shape`, `coords`, `alt`, `href`), `onclick`
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Membuat *image map* dasar dengan bentuk persegi panjang (`rect`):

```html
<img src="denah-lab.jpg" alt="Denah Lab" usemap="#labmap">
<map name="labmap">
  <area shape="rect" coords="10,20,180,140" alt="Meja Server" href="server.html">
</map>
```

**Output**

```text
Gambar denah-lab.jpg tampil dengan area persegi panjang (10,20 sampai 180,140) yang mengarah ke server.html.
```

### code snipet 2

Menentukan area klik lingkaran (`circle`) dengan titik pusat dan jari-jari:

```html
<img src="peta-kampus.png" alt="Peta Kampus" usemap="#kampusmap">
<map name="kampusmap">
  <area shape="circle" coords="240,190,36" alt="Perpustakaan" href="perpus.html">
</map>
```

**Output**

```text
Area lingkaran berpusat di (240,190) dengan radius 36px dapat diklik menuju perpus.html.
```

### code snipet 3

Mendefinisikan area poligon (`poly`) untuk kontur yang tidak beraturan:

```html
<img src="nusantara.png" alt="Peta" usemap="#pulau">
<map name="pulau">
  <area shape="poly" coords="120,80,175,90,195,135,145,160,105,125" alt="Wilayah Utara" href="utara.html">
</map>
```

**Output**

```text
Area poligon lima titik pada peta dapat diklik menuju utara.html.
```

### code snipet 4

Menggabungkan beberapa bentuk area (`rect`, `circle`, dan `default`) dalam satu peta:

```html
<img src="studio.jpg" alt="Studio" usemap="#studiomap">
<map name="studiomap">
  <area shape="rect" coords="20,30,160,150" alt="Monitor" href="monitor.html">
  <area shape="circle" coords="220,120,25" alt="Lampu" href="lampu.html">
  <area shape="default" alt="Ruang Utama" href="studio.html">
</map>
```

**Output**

```text
Klik di area monitor membuka monitor.html, lampu membuka lampu.html, dan sisa gambar membuka studio.html.
```

### code snipet 5

Memicu fungsi JavaScript saat area diklik menggunakan `onclick`:

```html
<img src="panel.png" alt="Panel" usemap="#panelmap">
<map name="panelmap">
  <area shape="circle" coords="90,90,30" alt="Tombol Uji" href="#uji" onclick="beriTahu()">
</map>
<script>
  function beriTahu() {
    console.log("Tombol uji diklik");
  }
</script>
```

**Output**

```text
Tombol uji diklik
```

## Security and Privacy

Pastikan nilai `href` pada `<area>` tervalidasi (hindari skema `javascript:` yang tidak tepercaya) dan hindari penyisipan *event handler* inline seperti `onclick` dari input pengguna. Sertakan atribut `alt` yang deskriptif agar pengguna pembaca layar tetap memahami tujuan setiap area klik.

## Technical Summary

Pemetaan koordinat `<area>` bergantung pada dimensi render gambar; jika gambar diskalakan secara responsif tanpa penyesuaian koordinat (misalnya pembaruan `coords` atau *image map* berbasis SVG/CSS), titik klik dapat bergeser dari objek visualnya.

## Spesifications

* **Elemen Utama:** `<img>`, `<map>`, `<area>`
* **Nilai `shape`:** `rect`, `circle`, `poly`, `default`
* **Format `coords`:** `x1,y1,x2,y2` (`rect`), `x,y,r` (`circle`), `x1,y1,x2,y2,...` (`poly`)

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| Browser Modern (Chrome, Firefox, Safari, Edge) | Penuh | Didukung penuh sejak standar HTML klasik |
| Tata Letak Responsif | Terbatas | Koordinat piksel statis memerlukan penskalaan tambahan agar presisi |
| Pembaca Layar & Navigasi Keyboard | Tinggi | Memerlukan atribut `alt` dan tautan/fokus yang valid pada `<area>` |

## Reference

* WHATWG. (2025). *HTML Living Standard: Image maps*. https://html.spec.whatwg.org/
* MDN Web Docs. (2025). *`<map>` & `<area>`*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/HTML/Element/map
* W3Schools. (2025). *HTML image maps*. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_images_imagemap.asp
