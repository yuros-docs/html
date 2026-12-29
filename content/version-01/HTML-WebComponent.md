---
date: 2026-12-28T10:44:00+07:00
title: "Web Components"
group: "HTML Advanced"
sorts: 142
terms: "programing"
owner: Azmia El Fakhira Averus
description: "Explanation of HTML Web Components covering HTML templates, custom elements, and Shadow DOM based on W3Schools documentation."
---

## General
Web Components memungkinkan pembuatan elemen kustom yang dapat digunakan ulang (*reusable*) di halaman web dengan tiga teknologi utama: **HTML templates** (`<template>`), **Custom Elements**, dan **Shadow DOM**. Elemen `<template>` menyimpan markup tersembunyi saat halaman dimuat dan baru dirender ketika digandakan via JavaScript; Custom Elements mendaftarkan tag baru (wajib huruf kecil dan mengandung tanda hubung `-`); sedangkan Shadow DOM mengisolasi struktur dan gaya CSS agar tidak bocor keluar maupun tertimpa gaya halaman utama.

## Attribute
| Atribut / API | Deskripsi |
| :--- | :--- |
| **`<template>`** | Wadah konten HTML tersembunyi saat *page load* hingga disalin lewat `content.cloneNode(true)` |
| **Nama Custom Element** | Harus diawali huruf kecil dan memuat tanda hubung (`-`) agar tidak bentrok dengan elemen HTML masa depan |
| **`extends HTMLElement`** | Kelas dasar untuk mendefinisikan perilaku elemen kustom |
| **`connectedCallback()`** | *Lifecycle hook* yang dipanggil setiap kali elemen ditambahkan ke halaman |
| **`customElements.define(name, cls)`** | Mendaftarkan nama tag kustom beserta konstruktor kelasnya |
| **`attachShadow({ mode })`** | Membuat Shadow DOM terenkapsulasi di dalam elemen kustom |

## Example

### code snipet 1
```html
<template id="menuCardTpl">
  <div class="card">
    <span class="title">Item Menu</span>
  </div>
</template>
<div id="menuContainer"></div>
<script>
  const tpl = document.getElementById("menuCardTpl");
  const clone = tpl.content.cloneNode(true);
  document.getElementById("menuContainer").appendChild(clone);
</script>
```

### code snipet 2
```html
<status-badge label="Siap"></status-badge>
<script>
  class StatusBadge extends HTMLElement {
    connectedCallback() {
      const label = this.getAttribute("label") || "Draft";
      this.textContent = `[${label}]`;
    }
  }
  customElements.define("status-badge", StatusBadge);
</script>
```

### code snipet 3
```html
<info-panel></info-panel>
<script>
  class InfoPanel extends HTMLElement {
    connectedCallback() {
      const shadow = this.attachShadow({ mode: "open" });
      shadow.innerHTML = `<style>:host { display: block; padding: 8px; }</style><slot>Kosong</slot>`;
    }
  }
  customElements.define("info-panel", InfoPanel);
</script>
```

### code snipet 4
```html
<template id="rowTpl">
  <tr><td class="col-nama"></td></tr>
</template>
<script>
  function buatBaris(nama) {
    const frag = document.getElementById("rowTpl").content.cloneNode(true);
    frag.querySelector(".col-nama").textContent = nama;
    return frag;
  }
</script>
```

### code snipet 5
```html
<price-tag currency="IDR" amount="25000"></price-tag>
<script>
  class PriceTag extends HTMLElement {
    connectedCallback() {
      const cur = this.getAttribute("currency") ?? "USD";
      const amt = this.getAttribute("amount") ?? "0";
      this.innerHTML = `<strong>${cur}${amt}</strong>`;
    }
  }
  customElements.define("price-tag", PriceTag);
</script>
```

## Security and Privacy
- Saat mengisi konten komponen dari atribut atau input pengguna, hindari penyisipan HTML mentah yang tidak tersanitasi (`innerHTML`) agar tidak memicu celah XSS.
- Enkapsulasi Shadow DOM membatasi kebocoran gaya CSS, tetapi bukan batas keamanan kriptografis atau kontrol akses data sensitif.

## Technical Summary
- `template.content` mengembalikan `DocumentFragment` yang dapat dikloning berulang kali dengan `cloneNode(true)` sebelum di-*append* ke DOM.
- Pemisahan gaya di dalam Shadow DOM menjaga konsistensi komponen lintas halaman tanpa mengubah aturan CSS global.

## Spesifications
- Standar: Web Components (HTML `<template>`, Custom Elements v1, Shadow DOM).
- Konvensi penamaan tag kustom: *lowercase* dengan minimal satu tanda hubung (`-`).

## Compability
- Didukung oleh *browser* modern; pada contoh materi menggunakan API standar `customElements.define()` dan `attachShadow()`.

## Reference
- W3Schools. (n.d.). HTML web components. W3Schools. ([https://www.w3schools.com/html/html_advanced_components.asp]
