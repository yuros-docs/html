---
date: 2026-12-28T09:00:00+07:00
title: "HTML Canvas Code Challenge"
group: "HTML Canvas Code Challenge"
sorts: 3
terms: "programing"
owner: Fathimah Al Zahra
description: "Latihan menyiapkan canvas di HTML beserta contohnya."
---

## General

Latihan ini menguji penyiapan canvas. Langkahnya: buat `<canvas>` dengan `id="myCanvas"`, lebar 200, tinggi 100, dan garis tepi hitam 1px, lalu ambil elemennya dengan `getElementById()` dan context 2D dengan `getContext("2d")`.

## Attribute

| Bagian | Keterangan |
| --- | --- |
| `width`, `height` | ukuran canvas |
| `getContext("2d")` | context untuk menggambar |
| `fillRect()` | menggambar persegi terisi |
| `arc()` | membuat lengkungan |
| `fillText()` | menulis teks |

## Example

###  code 1

Bendera Indonesia

```html
<!DOCTYPE html>
<html>
<body>

  <h1>Bendera Indonesia</h1>

  <canvas id="flag" width="300" height="200" style="border:1px solid gray;"></canvas>

  <script>
    const canvas = document.getElementById("flag");
    const ctx = canvas.getContext("2d");

    ctx.fillStyle = "red";
    ctx.fillRect(0, 0, canvas.width, canvas.height / 2);

    ctx.fillStyle = "white";
    ctx.fillRect(0, canvas.height / 2, canvas.width, canvas.height / 2);
  </script>

</body>
</html>
```

Output:

```
Judul "Bendera Indonesia", lalu kotak berukuran 300 x 200 dengan bagian atas merah dan bawah putih.
```

###  code 2

Kotak Biru

```html
<!DOCTYPE html>
<html>
<body>

<canvas id="kotak" width="200" height="100" style="border:1px solid black;"></canvas>

<script>
  const ctx = document.getElementById("kotak").getContext("2d");
  ctx.fillStyle = "blue";
  ctx.fillRect(20, 20, 60, 60);
</script>

</body>
</html>
```

Output:

```
Canvas 200 x 100 berisi persegi biru di sisi kiri.
```

###  code  3

Lingkaran

```html
<!DOCTYPE html>
<html>
<body>

<canvas id="bulat" width="150" height="150" style="border:1px solid black;"></canvas>

<script>
  const ctx = document.getElementById("bulat").getContext("2d");
  ctx.beginPath();
  ctx.arc(75, 75, 40, 0, 2 * Math.PI);
  ctx.fillStyle = "orange";
  ctx.fill();
</script>

</body>
</html>
```

Output:

```
Lingkaran oranye di tengah canvas.
```

###  code  4

Garis Diagonal

```html
<!DOCTYPE html>
<html>
<body>

<canvas id="garis" width="200" height="100" style="border:1px solid black;"></canvas>

<script>
  const ctx = document.getElementById("garis").getContext("2d");
  ctx.moveTo(0, 0);
  ctx.lineTo(200, 100);
  ctx.stroke();
</script>

</body>
</html>
```

Output:

```
Garis dari pojok kiri atas ke pojok kanan bawah.
```

###  code 5

Tulisan

```html
<!DOCTYPE html>
<html>
<body>

<canvas id="teks" width="250" height="80" style="border:1px solid black;"></canvas>

<script>
  const ctx = document.getElementById("teks").getContext("2d");
  ctx.font = "24px Arial";
  ctx.fillText("Halo Kelas", 60, 48);
</script>

</body>
</html>
```

Output:

```
Tulisan Halo Kelas di dalam canvas.
```

## Security and Privacy

- Isi canvas tidak terbaca otomatis oleh screen reader, jadi beri teks alternatif.
- Canvas bisa dipakai situs untuk fingerprinting.

## Technical Summary

Canvas digambar lewat JavaScript, dan titik (0, 0) berada di pojok kiri atas.

## Spesifications

Elemen canvas diatur dalam HTML Living Standard.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Browser modern | didukung |
| JavaScript | harus aktif agar gambar muncul |

## Reference

- Mozilla. (n.d.). Canvas API. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API
- W3Schools. (n.d.). HTML canvas challenge. https://www.w3schools.com/html/html_challenges_canvas.asp
