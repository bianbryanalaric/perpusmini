# PerpusMini (Aplikasi Perpustakaan Mini)

## Identitas
* **Nama:** Bryan Alaric
* **Kelas:** X PPLG
* **No. Absen:** 10
* **Mata Pelajaran:** Kejuruan PPLG / KKA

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

### Menu Utama
![](Screenshot-2026-12-02-112232.png)

### Tambah data buku
![](Screenshot-2026-12-02-112258.png)

### Ubah data buku
![](Screenshot-2026-12-02-112315.png)

### Hapus data buku
![](Screenshot-2026-12-02-112332.png)

### Peminjaman buku
![](Screenshot-2026-12-02-112603.png)

### Pengembaliaan buku
![](Screenshot-2026-12-02-112618.png)

## Use Case Diagram

### Use Case Diagram Sistem PerpusMini
![](use-case-diagram.png)

## Contoh Output

### Tambah data buku
![](output-tambah-buku.png)

### Tampilkan data buku
![](output-tampilkan-buku.png)

### Ubah data buku
![](output-ubah-buku.png)

### Hapus data buku
![](output-hapus-buku.png)

### Pinjam buku
![](output-pinjam-buku.png)

### Kembalikan buku
![](output-kembalikan-buku.png)

### Keluar aplikasi
![](output-keluar.png)
