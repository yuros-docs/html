---
date: 2026-12-27T09:05:00+07:00
title: "HTML Geolocation API"
group: "HTML"
sorts: 133
terms: "programing"
owner: Rio Surya Saputra
description: "Mengambil lokasi dengan Geolocation API"
---

## General
Geolocation API digunakan untuk mendapatkan posisi geografis pengguna. Karena menyangkut privasi, browser selalu meminta izin terlebih dahulu, dan API ini hanya berjalan pada konteks aman (HTTPS).

- `getCurrentPosition(sukses, gagal, opsi)` mengambil posisi satu kali.
- `coords.latitude`, `coords.longitude`, dan `coords.accuracy` berisi lintang, bujur, dan akurasi (meter).
- `watchPosition()` memantau posisi terus-menerus dan `clearWatch()` menghentikannya.
- Kode kesalahan: 1 izin ditolak, 2 posisi tidak tersedia, 3 waktu habis.

## Attribute
- `getCurrentPosition()`
- `watchPosition()`, `clearWatch()`
- `coords.latitude`, `longitude`, `accuracy`
- Kode kesalahan 1, 2, 3

## Example
> Lokasi bergantung pada perangkat. Hasil di bawah memakai lokasi simulasi di sekitar Jakarta.

### code snipet 1: Memeriksa dukungan browser

```javascript
if ("geolocation" in navigator) console.log("Geolocation didukung");
else console.log("Tidak didukung");
```

**Output:**

```text
Geolocation didukung
```

### code snipet 2: Mengambil koordinat

```javascript
navigator.geolocation.getCurrentPosition(pos => {
  console.log("Lintang: " + pos.coords.latitude);
  console.log("Bujur: " + pos.coords.longitude);
});
```

**Output:**

```text
Lintang: -6.2
Bujur: 106.8166
```

### code snipet 3: Membaca akurasi

```javascript
navigator.geolocation.getCurrentPosition(pos => {
  console.log("Akurasi: " + pos.coords.accuracy + " meter");
});
```

**Output:**

```text
Akurasi: 25 meter
```

### code snipet 4: Menangani kesalahan (izin ditolak)

```javascript
navigator.geolocation.getCurrentPosition(
  () => console.log("Berhasil"),
  err => {
    if (err.code === 1) console.log("Izin lokasi ditolak pengguna");
  }
);
```

**Output:**

```text
Izin lokasi ditolak pengguna
```

### code snipet 5: Memantau lalu menghentikan

```javascript
const id = navigator.geolocation.watchPosition(pos => {
  console.log("Posisi diterima: " + pos.coords.latitude);
});
navigator.geolocation.clearWatch(id);
console.log("Pemantauan dihentikan");
```

**Output:**

```text
Posisi diterima: -6.2
Pemantauan dihentikan
```

## Security and Privacy
Lokasi adalah data pribadi: minta izin, jelaskan tujuannya, kirim lewat HTTPS, dan jangan simpan lebih lama dari perlu.

## Technical Summary
Berjalan asinkron memakai callback.

## Spesifications
Spesifikasi W3C Geolocation; memerlukan konteks aman.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| Chrome | didukung |
| Firefox | didukung |
| Safari | didukung |
| Node.js | tidak tersedia secara bawaan |

## Reference
- W3Schools. (2026). *HTML Geolocation API*. https://www.w3schools.com/html/html5_geolocation.asp
