# Sistem Informasi & Manajemen Data Kelurahan/Kecamatan

Aplikasi web berbasis **HTML5**, **Tailwind CSS**, dan **JavaScript** untuk menyajikan informasi data kelurahan dan kecamatan secara publik sekaligus memudahkan pengelolaan data wilayah serta akun admin melalui *dashboard*.

> **Link Demo:** *(Belum tersedia / tambahkan tautan deploy jika sudah ada)*

---

## Fitur Utama

- **Manajemen Data Lokasi (CRUD):** Tambah, ubah, dan hapus data kelurahan/kecamatan lengkap dengan nama kecamatan, nama kelurahan, kode pos, alamat, daftar fasilitas, tautan Google Maps berkoordinat, estimasi jarak, serta unggah gambar dengan pratinjau dan kompresi otomatis.
- **Manajemen Akun Admin:** Buat, kelola, dan hapus akun admin (username dan password) untuk akses *dashboard* serta navigasi *login*/*logout*.
- **Pencarian & Filter Cepat:** Cari data berdasarkan nama kecamatan atau kelurahan secara langsung melalui kolom pencarian.
- **Tabel Interaktif & Pagination:** Atur jumlah entri per halaman (5, 10, 25, 50, atau 100) dan berpindah halaman menggunakan tombol **Previous** dan **Next**.
- **Penyimpanan Lokal (`localStorage`):** Menyimpan data lokasi dan akun admin secara lokal di *browser* tanpa ketergantungan *database* eksternal.
- **Desain Responsif:** Menyesuaikan tampilan *navbar*, tabel, dan formulir di berbagai ukuran layar *desktop* maupun *mobile*.

---

## Teknologi yang Digunakan

- **HTML5** — Struktur halaman publik dan *dashboard* admin
- **Tailwind CSS** — *Styling* antarmuka dan tata letak responsif
- **JavaScript** — Logika CRUD, pencarian, *pagination*, kompresi gambar, dan pengelolaan `localStorage`

---

## Preview Tampilan

### Halaman Utama
| Landing Page & Pencarian | Tabel Data Lokasi |
| :---: | :---: |
| ![Halaman Utama](https://github.com/user-attachments/assets/90682a60-1375-4f62-86f5-441dbaf75f50) | ![Data yang Sudah Ditambahkan](https://github.com/user-attachments/assets/25a900e0-582e-42d4-ab98-ba2f72900671) |

### Dashboard Admin
| Kelola Data Lokasi | Kelola Akun Admin |
| :---: | :---: |
| ![Web Kelola Lokasi](https://github.com/user-attachments/assets/c978aba4-4c66-49b9-8f98-d32bfbcfcf87) | ![Web Kelola Akun Admin](https://github.com/user-attachments/assets/3381da80-c693-4c72-b481-edb3be31e4e2) |

---

## Cara Menjalankan Proyek

1. *Clone* atau unduh repositori ini ke komputer lokal:
   ```bash
   git clone <url-repositori-kamu>
