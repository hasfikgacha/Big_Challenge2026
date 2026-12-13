# Project Big Challenge — SINF-1001 Pemrograman ANSI/C

**Pengolahan Frekuensi Kata dari Berkas Teks Menggunakan Bahasa C dengan Penyimpanan pada Berkas Biner**  
Semester Ganjil 2026/2027 — Program Studi Informatika, Fakultas MIPA, Universitas Syiah Kuala

**Dosen Pengasuh:**
- Prof. Dr. Taufik Fuadi Abidin, S.Si., M.Tech
- Fitria Nilamsari, M.Sc

**Anggota Kelompok:**
- **Diah Aliefa** (`260810701100011`) — Modul `parser.c`, `sorter.c`
- **Hasanul Fikri** (`260810701100013`) — Modul `data.c`, `binari.c`, `menu.c`
- **Bersama** — `kata.h`, `main.c`, `Makefile`

**Video Presentasi:** https://youtu.be/YWAGRlaN_dk

---

## Deskripsi Program

Program modular berbasis standar **ANSI C (C89/C90)** untuk mengolah berkas teks artikel berita bertag `<url>`, `<title>`, dan `<body>`. Program mengekstrak teks di dalam tag `<body>...</body>`, membersihkan karakter non-huruf, menghitung frekuensi kata unik (minimal 4 huruf) pada 26 rak abjad (`a`–`z`), mengurutkannya berdasarkan frekuensi tertinggi lalu alfabetis (A–Z), menyimpannya ke berkas biner, serta menyediakan menu interaktif untuk menampilkan *top-n* kata per abjad dan mencari frekuensi beserta peringkat kata langsung dari berkas biner.

## Fitur Utama

- **Ekstraksi & Normalisasi Teks:** Mengabaikan `<url>` dan `<title>`, mendukung `<body>` multibaris, mengubah huruf ke huruf kecil, menghapus apostrof ASCII (`'`) dan UTF-8 (`’`) agar kata seperti `Jum'at` tetap utuh menjadi `jumat`, serta mengganti angka dan tanda baca lain dengan spasi.
- **Manajemen Memori Dinamis:** Data dipartisi ke 26 rak abjad (`a`–`z`) dengan alokasi dinamis `realloc` (kapasitas awal 16 entri, digandakan saat penuh) dan dibebaskan bersih dengan `free` sebelum program berakhir.
- **Pengurutan Per Rak:** Menggunakan *Insertion Sort* pada masing-masing rak dengan aturan frekuensi menurun, lalu urutan alfabetis menaik (`strcmp`) untuk frekuensi sama.
- **Format Berkas Biner Tanpa Padding:** Menyimpan header `[total_kata_unik]` diikuti 26 blok `[abjad][jumlah_kata]` dan setiap entri `[panjang_kata][kata][frekuensi]`.
- **Menu Interaktif & Auto-Save:** Validasi input aman menggunakan `fgets` + `sscanf` (`"%d %c"`), pencarian *case-insensitive*, argumen baris perintah opsional untuk nama berkas biner kustom, serta penyimpanan otomatis jika Menu 2 atau 3 dipilih sebelum Menu 1.

## Struktur Berkas

| Berkas | Keterangan |
| :--- | :--- |
| `kata.h` | Definisi konstanta (`MAX_BARIS`, `MAX_KATA`, `JUMLAH_ABJAD`, `MAX_N`), struct (`Kata`, `Rak`, `DataKata`), dan prototipe fungsi antarmodul. |
| `main.c` | Alur utama program, menu interaktif, penanganan argumen baris perintah, dan fitur *auto-save*. |
| `parser.c` | Pembacaan berkas (`baca_file_input`), ekstraksi isi `<body>` (`ambil_body`), normalisasi teks (`bersihkan_teks`), dan tokenisasi (`proses_baris`). |
| `sorter.c` | Fungsi komparator multi-kriteria (`bandingkan_kata`) dan *Insertion Sort* per rak (`urutkan_rak`, `urutkan_semua`). |
| `data.c` | Inisialisasi, penambahan kata dengan perluasan memori dinamis `realloc`, penghitungan total unik, dan pembebasan memori (`bebaskan_data`). |
| `binari.c` | Penulisan (`tulis_binari`) dan pembacaan (`baca_binari`) berkas biner sesuai spesifikasi. |
| `menu.c` | Validasi nilai `n` (`minta_nilai_n`), penampilan maksimal `n` kata per abjad (`tampil_top_n`), dan pencarian kata (`cari_kata`). |
| `Makefile` | Otomatisasi kompilasi (`make`), eksekusi (`make run`), dan pembersihan (`make clean`). |
| `uji.txt` | Berkas uji kecil berisi 4 artikel berita (14 kata unik). |

## Kompilasi dan Menjalankan Program

### Prasyarat
- Kompiler `gcc` (GNU Compiler Collection)
- Utilitas `make` (opsional, disarankan pada Linux/WSL)

### 1. Menggunakan `Makefile` (Linux / WSL)
```bash
# Kompilasi seluruh modul
make

# Jalankan program (mode default: hasil.bin)
./big_challenge

# Kompilasi sekaligus jalankan
make run

# Hapus file objek, executable, dan hasil.bin
make clean
```

### 2. Kompilasi Manual dengan `gcc` (Linux / WSL / Windows)
```bash
gcc -Wall -Wextra -ansi -pedantic -O2 main.c parser.c sorter.c data.c binari.c menu.c -o big_challenge
```

Jalankan executable:
```bash
# Linux / WSL
./big_challenge

# Windows (PowerShell / CMD)
.\big_challenge.exe
```

### 3. Menentukan Nama Berkas Biner Kustom (Opsional)
```bash
# Linux / WSL
./big_challenge data_25k.bin

# Windows
.\big_challenge.exe data_25k.bin
```

## Panduan Pemakaian

1. Jalankan program lalu masukkan nama berkas teks masukan (misalnya `uji.txt` atau `Data-25K.txt`).
2. Setelah pemrosesan dan pengurutan selesai, pilih menu berikut:
   - `1` — Simpan luaran terurut ke berkas biner (`hasil.bin` atau nama dari argumen).
   - `2` — Tampilkan maksimum `n` kata (`1`–`20`) per abjad dari berkas biner beserta total kata unik.
   - `3` — Cari kata untuk melihat abjad, frekuensi, dan peringkatnya dari berkas biner.
   - `4` — Bebaskan memori dinamis dan keluar dari program.

## Ringkasan Hasil Pengujian

| Berkas Uji | Jumlah Baris | Total Token (≥ 4 huruf) | Kata Unik | Ukuran Biner | Waktu Proses |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `uji.txt` | 4 artikel | — | 14 | — | < 1 detik |
| `Data-25K.txt` | 25.000 | 4.751.528 | 64.313 | 1.028.958 byte (~1,0 MB) | 7,744 detik |
