---
date: 2026-12-28T09:00:00+07:00
title: "Web Storage API"
group: "HTML"
sorts: 137
terms: "programing"
owner: Nur Adelia Sispa
description: "Explanation of localStorage and sessionStorage along with code examples."
---

## General

Web Storage API adalah fitur browser untuk menyimpan data di perangkat pengguna dalam bentuk pasangan key dan value. Data ini tidak ikut terkirim ke server di setiap permintaan, berbeda dengan cookie.

Ada dua jenis. `localStorage` menyimpan data tanpa batas waktu, sehingga tetap ada setelah browser ditutup. `sessionStorage` menyimpan data hanya selama tab masih terbuka.

## Attribute

| Method / Properti | Fungsi |
|---|---|
| `setItem()` | Menyimpan data |
| `getItem()` | Mengambil data |
| `removeItem()` | Menghapus satu data |
| `clear()` | Menghapus semua data |
| `key()` | Mengambil nama key berdasarkan urutan |
| `length` | Jumlah data tersimpan |

## Example

Bentuk umum:

```javascript
localStorage.setItem("key", "value");
localStorage.getItem("key");
localStorage.removeItem("key");
```

### code snipet 1

Menyimpan pilihan tema.

```javascript
localStorage.setItem("tema", "gelap");
console.log(localStorage.getItem("tema"));
```

Output:

```
gelap
```

### code snipet 2

Mengingat langkah pendaftaran.

```javascript
sessionStorage.setItem("langkah", "2");
const langkah = Number(sessionStorage.getItem("langkah"));
console.log("Lanjut ke langkah " + (langkah + 1));
```

Output:

```
Lanjut ke langkah 3
```

### code snipet 3

Menghapus draf catatan.

```javascript
localStorage.setItem("draf", "Belajar HTML");
localStorage.removeItem("draf");
console.log(localStorage.getItem("draf"));
```

Output:

```
null
```

### code snipet 4

Menyimpan data objek.

```javascript
const profil = { nama: "Adel", kelas: "A" };
localStorage.setItem("profil", JSON.stringify(profil));
const hasil = JSON.parse(localStorage.getItem("profil"));
console.log(hasil.nama + " dari kelas " + hasil.kelas);
```

Output:

```
Adel dari kelas A
```

### code snipet 5

Menghitung dan mengosongkan daftar belanja.

```javascript
sessionStorage.clear();
sessionStorage.setItem("barang1", "Pensil");
sessionStorage.setItem("barang2", "Buku");
console.log(sessionStorage.length);
sessionStorage.clear();
console.log(sessionStorage.length);
```

Output:

```
2
0
```

## Security and Privacy

- Jangan menyimpan kata sandi, token penting, atau data pribadi sensitif.
- Data bisa dibaca oleh skrip lain di halaman yang sama, sehingga rawan jika ada serangan XSS.
- Data tidak dienkripsi otomatis.

## Technical Summary

- Data disimpan sebagai teks. Gunakan `JSON.stringify()` untuk objek.
- Penyimpanan terpisah untuk tiap origin (protokol, domain, dan port).
- Kapasitasnya terbatas, sekitar 5 MB.

## Spesifications

| Item | Keterangan |
|---|---|
| Nama | Web Storage API |
| Standar | HTML Living Standard |
| Bahasa | JavaScript |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | Chrome, Edge, Firefox, Safari |
| Node.js | Sebagian | Tergantung versi dan pengaturan |
| Mode privat | Terbatas | Data hilang setelah sesi privat ditutup |

## Reference

- W3Schools. (n.d.). *HTML Web Storage API*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html5_webstorage.asp
