# Laporan Praktikum Pertemuan 5 — Pemrograman Web 1

**Nama:** Muhammad Mudrikah Hanafi  
**NIM:** 2510010222  
**Kelas:** (Isi kelas kamu)

## Percobaan 1 — Box Model

### A. Box Sizing

| No | Kondisi | Lebar Kotak A | Lebar Kotak B |
|---|---|---:|---:|
| 1 | Padding 20px | 350px | 300px |
| 2 | Padding 40px | 390px | 300px |

### B. Margin Collapsing

| No | Kondisi | Jarak Judul dan Paragraf |
|---|---|---:|
| 3 | Block biasa | 30px |
| 4 | Flex column | 50px |

### C. Inline dan Inline-block

| No | Kondisi | Latar Menimpa Teks Lain? |
|---|---|---|
| 5 | Inline | Ya |
| 6 | Inline-block | Tidak |

## Percobaan 2 — Flexbox

### Tabel Pengamatan

| No | Eksperimen | Hasil Pengamatan |
|---|---|---|
| 1 | display: flex | Item tersusun secara horizontal. |
| 2 | space-between | Item pertama di kiri dan terakhir di kanan. |
| 3 | space-evenly | Jarak antar-item dan tepi container sama. |
| 4 | align-items: stretch dan center | Stretch memenuhi tinggi container, sedangkan center menempatkan item di tengah. |
| 5 | flex-direction: column | Item tersusun vertikal dan berada di tengah dengan justify-content: center. |
| 6 | flex-wrap | Item dapat menyusut atau berpindah ke baris berikutnya. |
| 7 | flex-grow | Item B mengambil ruang kosong yang tersedia. |
| 8 | flex | Item A memiliki lebar tetap 200px, sedangkan B dan C berbagi sisa ruang dengan perbandingan 1:2. |
| 9 | order: -1 | Item C berpindah ke urutan pertama. |
| 10 | margin-left: auto | Item C terdorong ke kanan. |
| 11 | gap: 24px | Memberikan jarak 24px antar-item. |

## Percobaan 3 — Positioning

### Tabel Pengamatan

| No | Eksperimen | Hasil Pengamatan |
|---|---|---|
| 1 | Header sticky | Header tetap menempel di bagian atas saat halaman digulir. |
| 2a | Fixed tanpa padding-top | Konten dapat tertutup oleh header. |
| 2b | Fixed dengan padding-top 64px | Konten bergeser ke bawah sehingga tidak tertutup header. |
| 3 | .notif tanpa position: relative | Badge mengikuti acuan posisi terdekat lainnya. |
| 4 | z-index 3 dan 5 | Elemen dengan z-index 5 berada di depan elemen dengan z-index 3. |
| 5 | Header z-index 1 | Kotak dengan z-index lebih tinggi dapat menutupi header. |
| 6 | Tombol Bantuan pada layar 375px | Tombol tetap berada di pojok kanan bawah saat halaman digulir. |

## Percobaan 4 — Dashboard SIAKAD Mini

Dashboard dibuat menggunakan HTML dan CSS dengan komponen berikut:

1. Navbar dengan posisi sticky.
2. Tombol notifikasi dengan badge.
3. Profil Admin Prodi dengan avatar.
4. Tombol Logout.
5. Sidebar dengan lima menu utama.
6. Menu Pengaturan di bagian bawah sidebar.
7. Empat kartu statistik mahasiswa, dosen, mata kuliah, dan kelas hari ini.
8. Label Baru pada kartu Kelas Hari Ini.
9. Panel Pengumuman.
10. Tampilan responsif untuk desktop dan mobile.

### Screenshot Desktop

![Dashboard Desktop](p4-dashboard/desktop.png)

### Screenshot Mobile

![Dashboard Mobile](p4-dashboard/mobile.png)

## Analisis

### 1. Mengapa menggunakan box-sizing: border-box?

Agar ukuran elemen sudah mencakup padding dan border. Dengan begitu, ukuran elemen lebih mudah diatur dan tidak bertambah di luar ukuran yang ditentukan.

### 2. Apa yang dimaksud main axis dan cross axis pada Flexbox?

Main axis adalah sumbu utama, sedangkan cross axis adalah sumbu silang. Ketika menggunakan flex-direction: column, sumbu utama berubah menjadi vertikal sehingga justify-content mengatur posisi secara vertikal.

### 3. Bagaimana pembagian lebar item B dan C?

Dengan container 1000px dan item A sebesar 200px, sisa ruang 800px dibagi dengan perbandingan 1:2. Hasilnya, B sekitar 266,7px dan C sekitar 533,3px. Jika menggunakan flex: 1 1 auto, ukuran awal item ikut diperhitungkan sehingga hasil pembagian dapat berbeda.

### 4. Mengapa badge notifikasi menempel pada tombol?

Karena tombol .notif menggunakan position: relative, sedangkan badge menggunakan position: absolute. Dengan demikian, posisi badge mengikuti tombol notifikasi.

### 5. Apa perbedaan sticky dan fixed?

Sticky mengikuti alur halaman dan menempel ketika mencapai posisi tertentu. Fixed selalu berada pada posisi yang sama di layar. Pada dashboard ini digunakan sticky agar navbar tetap mudah diakses saat halaman digulir.

### 6. Apa fungsi flex: 1 pada wrapper?

Flex: 1 membuat wrapper mengambil ruang kosong yang tersedia. Jika dihapus, wrapper tidak lagi otomatis mengisi ruang yang tersisa sehingga tata letak dapat berubah.

## Kesimpulan

Melalui praktikum ini, saya mempelajari Box Model, Flexbox, Positioning, serta penerapannya dalam membuat Dashboard SIAKAD Mini. Saya memahami cara mengatur ukuran, jarak, posisi, dan susunan elemen menggunakan CSS. Saya juga mempelajari cara membuat tampilan web responsif untuk desktop dan mobile. Kendala yang saya temui adalah menyesuaikan posisi beberapa elemen agar tampil dengan benar. Setelah melakukan perbaikan, proyek praktikum menjadi lebih lengkap.