---
date: 2026-12-29T10:42:00+07:00
title: "HTML - What is a Web API?"
group: "HTML"
sorts: 138
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Penjelasan mengenai Web API, jenis-jenis HTML Web API, cara penggunaannya, serta contoh penerapan sederhana dengan JavaScript."
---

## General

Web API (*Web Application Programming Interface*) adalah antarmuka pemrograman yang menyediakan kumpulan fungsi agar sebuah aplikasi atau halaman web dapat menggunakan fitur tertentu dari browser, sistem operasi, atau layanan lain. API menjadi penghubung yang memudahkan pengembang mengakses kemampuan tersebut tanpa harus membuat seluruh proses dari awal.

Web API dapat memperluas kemampuan browser, menyederhanakan pekerjaan yang rumit, dan menyediakan cara pemanggilan fungsi yang lebih mudah. Browser modern menyediakan sejumlah API bawaan, misalnya:

- **Geolocation API** untuk memperoleh lokasi pengguna berdasarkan koordinat, setelah mendapat izin.
- **Drag and Drop API** untuk memindahkan elemen dengan cara menyeret dan melepas.
- **Web Storage API** untuk menyimpan data berbentuk pasangan kunci dan nilai di browser.
- **Web Workers API** untuk menjalankan pekerjaan JavaScript di latar belakang agar halaman tetap responsif.
- **Server-Sent Events (SSE) API** untuk menerima pembaruan dari server secara berkelanjutan.
- **Canvas API** untuk menggambar grafik melalui JavaScript.

Selain API bawaan browser, terdapat juga **Third-Party API**, yaitu API dari layanan eksternal yang perlu diintegrasikan secara terpisah. Contohnya API YouTube untuk menampilkan video atau API media sosial untuk mengambil konten tertentu.

## Attribute

Web API bukan elemen HTML yang memiliki atribut khusus. API merupakan antarmuka yang digunakan melalui JavaScript. Beberapa konsep dan metode yang umum dijumpai antara lain:

| Komponen | Keterangan |
|---|---|
| API | Kumpulan aturan dan fungsi untuk mengakses kemampuan atau data suatu sistem. |
| Browser API | API yang disediakan langsung oleh browser. |
| Third-Party API | API yang disediakan layanan eksternal dan perlu diintegrasikan. |
| `navigator.geolocation` | Antarmuka untuk mengakses layanan lokasi browser. |
| `localStorage` | Fasilitas penyimpanan data pada browser. |
| `addEventListener()` | Metode untuk menjalankan fungsi ketika suatu peristiwa terjadi. |
| `Worker` | Antarmuka untuk membuat proses JavaScript di latar belakang. |
| `fetch()` | Fungsi untuk melakukan permintaan ke sumber daya, termasuk layanan API. |

## Example

Contoh berikut menggunakan beberapa Web API bawaan browser. Kode dibuat sederhana dan menggunakan skenario yang berbeda dari contoh pada materi sumber.

### code snipet 1

**Menampilkan lokasi pengguna dengan Geolocation API**

```html
<button onclick="lihatLokasi()">Periksa Lokasi</button>
<p id="lokasi">Lokasi belum diperiksa.</p>

<script>
function lihatLokasi() {
  const hasil = document.getElementById("lokasi");

  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(
      posisi => {
        hasil.textContent =
          `Latitude: ${posisi.coords.latitude}, Longitude: ${posisi.coords.longitude}`;
      },
      () => hasil.textContent = "Izin lokasi tidak diberikan atau lokasi gagal diakses."
    );
  } else {
    hasil.textContent = "Browser tidak mendukung Geolocation.";
  }
}
</script>
```

### code snipet 2

**Menyimpan nama pengguna dengan Web Storage API**

```html
<input id="nama" placeholder="Masukkan nama">
<button onclick="simpanNama()">Simpan</button>
<p id="pesan"></p>

<script>
function simpanNama() {
  const nama = document.getElementById("nama").value;
  localStorage.setItem("namaPengguna", nama);
  document.getElementById("pesan").textContent = "Nama berhasil disimpan.";
}
</script>
```

### code snipet 3

**Mengubah warna kotak melalui Drag and Drop API**

```html
<div id="kotak" draggable="true"
     style="width:100px;height:100px;background:orange;">
  Seret saya
</div>
<div id="tujuan" style="margin-top:20px;padding:25px;border:1px solid black;">
  Lepaskan di sini
</div>

<script>
const kotak = document.getElementById("kotak");
const tujuan = document.getElementById("tujuan");

kotak.addEventListener("dragstart", event => {
  event.dataTransfer.setData("text", event.target.id);
});

tujuan.addEventListener("dragover", event => event.preventDefault());

tujuan.addEventListener("drop", event => {
  event.preventDefault();
  tujuan.appendChild(document.getElementById(event.dataTransfer.getData("text")));
});
</script>
```

