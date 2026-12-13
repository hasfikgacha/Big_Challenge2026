Project Big Challenge — Pengindeks & Pencari Kata Berita (ANSI C)Program modular berbasis bahasa ANSI C (C89/C90) untuk mengekstrak isi berita dari berkas teks, menghitung frekuensi kata unik per abjad (a–z), mengurutkannya, menyimpannya dalam format berkas biner, serta menyediakan menu pencarian dan penampilan kata teratas secara interaktif.Proyek ini disusun untuk memenuhi tugas Project Big Challenge Mata Kuliah SINF-1001 Pemrograman ANSI/C (Kelas A), Program Studi Informatika, FMIPA Universitas Syiah Kuala, Semester Ganjil 2026/2027.Anggota KelompokNamaNIMPembagian Modul UtamaDiah Aliefa260810701100011parser.c, sorter.c, kata.h, main.cHasanul Fikri260810701100013data.c, binari.c, menu.c, kata.h, main.cVideo PresentasiVideo demo dan penjelasan arsitektur program dapat dilihat melalui tautan berikut:https://youtu.be/YWAGRlaN_dkFitur UtamaEkstraksi Tag <body>: Membaca berkas teks berita secara baris demi baris dan hanya memproses teks di dalam tag <body>...</body> (termasuk isi yang terbagi ke beberapa baris), sementara tag <url> dan <title> diabaikan.Normalisasi Teks: Mengubah seluruh huruf menjadi huruf kecil, menghapus tanda apostrof (' dan ’) agar kata seperti Jum'at tetap utuh menjadi jumat, mengganti karakter non-huruf menjadi spasi, serta menyaring kata dengan panjang minimal 4 huruf.Alokasi Memori Dinamis (26 Rak Abjad): Kata dikelompokkan ke dalam 26 rak abjad (a–z) dengan kapasitas dinamis yang meluas otomatis menggunakan realloc dan dibebaskan kembali melalui free sebelum program berakhir.Pengurutan Multi-Kriteria: Setiap rak abjad diurutkan menggunakan algoritma Insertion Sort berdasarkan frekuensi tertinggi ke terendah, lalu secara alfabetis (A–Z) apabila frekuensinya sama.Penyimpanan Biner Tanpa Padding: Menyimpan dan membaca kembali hasil pengindeksan dalam format berkas biner ([total_kata_unik] diikuti 26 blok [abjad][jumlah_kata] dan entri [panjang_kata][kata][frekuensi]).Menu Interaktif & Auto-Save: Mendukung penyimpanan biner, tampilan top-$n$ kata per abjad ($1 \le n \le 20$), pencarian kata (case-insensitive) beserta frekuensi dan peringkatnya, serta penyimpanan biner otomatis jika Menu 2 atau 3 dijalankan sebelum Menu 1.Struktur BerkasBig_Challange2026/
├── kata.h       # Definisi konstanta, struct (Kata, Rak, DataKata), dan prototipe fungsi
├── main.c       # Alur utama program, argumen baris perintah, dan loop menu
├── parser.c     # Pembacaan berkas, ekstraksi tag <body>, pembersihan teks, dan tokenisasi
├── sorter.c     # Fungsi pembanding dan algoritma Insertion Sort per rak abjad
├── data.c       # Inisialisasi, penambahan kata (realloc), dan dealokasi memori (free)
├── binari.c     # Penulisan dan pembacaan berkas biner
├── menu.c       # Validasi nilai n, tampilan top-n per abjad, dan pencarian kata
├── Makefile     # Otomatisasi kompilasi (make, make run, make clean)
├── uji.txt      # Berkas uji kecil (4 artikel, 14 kata unik)
└── README.md    # Dokumentasi proyek
Prasyarat & KompilasiPastikan kompiler gcc (dan utilitas make bila menggunakan Makefile) telah terpasang.1. Menggunakan Makefile (Linux / WSL)make
Target tambahan yang tersedia:make run — Mengompilasi (jika perlu) lalu langsung menjalankan ./big_challenge.make clean — Menghapus berkas objek (*.o), executable (big_challenge), dan berkas biner bawaan (hasil.bin).2. Kompilasi Manual dengan gccgcc -Wall -Wextra -ansi -pedantic -O2 main.c parser.c sorter.c data.c binari.c menu.c -o big_challenge
Cara Menjalankan ProgramMode Standar (Berkas Biner Bawaan hasil.bin)# Linux / WSL
./big_challenge

# Windows (PowerShell / CMD)
.\big_challenge.exe
Mode Kustom (Menentukan Nama Berkas Biner via Argumen)# Linux / WSL
./big_challenge data_25k.bin

# Windows (PowerShell / CMD)
.\big_challenge.exe data_25k.bin
Panduan Pemakaian SingkatSetelah program berjalan, masukkan nama berkas teks input (misalnya uji.txt atau Data-25K.txt).Tunggu hingga program selesai memproses dan menampilkan total kata unik.Pilih menu yang tersedia:1 — Menyimpan data terurut ke berkas biner.2 — Menampilkan maksimal n kata teratas ($1 \le n \le 20$) per abjad dari berkas biner.3 — Mencari satu kata dari berkas biner untuk melihat abjad, frekuensi, dan peringkatnya.4 — Membebaskan memori dinamis dan keluar dari program.
