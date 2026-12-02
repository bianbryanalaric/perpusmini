# PerpusMini (Aplikasi Perpustakaan Mini)

## Identitas
* **Nama:** Bryan Alaric
* **Kelas:** X PPLG
* **No. Absen:** 10
* **Mata Pelajaran:** Kejuruan PPLG 

## Deskripsi Aplikasi
**PerpusMini** adalah aplikasi manajemen perpustakaan mini berbasis Python yang digunakan untuk mengelola data buku secara sederhana, meliputi penambahan data buku, penampilan daftar buku, pengubahan data buku, penghapusan buku, serta transaksi peminjaman dan pengembalian buku dengan validasi input ID/nomor buku, validasi status buku, dan pengecekan kapasitas buku.

## Fitur dan Keterangan
1. **Menu Utama:** Menampilkan pilihan menu `1–6` untuk menjalankan fitur atau `0` untuk keluar dari aplikasi.
2. **Tambah Data Buku:** Meminta input judul buku dan nama penulis, memeriksa kapasitas, menyimpan data buku dengan status awal **Tersedia**, serta menampilkan nomor buku.
3. **Tampilkan Data Buku:** Membaca seluruh data buku dan menampilkan **Nomor**, **Judul**, **Penulis**, serta **Status**.
4. **Ubah Data Buku:** Mencari buku berdasarkan nomor buku; jika ditemukan maka judul dan penulis dapat diperbarui tanpa mengubah status buku.
5. **Hapus Data Buku:** Mencari buku berdasarkan nomor buku; menghapus data buku apabila memenuhi syarat validasi status.
6. **Pinjam Buku:** Mencari buku berdasarkan nomor buku; mengubah status buku menjadi **Dipinjam** apabila tersedia.
7. **Kembalikan Buku:** Mencari buku berdasarkan nomor buku; mengubah status buku kembali menjadi **Tersedia** apabila sedang dipinjam.
8. **Keluar Aplikasi:** Mengakhiri program dan menampilkan pesan perpisahan.
9. **Validasi Status Buku, Periksa Nomor Buku & Periksa Kapasitas:** Proses pendukung di dalam sistem untuk memastikan kevalidan nomor buku, status buku, serta kapasitas penyimpanan buku.

## Mockup

### 1. Menu Beranda
![Mockup Beranda](mockup/01-beranda.png)
*Keterangan: Menampilkan ringkasan jumlah buku, buku tersedia, buku dipinjam, akses cepat, dan aktivitas terbaru.*

### 2. Menu Tambah Data Buku
![Mockup Tambah Data Buku](mockup/02-tambah-buku.png)
*Keterangan: Form input judul buku dan nama penulis dengan status awal otomatis Tersedia.*

### 3. Menu Ubah Data Buku
![Mockup Ubah Data Buku](mockup/03-ubah-buku.png)
*Keterangan: Form untuk mengubah judul dan penulis buku berdasarkan ID tanpa mengubah status peminjaman.*

### 4. Menu Hapus Data Buku
![Mockup Hapus Data Buku](mockup/04-hapus-buku.png)
*Keterangan: Kotak konfirmasi penghapusan data buku (buku yang sedang dipinjam tidak dapat dihapus).*

### 5. Menu Peminjaman dan Pengembalian
![Mockup Peminjaman dan Pengembalian](mockup/05-peminjaman-pengembalian.png)
*Keterangan: Form transaksi peminjaman dan pengembalian buku menggunakan ID atau judul buku.*

## Use Case Diagram
![Use Case Diagram Sistem PerpusMini](diagram/use-case-diagram.png)
*Keterangan: Diagram use case Sistem PerpusMini yang menggambarkan interaksi Petugas / Pengguna dengan fitur tambah buku, tampilkan buku, ubah data buku, hapus buku, pinjam buku, kembalikan buku, dan keluar aplikasi, beserta relasi `<<include>>` / `<<extend>>` untuk cari buku, validasi status buku, periksa nomor buku, dan periksa kapasitas.*

## Contoh Output

### 1. Tambah Data Buku (Menu 1)
![Contoh Output Tambah Data Buku](output/01-tambah-data-buku.png)
*Keterangan: Contoh input judul buku dan nama penulis pada menu 1 hingga muncul pesan buku berhasil ditambahkan.*

### 2. Tampilkan Data Buku (Menu 2)
![Contoh Output Tampilkan Data Buku](output/02-tampilkan-data-buku.png)
*Keterangan: Contoh tampilan daftar buku yang memuat nomor, judul, penulis, dan status Tersedia.*

### 3. Ubah Data Buku (Menu 3)
![Contoh Output Ubah Data Buku](output/03-ubah-data-buku.png)
*Keterangan: Contoh pengubahan judul dan penulis buku berdasarkan nomor buku dengan status tetap sama.*

### 4. Hapus Data Buku (Menu 4)
![Contoh Output Hapus Data Buku](output/04-hapus-data-buku.png)
*Keterangan: Contoh penghapusan buku berdasarkan nomor buku dan pengecekan ulang pada daftar buku.*

### 5. Pinjam Buku (Menu 5)
![Contoh Output Pinjam Buku](output/05-pinjam-buku.png)
*Keterangan: Contoh transaksi peminjaman buku berdasarkan nomor buku sehingga status berubah menjadi Dipinjam.*

### 6. Kembalikan Buku (Menu 6)
![Contoh Output Kembalikan Buku](output/06-kembalikan-buku.png)
*Keterangan: Contoh transaksi pengembalian buku berdasarkan nomor buku sehingga status kembali menjadi Tersedia.*

### 7. Keluar Aplikasi (Menu 0)
![Contoh Output Keluar Aplikasi](output/07-keluar-aplikasi.png)
*Keterangan: Contoh pemilihan menu 0 untuk keluar dari aplikasi PerpusMini.*
