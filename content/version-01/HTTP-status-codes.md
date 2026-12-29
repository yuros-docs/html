---
date: 2026-12-27 09:00:00 +0700
title: HTTP Status Codes
group: HTML References
sorts: 10
terms: Programming, http, status codes, client errors, server errors
owner: Shofi Naqiyya Zahida
description: Getting to know the HTTP status codes that servers use to show the result of requests sent by the browser or client.
---
## General
HTTP Status Codes adalah kode yang dikirimkan oleh server sebagai respons terhadap permintaan dari browser atau client.

Kode ini membantu mengetahui apakah permintaan berhasil, dialihkan ke alamat lain, atau mengalami kesalahan. Salah satu kode yang paling umum adalah 200 OK, yang menunjukkan bahwa permintaan berhasil diproses.

HTTP Status Codes dibagi menjadi lima kelompok berdasarkan angka awalnya.
## Attributes
### 1. Informational Codes (100-199)
| Kode | Keterangan |
|---|---|
| 100 Continue | Server menerima header permintaan dan client dapat melanjutkan pengiriman data. |
| 101 Switching Protocols | Server menyetujui perubahan protokol yang diminta client. |
| 103 Early Hints | Memberikan informasi awal agar browser dapat mulai memuat sumber daya sebelum server mengirim respons lengkap. |
### 2. Successful Codes (200-299)
| Kode | Keterangan |
|---|---|
| 200 OK | Permintaan berhasil diproses. |
| 201 Created | Permintaan berhasil dan menghasilkan sumber daya baru. |
| 202 Accepted | Permintaan diterima, tetapi prosesnya belum selesai. |
| 203 Non-Authoritative Information | Permintaan berhasil, tetapi informasi yang diberikan berasal dari sumber lain. |
| 204 No Content | Permintaan berhasil, tetapi tidak ada konten yang dikirimkan. |
| 205 Reset Content | Permintaan berhasil dan client diminta mengatur ulang tampilan dokumen. |
| 206 Partial Content | Server hanya mengirim sebagian konten yang diminta. |
### 3. Redirection Codes (300-399)
| Kode | Keterangan |
|---|---|
| 300 Multiple Choices | Tersedia beberapa pilihan alamat yang dapat dibuka pengguna. |
| 301 Moved Permanently | Halaman telah dipindahkan secara permanen ke URL baru. |
| 302 Found | Halaman dipindahkan sementara ke URL lain. |
| 303 See Other | Sumber daya dapat ditemukan melalui URL lain. |
| 304 Not Modified | Halaman belum mengalami perubahan sejak terakhir diminta. |
| 307 Temporary Redirect | Pengalihan halaman dilakukan sementara. |
| 308 Permanent Redirect | Pengalihan halaman dilakukan secara permanen. |
### 4. Client Error Codes (400-499)
| Kode | Keterangan |
|---|---|
| 400 Bad Request | Permintaan tidak dapat diproses karena format atau sintaksnya salah. |
| 401 Unauthorized | Permintaan membutuhkan autentikasi yang belum berhasil atau belum diberikan. |
| 402 Payment Required | Kode yang disediakan untuk penggunaan di masa mendatang. |
| 403 Forbidden | Server menolak permintaan karena akses tidak diizinkan. |
| 404 Not Found | Halaman atau sumber daya yang diminta tidak ditemukan. |
| 405 Method Not Allowed | Metode permintaan tidak didukung oleh halaman tersebut. |
| 406 Not Acceptable | Server tidak dapat memberikan respons yang sesuai dengan format yang diterima client. |
| 407 Proxy Authentication Required | Client harus melakukan autentikasi melalui proxy terlebih dahulu. |
| 408 Request Timeout | Server terlalu lama menunggu permintaan dari client. |
| 409 Conflict | Permintaan tidak dapat diselesaikan karena terjadi konflik. |
| 410 Gone | Sumber daya yang diminta sudah tidak tersedia. |
| 411 Length Required | Header Content-Length harus disertakan dalam permintaan. |
| 412 Precondition Failed | Persyaratan dalam permintaan tidak terpenuhi. |
| 413 Content Too Large | Ukuran data yang dikirim terlalu besar. |
| 414 URI Too Long | Alamat URI yang diminta terlalu panjang. |
| 415 Unsupported Media Type | Jenis media yang dikirim tidak didukung server. |
| 416 Range Not Satisfiable | Server tidak dapat menyediakan bagian file yang diminta. |
| 417 Expectation Failed | Server tidak dapat memenuhi persyaratan pada header Expect. |
| 429 Too Many Requests | Client mengirim terlalu banyak permintaan dalam waktu tertentu. |
### 5. Server Error Codes (500-599)
| Kode | Keterangan |
|---|---|
| 500 Internal Server Error | Terjadi kesalahan umum pada server. |
| 501 Not Implemented | Server tidak mengenali metode permintaan atau tidak dapat memenuhinya. |
| 502 Bad Gateway | Server yang bertindak sebagai gateway menerima respons tidak valid dari server lain. |
| 503 Service Unavailable | Server sedang tidak tersedia, misalnya karena kelebihan beban atau sedang mengalami gangguan. |
| 504 Gateway Timeout | Server gateway tidak menerima respons tepat waktu dari server lain. |
| 505 HTTP Version Not Supported | Server tidak mendukung versi protokol HTTP yang digunakan. |
| 511 Network Authentication Required | Client harus melakukan autentikasi untuk mendapatkan akses jaringan. |
## Example
Tidak ada contoh code pada page.
## Security and Privacy
HTTP Status Codes dapat memberikan informasi mengenai kondisi permintaan dan akses terhadap sumber daya.

