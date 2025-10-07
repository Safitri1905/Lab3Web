# Data Diri

Nama : Safitri Eka Ramadhani

NIM : 312410431

Kelas : TI.24.A.3

# 🧾 HTML Lanjutan  
### Praktikum Membuat List, Table, dan Form

## 📘 Deskripsi Umum
Pada praktikum **HTML Lanjutan** ini, kita belajar tentang tiga elemen penting dalam pengembangan halaman web, yaitu:

1. **List (Daftar)** — digunakan untuk menampilkan data secara berurutan atau tidak berurutan.  
2. **Table (Tabel)** — digunakan untuk menampilkan data dalam bentuk kolom dan baris.  
3. **Form (Formulir)** — digunakan untuk mengumpulkan data dari pengguna.  

Tujuan dari praktikum ini adalah agar mahasiswa mampu memahami dan mengimplementasikan struktur dasar HTML untuk menyajikan data dengan rapi dan terorganisir.

## 1. Membuat List 
### Kode Dasar HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HTML Lanjutan</title>
</head>
<body>
  <header>
    <h1>Membuat List</h1>
  </header>
</body>
</html>
```

### Jenis - Jenis List
### a). Order List (Daftar Berurutan)
```html
<section id="order-list">
  <h2>Ordered List</h2>
  <ol>
    <li>Pemrograman Web</li>
    <li>Sistem Informasi</li>
    <li>Basis Data 2</li>
  </ol>
</section>
```
📸

<img src="docs/hasil l1.png" width="500">

Penjelasan:
- `<ol>` → membuat list bernomor (1, 2, 3, …).
- `<li>` → setiap item dalam list.
- Digunakan untuk data yang terurut atau berurutan secara logis.

### b). Unordered List (List Tak Bernomor)
```html
<section id="unorder-list">
  <h2>Unordered List</h2>
  <ul type="square">
    <li>Jaringan Komputer</li>
    <li>Struktur Data</li>
    <li>Algoritma & Pemrograman</li>
  </ul>
</section>
```
📸

<img src="docs/hasil l2.png" width="500">

Penjelasan:
- `<ul>` → membuat list tidak bernomor.
- `type="square"` → bentuk simbol bisa diubah (circle, square, disc).
- Cocok untuk daftar tanpa urutan tertentu.

### c). Description List (List Deskriptif)
```html
<section id="description-list">
  <h2>Description List</h2>
  <dl>
    <dt>Fakultas Teknik</dt>
    <dd>Teknik Industri</dd>
    <dd>Teknik Informatika</dd>
    <dd>Teknik Lingkungan</dd>

    <dt>Fakultas Ekonomi dan Bisnis</dt>
    <dd>Akuntansi</dd>
    <dd>Manajemen</dd>
    <dd>Bisnis Digital</dd>
  </dl>
</section>
```
📸

<img src="docs/hasil l3.png" width="500">

Penjelasan:
- `<dl>` → description list (daftar deskripsi).
- `<dt>` → term atau kategori utama.
- `<dd>` → deskripsi dari kategori tersebut.
- Biasa digunakan untuk menjelaskan istilah atau kelompok data.

## 2. Membuat Table
### Kode Dasar HTML
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HTML Lanjutan - Table</title>
</head>
<body>
  <header>
    <h1>Membuat Table</h1>
  </header>
</body>
</html>
```

### Table Sederhana
 ```html
<table border="1" cellpadding="2" cellspacing="1">
  <thead>
    <tr>
      <th>No.</th>
      <th>Fakultas</th>
      <th>Program Studi</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1.</td>
      <td>Teknik</td>
      <td>Teknik Informatika</td>
    </tr>
    <tr>
      <td>2.</td>
      <td>Teknik</td>
      <td>Teknik Industri</td>
    </tr>
    <tr>
      <td>3.</td>
      <td>Teknik</td>
      <td>Teknik Lingkungan</td>
    </tr>
  </tbody>
</table>
```
📸

<img src="docs/hasil t1.png" width="500">

Penjelasan:
- `<table>` → membuat tabel.
- border → garis tepi tabel.
- cellpadding → jarak antara isi dan garis tepi sel.
- cellspacing → jarak antar sel tabel.
- `<thead>` dan `<tbody>` → membedakan bagian kepala dan isi tabel.

