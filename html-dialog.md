---
date: 2026-12-28T12:17:00+07:00
title: "HTML Dialog (<dialog> Element)"
group: "HTML"
sorts: 24
terms: "programing"
owner: Aisha Kamila
description: "Comprehensive documentation on the HTML <dialog> element for creating modal and non-modal dialog boxes, how to open and close them, styling with CSS ::backdrop, and controls without JavaScript."
---

## General
Elemen HTML `<dialog>` digunakan untuk membuat kotak *pop-up* yang muncul di bagian atas halaman web, seperti pesan penting, kotak konfirmasi, pertanyaan, atau formulir singkat. Browser menangani sebagian besar perilakunya secara otomatis—mulai dari menampilkan dialog di lapisan paling atas, meredupkan latar belakang halaman (*backdrop*), menutup dialog saat pengguna menekan tombol `Esc`, hingga memindahkan fokus *keyboard* ke dalam dialog[cite: 21].

Dialog umumnya digunakan untuk:
- Kotak konfirmasi (misalnya *"Apakah Anda yakin ingin menghapus ini?"*)
- Formulir *login* atau pendaftaran (*sign-up*)
- Pesan penting yang wajib dibaca oleh pengguna[cite: 21]

## Attribute
Berikut adalah atribut, metode, dan elemen pendukung utama pada HTML `<dialog>`:

- **Metode JavaScript**
  - `showModal()`: Membuka dialog secara **modal** (memblokir sisa halaman hingga dialog ditutup, menampilkan *backdrop* yang bisa di-style dengan `::backdrop`, dan tertutup dengan tombol `Esc`).
  - `show()`: Membuka dialog secara **non-modal** (halaman di belakang tetap dapat digunakan, tanpa *backdrop*, tidak tertutup otomatis oleh tombol `Esc`, cocok untuk kotak bantuan kecil atau jendela *chat*).
  - `close()`: Menutup dialog yang sedang terbuka.
- **Atribut HTML**
  - `open`: Menentukan bahwa dialog dalam keadaan terbuka/tampil saat halaman dimuat.
  - `closedby="any"`: Memungkinkan pengguna menutup dialog dengan mengklik area di luar kotak dialog (*backdrop*).
  - `method="dialog"` (pada `<form>`): Menutup dialog secara otomatis saat formulir di dalamnya dikirim (*submit*) tanpa memerlukan JavaScript.
  - `commandfor` & `command` (pada `<button>`): Atribut HTML baru untuk membuka (`show-modal`) dan menutup (`close`) dialog tanpa JavaScript berdasarkan `id` dialog.
- **Pseudo-elemen CSS**
  - `::backdrop`: Mengatur tampilan lapisan latar belakang di belakang dialog saat dibuka menggunakan `showModal()`[cite: 21].

## Example

### code snipet 1
**Dialog Modal Dasar dengan Tombol Buka dan Tutup**
```html
<button id="openBtn">Buka Dialog</button>

<dialog id="myDialog">
  <p>Halo! Ini adalah kotak dialog modal.</p>
  <button id="closeBtn">Tutup</button>
</dialog>

<script>
  const dialog = document.getElementById("myDialog");
  document.getElementById("openBtn").addEventListener("click", () => {
    dialog.showModal();
  });
  document.getElementById("closeBtn").addEventListener("click", () => {
    dialog.close();
  });
</script>
```

### code snipet 2
**Membuka Dialog Non-Modal dengan `show()`**
```html
<button id="openNote">Buka Catatan</button>

<dialog id="noteDialog">
  <p>Catatan kecil: halaman di belakang tetap bisa diklik.</p>
  <button id="closeNote">Tutup</button>
</dialog>

<script>
  const noteDialog = document.getElementById("noteDialog");
  document.getElementById("openNote").addEventListener("click", () => {
    noteDialog.show();
  });
  document.getElementById("closeNote").addEventListener("click", () => {
    noteDialog.close();
  });
</script>
```

### code snipet 3
**Menutup Dialog Menggunakan `<form method="dialog">` Tanpa JavaScript**
```html
<dialog open>
  <form method="dialog">
    <p>Apakah Anda ingin menyimpan perubahan?</p>
    <button value="no">Tidak</button>
    <button value="yes">Ya</button>
  </form>
</dialog>
```

### code snipet 4
**Menutup Dialog dengan Mengklik Area Luar (`closedby="any"`)**
```html
<button onclick="document.getElementById('infoDialog').showModal()">
  Info
</button>

<dialog id="infoDialog" closedby="any">
  <p>Klik di luar kotak ini untuk menutup dialog.</p>
  <button onclick="this.closest('dialog').close()">Tutup</button>
</dialog>
```

### code snipet 5
**Styling Kotak `<dialog>` dengan CSS**
```css
dialog {
  border: none;
  border-radius: 10px;
  padding: 24px;
  max-width: 420px;
  box-shadow: 0 6px 24px rgba(0, 0, 0, 0.25);
  font-family: sans-serif;
}
```