Beberapa kode status yang berkaitan dengan keamanan meliputi:

- 401 Unauthorized: Menunjukkan bahwa permintaan membutuhkan autentikasi.
- 403 Forbidden: Menunjukkan bahwa server menolak akses terhadap sumber daya.
- 429 Too Many Requests: Menunjukkan bahwa client mengirim terlalu banyak permintaan dalam waktu tertentu.

Kode status tersebut membantu pengembang memahami kondisi akses dan menangani permintaan yang tidak sesuai. Namun, HTTP Status Codes bukan mekanisme keamanan yang berdiri sendiri.
## Technical Summary
HTTP Status Codes digunakan untuk menunjukkan hasil komunikasi antara client dan server. Kode tersebut dibagi menjadi lima kelompok, yaitu informational, successful, redirection, client error, dan server error.

Dengan memahami kode status HTTP, pengembang dapat mengetahui apakah permintaan berhasil, membutuhkan pengalihan, atau mengalami masalah pada client maupun server.
## Spesifications
Spesifikasi teknologi HTTP Status Codes meliputi:

- Protocol: Hypertext Transfer Protocol (HTTP).
- Response: Kode status dikirimkan oleh server sebagai bagian dari respons HTTP.
- Status Code Format: Menggunakan tiga digit angka.
- Status Code Classes: Terdiri dari lima kelompok, yaitu 1xx, 2xx, 3xx, 4xx, dan 5xx.
- Informational (1xx): Menunjukkan informasi awal mengenai permintaan.
- Successful (2xx): Menunjukkan bahwa permintaan berhasil.
- Redirection (3xx): Menunjukkan bahwa tindakan lanjutan diperlukan untuk menyelesaikan permintaan.
- Client Error (4xx): Menunjukkan adanya kesalahan pada permintaan client.
- Server Error (5xx): Menunjukkan adanya kesalahan pada server.
## Compability
| Component | Compatibility |
|:---|:---|
| HTTP/1.1 | Mendukung penggunaan kode status HTTP dalam respons server. |
| HTTP/2 | Mendukung penggunaan kode status HTTP dalam komunikasi client dan server. |
| HTTP/3 | Mendukung penggunaan kode status HTTP dalam komunikasi berbasis HTTP/3. |
| Web Browser | Menggunakan kode status HTTP untuk mengetahui hasil permintaan terhadap server. |
| Web Server | Mengirimkan kode status sebagai bagian dari respons HTTP. |
| REST API | Menggunakan kode status HTTP untuk menunjukkan hasil permintaan API. |
| HTTP Client | Membaca dan memproses kode status dari respons server. |

## Reference
W3Schools. (n.d.). _HTTP status codes_. [W3schools.](https://www.w3schools.com/tags/ref_httpmessages.asp)
