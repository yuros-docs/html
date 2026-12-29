---
date: 2026-12-28T021:00:00+07:00
title: "HTML Drag and Drop API"
group: "HTML"
sorts: 132
terms: "programming"
owner: "sinta-nurjannah"
description: "Documentation about the HTML Drag and Drop API (draggable, ondragstart, ondragover, ondrop, and DataTransfer), complete with five simple code examples." 
---

## General
**HTML Drag and Drop API** memungkinkan elemen di halaman web "diambil" (*drag*) lalu dipindahkan atau dilepaskan (*drop*) ke lokasi target tertentu menggunakan penunjuk tetikus (*mouse*) atau gestur yang didukung peramban.

## Attribute
Atribut, *event handler*, dan metode utama yang digunakan dalam dokumentasi Drag and Drop API meliputi: **`draggable="true"`**: Atribut global HTML untuk menandai elemen (seperti `<div>`, teks, atau tautan) agar dapat ditarik.
- **`ondragstart`**: *Event* yang dipicu saat pengguna mulai menyeret elemen; biasanya dipakai untuk mengisi payload melalui `event.dataTransfer.setData()`.
- **`ondragover`**: *Event* yang dipicu saat elemen berada di atas target drop; wajib memanggil `event.preventDefault()` agar target mengizinkan operasi *drop*.
- **`ondrop`**: *Event* yang dipicu saat elemen dilepaskan di atas target; dipakai untuk mengambil data dengan `event.dataTransfer.getData()` dan memindahkannya.
- **`dataTransfer.setData(format, data)`**: Menyimpan tipe dan nilai data selama proses *drag and drop* berlangsung.
- **`dataTransfer.getData(format)`**: Membaca kembali data yang sebelumnya disimpan dengan format yang cocok.

## Example

### Contoh 1
Membuat elemen kartu/gambar sederhana dapat ditarik menggunakan atribut `draggable="true"`.
```html
<div id="kartu-buku" draggable="true">Buku Katalog DDC</div>

<script>
  const kartu = document.getElementById("kartu-buku");
  console.log("draggable:", kartu.draggable);
  console.log("teks:", kartu.textContent);
</script>
```

**Output:**
```text
draggable: true
teks: Buku Katalog DDC
```

### Contoh 2
Menyiapkan data saat tarikan dimulai menggunakan `ondragstart` dan `dataTransfer.setData()`.

```html
<div id="item-1" draggable="true" ondragstart="mulaiTarik(event)">Arsip 01</div>

<script>
  function mulaiTarik(ev) {
    ev.dataTransfer.setData("text/plain", ev.target.id);
    console.log("Data tersimpan:", ev.dataTransfer.getData("text/plain"));
  }
</script>
```

**Output:**
```text
Data tersimpan: item-1
```

### Contoh 3
Mengizinkan wadah tujuan menerima *drop* dengan memanggil `preventDefault()` pada `ondragover`.
```html
<div id="rak-tujuan" ondragover="izinkanDrop(event)">Rak Tujuan</div>

<script>
  function izinkanDrop(ev) {
    ev.preventDefault();
    console.log("Target siap menerima drop:", ev.currentTarget.id);
  }
</script>
```

**Output:**
```text
Target siap menerima drop: rak-tujuan
```

### Contoh 4
Memindahkan elemen dari kotak asal ke kotak tujuan saat peristiwa `ondrop` terjadi.
```html
<div id="kotak-asal" ondragover="event.preventDefault()" ondrop="lepas(event)">
  <span id="dokumen-a" draggable="true" ondragstart="mulaiTarik(event)">Dokumen A</span>
</div>
<div id="kotak-tujuan" ondragover="event.preventDefault()" ondrop="lepas(event)"></div>

<script>
  function mulaiTarik(ev) {
    ev.dataTransfer.setData("text", ev.target.id);
  }

  function lepas(ev) {
    ev.preventDefault();
    const idElemen = ev.dataTransfer.getData("text");
    ev.currentTarget.appendChild(document.getElementById(idElemen));
    console.log("Dipindahkan ke:", ev.currentTarget.id);
  }
</script>
```

**Output:**
```text
Dipindahkan ke: kotak-tujuan
```

### Contoh 5
Menarik teks/tautan ke dalam area *drop* dan menampilkan ringkasan status pemindahan.
```html
<a id="tautan-referensi" href="[https://example.com](https://example.com)" draggable="true" ondragstart="mulaiTarik(event)">
  Referensi Digital
</a>
<div id="panel-drop" ondragover="event.preventDefault()" ondrop="terimaTautan(event)"></div>

<script>
  function mulaiTarik(ev) {
    ev.dataTransfer.setData("text", ev.target.textContent.trim());
  }

  function terimaTautan(ev) {
    ev.preventDefault();
    const judul = ev.dataTransfer.getData("text");
    ev.currentTarget.textContent = "Tersimpan: " + judul;
    console.log(ev.currentTarget.textContent);
  }
</script>
```

**Output:**
```text
Tersimpan: Referensi Digital
l
```

## Security and Privacy
- **Data Lintas Konteks Tidak Tepercaya**: Payload `dataTransfer` dapat berasal dari *drag* internal halaman maupun seretan dari tab/aplikasi lain, sehingga nilainya harus divalidasi sebelum dipakai.
- **Hindari Injeksi HTML**: Jangan langsung memasukkan hasil `getData()` ke `innerHTML`; gunakan `textContent` atau `appendChild()` pada elemen yang sudah dikontrol.
- **Privasi & Aksesibilitas**: Fitur *drag and drop* bawaan HTML5 kurang ramah untuk pengguna *keyboard* atau layar sentuh tertentu, sehingga aplikasi produksi sebaiknya menyediakan alternatif tombol atau ARIA *controls*.

## Technical Summary
- **Siklus *Event* Berurutan**: Alur tipikalnya adalah `dragstart` -> `dragenter`/`dragover` -> `drop` -> `dragend`.
- **Peran `preventDefault()`**: Secara bawaan peramban menolak *drop* pada sebagian besar elemen (dan pada tautan/gambar bisa membuka URL), sehingga `preventDefault()` wajib dipanggil di `ondragover` dan `ondrop`.
- **Pemindahan *Node* DOM**: Memanggil `appendChild()` pada elemen yang sudah ada di DOM akan memindahkannya ke wadah baru, bukan menduplikasinya.

## Spesifications
| Spesifikasi | Status / Standar | Keterangan |
| --- | --- | --- |
| **HTML Living Standard (WHATWG)** | Living Standard | Mendefinisikan atribut `draggable`, antarmuka `DataTransfer`, serta *event* drag-and-drop. |
| **UI Events / DOM Event Model** | Standard | Mengatur propagasi *event* penunjuk dan pencegahan perilaku bawaan peramban. |

## Compability
| Peramban Web | Dukungan Drag and Drop API | Versi Minimum Dukungan |
| --- | --- | --- |
| **Google Chrome** | Didukung | Versi 4+ |
| **Microsoft Edge** | Didukung | Versi 9+ |
| **Mozilla Firefox** | Didukung | Versi 3.5+ |
| **Apple Safari** | Didukung | Versi 6+ |
| **Opera** | Didukung | Versi 12+ |

## Reference
- W3Schools. (2026). *HTML Drag and Drop API*. Diakses pada 28 Desember 2026 dari https://www.w3schools.com/html/html5_draganddrop.asp