### Tabel dengan `rowspan`
 ```html
<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>No.</th>
      <th>Fakultas</th>
      <th>Program Studi</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1.</td>
      <td rowspan="3">Teknik</td>
      <td>Teknik Informatika</td>
    </tr>
    <tr>
      <td>2.</td>
      <td>Teknik Industri</td>
    </tr>
    <tr>
      <td>3.</td>
      <td>Teknik Lingkungan</td>
    </tr>
  </tbody>
</table>
```
📸

<img src="docs/hasil t2.png" width="500">

Penjelasan:
- `rowspan="3"` → menggabungkan 3 baris dalam kolom “Fakultas”.4
- Berguna untuk menampilkan data yang berulang pada kolom yang sama.
- Membuat tabel terlihat lebih rapi dan efisien.

## 2. Membuat Form
### Kode Dasar HTML
```html
<!DOCTYPE html> 
<html lang="en"> 
<head> 
    <meta charset="UTF-8"> 
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> 
    <title>HTML Lanjutan - Form</title> 
    <link rel="stylesheet" href="style1.css">
</head> 
<body> 
    <header> 
        <h1>Membuat Form</h1> 
    </header> 
</body> 
</html>  
```

### Form Data Pelanggan
```html
<form action="proses.php" method="post">
  <fieldset>
    <legend>Data Pelanggan</legend>

    <p>
      <label for="nama">Nama</label>
      <input type="text" id="nama" name="nama">
    </p>

    <p>
      <label for="alamat">Alamat</label>
      <textarea id="alamat" name="alamat" cols="20" rows="3"></textarea>
    </p>

    <p>
      <label>Jenis Kelamin</label>
      <input id="jk_l" type="radio" name="kelamin" value="L" />
      <label for="jk_l">Laki-laki</label>
      <input id="jk_p" type="radio" name="kelamin" value="P" />
      <label for="jk_p">Perempuan</label>
    </p>

    <p>
      <input type="submit" value="Kirim">
    </p>
  </fieldset>
</form>
```
📸

<img src="docs/hasil f1.png" width="500">

Penjelasan:
- `<form>` → elemen utama formulir.
- `action="proses.php"` → file tujuan untuk memproses data.
- `method="post"` → metode pengiriman data (lebih aman daripada GET).
- `<fieldset>` → mengelompokkan bagian dalam form.
- `<legend>` → judul dari kelompok form.
- `<input type="text">`, `<textarea>`, `<input type="radio">` → elemen input pengguna.
- `<input type="submit">` → tombol kirim.

### CSS untuk Form
Buat file baru dengan nama "style1.css" lalu isi dengan perintah di bawah ini.
```css
form p > label {
  display: inline-block;
  width: 100px;
}
form input[type="text"],
form textarea {
  border: 1px solid #197a43;
}
form input[type="submit"] {
  border: 1px solid #197a43;
  background-color: #197a43;
  color: #ffffff;
  font-weight: bold;
  padding: 5px 15px;
}
```
📸

<img src="docs/hasil f2.png" width="500">

Penjelasan:
- `display: inline-block; width: 100px;` → membuat label sejajar rapi.
- `border: 1px solid #197a43;` → memberi garis hijau pada input.
- `background-color dan color` → warna latar dan teks tombol.
- `padding` → memberi ruang agar tombol tidak terlalu kecil.

