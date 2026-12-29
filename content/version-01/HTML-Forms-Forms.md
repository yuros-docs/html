---
date: 2026-12-29 09:13:00 +07:00
title: "HTML Forms"
group: "html"
sorts: 107
terms: "programing"
owner: Ayu Kamila
description: "Understanding the use of form elements in HTML to collect and submit user input."
---

## General

HTML Forms merupakan fitur HTML yang digunakan untuk mengumpulkan informasi atau masukan dari pengguna. Data yang dimasukkan biasanya dikirimkan ke server untuk diproses lebih lanjut. Form dapat digunakan untuk berbagai keperluan, seperti mengisi nama, memilih pilihan tertentu, dan mengirimkan informasi melalui tombol submit.

Elemen utama yang digunakan untuk membuat form adalah `<form>`. Elemen ini berfungsi sebagai wadah bagi berbagai elemen input, seperti kolom teks, checkbox, radio button, dan tombol submit. Dengan menggabungkan elemen-elemen tersebut, halaman web dapat menyediakan tempat bagi pengguna untuk memasukkan dan mengirimkan data.

### HTML `<form>` Element

Elemen `<form>` digunakan untuk membuat formulir pada halaman web. Elemen ini menjadi wadah bagi berbagai komponen yang digunakan untuk menerima input dari pengguna.

**Contoh:**

```
<form>
  <label>Nama:</label>
  <input type="text">
  <input type="submit" value="Kirim">
</form>
```

**Output:**

Formulir yang menampilkan kolom untuk memasukkan nama dan tombol Kirim.

Elemen `<form>` mengelompokkan komponen input menjadi satu formulir. Pengguna dapat mengisi kolom yang tersedia, kemudian mengirimkan data melalui tombol submit.

### HTML `<input>` Element

Elemen `<input>` merupakan elemen yang paling sering digunakan dalam sebuah form. Tampilan dan fungsi elemen ini ditentukan oleh atribut `type`. Setiap jenis input memiliki kegunaan yang berbeda sesuai dengan kebutuhan formulir.

Beberapa jenis input yang dibahas pada halaman W3Schools antara lain:

| Jenis Input | Fungsi                                                                  |
| ----------- | ----------------------------------------------------------------------- |
| `text`      | Membuat kolom untuk memasukkan teks satu baris.                         |
| `radio`     | Membuat pilihan yang hanya dapat dipilih satu.                          |
| `checkbox`  | Membuat pilihan yang memungkinkan pengguna memilih nol atau lebih opsi. |
| `submit`    | Membuat tombol untuk mengirimkan data form.                             |
| `button`    | Membuat tombol yang dapat diklik.                                       |

Penggunaan atribut `type` memungkinkan satu elemen `<input>` memiliki berbagai bentuk dan fungsi. Oleh karena itu, jenis input perlu disesuaikan dengan informasi yang ingin dikumpulkan.

### Text Fields

`<input type="text">` digunakan untuk membuat kolom input teks satu baris. Kolom ini memungkinkan pengguna memasukkan informasi berupa tulisan, misalnya nama depan dan nama belakang.

**Contoh:**
```
<form>
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname"><br>

  <label for="lname">Last name:</label><br>
  <input type="text" id="lname" name="lname">
</form>
```

**Output:**

Formulir menampilkan dua kolom teks, yaitu First name dan Last name.

Pada contoh tersebut, dua elemen input digunakan untuk menerima nama depan dan nama belakang. Formulirnya sendiri tidak terlihat secara langsung, tetapi kolom input akan ditampilkan pada halaman. Secara default, lebar kolom input teks adalah sekitar 20 karakter.

### HTML `<label>` Element

Elemen `<label>` digunakan untuk memberikan keterangan atau nama pada elemen form. Label membantu pengguna memahami informasi yang perlu dimasukkan ke dalam kolom tertentu.

Elemen ini juga bermanfaat bagi pengguna yang menggunakan *screen reader* karena perangkat tersebut dapat membacakan label ketika pengguna berfokus pada input. Selain itu, label mempermudah pengguna memilih radio button atau checkbox karena pengguna dapat mengeklik teks label untuk mengubah pilihan.

Atribut `for` pada `<label>` harus memiliki nilai yang sama dengan atribut `id` pada elemen input yang ingin dihubungkan.

**Contoh:**

```
<label for="fname">First name:</label>
<input type="text" id="fname" name="fname">
```

**Output:**

Teks First name ditampilkan sebagai keterangan untuk kolom input.

