---
date: 2026-12-28T09:00:00+07:00
title: "HTML Event Attributes"
group: "html"
sorts: 151
terms: "programing"
owner: 
- "Andini Aida Ramadhani"
description: "A reference categorizing global HTML event attributes that allow web elements to trigger JavaScript code upon user interactions or window events."
---

## General

HTML memiliki kemampuan untuk memicu eksekusi skrip JavaScript secara otomatis ketika terjadi suatu peristiwa (*event*) di dalam peramban, seperti saat halaman selesai dimuat, tombol diklik, atau masukan formulir diubah.

## Attribute

Atribut *event* global di dalam standar HTML dikelompokkan ke dalam tujuh kategori utama berdasarkan pemicunya:

1. **Window Event Attributes:** Dipicu oleh objek `window` (umumnya pada tag `<body>`), seperti `onload`, `onresize`, `onoffline`, `ononline`, `onbeforeprint`, dan `onafterprint`.
2. **Form Events:** Dipicu oleh interaksi pada elemen formulir HTML, meliputi `onchange`, `onfocus`, `onblur`, `oninput`, dan `onsubmit`.
3. **Keyboard Events:** Dipicu saat pengguna menekan atau melepas tombol keyboard, yakni `onkeydown`, `onkeypress`, dan `onkeyup`.
4. **Mouse Events:** Dipicu oleh interaksi kursor mouse pada elemen, seperti `onclick`, `ondblclick`, `onmouseover`, `onmouseout`, `onmousedown`, `onmouseup`, dan `onwheel`.
5. **Drag Events:** Mengatur interaksi seret-dan-lepas (*drag-and-drop*), meliputi `ondrag`, `ondragstart`, `ondragend`, `ondragover`, `ondragenter`, `ondragleave`, dan `ondrop`.
6. **Clipboard Events:** Dipicu oleh aktivitas papan klip, yaitu `oncopy`, `oncut`, dan `onpaste`.
7. **Media Events:** Dipicu oleh elemen media (`<video>`, `<audio>`, `<img>`), seperti `onplay`, `onpause`, `onended`, `onvolumechange`, dan `onerror`.

## Security and Privacy

Kebijakan keamanan **Content Security Policy (CSP)** yang ketat akan memblokir atribut *event* sebaris (*inline event handlers* seperti `onclick="..."`) di dalam tag HTML untuk mencegah serangan *Cross-Site Scripting* (XSS). Gunakan metode `addEventListener()` pada file JavaScript terpisah sebagai praktik keamanan terbaik.

## Technical Summary

Ketika parser HTML memproses atribut *event* pada elemen, peramban membungkus nilai atribut tersebut menjadi fungsi *event handler* pada properti DOM elemen terkait. Di dalam DOM, peristiwa mengalir melalui tiga fase: *Capturing Phase*, *Target Phase*, dan *Bubbling Phase*.

## Spesifications

* **Standar Spesifikasi:** HTML Living Standard (WHATWG) — Section 8.1.5 (`Event handlers`)
* **Penamaan Atribut:** Seluruh atribut event diawali prefiks `on` menggunakan huruf kecil
* **Antarmuka Event DOM:** `Event`, `MouseEvent`, `KeyboardEvent`, `InputEvent`, `DragEvent`, `ClipboardEvent`

## Compability

| Kategori Event HTML | Google Chrome | Mozilla Firefox | Apple Safari | Microsoft Edge |
| :--- | :--- | :--- | :--- | :--- |
| **Window & Form Events** | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh |
| **Mouse & Keyboard Events** | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh |
| **Clipboard Events (`oncopy`, `onpaste`)** | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh |
| **Drag & Drop Events** | Didukung Penuh | Didukung Penuh | Didukung (Desktop) | Didukung Penuh |
| **HTML5 Media Events** | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh |

## Reference

- Mozilla Developer Network. (2024). *Event reference — Web APIs | MDN*. MDN Web Docs. https://mozilla.org
- Refsnes Data. (2024). *HTML Event Attributes*. W3Schools. https://w3schools.com
