---
date: 2026-12-29T00:18:00+07:00
title: "Keyboard Focus and tabindex"
group: "HTML"
sorts: 128
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Explanation of keyboard accessibility, focus indicators, and using the tabindex attribute in HTML."
---

## General

Aksesibilitas *keyboard* memastikan pengguna dapat menavigasi dan mengoperasikan halaman web hanya menggunakan *keyboard* (misalnya dengan tombol `Tab`, `Shift+Tab`, `Enter`, dan `Space`) tanpa bergantung pada *mouse*. Elemen HTML interaktif bawaan seperti `<a>`, `<button>`, `<input>`, `<select>`, dan `<textarea>` secara otomatis dapat menerima fokus (*focusable*).

Untuk mengelola urutan fokus atau membuat elemen non-interaktif dapat menerima fokus, HTML menyediakan atribut `tabindex`. Selain itu, penggunaan indikator fokus visual (`:focus` atau `:focus-visible` di CSS) sangat penting agar pengguna mengetahui elemen mana yang sedang aktif.

## Attribute

* **`tabindex="0"`**: Menjadikan elemen dapat difokuskan mengikuti urutan alami dokumen HTML.
* **`tabindex="-1"`**: Mengeluarkan elemen dari urutan navigasi tombol `Tab`, tetapi masih dapat difokuskan secara terprogram menggunakan JavaScript (`element.focus()`).
* **`tabindex="> 0"`**: Menentukan urutan fokus manual (umumnya dihindari karena dapat mengacaukan alur navigasi alami).
* **`:focus-visible`**: Selektor CSS untuk menampilkan indikator visual fokus secara jelas saat pengguna bernavigasi menggunakan *keyboard*.

## Example

### code snipet 1

Navigasi fokus alami menggunakan elemen interaktif bawaan HTML (`<a>`, `<input>`, dan `<button>`).

```html
<form>
  <label for="email">Email:</label>
  <input type="email" id="email" placeholder="nama@email.com">
  <button type="submit">Kirim</button>
  <a href="/bantuan">Bantuan</a>
</form>
```

**Output:**
Menekan tombol `Tab` akan memindahkan fokus secara berurutan dari kolom input Email, tombol Kirim, lalu tautan Bantuan.

### code snipet 2

Memberikan indikator fokus visual yang jelas pada tombol menggunakan pseudo-kelas CSS `:focus-visible`.

```html
<style>
  button:focus-visible {
    outline: 3px solid #005fcc;
    outline-offset: 2px;
  }
</style>

<button type="button">Simpan Perubahan</button>
```

**Output:**
Saat tombol difokuskan dengan tombol `Tab`, garis tepi biru (`outline`) akan muncul dengan jelas di sekeliling tombol.

### code snipet 3

Menggunakan `tabindex="0"` pada elemen `<div>` agar dapat menerima fokus dalam urutan alami halaman.

```html
<div tabindex="0" style="padding: 10px; border: 1px solid #ccc;">
  Kotak informasi yang dapat difokuskan dengan tombol Tab.
</div>
```

**Output:**
Pengguna dapat mengarahkan fokus ke kotak `<div>` tersebut menggunakan tombol `Tab`.

### code snipet 4

Menggunakan `tabindex="-1"` agar elemen tidak masuk dalam urutan `Tab`, tetapi tetap dapat difokuskan melalui JavaScript.

```html
<h2 id="errorBanner" tabindex="-1">Terjadi kesalahan pada formulir!</h2>
<button type="button" onclick="focusError()">Lihat Pesan Error</button>

<script>
function focusError() {
  document.getElementById("errorBanner").focus();
}
</script>
```

**Output:**
Elemen `<h2>` dilewati saat menekan `Tab`, tetapi fokus langsung berpindah ke elemen tersebut saat tombol diklik.

### code snipet 5

Contoh elemen kustom menggunakan `<button>` asli dibandingkan elemen `<div>` agar aksesibilitas *keyboard* (tombol `Enter` dan `Space`) langsung berfungsi.

```html
<!-- Direkomendasikan -->
<button type="button" onclick="alert('Menu dibuka')">Buka Menu</button>
```

**Output:**
Tombol dapat difokuskan dengan `Tab` dan langsung diaktifkan dengan menekan `Enter` atau `Space`.

## Security and Privacy

Tidak ada dampak langsung terhadap keamanan dan privasi pada pengaturan fokus *keyboard* dan `tabindex`.

## Technical Summary

Peramban membangun *focus order* berdasarkan urutan elemen di dalam DOM. Atribut `tabindex` memodifikasi perilaku fokus pada *accessibility tree* sehingga elemen tertentu dapat disertakan, dikeluarkan, atau difokuskan secara terprogram.

## Spesifications

* Bagian dari standar HTML5 Global Attributes (`tabindex`).
* Mengacu pada pedoman aksesibilitas web WCAG 2.1 (Focus Order dan Focus Visible).

## Compability

| Teknologi | Status | Keterangan |
| :--- | :--- | :--- |
| Modern Web Browsers & Screen Readers | Kompatibel | Didukung penuh oleh Chrome, Firefox, Edge, Safari, serta pembaca layar seperti NVDA dan VoiceOver. |

## Reference

* W3Schools. (n.d.). *HTML Accessibility - Keyboard Focus and tabindex*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/html/html_accessibility_keyboard.asp
