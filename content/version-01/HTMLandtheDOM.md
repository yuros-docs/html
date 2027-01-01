---
date: 2026-12-29T09:00:00+07:00
title: "HTML DOM (Document Object Model)"
group: "HTML"
sorts: 140
terms: "progaming"
owner: Mutiara Rengganis
description: "penjelasan lengkap mengenai HTML DOM (Document Object Model), cara kerja pohon objek, manipulasi elemen dengan JavaScript, beserta contoh kode dan output."
---

## General

**HTML DOM (Document Object Model)** adalah antarmuka pemrograman standar untuk dokumen HTML yang merepresentasikan halaman web sebagai struktur pohon objek (*tree structure*). Setiap elemen HTML, atribut, dan teks di dalam dokumen dianggap sebagai sebuah **node** (simpul) atau objek.

Dengan adanya DOM, bahasa pemrograman seperti **JavaScript** dapat berinteraksi secara dinamis dengan halaman web untuk:
* Mengubah konten teks dan struktur elemen HTML.
* Mengubah atribut HTML (seperti `src`, `href`, atau `class`).
* Mengubah gaya tampilan (CSS) secara langsung.
* Menambahkan atau menghapus elemen HTML yang ada.
* Merespons interaksi pengguna melalui *event* (seperti klik tombol, ketikan *keyboard*, atau pergerakan *mouse*).

## Attribute

Dalam konteks manipulasi DOM menggunakan JavaScript, tidak ada atribut HTML khusus untuk "DOM" itu sendiri, melainkan **properti dan metode bawaan objek `document` serta elemen (Node/Element)** yang sering digunakan:

* **`id`**: Atribut HTML paling penting untuk menargetkan satu elemen unik secara cepat menggunakan `document.getElementById()`.
* **`class`**: Digunakan untuk mengelompokkan beberapa elemen agar bisa diakses sekaligus menggunakan `document.getElementsByClassName()` atau `document.querySelectorAll()`.
* **`innerHTML` / `textContent`**: Properti objek DOM untuk membaca atau mengganti isi teks/HTML di dalam sebuah elemen.
* **`style`**: Properti untuk mengubah aturan CSS elemen secara *inline* melalui JavaScript.
* **`value`**: Properti khusus pada elemen formulir (seperti `<input>`) untuk mengambil atau mengubah nilai yang diketik pengguna.

## Example

Berikut adalah lima contoh penerapan kasus sederhana manipulasi HTML DOM menggunakan JavaScript beserta output tampilannya.

### code snipet 1: Mengubah Teks Elemen dengan `getElementById()`

Contoh paling dasar untuk mencari sebuah elemen berdasarkan `id`-nya lalu mengganti isi teksnya.

```html
<p id="pesan">Teks awal sebelum diubah.</p>
<button onclick="ubahTeks()">Ubah Teks</button>

<script>
  function ubahTeks() {
    document.getElementById("pesan").textContent = "Halo! Teks berhasil diubah melalui DOM.";
  }
</script>
```

**Output:**
> *(Sebelum tombol diklik)*
> Teks awal sebelum diubah.
> `[ Ubah Teks ]`
>
> *(Setelah tombol diklik)*
> Halo! Teks berhasil diubah melalui DOM.
> `[ Ubah Teks ]`

### code snipet 2: Mengubah Gaya CSS Secara Dinamis (`element.style`)

Mengubah warna teks dan ukuran huruf pada sebuah judul saat pengguna menekan tombol.

```html
<h3 id="judul">Judul Web Interaktif</h3>
<button onclick="gantiGaya()">Ubah Warna & Ukuran</button>

<script>
  function gantiGaya() {
    const elemen = document.getElementById("judul");
    elemen.style.color = "blue";
    elemen.style.fontSize = "28px";
  }
</script>
```

**Output:**
> *(Sebelum tombol diklik)*
> **Judul Web Interaktif** *(Warna hitam, ukuran standar)*
> `[ Ubah Warna & Ukuran ]`
>
> *(Setelah tombol diklik)*
> **Judul Web Interaktif** *(Teks berubah menjadi warna biru dan berukuran lebih besar)*
> `[ Ubah Warna & Ukuran ]`

### code snipet 3: Menambahkan Elemen Baru ke Dalam Halaman (`createElement` & `appendChild`)

Membuat item daftar (`<li>`) baru dan memasukkannya ke dalam daftar yang sudah ada.

```html
<ul id="daftarBelanja">
  <li>Beras</li>
  <li>Gula</li>
</ul>
<button onclick="tambahItem()">Tambah Kopi</button>

<script>
  function tambahItem() {
    const itemBaru = document.createElement("li");
    itemBaru.textContent = "Kopi";
    document.getElementById("daftarBelanja").appendChild(itemBaru);
  }
</script>
```

