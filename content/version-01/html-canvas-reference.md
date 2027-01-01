---
date: 2026-12-29T00:19:00+07:00
title: "HTML Canvas"
group: "HTML"
sorts: 146
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Reference overview of HTML Canvas 2D drawing methods and properties used with JavaScript."
---

## General

Elemen `<canvas>` pada HTML menyediakan area gambar berbasis piksel yang dapat dimanipulasi menggunakan JavaScript. Halaman referensi **HTML Canvas** merangkum berbagai properti dan metode dari konteks penggambaran 2D (`getContext("2d")`), seperti pengaturan warna dan gaya (`fillStyle`, `strokeStyle`, `lineWidth`), penggambaran bentuk dasar (`fillRect()`, `strokeRect()`, `arc()`), pembuatan jalur (`beginPath()`, `moveTo()`, `lineTo()`, `stroke()`), serta penggambaran teks (`fillText()`).

## Attribute

* **Gaya & Warna**: `fillStyle`, `strokeStyle`, dan `lineWidth`.

* **Bentuk Persegi**: `fillRect(x, y, width, height)`, `strokeRect()`, dan `clearRect()`.

* **Jalur & Kurva**: `beginPath()`, `moveTo()`, `lineTo()`, `arc()`, `fill()`, dan `stroke()`.

* **Teks**: `font`, `fillText()`, dan `strokeText()`.

## Example

### code snipet 1

Menggambar persegi panjang berisi warna hijau tua menggunakan `fillStyle` dan `fillRect()`.

```
<canvas id="canvas1" width="220" height="120" style="border:1px solid #ccc;"></canvas>
<script>
const c = document.getElementById("canvas1");
const ctx = c.getContext("2d");
ctx.fillStyle = "#2e7d32";
ctx.fillRect(30, 25, 160, 70);
</script>

```

**Output:**
Menampilkan kotak berwarna hijau tua di tengah area kanvas.

### code snipet 2

Menggambar kotak hanya dengan garis tepi (*outline*) menggunakan `strokeStyle`, `lineWidth`, dan `strokeRect()`.

```
<canvas id="canvas2" width="220" height="120" style="border:1px solid #ccc;"></canvas>
<script>
const ctx = document.getElementById("canvas2").getContext("2d");
ctx.strokeStyle = "#1565c0";
ctx.lineWidth = 4;
ctx.strokeRect(40, 20, 140, 80);
</script>

```

**Output:**
Menampilkan bingkai persegi panjang berwarna biru dengan ketebalan garis 4 piksel.

### code snipet 3

Menggambar garis diagonal menggunakan `beginPath()`, `moveTo()`, `lineTo()`, dan `stroke()`.

```
<canvas id="canvas3" width="220" height="120" style="border:1px solid #ccc;"></canvas>
<script>
const ctx = document.getElementById("canvas3").getContext("2d");
ctx.beginPath();
ctx.moveTo(20, 100);
ctx.lineTo(200, 20);
ctx.strokeStyle = "#d84315";
ctx.lineWidth = 3;
ctx.stroke();
</script>

```

**Output:**
Menampilkan satu garis diagonal berwarna oranye kemerahan dari kiri bawah ke kanan atas.

### code snipet 4

Menggambar lingkaran penuh berwarna kuning menggunakan `arc()`.

```
<canvas id="canvas4" width="220" height="120" style="border:1px solid #ccc;"></canvas>
<script>
const ctx = document.getElementById("canvas4").getContext("2d");
ctx.beginPath();
ctx.arc(110, 60, 40, 0, Math.PI * 2);
ctx.fillStyle = "#fbc02d";
ctx.fill();
</script>

```

**Output:**
Menampilkan lingkaran penuh berwarna kuning di bagian tengah kanvas.

### code snipet 5

Menampilkan teks di dalam area kanvas menggunakan properti `font` dan metode `fillText()`.

```
<canvas id="canvas5" width="260" height="100" style="border:1px solid #ccc;"></canvas>
<script>
const ctx = document.getElementById("canvas5").getContext("2d");
ctx.font = "20px Arial";
ctx.fillStyle = "#333333";
ctx.fillText("Belajar Canvas 2D", 40, 58);
</script>

```

**Output:**
Menampilkan teks `Belajar Canvas 2D` berwarna abu-abu gelap di dalam kanvas.

## Security and Privacy

Tidak ada dampak langsung terhadap keamanan dan privasi pada penggambaran grafis dasar; namun, memuat gambar lintas domain (*cross-origin*) dapat membatasi akses pembacaan piksel oleh peramban (*tainted canvas*).

## Technical Summary

Canvas API menyediakan permukaan *bitmap* 2D berbasis JavaScript yang dirender secara langsung oleh *rendering engine* peramban tanpa menyimpan simpul DOM untuk setiap objek gambar.

## Spesifications

* Bagian dari standar HTML5 Canvas 2D Context (WHATWG).

* Menggunakan objek `CanvasRenderingContext2D`.

## Compability

| Teknologi | Status | Keterangan | 
| ----- | ----- | ----- | 
| Modern Web Browsers | Kompatibel | Didukung penuh oleh Chrome, Firefox, Edge, dan Safari. | 

## Reference

* W3Schools. (n.d.). *HTML Canvas Reference*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/tags/ref_canvas.asp
