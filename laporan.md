## Percobaan 1 — Box Model

### Tabel Pengamatan A — Box Sizing

| No | Kondisi | Lebar Kotak A (px) | Lebar Kotak B (px) |
|---|---|---:|---:|
| 1 | Padding 20px | 350 | 300 |
| 2 | Padding 40px | 390 | 300 |

### Tabel Pengamatan B — Margin Collapsing

| No | Kondisi | Jarak judul–paragraf (px) |
|---|---|---:|
| 3 | Block biasa | 30 |
| 4 | Di dalam flex column | 50 |

### Tabel Pengamatan C — Inline dan Inline-block

| No | Kondisi .menu a | Latar menimpa teks lain? |
|---|---|---|
| 5 | Inline (bawaan) | Ya |
| 6 | Inline-block | Tidak |


## Percobaan 2 — Flexbox

### Tabel Pengamatan — Flexbox

| No | Percobaan | Hasil Pengamatan |
|---|---|---|
| 1 | display: flex | Item tersusun horizontal |
| 2 | justify-content | Mengatur posisi item secara horizontal |
| 3 | align-items | Mengatur posisi item pada sumbu silang |
| 4 | flex-direction: column | Item tersusun vertikal |
| 5 | flex-wrap | Item dapat berpindah ke baris berikutnya |
| 6 | flex-grow | Item B mengambil ruang kosong |
| 7 | flex | Item dibagi berdasarkan perbandingan 1:2 setelah A |
| 8 | order | Item C berpindah ke posisi pertama |
| 9 | margin-left: auto | Item C terdorong ke sisi kanan |
| 10 | gap | Memberikan jarak 24px antar-item |

## Percobaan 3 — Positioning

### Tabel Pengamatan — Positioning

| No | Eksperimen | Pengamatan |
|---|---|---|
| 1 | Header sticky saat digulir | Header tetap menempel di bagian atas saat halaman digulir. |
| 2a | Header fixed tanpa padding-top body | Judul dan paragraf pertama tertutup header. |
| 2b | Header fixed dengan padding-top 64px | Konten bergeser ke bawah sehingga tidak tertutup header. |
| 3 | .notif tanpa position: relative | Badge berpindah ke pojok kanan atas header. |
| 4 | .lapis-1 z-index 3, lalu .lapis-2 z-index 5 | Lapis 2 berada paling depan. |
| 5 | Header z-index 1 | Kotak Lapis 1 dan Lapis 2 dapat menutupi header. |
| 6 | Tombol Bantuan di layar 375 px | Tombol Bantuan tetap berada di pojok kanan bawah saat halaman digulir. |