### code snipet 6
**Styling Latar Belakang Dialog dengan `::backdrop` Gelap**
```css
dialog::backdrop {
  background: rgba(0, 0, 0, 0.55); /* meredupkan halaman di belakang */
}
```

### code snipet 7
**Styling `::backdrop` dengan Gradasi Warna (*Gradient*)**
```css
dialog::backdrop {
  background-color: #1fc8db; /* fallback jika browser tidak mendukung gradasi */
  background-image: linear-gradient(140deg, #EADEDB 0%, #BC70A4 50%, #BFD641 75%);
  opacity: 0.75;
}
```

### code snipet 8
**Membuka dan Menutup Dialog Tanpa JavaScript (`commandfor` & `command`)**
```html
<button commandfor="nativeDialog" command="show-modal">Buka Dialog</button>

<dialog id="nativeDialog">
  <p>Halo! Dialog ini bekerja tanpa JavaScript.</p>
  <button commandfor="nativeDialog" command="close">Tutup</button>
</dialog>
```

### code snipet 9
**Perbandingan Modal `<dialog>` Lengkap dengan `form` dan `::backdrop`**
```html
<!DOCTYPE html>
<html>
<head>
<style>
  dialog::backdrop { background: rgba(15, 23, 42, 0.6); }
  dialog { border: none; border-radius: 8px; padding: 20px; }
</style>
</head>
<body>
  <button id="deleteBtn">Hapus Data</button>
  <dialog id="confirmDialog">
    <form method="dialog">
      <p>Yakin ingin menghapus item ini?</p>
      <button value="cancel">Batal</button>
      <button value="confirm">Hapus</button>
    </form>
  </dialog>
  <script>
    const d = document.getElementById("confirmDialog");
    document.getElementById("deleteBtn").onclick = () => d.showModal();
  </script>
</body>
</html>
```

## Security and Privacy
- **Aksesibilitas & Manajemen Fokus**: Menggunakan elemen native `<dialog>` dengan `showModal()` secara otomatis mengunci interaksi hanya di dalam kotak dialog dan memindahkan fokus *keyboard*, sehingga mencegah pengguna berinteraksi secara tidak sengaja dengan elemen sensitif di latar belakang halaman[cite: 21].
- **Penanganan Input Formulir**: Saat menggunakan `<form method="dialog">` untuk konfirmasi atau *login*, pastikan validasi data tetap dilakukan dengan aman dan tidak menyimpan kredensial sensitif secara terbuka di dalam teks HTML[cite: 21].
- **Privasi Data**: Elemen `<dialog>` berjalan sepenuhnya di sisi klien (*client-side*) di dalam browser tanpa mengirimkan data ke pihak ketiga.

## Technical Summary
Secara teknis, elemen `<dialog>` berstatus tersembunyi secara *default* hingga dibuka menggunakan atribut `open`, metode `show()`, atau `showModal()`[cite: 21]. Saat dibuka sebagai **modal** (`showModal()`), browser menempatkan dialog pada *top layer* halaman, memblokir akses ke konten di belakangnya, dan menambahkan pseudo-elemen `::backdrop`[cite: 21]. Untuk kasus yang lebih ringan seperti menu, *tooltip*, atau notifikasi yang tidak mengharuskan pengguna merespons sebelum melanjutkan, **Popover API** lebih disarankan dibanding modal `<dialog>`[cite: 21].

## Spesifications
- **Tag HTML**: `<dialog>`
- **Metode Kontrol**: `showModal()`, `show()`, `close()`
- **Atribut Pendukung**: `open`, `closedby="any"`, `method="dialog"` (pada `<form>`), `commandfor` & `command` (pada `<button>`)
- **Pseudo-elemen CSS**: `::backdrop`[cite: 21]

## Compability

| Fitur / Teknologi | Modal `<dialog>` (`showModal()`) | Non-Modal `<dialog>` (`show()`) | Popover |
| :--- | :--- | :--- | :--- |
| **Memblokir Halaman Utama** | Ya | Tidak | Tidak |
| **Backdrop (`::backdrop`)** | Ya | Tidak | Tergantung styling |
| **Tutup dengan Tombol `Esc`** | Ya (Otomatis) | Tidak | Ya |
| **Tutup Saat Klik di Luar** | Hanya dengan `closedby="any"` | Tidak | Ya (Default) |
| **Kebutuhan JavaScript** | Opsional (bisa pakai `commandfor`/`command`) | Memerlukan JS (`show()`) | Tidak perlu JS |
| **Penggunaan Ideal** | Konfirmasi, formulir, peringatan penting | Kotak bantuan kecil, *chat window* | Menu, *tooltip*, petunjuk, notifikasi |

*Catatan: Atribut `commandfor` dan `command` merupakan fitur baru; periksa dukungan browser terlebih dahulu dan gunakan metode JavaScript jika perlu mendukung browser versi lama[cite: 21].*

## Reference
- Mozilla Developer Network (MDN). (n.d.). *\<dialog\>: The Dialog element*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog
- W3Schools. (n.d.). *HTML Dialog*. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_dialog.asp
