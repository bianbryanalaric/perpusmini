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

### Beranda
![](<mockup/Cuplikan layar 2026-12-02 162807.png>)

### Tambah data buku
![](<mockup/Cuplikan layar 2026-12-02 162819.png>)

### Ubah data buku
![](<mockup/Cuplikan layar 2026-12-02 162830.png>)

### Hapus data buku
![](<mockup/Cuplikan layar 2026-12-02 162839.png>)

### Peminjaman dan pengembalian buku
![](<mockup/Cuplikan layar 2026-12-02 162850.png>)

## Use Case Diagram

### Use Case Diagram Sistem PerpusMini
![](<diagram/Cuplikan layar 2026-12-02 163954.png>)

## Contoh Output

### Tambah data buku
![](<output/Cuplikan layar 2026-12-02 164629.png>)

### Tampilkan data buku
![](<output/Cuplikan layar 2026-12-02 164704.png>)

### Ubah data buku
![](<output/Cuplikan layar 2026-12-02 165148.png>)

### Hapus data buku
![](<output/Cuplikan layar 2026-12-02 165240.png>)

### Pinjam buku
![](<output/Cuplikan layar 2026-12-02 165323.png>)

### Kembalikan buku
![](<output/Cuplikan layar 2026-12-02 165425.png>)

### Keluar aplikasi
![](<output/Cuplikan layar 2026-12-02 165509.png>)
