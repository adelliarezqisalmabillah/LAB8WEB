# 📄 README – Aplikasi Data Barang (PHP & MySQL)

**Nama:** Adellia Rezqi Salmabillah
**NIM:** 312410395
**Mata Kuliah:** Pemrograman Web
**Kelas:** TI 24 A.3

---

## 📘 Deskripsi Tugas

Aplikasi ini dibuat untuk memenuhi tugas mata kuliah Pemrograman Web, yaitu membangun sistem CRUD sederhana untuk mengelola **Data Barang**. Fitur utama dari aplikasi ini meliputi:

* Menampilkan data barang
* Menambah data barang
* Mengubah data barang
* Menghapus data barang
* Menampilkan gambar barang

Semua data disimpan di database MySQL, dan file gambar disimpan di folder khusus.

---

## 📁 Struktur Folder Project

```
project/
│── data_barang.php
│── tambah.php
│── ubah.php
│── hapus.php
│── koneksi.php
│── style.css
│── README.md
│
├── gambar/
│     ├── hp_samsung.png
│     ├── hp_xiaomi.png
│     ├── hp_oppo.png
│
└── ss/
      ├── index.png
      ├── tambah.png
      ├── ubah.png
      └── koneksi.png
```

---

## 🖼️ Screenshot Program

### 1. Halaman Index (Data Barang)

![data](data barang.png)

### 2. Halaman Tambah Barang

![Tambah](tambah.png)

### 3. Kode Koneksi Database

![Koneksi](koneksi.png)

---

## 🗂️ Struktur Tabel `data_barang`

| Kolom      | Tipe               | Keterangan       |
| ---------- | ------------------ | ---------------- |
| id_barang  | INT AUTO_INCREMENT | Primary Key      |
| nama       | VARCHAR            | Nama barang      |
| kategori   | VARCHAR            | Kategori barang  |
| harga_jual | INT                | Harga jual       |
| harga_beli | INT                | Harga beli       |
| stok       | INT                | Jumlah stok      |
| gambar     | VARCHAR            | Nama file gambar |

---

## 🧾 Contoh Insert Data

```sql
INSERT INTO data_barang (nama, kategori, harga_jual, harga_beli, stok, gambar)
VALUES
('HP Samsung Android', 'Elektronik', 2400000, 2000000, 5, 'hp_samsung.png'),
('HP Xiaomi Android', 'Elektronik', 1400000, 1000000, 5, 'hp_xiaomi.png'),
('HP OPPO Android', 'Elektronik', 2300000, 1800000, 5, 'hp_oppo.png');
```

---

## 🖼️ Kode Menampilkan Gambar

```php
<img src="gambar/<?= $row['gambar']; ?>" width="100">
```

---

## 🚀 Cara Menjalankan Program

1. Simpan project ke dalam folder server (XAMPP/htdocs atau Laragon/www).
2. Buat database dan tabel `data_barang` sesuai struktur.
3. Pastikan file gambar berada di folder `/gambar`.
4. Pastikan screenshot berada di folder `/ss`.
5. Jalankan Apache & MySQL.
6. Akses melalui browser:

```
http://localhost/namaproject/data_barang.php
```
