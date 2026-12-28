---
date: 2026-12-28T09:00:00+07:00
title: "Server-Sent Events API"
group: "html"
sorts: 135
terms: "programing"
owner: "Kaesya Nursyafitri"
description: "Discussion of the Server-Sent Events API in HTML."
---
## General
Server-Sent Events (SSE) merupakan teknologi yang memungkinkan server mengirimkan pesan atau pembaruan secara otomatis ke halaman web melalui koneksi HTTP. Dengan teknologi ini, halaman web tidak perlu terus-menerus meminta data terbaru kepada server karena pembaruan dapat dikirim langsung ketika tersedia.

SSE biasanya digunakan untuk menampilkan informasi yang berubah secara berkala, seperti pemberitahuan media sosial, perubahan harga saham, berita terbaru, dan hasil pertandingan olahraga. Proses pengiriman data pada SSE hanya berjalan satu arah, yaitu dari server menuju browser pengguna.

Untuk menerima pembaruan tersebut, browser menggunakan objek `EventSource` yang terhubung dengan halaman pada server yang menyediakan data.
## Attribute
Server-Sent Events tidak memiliki atribut HTML khusus. Penggunaannya dilakukan melalui objek JavaScript `EventSource` dan beberapa event yang tersedia, yaitu:

- `onopen`: dijalankan ketika koneksi dengan server berhasil dibuka.
- `onmessage`: dijalankan ketika browser menerima pesan dari server.
- `onerror`: dijalankan ketika terjadi kesalahan pada koneksi atau penerimaan data.

Data yang diterima melalui SSE dapat diakses menggunakan `event.data`.
## Example
### 1. Menerima Notifikasi dari Server
**Code:**
```javascript
const source = new EventSource("demo_sse.php");
source.onmessage = function(event) {
  document.getElementById("result").innerHTML += event.data + "<br>";
};
```
**Output:**
```text
Notifikasi baru dari server
```
### 2. Memeriksa Dukungan Browser
**Code:**
```javascript
if (typeof(EventSource) !== "undefined") {
  document.getElementById("result").innerHTML =
    "Browser mendukung SSE";
} else {
  document.getElementById("result").innerHTML =
    "Browser tidak mendukung SSE";
}
```
**Output:**
```text
Browser mendukung SSE
```
### 3. Mengirim Data dari Server Menggunakan PHP
**Code:**
```php
<?php
header('Content-Type: text/event-stream');
header('Cache-Control: no-cache');
echo "data: Status pesanan sedang diproses\n\n";
flush();
?>
```
**Output:**
```text
data: Status pesanan sedang diproses
```
### 4. Mengirim Data dari Server Menggunakan ASP
**Code:**
```asp
<%
Response.ContentType = "text/event-stream"
Response.Expires = -1
Response.Write("data: Selamat datang!")
Response.Flush()
%>
```
**Output:**
```text
data: Selamat datang!
```
### 5. Menggunakan Event pada EventSource
**Code:**
```javascript
const source = new EventSource("demo_sse.php");

source.onopen = function() {
  console.log("Koneksi berhasil dibuka");
};

source.onmessage = function(event) {
  console.log("Pesan: " + event.data);
};

source.onerror = function() {
  console.log("Terjadi kesalahan koneksi");
};
```
**Output:**
```text
Koneksi berhasil dibuka
Pesan: Pesanan sedang diproses
```
## Security and Privacy
Tidak ada pengaruh terhadap security and privacy.
## Technical Summary
Server-Sent Events merupakan teknologi yang digunakan untuk mengirimkan pembaruan data dari server ke browser secara otomatis melalui HTTP. Teknologi ini menggunakan objek `EventSource` untuk menerima pesan dan event seperti `onopen`, `onmessage`, serta `onerror` untuk menangani kondisi koneksi dan penerimaan data.
## Spesifications
Materi W3Schools membahas penggunaan Server-Sent Events API, tetapi tidak mencantumkan spesifikasi teknis atau versi standar secara khusus.
## Compability
Server-Sent Events didukung oleh beberapa browser dengan versi minimum sebagai berikut:

| Browser | Versi Minimum |
|---|---:|
| Chrome | 6 |
| Edge | 79 |
| Firefox | 6 |
| Safari | 5 |
| Opera | 11.5 |
## Reference
- W3Schools. (n.d.). *Server-Sent Events API*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html5_serversentevents.asp
