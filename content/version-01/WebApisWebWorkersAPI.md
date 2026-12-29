---
date: 2026-12-28T22:00:00+07:00
title: "HTML Web Workers API"
group: "HTML"
sorts: 138
terms: "programing"
owner: "Your Name"
description: "HTML Web Workers API brief notes: running scripts in the background, postMessage and onmessage communication, worker termination, code examples with output." 
---

## General
Skrip berat yang dijalankan langsung di *main thread* sering bikin halaman macet sampai prosesnya kelar. **Web Workers API** ngatasin ini dengan menjalankan file JavaScript terpisah di latar belakang, jadi klik tombol, gulir layar, atau ketik input tetap jalan tanpa tersendat.

Dari halaman W3Schools *Web Workers API*, alur dasarnya meliputi cek dukungan browser, bikin file worker eksternal (misalnya `demo_workers.js`), bikin objek `new Worker(...)`, kirim-terima pesan lewat `postMessage()` dan `onmessage`, lalu matikan pakai `terminate()` kalau sudah tidak dipakai.

## Attribute
Bagian inti yang dipakai di dokumentasi dan kode Web Worker:
- **`new Worker(url)`**: Membuat *dedicated worker* dari file JavaScript eksternal.
- **`postMessage(data)`**: Mengirim data dari worker ke halaman utama, atau sebaliknya.
- **`onmessage` / `event.data`**: *Event handler* untuk menangkap pesan masuk; isinya ada di `event.data`.
- **`terminate()`**: Menghentikan worker dari sisi halaman utama dan melepas memori/proses latar belakang.
- **`onerror`**: *Event handler* untuk menangkap error yang terjadi di dalam worker.
- **Batasan objek global**: Worker tidak punya akses langsung ke `window`, `document`, dan `parent`.

## Example

### Contoh 1
Cek apakah browser mendukung `Worker` sebelum membuat instance baru.
```html
<script>
  const didukung = typeof Worker !== "undefined";
  console.log("Web Worker didukung:", didukung);
</script>

```

**Output:**
```text
Web Worker didukung: true
```

### Contoh 2
Worker menghitung angka berurutan lalu mengirim hasilnya ke halaman utama lewat `postMessage()`.
```javascript
// worker_hitung.js
let angka = 0;

function hitung() {
  angka += 1;
  postMessage(angka);
  if (angka < 3) {
    setTimeout(hitung, 300);
  }
}

hitung();

```

```html
<!-- main.js / halaman -->
<script>
  const worker = new Worker("worker_hitung.js");
  worker.onmessage = function (event) {
    console.log("Hitungan:", event.data);
  };
</script>
```

**Output:**
```text
Hitungan: 1
Hitungan: 2
Hitungan: 3
```

### Contoh 3
Kirim teks dari halaman utama ke worker, lalu worker membalas dengan versi huruf kapital.
```javascript
// worker_kapital.js
onmessage = function (event) {
  const hasil = String(event.data).toUpperCase();
  postMessage(hasil);
};

```

```html
<script>
  const worker = new Worker("worker_kapital.js");
  worker.onmessage = function (event) {
    console.log("Balasan:", event.data);
  };
  worker.postMessage("rak buku 796");
</script>
```

**Output:**
```text
Balasan: RAK BUKU 796
```

### Contoh 4
Menghentikan worker dengan `terminate()` lalu mengosongkan variabel agar bisa dibuat ulang nanti.
```html
<script>
  let w = new Worker("worker_hitung.js");
  w.terminate();
  w = undefined;

  console.log("Status w setelah reset:", typeof w);
</script>
```

**Output:**
```text
Status w setelah reset: undefined
```

### Contoh 5
Menangkap kegagalan di dalam worker memakai `onerror`.
```javascript
// worker_error.js
onmessage = function () {
  throw new Error("Format data salah");
};

```

```html
<script>
  const worker = new Worker("worker_error.js");
  worker.onerror = function (event) {
    console.log("Error worker:", event.message);
  };
  worker.postMessage("cek");
</script>
```

**Output:**
```text
Error worker: Uncaught Error: Format data salah
```

## Security and Privacy
- **Asal file (*Same-Origin*)**: File worker harus mengikuti aturan *origin* yang sama (atau mekanisme *Blob*/CORS yang diizinkan); skrip worker dari sumber yang tidak dipercaya tetap berisiko.
-;**Jangan taruh rahasia di worker**: Worker berjalan di sisi klien, jadi token privat atau kunci API rahasia tidak boleh disimpan di dalamnya.
- **Cek isi pesan**: Perlakukan `event.data` sebagai input luar; validasi dulu sebelum dipakai untuk logika atau render.
- **Bersihkan worker**: Panggil `terminate()` saat fitur ditutup supaya proses latar belakang tidak menggantung.

## Technical Summary
- **Komunikasi salinan pesan**: Data yang lewat `postMessage()` umumnya disalin (*structured clone*), bukan berbagi memori langsung seperti variabel global.
- **Tanpa akses DOM**: Karena tidak menyentuh `document`, pembaruan tampilan selalu dikembalikan ke *main thread* lewat `onmessage`.
- **Kebutuhan server lokal**: Menjalankan `new Worker("file.js")` lewat `file://` sering diblokir browser; pakai server lokal (misalnya Live Server) saat uji coba.

## Spesifications
| Spesifikasi | Status | Keterangan |
| --- | --- | --- |
| **HTML Living Standard (WHATWG)** | Living Standard | Mengatur `Worker`, `DedicatedWorkerGlobalScope`, `postMessage`, dan `terminate`. |
| **Structured Clone Algorithm** | Standard | Menentukan tipe data yang bisa dikirim antar-thread. |

## Compability
| Browser | Dukungan Web Workers | Versi Minimum |
| --- | --- | --- |
| **Google Chrome** | Didukung | 4+ |
| **Mozilla Firefox** | Didukung | 3.5+ |
| **Apple Safari** | Didukung | 4+ |
| **Microsoft Edge** | Didukung | 12+ |
| **Opera** | Didukung | 10.6+ |
| **Internet Explorer** | Didukung | 10+ |

## Reference
- W3Schools. (2026). *HTML Web Workers API*. Diakses pada 26 Desember 2026 dari https://www.w3schools.com/html/html5_webworkers.asp