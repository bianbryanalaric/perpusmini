# PerpusMini (Aplikasi Perpustakaan Mini)

## Identitas
* **Nama:** Bryan Alaric
* **Kelas:** X PPLG
* **No. Absen:** 10
* **Mata Pelajaran:** Kejuruan PPLG / KKA

## Deskripsi Aplikasi
**PerpusMini** adalah aplikasi manajemen perpustakaan mini berbasis Python yang digunakan untuk mengelola data buku secara sederhana, meliputi penambahan data buku, penampilan daftar buku, pengubahan data buku, penghapusan buku, serta transaksi peminjaman dan pengembalian buku dengan validasi input ID dan batasan kapasitas maksimal 10 buku.

## Fitur dan Keterangan
1. **Menu Utama:** Menampilkan pilihan menu `1–6` untuk menjalankan fitur atau `0` untuk keluar dari aplikasi.
2. **Tambah Buku:** Meminta input judul dan penulis, memeriksa kapasitas (`jumlah < 10`), menyimpan data buku dengan status awal **Tersedia**, serta menampilkan pesan berhasil atau kapasitas penuh.
3. **Tampilkan Buku:** Membaca seluruh data buku dan menampilkan **ID**, **Judul**, **Penulis**, serta **Status**; pengguna dapat memilih untuk melihat daftar kembali.
4. **Ubah Buku:** Mencari buku berdasarkan ID; jika ditemukan maka judul dan penulis dapat diperbarui tanpa mengubah status buku, jika tidak ditemukan menampilkan pesan kesalahan.
5. **Hapus Buku:** Mencari buku berdasarkan ID; menghapus data apabila statusnya tidak sedang **Dipinjam**, dan menolak penghapusan jika buku tidak ditemukan atau sedang dipinjam.
6. **Pinjam Buku:** Mencari buku berdasarkan ID; mengubah status buku menjadi **Dipinjam** apabila masih **Tersedia**, atau menampilkan pesan jika tidak ditemukan / sudah dipinjam.
7. **Kembalikan Buku:** Mencari buku berdasarkan ID; mengubah status buku kembali menjadi **Tersedia** apabila berstatus **Dipinjam**, atau menampilkan pesan jika tidak ditemukan / sudah tersedia.
8. **Logout / Keluar:** Menampilkan konfirmasi keluar (`y` untuk mengakhiri aplikasi, `n` untuk kembali ke menu utama).
9. **Validasi Input ID:** Memeriksa kevalidan input ID/angka; jika input tidak valid maka menampilkan pesan peringatan dan meminta input ulang.
10. **Cek Kapasitas Buku:** Memeriksa jumlah buku yang tersimpan; menolak penambahan buku baru apabila jumlah sudah mencapai `>= 10`.

## Mockup

### 1. Menu Beranda
![Mockup Beranda](mockup/01-beranda.jpg)
*Keterangan: Menampilkan ringkasan jumlah buku, buku tersedia, buku dipinjam, akses cepat, dan aktivitas terbaru.*

### 2. Menu Tambah Data Buku
![Mockup Tambah Data Buku](mockup/02-tambah-buku.jpg)
*Keterangan: Form input judul buku dan nama penulis dengan status awal otomatis Tersedia.*

### 3. Menu Ubah Data Buku
![Mockup Ubah Data Buku](mockup/03-ubah-buku.jpg)
*Keterangan: Form untuk mengubah judul dan penulis buku berdasarkan ID tanpa mengubah status peminjaman.*

### 4. Menu Hapus Data Buku
![Mockup Hapus Data Buku](mockup/04-hapus-buku.jpg)
*Keterangan: Kotak dialog konfirmasi penghapusan data buku (buku yang sedang dipinjam tidak dapat dihapus).*

### 5. Menu Peminjaman dan Pengembalian
![Mockup Peminjaman dan Pengembalian](mockup/05-peminjaman-pengembalian.jpg)
*Keterangan: Form transaksi peminjaman dan pengembalian buku menggunakan ID atau judul buku.*

## Use Case Diagram
![Use Case Diagram PerpusMini](diagram/use-case-diagram.jpg)
*Keterangan: Diagram use case yang menggambarkan interaksi Petugas/Pengguna dengan seluruh fitur pada sistem PerpusMini.*

## Contoh Output
![Contoh Output Aplikasi](output/contoh-output.jpg)
*Keterangan: Contoh tampilan hasil eksekusi program PerpusMini saat dijalankan.*