### code snipet 4

**Menjalankan perhitungan di latar belakang dengan Web Workers API**

Simpan kode berikut dalam dua file pada folder yang sama.

File `index.html`:

```html
<button onclick="hitung()">Mulai Hitung</button>
<p id="hasil">Menunggu proses...</p>

<script>
const pekerja = new Worker("worker.js");

function hitung() {
  pekerja.postMessage(5);
}

pekerja.onmessage = event => {
  document.getElementById("hasil").textContent = event.data;
};
</script>
```

File `worker.js`:

```javascript
onmessage = event => {
  const angka = event.data;
  postMessage(angka * angka);
};
```

### code snipet 5

**Menggambar bentuk sederhana dengan Canvas API**

```html
<canvas id="kanvas" width="220" height="120"></canvas>

<script>
const canvas = document.getElementById("kanvas");
const konteks = canvas.getContext("2d");

konteks.fillStyle = "teal";
konteks.fillRect(20, 20, 150, 70);
konteks.fillStyle = "white";
konteks.font = "16px Arial";
konteks.fillText("Halo API!", 45, 60);
</script>
```

## Security and Privacy

Penggunaan Web API perlu memperhatikan keamanan dan privasi pengguna. Hal-hal yang perlu diterapkan antara lain:

- **Periksa dukungan browser:** Pastikan browser mendukung API yang akan digunakan dan sediakan alternatif jika tidak tersedia.
- **Tangani kesalahan:** Gunakan pemeriksaan kondisi serta penanganan error agar aplikasi tetap dapat memberikan respons ketika API gagal.
- **Minta persetujuan pengguna:** API yang mengakses data sensitif, seperti lokasi, harus meminta izin terlebih dahulu.
- **Batasi data:** Ambil dan simpan hanya data yang benar-benar diperlukan. Jangan menyimpan informasi pribadi tanpa alasan yang jelas.
- **Lindungi kredensial:** Jangan menaruh API key rahasia atau token privat di kode JavaScript sisi klien. Simpan rahasia pada sisi server.
- **Gunakan koneksi aman:** Fitur browser tertentu, termasuk Geolocation API, umumnya memerlukan secure context seperti HTTPS (dengan pengecualian lingkungan lokal tertentu).

## Technical Summary

Web API menyediakan fungsi yang dapat dipanggil JavaScript untuk berinteraksi dengan browser, perangkat, atau layanan eksternal. API bawaan browser biasanya diakses melalui objek global seperti `navigator`, `localStorage`, `Worker`, dan `document`. Pengembang perlu memeriksa ketersediaan API, meminta izin jika diperlukan, serta menangani kemungkinan kegagalan.

Alur penggunaan secara umum:

1. Periksa apakah fitur API tersedia.
2. Panggil metode atau properti API yang dibutuhkan.
3. Berikan respons terhadap hasilnya.
4. Tangani kesalahan dan kondisi ketika izin ditolak atau fitur tidak didukung.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Teknologi utama | HTML dan JavaScript |
| Lingkungan | Browser web modern |
| Jenis API | Browser API dan Third-Party API |
| Cara akses | Melalui objek, properti, dan metode JavaScript |
| Kebutuhan izin | Bergantung pada jenis API; akses lokasi memerlukan persetujuan pengguna |
| Penanganan proses | Dapat menggunakan callback, event, Promise, atau mekanisme lain sesuai API |
| Keamanan koneksi | Beberapa API memerlukan HTTPS atau secure context |

## Compability

| Teknologi / Browser | Kompatibilitas |
|---|---|
| Google Chrome | Mendukung banyak Web API modern; dukungan tiap API dapat berbeda menurut versi. |
| Mozilla Firefox | Mendukung banyak Web API modern; periksa dukungan fitur tertentu. |
| Microsoft Edge | Mendukung banyak Web API modern berbasis Chromium. |
| Apple Safari | Mendukung berbagai Web API, tetapi beberapa fitur dapat memiliki batasan atau perbedaan implementasi. |
| Perangkat Android | Dukungan bergantung pada browser dan versi sistem. |
| Perangkat iOS | Dukungan bergantung pada Safari atau browser yang digunakan serta versi sistem. |

Tidak semua browser menyediakan seluruh API dengan kemampuan yang sama. Periksa kompatibilitas API tertentu sebelum menggunakannya pada aplikasi produksi.

## Reference

- https://www.w3schools.com/html/html5_api_whatis.asp
