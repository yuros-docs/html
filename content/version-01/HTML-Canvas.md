---
date: 2026-12-28T09:10:00+07:00
title: "Canvas"
group: "HTML Graphics"
sorts: 114
terms: "markup"
owner: Azmia El Fakhira Averus
description: "Explanation of the HTML <canvas> element for drawing graphics on the fly via JavaScript, including lines, circles, text, gradients, and images based on W3Schools."
---

## General
Elemen HTML `<canvas>` digunakan untuk menggambar grafis secara dinamis (*on the fly*) melalui JavaScript. Secara bawaan, `<canvas>` hanyalah wadah persegi panjang tanpa border maupun isi, sehingga wajib menyertakan atribut `id` (agar dapat dirujuk oleh skrip), `width`, dan `height`, serta dapat diberi border melalui atribut `style`. Dengan mengambil konteks 2D (`getContext("2d")`), pengembang dapat menggambar jalur/garis, lingkaran, teks (terisi maupun bergaris tepi), gradien linier maupun radial, serta menambahkan gambar ke dalam area canvas.

## Attribute
| Atribut / Metode | Deskripsi |
| :--- | :--- |
| **`id`** | Pengenal elemen `<canvas>` agar dapat diakses dari JavaScript |
| **`width` / `height`** | Menentukan dimensi lebar dan tinggi area gambar canvas |
| **`style`** | Menambahkan gaya visual seperti border (`border:1px solid #000000;`) |
| **`getContext("2d")`** | Mengambil konteks penggambaran dua dimensi pada elemen canvas |
| **`moveTo()` / `lineTo()` / `stroke()`** | Menentukan titik awal/akhir dan menggambar garis |
| **`beginPath()` / `arc()`** | Memulai jalur baru dan menggambar busur atau lingkaran |
| **`fillText()` / `strokeText()`** | Menggambar teks solid atau teks bergaris tepi dengan properti `font` |
| **`createLinearGradient()` / `createRadialGradient()`** | Membuat gradien warna linier atau melingkar menggunakan `addColorStop()` |
| **`drawImage()`** | Menampilkan elemen gambar ke koordinat tertentu pada canvas |

## Example

### code snipet 1
```html
<canvas id="diagramGaris" width="240" height="120" style="border:1px solid #333;"></canvas>
<script>
  const c = document.getElementById("diagramGaris");
  const ctx = c.getContext("2d");
  ctx.moveTo(20, 100);
  ctx.lineTo(120, 30);
  ctx.lineTo(220, 80);
  ctx.stroke();
</script>
```

### code snipet 2
```html
<canvas id="lingkaranTarget" width="200" height="140"></canvas>
<script>
  const c = document.getElementById("lingkaranTarget");
  const ctx = c.getContext("2d");
  ctx.beginPath();
  ctx.arc(100, 70, 50, 0, 2 * Math.PI);
  ctx.stroke();
  ctx.beginPath();
  ctx.arc(100, 70, 20, 0, 2 * Math.PI);
  ctx.stroke();
</script>
```

### code snipet 3
```html
<canvas id="labelBanner" width="260" height="100"></canvas>
<script>
  const c = document.getElementById("labelBanner");
  const ctx = c.getContext("2d");
  ctx.font = "24px Verdana";
  ctx.fillText("Grafis 2D", 20, 45);
  ctx.strokeText("HTML5", 20, 80);
</script>
```

### code snipet 4
```html
<canvas id="gradienKartu" width="240" height="120"></canvas>
<script>
  const c = document.getElementById("gradienKartu");
  const ctx = c.getContext("2d");
  const grd = ctx.createLinearGradient(0, 0, 240, 120);
  grd.addColorStop(0, "#1e3a8a");
  grd.addColorStop(1, "#38bdf8");
  ctx.fillStyle = grd;
  ctx.fillRect(10, 10, 220, 100);
</script>
```

### code snipet 5
```html
<canvas id="kanvasFoto" width="240" height="160"></canvas>
<img id="sumberLogo" src="/assets/logo.png" alt="Logo" hidden>
<script>
  const c = document.getElementById("kanvasFoto");
  const ctx = c.getContext("2d");
  const img = document.getElementById("sumberLogo");
  img.addEventListener("load", () => {
    ctx.drawImage(img, 20, 20, 120, 120);
  });
</script>
```

## Security and Privacy
- Saat menggambar gambar eksternal dengan `drawImage()`, pastikan sumber aset tepercaya dan kompatibel dengan kebijakan CORS bila isi canvas perlu dibaca kembali oleh skrip.
- Jangan menampilkan teks sensitif dari input mentah pengguna tanpa validasi karena canvas tetap merender langsung ke bitmap halaman.

## Technical Summary
- Elemen `<canvas>` hanya menyediakan permukaan raster kosong; seluruh logika visual dieksekusi melalui JavaScript API `getContext("2d")`.
- Gradien dibuat lewat `createLinearGradient()` atau `createRadialGradient()`, dilengkapi `addColorStop()`, lalu diterapkan ke `ctx.fillStyle` sebelum memanggil `ctx.fillRect()`.
- Urutan pemanggilan jalur (`beginPath()` sebelum `arc()`) menjaga agar bentuk baru tidak terhubung ke jalur sebelumnya.

## Spesifications
- Elemen: HTML5 `<canvas>`.
- Konteks grafis pada materi: 2D (`getContext("2d")`).
- Kapabilitas utama: jalur/garis, lingkaran, teks solid & stroke, gradien linier & radial, dan gambar.

## Compatibility

| Browser | Support | Notes |
| :--- | :---: | :--- |
| Chrome | Supported | Mendukung elemen HTML `<canvas>` pada versi modern. |
| Edge | Supported | Didukung penuh pada Chromium/modern Edge. |
| Firefox | Supported | Didukung penuh pada versi modern. |
| Safari | Supported | Didukung penuh pada versi modern. |
| Opera | Supported | Didukung penuh pada versi modern. |

## Reference
- W3Schools. (n.d.). HTML canvas. W3Schools. ([https://www.w3schools.com/html/html5_canvas.asp]
