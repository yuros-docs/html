---
date: 2026-12-28T13:15:00+07:00
title: "HTML URL Encoding"
group: "HTML"
sorts: 101
terms: "markup"
owner: "Kaesya Nursyafitri"
description: "An explanation of URLs, their structure, and the URL encoding process used to transform characters so they can be transmitted over the internet."
---
# HTML URL Encoding
## General
URL (Uniform Resource Locator) merupakan alamat yang digunakan untuk mengakses suatu halaman atau sumber di internet. URL dapat berupa nama domain, seperti w3schools.com, maupun alamat IP. Browser menggunakan URL untuk meminta halaman atau dokumen dari server web.
Secara umum, URL memiliki susunan berikut:
`scheme://prefix.domain:port/path/filename`
Berikut penjelasan setiap bagiannya:

- **Scheme**: Menentukan jenis layanan internet yang digunakan, seperti HTTP atau HTTPS.
- **Prefix**: Menentukan awalan domain. Pada HTTP, awalan yang umum digunakan adalah www.
- **Domain**: Nama domain internet, contohnya w3schools.com.
- **Port**: Menentukan nomor port pada server. Port default untuk HTTP adalah 80.
- **Path**: Menunjukkan jalur atau lokasi sumber pada server. Jika tidak dicantumkan, alamat akan mengarah ke direktori utama situs.
- **Filename**: Menunjukkan nama dokumen atau sumber yang akan diakses.
Beberapa scheme yang umum digunakan dalam URL adalah:
| Scheme | Kepanjangan | Kegunaan |
|---|---|---|
| HTTP | HyperText Transfer Protocol | Digunakan untuk mengakses halaman web tanpa enkripsi. |
| HTTPS | Secure HyperText Transfer Protocol | Digunakan untuk mengakses halaman web dengan enkripsi. |
| FTP | File Transfer Protocol | Digunakan untuk mengunduh atau mengunggah file. |
| FILE | - | Digunakan untuk mengakses file yang terdapat di komputer. |

**URL Encoding** merupakan proses mengubah karakter tertentu dalam URL ke format yang dapat dikirim melalui internet. Proses ini diperlukan karena URL hanya dapat dikirim menggunakan kumpulan karakter ASCII. Apabila URL mengandung karakter di luar ASCII, karakter tersebut harus dikonversi terlebih dahulu.

Dalam proses URL Encoding, karakter non-ASCII diubah menjadi tanda `%` yang diikuti angka heksadesimal. URL juga tidak dapat menggunakan spasi secara langsung. Oleh karena itu, spasi biasanya diganti dengan tanda `+` atau `%20`.
## Attribute
Tidak ada atribut HTML khusus yang dibahas secara khusus dalam materi HTML URL Encoding pada W3Schools.
## EXample
## Example
Contoh dibuat sendiri berdasarkan materi dan dijalankan dengan Node.js v22.
###  code snipet 1
**Bagian-bagian URL**

Memecah alamat menjadi scheme, domain, dan path.

```js
const url = new URL("https://www.w3schools.com/html/default.asp");
console.log("Scheme:", url.protocol);
console.log("Domain:", url.hostname);
console.log("Path  :", url.pathname);
```
**Output:**
```text
Scheme: https:
Domain: www.w3schools.com
Path  : /html/default.asp
```
###  code snipet 2
**Spasi menjadi %20 atau +**

`encodeURIComponent()` memakai `%20`, sedangkan `URLSearchParams` memakai `+`.

```js
console.log(encodeURIComponent("Halo Dunia"));
console.log(new URLSearchParams({ q: "Halo Dunia" }).toString());
```
**Output:**
```text
Halo%20Dunia
q=Halo+Dunia
```
###  code snipet 3
**Karakter non-ASCII dengan UTF-8**

Karakter di luar ASCII diubah menjadi `%` diikuti angka heksadesimal.

```js
console.log(encodeURIComponent("€"));
console.log(encodeURIComponent("£"));
console.log(encodeURIComponent("©"));
```
**Output:**
```text
%E2%82%AC
%C2%A3
%C2%A9
```
###  code snipet 4
**Perbedaan Windows-1252 dan UTF-8**

Karakter yang sama dapat menghasilkan kode berbeda. Untuk `£` dan `À`, byte `latin1` sama dengan Windows-1252.

```js
for (const huruf of ["£", "À"]) {
  const kode = Buffer.from(huruf, "latin1").toString("hex").toUpperCase();
  console.log(huruf, "Windows-1252: %" + kode, "| UTF-8:", encodeURIComponent(huruf));
}
```

**Output:**
```text
£ Windows-1252: %A3 | UTF-8: %C2%A3
À Windows-1252: %C0 | UTF-8: %C3%80
```
###  code snipet 5
**Data form sebelum dikirim**

Meniru encoding yang dilakukan browser saat tombol Submit ditekan.

```js
const data = new URLSearchParams({ nama: "Kaesya Nursyafitri", kota: "Jakarta" });
console.log("https://example.com/kirim?" + data.toString());
```
**Output:**
```text
https://example.com/kirim?nama=Kaesya+Nursyafitri&kota=Jakarta
```
## Security and Privacy
Tidak ada pengaruh terhadap security and privacy yang dibahas secara khusus dalam materi HTML URL Encoding pada W3Schools.
## Technical Summary
- URL merupakan alamat yang digunakan untuk mengakses halaman atau sumber di internet.
- URL memiliki beberapa bagian, yaitu scheme, prefix, domain, port, path, dan filename.
- Scheme menunjukkan jenis layanan internet yang digunakan.
- URL Encoding digunakan untuk mengubah karakter tertentu agar dapat dikirim melalui internet.
- URL hanya dapat dikirim menggunakan kumpulan karakter ASCII.
- Karakter non-ASCII diubah menjadi tanda `%` yang diikuti angka heksadesimal.
- Spasi dalam URL biasanya diubah menjadi tanda `+` atau `%20`.
- Browser melakukan encoding berdasarkan character set yang digunakan pada halaman.
- Character set default dalam HTML5 adalah UTF-8.
## Spesifications
| Bagian | Keterangan |
|---|---|
| Nama | HTML URL Encoding |
| Kepanjangan URL | Uniform Resource Locator |
| Fungsi URL | Menunjukkan alamat halaman atau sumber di internet. |
| Fungsi URL Encoding | Mengubah karakter tertentu ke format yang dapat dikirim melalui internet. |
| Format encoding | Tanda `%` diikuti angka heksadesimal. |
| Character set untuk pengiriman URL | ASCII |
| Pengganti spasi | `+` atau `%20` |
| Character set default HTML5 | UTF-8 |
## Compability
URL Encoding digunakan untuk mengubah karakter tertentu agar dapat dikirim melalui internet dalam format yang sesuai. Browser melakukan proses encoding berdasarkan character set yang digunakan pada halaman web.

Dalam HTML5, character set default yang digunakan adalah UTF-8. Oleh karena itu, hasil encoding suatu karakter dapat berbeda apabila menggunakan character set yang berbeda, seperti Windows-1252 dan UTF-8.
## Reference
W3Schools. (n.d.). HTML URL Encoding. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_urlencode.asp
