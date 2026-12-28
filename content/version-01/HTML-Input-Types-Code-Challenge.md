---
date: 2026-12-28T09:00:00+07:00
title: "HTML Input Types Code Challenge"
group: "HTML"
sorts: 109
terms: "programing"
owner: Nur Adelia Sispa
description: "Explanation of HTML input types along with example code."
---

## General

Elemen `<input>` dipakai untuk menerima data dari pengguna. Jenis datanya ditentukan oleh atribut `type`, misalnya teks, email, kata sandi, angka, atau tanggal. Jika `type` tidak ditulis, jenisnya adalah `text`.

Code Challenge pada halaman ini berupa latihan membuat form login.

## Attribute

| Atribut / Type | Fungsi |
|---|---|
| `type="email"` | Isian alamat email |
| `type="password"` | Karakter disembunyikan |
| `type="number"` | Isian angka |
| `type="date"` | Pilihan tanggal |
| `type="radio"` | Memilih satu pilihan |
| `type="checkbox"` | Memilih lebih dari satu |
| `type="submit"` | Mengirim form |
| `required` | Wajib diisi |

## Example

Bentuk umum:

```html
<form>
  <label for="idInput">Label</label>
  <input type="jenis" id="idInput" name="namaData">
</form>
```

### code snipet 1

Form login anggota perpustakaan.

```html
<form>
  <label for="surel">Email anggota:</label>
  <input type="email" id="surel" name="surel" required><br>
  <label for="sandi">Kata sandi:</label>
  <input type="password" id="sandi" name="sandi" required><br>
  <input type="submit" value="Masuk">
</form>
```

Output:

```
Kolom email, kolom kata sandi, dan tombol "Masuk"
```

### code snipet 2

Peminjaman ruang belajar.

```html
<form>
  <label for="tgl">Tanggal:</label>
  <input type="date" id="tgl" name="tgl"><br>
  <label for="orang">Jumlah orang:</label>
  <input type="number" id="orang" name="orang" min="1" max="8">
</form>
```

Output:

```
Pilihan tanggal dan kolom angka 1 sampai 8
```

### code snipet 3

Pilihan minuman.

```html
<form>
  <input type="radio" id="panas" name="suhu" value="panas">
  <label for="panas">Panas</label>
  <input type="radio" id="dingin" name="suhu" value="dingin">
  <label for="dingin">Dingin</label><br>
  <input type="checkbox" id="gula" name="gula">
  <label for="gula">Tambah gula</label>
</form>
```

Output:

```
Dua pilihan suhu (pilih satu) dan satu kotak centang gula
```

### code snipet 4

Pengaturan tampilan.

```html
<form>
  <label for="warna">Warna tema:</label>
  <input type="color" id="warna" name="warna" value="#008080"><br>
  <label for="ukuran">Ukuran huruf:</label>
  <input type="range" id="ukuran" name="ukuran" min="12" max="24">
</form>
```

Output:

```
Pemilih warna dan penggeser ukuran huruf
```

### code snipet 5

Pencarian dan nomor telepon.

```html
<form>
  <input type="search" name="cari" placeholder="Cari judul buku"><br>
  <input type="tel" name="telepon" placeholder="Nomor HP"><br>
  <input type="reset" value="Hapus Isian">
</form>
```

Output:

```
Kolom pencarian, kolom nomor HP, dan tombol "Hapus Isian"
```

## Security and Privacy

- `type="password"` hanya menyembunyikan tampilan, bukan mengenkripsi data.
- Kirim data login lewat HTTPS dengan `method="post"`.
- Validasi di browser bisa dilewati, jadi server tetap harus memeriksa data.

## Technical Summary

- Atribut `name` diperlukan agar data ikut terkirim.
- Radio button dengan `name` yang sama menjadi satu kelompok.
- `<label for>` harus sama dengan `id` input.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | HTML |
| Standar | HTML Living Standard |
| Elemen | `<input>` |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | Tampilan bisa sedikit berbeda |
| Browser HP | Ya | Keyboard menyesuaikan jenis input |
| JavaScript | Ya | Untuk validasi tambahan |

## Reference

- W3Schools. (n.d.). *HTML input types code challenge*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_challenges_input_types.asp
