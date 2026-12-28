---
date: 2026-12-26 22:00:00+07:00
title: "HTML Progress and Meter"
group: "HTML"
sorts: 111
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to using HTML progress and meter elements to display task completion and measurements within a known range."
---

## General
HTML memiliki dua elemen yang menampilkan nilai dalam bentuk batang (*bar*):

- **`<progress>`**: Menunjukkan seberapa banyak suatu tugas telah selesai (mis. progres unduhan).
- **`<meter>`**: Menunjukkan pengukuran dalam rentang yang diketahui (mis. penggunaan disk, level baterai, nilai ujian).

Browser menggambar batang secara otomatis tanpa memerlukan gambar atau CSS tambahan.

Atribut `value` pada `<progress>` menentukan kemajuan saat ini, sedangkan `max` adalah total nilai. Jika `value` dihilangkan, browser menampilkan batang bergerak (*indeterminate*) yang menandakan proses sedang berjalan.

Pada `<meter>`, rentang diatur dengan `min` dan `max` (default 0 sampai 1). Atribut `low`, `high`, dan `optimum` dapat digunakan untuk menunjukkan apakah nilai bagus atau buruk melalui warna batang (hijau/kuning/merah).

## Attribute
Atribut dan elemen pada `<progress>` dan `<meter>`:

- **`<progress>`**: Elemen untuk progres tugas yang menuju penyelesaian.
- **`value`**: Nilai kemajuan/pengukuran saat ini.
- **`max`**: Nilai maksimum rentang.
- **`<meter>`**: Elemen untuk pengukuran skalar dalam rentang tertentu.
- **`min`**: Nilai minimum rentang pada `<meter>`.
- **`low`**: Batas bawah rentang (di bawahnya dianggap rendah).
- **`high`**: Batas atas rentang (di atasnya dianggap tinggi).
- **`optimum`**: Nilai ideal yang menentukan apakah nilai termasuk baik/buruk.
- **`<label for="...">`**: Elemen aksesibilitas untuk memberi nama pada batang.

## Example

###  code snipet 1

```html
<!DOCTYPE html>
<html>
<body>
  <label for="upload">Mengunggah foto profil:</label>
  <progress id="upload" value="45" max="100">45%</progress>
  <p>Berkas sedang dikirim ke server.</p>
</body>
</html>
```

Output:

```text
Mengunggah foto profil:
[█████████░░░░░░░░░░░] 45%
Berkas sedang dikirim ke server.
```

###  code snipet 2

```html
<!DOCTYPE html>
<html>
<body>
  <label for="loading">Memuat data:</label>
  <progress id="loading" max="100"></progress>
  <p>Mohon tunggu sebentar...</p>
</body>
</html>
```

Output:

```text
Memuat data:
[░░░░░░░░░░░░░░░░░░░░] (batang bergerak)
Mohon tunggu sebentar...
```

###  code snipet 3

```html
<!DOCTYPE html>
<html>
<body>
  <label for="storage">Ruang penyimpanan terpakai:</label>
  <meter id="storage" value="75" min="0" max="100">75%</meter>
  <p>75 dari 100 GB telah digunakan.</p>
</body>
</html>
```

Output:

```text
Ruang penyimpanan terpakai:
[███████████████░░░░░] 75%
75 dari 100 GB telah digunakan.
```

###  code snipet 4

```html
<!DOCTYPE html>
<html>
<body>
  <p>Level baterai:</p>
  <meter value="85" min="0" max="100" low="20" high="80" optimum="100">85%</meter>
  <meter value="50" min="0" max="100" low="20" high="80" optimum="100">50%</meter>
  <meter value="15" min="0" max="100" low="20" high="80" optimum="100">15%</meter>
</body>
</html>
```

Output:

```text
Level baterai:
[█████████████████░░░] 85%  (hijau)
[██████████░░░░░░░░░░] 50%  (kuning)
[███░░░░░░░░░░░░░░░░░] 15%  (merah)
```

###  code snipet 5

```html
<!DOCTYPE html>
<html>
<body>
  <label for="formProgress">Kemajuan pengisian formulir:</label>
  <progress id="formProgress" value="0" max="4">0 dari 4</progress>
  <p id="stepInfo">0 dari 4 langkah selesai.</p>
  <button onclick="completeStep()">Selesaikan Langkah</button>

  <script>
    function completeStep() {
      var bar = document.getElementById("formProgress");
      if (bar.value < bar.max) {
        bar.value = bar.value + 1;
      }
      document.getElementById("stepInfo").innerHTML =
        bar.value + " dari " + bar.max + " langkah selesai.";
    }
  </script>
</body>
</html>
```

Output (setelah tombol diklik 1 kali):

```text
Kemajuan pengisian formulir:
[█████░░░░░░░░░░░░░░░] 1 dari 4
1 dari 4 langkah selesai.
```

## Security and Privacy
- **Validasi Batas Nilai**: Atribut `value` yang melebihi `max` atau di bawah `min` dapat ditampilkan secara tidak konsisten; validasi nilainya di sisi server/JavaScript agar tetap dalam rentang.
- **Manipulasi DOM**: Saat memperbarui `value` melalui JavaScript, pastikan data berasal dari sumber tepercaya dan tidak disisipkan langsung ke `innerHTML` tanpa sanitasi (risiko XSS).

## Technical Summary
- `<progress>` digunakan untuk kemajuan tugas (0 hingga `max`, default `max=1`), sedangkan `<meter>` untuk pengukuran dalam rentang (`min` hingga `max`).
- Tanpa atribut `value`, `<progress>` menjadi *indeterminate* (animasi batang bergerak).
- `<meter>` tidak boleh digunakan untuk progres; gunakan `<progress>`.
- Warna default batang `meter` diatur browser berdasarkan `low`, `high`, dan `optimum`, namun tampilan dapat berbeda antar browser.
- Selalu sediakan teks fallback di antara tag pembuka dan penutup untuk browser lama dan pembaca layar.

## Spesifications
- **Standar**: HTML Living Standard (WHATWG).
- **Default `max`**: `1` (baik untuk `<progress>` maupun `<meter>` jika tidak ditentukan).
- **Default `min` pada `<meter>`**: `0`.
- **Rentang Nilai**: `value` harus berada di antara `min` dan `max`.
- **Kategori Konten**: *Flow content*, *Phrasing content*, *Labelable*.

## Compability

| Fitur | Chrome / Edge | Firefox | Safari | Catatan Kompatibilitas |
|---|---|---|---|---|
| `<progress>` | Didukung penuh | Didukung penuh | Didukung penuh | Default styling berbeda tiap browser. |
| `<meter>` | Didukung penuh | Didukung penuh | Didukung penuh | Warna batang bergantung tema OS/browser. |
| Atribut `low`, `high`, `optimum` | Didukung | Didukung | Didukung | Hanya berlaku pada `<meter>`. |
| `<progress>` tanpa `value` | Didukung | Didukung | Didukung | Menampilkan animasi indeterminate. |
| Internet Explorer | IE10+ | — | — | Tidak mendukung styling CSS penuh pada elemen. |

## Reference

- W3Schools. (n.d.). *HTML progress and meter*. W3Schools. https://www.w3schools.com/html/html_progress_meter.asp