## HTML Latihan - Formulir Data Pelanggan
### Code
```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Form Latihan - Negara & Bahasa</title>
  <link rel="stylesheet" href="style2.css">
</head>
<body>

  <div class="info">
    <b>Nama:</b> Safitri Eka Ramadhani <br>
    <b>NIM:</b> 312410431 <br>
    <b>Kelas:</b> TI.24.A.3 <br>
    <b>Mata Kuliah:</b> Pemrograman Web 1
  </div>

  <h2>Formulir Data Pelanggan</h2>

    <form action="frm.php" method="post" onsubmit="kirimData(event)">
        <header>Data Pelanggan</header>
        <div>
            <label for="nama">Nama:</label>
            <input type="text" id="nama" name="nama" required>
        </div>

        <div>
            <label for="negara">Negara:</label>
            <select id="negara" name="negara" required>
            <option value="">-- Pilih Negara --</option>
            <option value="Indonesia">Indonesia</option>
            <option value="Jepang">Jepang</option>
            <option value="Korea Selatan">Korea Selatan</option>
            <option value="Perancis">Perancis</option>
            <option value="Jerman">Jerman</option>
            <option value="Amerika Serikat">Amerika Serikat</option>
            </select>
        </div>

        <div>
            <label for="alamat">Alamat:</label>
            <textarea id="alamat" name="alamat" required></textarea>
        </div>

        <div>
            <label for="bahasa">Bahasa Negara:</label>
            <select id="bahasa" name="bahasa[]" multiple required>
            <option value="Bahasa Indonesia">Bahasa Indonesia</option>
            <option value="Bahasa Jepang">Bahasa Jepang</option>
            <option value="Bahasa Korea">Bahasa Korea</option>
            <option value="Bahasa Perancis">Bahasa Perancis</option>
            <option value="Bahasa Jerman">Bahasa Jerman</option>
            <option value="Bahasa Inggris">Bahasa Inggris</option>
            </select>
        </div>

        <div class="gender-group" style="grid-column: 1 / 2;">
            <label>Jenis Kelamin:</label>
            <label><input type="radio" name="gender" value="Laki-laki" required> Laki-laki</label>
            <label><input type="radio" name="gender" value="Perempuan" required> Perempuan</label>
        </div>

        <div class="full-width">
            <input type="submit" value="Kirim Data">
        </div>
  </form>
</body>
</html>
```
### CSS untuk Dropdown dan Listbox
Buat file baru dengan nama "style2.css" lalu isi dengan perintah di bawah ini.
```css
body {
      font-family: "Poppins", sans-serif;
      background: linear-gradient(135deg, #ede2ff, #f4e6ff);
      color: #3b3b58;
      display: flex;
      flex-direction: column;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 50px 20px;
      overflow-x: hidden;
    }

    h2 {
      color: #4b3f72;
      text-align: center;
      font-size: 2em;
      margin-bottom: 25px;
      letter-spacing: 1px;
      opacity: 0;
      transform: translateY(25px);
      animation: fadeUp 1s ease forwards 0.3s;
    }

    .info {
      background: #fff;
      padding: 20px 30px;
      border-radius: 16px;
      box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08);
      margin-bottom: 35px;
      line-height: 1.6;
      width: 100%;
      max-width: 600px;
      opacity: 0;
      transform: translateY(25px);
      animation: fadeUp 1s ease forwards;
    }

    .info b {
      color: #6b5ea3;
    }

    form {
      background: #fff;
      border-radius: 16px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
      padding: 40px;
      width: 100%;
      max-width: 800px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 25px 40px;
      opacity: 0;
      transform: translateY(40px);
      animation: fadeUp 1.2s ease forwards 0.6s;
    }

    header {
      grid-column: 1 / 3;
      text-align: center;
      font-weight: 600;
      font-size: 20px;
      color: #4b3f72;
      margin-bottom: 10px;
    }

    label {
      display: block;
      margin-bottom: 6px;
      font-weight: 600;
      color: #5a4e80;
    }

    input[type="text"],
    textarea,
    select {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid #d3c7f3;
      border-radius: 10px;
      background-color: #fafaff;
      transition: all 0.3s ease;
      font-family: inherit;
    }

    input[type="text"]:focus,
    textarea:focus,
    select:focus {
      border-color: #a894e3;
      box-shadow: 0 0 6px rgba(168, 148, 227, 0.5);
      outline: none;
      background-color: #ffffff;
    }

    textarea {
      resize: none;
      height: 80px;
    }

    select[multiple] {
      height: 100px;
    }

    .gender-group {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .full-width {
      grid-column: 1 / 3;
      margin-top: 10px;
    }

    input[type="submit"] {
      background: linear-gradient(135deg, #bda3ff, #d9b8f0);
      color: white;
      padding: 12px;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      transition: all 0.3s ease;
      font-weight: 600;
      width: 100%;
      font-size: 1em;
      letter-spacing: 0.4px;
    }

    input[type="submit"]:hover {
      background: linear-gradient(135deg, #a88ee8, #caa7ea);
      transform: translateY(-2px);
      box-shadow: 0 4px 15px rgba(168, 148, 227, 0.4);
    }

    @keyframes fadeUp {
      from {
        opacity: 0;
        transform: translateY(30px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @media (max-width: 700px) {
      form {
        grid-template-columns: 1fr;
      }
      header {
        grid-column: 1;
      }
      .full-width {
        grid-column: 1;
      }
    }
```
📸

<img src="docs/hasil latihan.png" width="500">