Pada contoh tersebut, nilai `for="fname"` dihubungkan dengan `id="fname"` pada elemen input. Hubungan ini membuat label terhubung dengan kolom teks yang sesuai.

### Radio Buttons

`<input type="radio">` digunakan untuk membuat pilihan berbentuk tombol radio. Jenis input ini memungkinkan pengguna memilih satu opsi dari sejumlah pilihan yang tersedia.

Radio button biasanya digunakan ketika pengguna hanya diperbolehkan memilih satu jawaban. Misalnya, memilih bahasa pemrograman favorit dari beberapa pilihan.

**Contoh:**
```
<form>
  <input type="radio" id="html" name="language" value="HTML">
  <label for="html">HTML</label><br>

  <input type="radio" id="css" name="language" value="CSS">
  <label for="css">CSS</label><br>

  <input type="radio" id="javascript" name="language" value="JavaScript">
  <label for="javascript">JavaScript</label>
</form>
```

**Output:**

Tiga pilihan radio button yang terdiri dari HTML, CSS, dan JavaScript.

Pada contoh tersebut, ketiga radio button menggunakan nilai `name` yang sama sehingga termasuk dalam satu kelompok pilihan. Pengguna hanya dapat memilih satu opsi dari kelompok tersebut.

### Checkboxes

`<input type="checkbox">` digunakan untuk membuat kotak pilihan yang dapat dicentang oleh pengguna. Berbeda dengan radio button, checkbox memungkinkan pengguna memilih nol, satu, atau beberapa opsi sekaligus.

Jenis input ini sesuai digunakan ketika formulir menyediakan beberapa pilihan yang tidak saling membatasi.

**Contoh:**
```
<form>
  <input type="checkbox" id="bike" name="vehicle1" value="Bike">
  <label for="bike">I have a bike</label><br>

  <input type="checkbox" id="car" name="vehicle2" value="Car">
  <label for="car">I have a car</label><br>

  <input type="checkbox" id="boat" name="vehicle3" value="Boat">
  <label for="boat">I have a boat</label>
</form>
```

**Output:**

Tiga pilihan checkbox, yaitu I have a bike, I have a car, dan I have a boat.

Setiap pilihan dapat dicentang secara terpisah. Pengguna dapat memilih lebih dari satu opsi atau membiarkan seluruh pilihan tidak dicentang.

### The Submit Button

`<input type="submit">` digunakan untuk membuat tombol yang berfungsi mengirimkan data formulir kepada *form-handler*. Form-handler merupakan file pada server yang berisi skrip untuk memproses data yang dikirimkan.

Lokasi form-handler ditentukan melalui atribut `action` pada elemen `<form>`. Ketika tombol submit ditekan, data formulir akan dikirimkan ke alamat yang telah ditentukan.

**Contoh:**
```
<form action="/action_page.php">
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname" value="John"><br>

  <label for="lname">Last name:</label><br>
  <input type="text" id="lname" name="lname" value="Doe"><br><br>

  <input type="submit" value="Submit">
</form>
```

**Output:**

Formulir menampilkan kolom First name dan Last name yang berisi nilai awal John dan Doe, serta tombol Submit.

Atribut `action` menentukan alamat tujuan pengiriman data. Ketika tombol Submit ditekan, data pada formulir akan dikirimkan ke file `/action_page.php` untuk diproses.

### The Name Attribute for `<input>`

Atribut `name` digunakan untuk memberikan nama pada elemen input. Atribut ini penting karena setiap kolom input harus memiliki `name` agar nilainya dapat disertakan ketika formulir dikirimkan.

Jika atribut `name` tidak dicantumkan, nilai dari kolom input tersebut tidak akan ikut dikirimkan. Oleh karena itu, setiap input yang datanya perlu dikirimkan harus memiliki atribut `name`.

**Contoh:**
```
<form action="/action_page.php">
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" value="John"><br><br>

  <input type="submit" value="Submit">
</form>
```

Pada contoh tersebut, kolom First name tidak memiliki atribut `name`. Akibatnya, nilai John tidak akan disertakan dalam data yang dikirimkan ketika tombol Submit ditekan.

## Attribute

