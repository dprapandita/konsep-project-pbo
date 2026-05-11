# 📄 Laporan Project — Tracker Aktivitas

# 1. Definisi Sistem

## 📌 Definisi

Tracker Aktivitas adalah aplikasi berbasis C# dan PostgreSQL yang digunakan untuk mencatat aktivitas harian pengguna, seperti belajar, coding, hiburan, dan aktivitas lainnya. Sistem ini membantu pengguna memonitor penggunaan waktu serta menampilkan laporan aktivitas berdasarkan kategori dan tanggal.

Aplikasi ini menerapkan konsep:

* CRUD (Create, Read, Update, Delete)
* Object Oriented Programming (OOP) pada C#
* Database PostgreSQL
* Query agregasi menggunakan GROUP BY

---

# 2. Tujuan Sistem

## 🎯 Tujuan

* Membantu pengguna mencatat aktivitas harian
* Menyediakan laporan penggunaan waktu
* Mempermudah pengelolaan data aktivitas
* Mengimplementasikan konsep database dan pemrograman berorientasi objek

---

# 3. Fitur Sistem

## ✅ Fitur Utama

1. Tambah aktivitas
2. Lihat daftar aktivitas
3. Edit aktivitas
4. Hapus aktivitas
5. Laporan aktivitas

---

# 4. Use Case Diagram (Deskripsi)

## 👤 Aktor

### User

Pengguna yang mengoperasikan aplikasi.

---

## 📋 Use Case

| No | Use Case         | Deskripsi                       |
| -- | ---------------- | ------------------------------- |
| 1  | Tambah Aktivitas | User menambahkan data aktivitas |
| 2  | Lihat Aktivitas  | User melihat daftar aktivitas   |
| 3  | Edit Aktivitas   | User mengubah data aktivitas    |
| 4  | Hapus Aktivitas  | User menghapus data aktivitas   |
| 5  | Lihat Laporan    | User melihat laporan aktivitas  |

---

# 5. Deskripsi Use Case

## 📌 Tambah Aktivitas

### Alur:

1. User memilih menu tambah aktivitas
2. User memasukkan data
3. Sistem menyimpan data ke database

---

## 📌 Edit Aktivitas

### Alur:

1. User memilih data berdasarkan ID
2. User mengubah data
3. Sistem memperbarui data

---

## 📌 Hapus Aktivitas

### Alur:

1. User memilih ID aktivitas
2. Sistem menghapus data dari database

---

## 📌 Lihat Laporan

### Alur:

1. User memilih menu laporan
2. Sistem menjalankan query GROUP BY
3. Sistem menampilkan hasil laporan

---

# 6. Flowchart Sistem

## 🔄 Flowchart Utama

text id="3qg0gl"
Start
  ↓
Tampilkan Menu
  ↓
Pilih Menu
  ↓
+----------------------+
| 1. Tambah Aktivitas  |
| 2. Lihat Aktivitas   |
| 3. Edit Aktivitas    |
| 4. Hapus Aktivitas   |
| 5. Laporan           |
| 6. Keluar            |
+----------------------+
  ↓
Proses Sesuai Pilihan
  ↓
Kembali ke Menu
  ↓
End

---

# 7. Flowchart Tambah Aktivitas

text id="dct14s"
Start
  ↓
Input Nama Aktivitas
  ↓
Input Kategori
  ↓
Input Durasi
  ↓
Input Tanggal
  ↓
Simpan ke Database
  ↓
Tampilkan Pesan Berhasil
  ↓
End

---

# 8. Flowchart Edit Aktivitas

text id="hn8tjq"
Start
  ↓
Input ID Aktivitas
  ↓
Cari Data
  ↓
Data Ditemukan?
 ├── Tidak → Tampilkan Error
 └── Ya
        ↓
   Input Data Baru
        ↓
   Update Database
        ↓
   Tampilkan Berhasil
        ↓
        End

---

# 9. Flowchart Hapus Aktivitas

text id="2pfhry"
Start
  ↓
Input ID Aktivitas
  ↓
Cari Data
  ↓
Data Ada?
 ├── Tidak → Error
 └── Ya
        ↓
   Hapus Data
        ↓
   Tampilkan Berhasil
        ↓
        End

---

# 10. Flowchart Laporan

text id="j4fbj9"
Start
  ↓
Pilih Jenis Laporan
  ↓
Jalankan Query GROUP BY
  ↓
Ambil Data dari Database
  ↓
Tampilkan Hasil
  ↓
End

---

# 11. Database yang Digunakan

## 🗄 Tabel Aktivitas

| Field    | Tipe Data |
| -------- | --------- |
| id       | SERIAL    |
| nama     | VARCHAR   |
| kategori | VARCHAR   |
| durasi   | INT       |
| tanggal  | DATE      |

---

# 12. Query Laporan Utama

## 📊 Total Durasi per Kategori

sql id="fz0azm"
SELECT kategori, SUM(durasi) AS total_jam
FROM aktivitas
GROUP BY kategori;

---

# 13. Kesimpulan

Tracker Aktivitas merupakan aplikasi sederhana yang dapat membantu pengguna dalam mencatat dan memonitor aktivitas harian. Sistem ini berhasil mengimplementasikan konsep CRUD, OOP pada C#, serta penggunaan query agregasi GROUP BY pada PostgreSQL untuk menghasilkan laporan aktivitas.