**Output:**
> *(Sebelum tombol diklik)*
> * Beras
> * Gula
> `[ Tambah Kopi ]`
>
> *(Setelah tombol diklik)*
> * Beras
> * Gula
> * Kopi
> `[ Tambah Kopi ]`

### code snipet 4: Menggunakan `querySelector()` dan Menangani Input Pengguna

Mengambil teks yang diketik pengguna dari kotak input lalu menampilkannya sebagai sapaan.

```html
<input type="text" id="inputNama" placeholder="Masukkan nama Anda">
<button onclick="sapa()">Sapa Saya</button>
<p id="hasilSapaan"></p>

<script>
  function sapa() {
    const nama = document.querySelector("#inputNama").value;
    document.querySelector("#hasilSapaan").textContent = "Selamat datang, " + nama + "!";
  }
</script>
```

**Output:**
> *(Pengguna mengetik "Mutiara" lalu mengklik tombol)*
> `[ Mutiara ]` `[ Sapa Saya ]`
>
> Selamat datang, Mutiara!

### code snipet 5: Menambahkan *Event Listener* (`addEventListener`)

Cara modern memisahkan kode JavaScript dari HTML untuk merespons klik pengguna.

```html
<button id="tombolHitung">Klik Saya: 0</button>

<script>
  let hitung = 0;
  const tombol = document.getElementById("tombolHitung");

  tombol.addEventListener("click", function() {
    hitung++;
    tombol.textContent = "Klik Saya: " + hitung;
  });
</script>
```

**Output:**
> *(Saat pertama kali dimuat)*
> `[ Klik Saya: 0 ]`
>
> *(Setelah tombol diklik 3 kali)*
> `[ Klik Saya: 3 ]`

## Security and Privacy

* **DOM-Based Cross-Site Scripting (XSS):** Menggunakan properti `innerHTML` untuk menyisipkan data dari input pengguna secara langsung sangat berisiko karena peramban akan mengeksekusi tag `<script>` atau atribut *event* berbahaya. **Solusi:** Gunakan `textContent` atau `innerText` jika hanya ingin menampilkan teks biasa, atau lakukan sanitasi data terlebih dahulu.
* **Manipulasi Data Sisi Klien:** Perubahan yang dilakukan melalui DOM hanya terjadi di peramban pengguna (*client-side*). Jangan pernah mengandalkan manipulasi DOM sebagai validasi keamanan utama (misalnya menyembunyikan tombol admin menggunakan CSS/DOM), karena pengguna dapat dengan mudah mengubah DOM kembali melalui *Developer Tools*.

## Technical Summary

| Kategori | Detail Teknis |
| :--- | :--- |
| **Struktur Data** | Pohon hierarki (*Tree Structure* terdiri dari Document, Element, Attribute, dan Text Node) |
| **Objek Utama** | `window.document` (titik masuk utama ke seluruh struktur halaman) |
| **Bahasa Utama** | JavaScript (ECMAScript) melalui Web API peramban |
| **Sifat Pembaruan** | *Live* (perubahan pada DOM langsung memperbarui tampilan halaman di memori/layar) |
| **Dampak Performa** | Manipulasi DOM yang terlalu sering dapat memicu *reflow* dan *repaint* yang memperlambat halaman |

## Spesifications

Standar HTML DOM dikembangkan dan dikelola oleh organisasi standar web berikut:

* **DOM Living Standard (WHATWG):** Spesifikasi utama yang selalu diperbarui untuk mendefinisikan model node, *event*, dan metode manipulasi dokumen di peramban modern.
* **W3C DOM Level 1, 2, dan 3:** Standar historis dari *World Wide Web Consortium* yang menjadi fondasi awal antarmuka pemrograman dokumen HTML dan XML.

## Compability

HTML DOM didukung secara menyeluruh di seluruh peramban web modern serta lingkungan pengembangan web.

| Browser / Teknologi | Dukungan DOM Dasar | `querySelector` / `addEventListener` | Catatan |
| :--- | :--- | :--- | :--- |
| **Google Chrome** | Ya (v1+) | Penuh | Mendukung seluruh API DOM modern |
| **Mozilla Firefox** | Ya (v1+) | Penuh | Mendukung seluruh API DOM modern |
| **Microsoft Edge** | Ya (v12+) | Penuh | Mendukung seluruh API DOM modern |
| **Apple Safari** | Ya (v1+) | Penuh | Mendukung seluruh API DOM modern |
| **Opera** | Ya (v9+) | Penuh | Mendukung seluruh API DOM modern |
| **Node.js (Server)** | Tidak secara native | Memerlukan library | Perlu paket pihak ketiga seperti `jsdom` |

## Reference

* Mozilla Developer Network. (2024). *Introduction to the DOM*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction
* W3Schools. (2024). *HTML DOM Tutorial*. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_advanced_dom.asp
* WHATWG. (2024). *DOM Living Standard*. https://dom.spec.whatwg.org/