- `<form>`: Membuat formulir untuk mengumpulkan input pengguna.
- `<input>`: Membuat elemen untuk menerima atau mengirimkan input.
- `type="text"`: Membuat kolom input teks satu baris.
- `type="radio"`: Membuat pilihan yang hanya dapat dipilih satu.
- `type="checkbox"`: Membuat pilihan yang dapat dipilih lebih dari satu.
- `type="submit"`: Membuat tombol untuk mengirimkan formulir.
- `type="button"`: Membuat tombol yang dapat diklik.
- `<label>`: Memberikan keterangan pada elemen input.
- `for`: Menghubungkan label dengan elemen input berdasarkan ID.
- `id`: Memberikan identitas pada elemen HTML.
- `name`: Memberikan nama pada input agar nilainya dapat dikirimkan.
- `value`: Menentukan nilai yang dimiliki oleh input.
- `action`: Menentukan alamat tujuan pengiriman data formulir.

## Example
### code snipet 1: Membuat Form Sederhana
```
<form>
  <label for="name">Nama:</label>
  <input type="text" id="name" name="name">
  <input type="submit" value="Kirim">
</form>
```
**Output:**
Formulir dengan kolom Nama dan tombol Kirim.
**Penjelasan:** Elemen `<form>` digunakan sebagai wadah formulir. Kolom teks dibuat menggunakan input `type="text"`, sedangkan tombol Kirim menggunakan input `type="submit"`.

### code snipet 2: Membuat Text Fields
```
<form>
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname"><br>

  <label for="lname">Last name:</label><br>
  <input type="text" id="lname" name="lname">
</form>
```
**Output:** Dua kolom teks untuk memasukkan nama depan dan nama belakang.
**Penjelasan:** Elemen input `type="text"` membuat kolom teks satu baris. Setiap kolom memiliki label yang dihubungkan melalui atribut `for` dan `id`.

### code snipet 3: Membuat Radio Buttons
```
<form>
  <input type="radio" id="html" name="language" value="HTML">
  <label for="html">HTML</label><br>

  <input type="radio" id="css" name="language" value="CSS">
  <label for="css">CSS</label>
</form>
```
**Output:** Dua pilihan radio button, yaitu HTML dan CSS.
**Penjelasan:** Radio button digunakan untuk memilih satu opsi dari beberapa pilihan. Kedua input menggunakan atribut name yang sama sehingga berada dalam satu kelompok.

### code snipet 4: Membuat Checkboxes
```
<form>
  <input type="checkbox" id="bike" name="vehicle1" value="Bike">
  <label for="bike">Bike</label><br>

  <input type="checkbox" id="car" name="vehicle2" value="Car">
  <label for="car">Car</label>
</form>
```
**Output:** Dua pilihan checkbox, yaitu Bike dan Car.
**Penjelasan:** Checkbox memungkinkan pengguna memilih lebih dari satu opsi. Setiap pilihan dapat dicentang atau dibiarkan kosong secara terpisah.

### code snipet 5: Membuat Form dengan Submit Button
```
<form action="/action_page.php">
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname" value="John"><br>

  <label for="lname">Last name:</label><br>
  <input type="text" id="lname" name="lname" value="Doe"><br><br>

  <input type="submit" value="Submit">
</form>
```
**Output:** Formulir dengan dua kolom nama yang berisi John dan Doe, serta tombol Submit.
**Penjelasan:** Atribut action menentukan alamat tujuan pengiriman data. Tombol Submit digunakan untuk mengirimkan nilai dari kolom input yang memiliki atribut name ke form-handler.

## Security and Privacy
Form HTML digunakan untuk mengumpulkan informasi dari pengguna dan mengirimkannya ke server. Oleh karena itu, data yang dimasukkan perlu dikelola dengan tepat. Penggunaan atribut action menentukan tujuan pengiriman data, sedangkan atribut name menentukan nilai input yang disertakan dalam pengiriman formulir.

## Technical Summary
HTML Forms merupakan fitur HTML untuk mengumpulkan dan mengirimkan input pengguna. Elemen <form> berfungsi sebagai wadah, sedangkan <input> menyediakan berbagai jenis masukan seperti teks, radio button, checkbox, dan tombol submit. Elemen <label> memberikan keterangan pada input, sementara atribut action dan name berperan dalam proses pengiriman data ke server.

## Spesifications
- Bahasa: HTML.
- Kategori: HTML Forms.
- Elemen utama: <form>.
- Elemen input: <input>.
- Jenis input: Text, radio, checkbox, submit, dan button.
- Elemen pendukung: <label>.
- Atribut penting: type, id, for, name, value, dan action.
- Fungsi utama: Mengumpulkan dan mengirimkan input pengguna.

## Compability

| Teknologi | Dukungan |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |

## Reference
- W3Schools. (n.d.). HTML Forms. https://www.w3schools.com/html/html_forms.asp
