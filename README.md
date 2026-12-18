# Mini Project Inventori - Kelompok 6 ALPRO

Program manajemen data barang sederhana berbasis C++ (Dev C++), dibuat untuk **Modul 13: Mini Project Integrasi Searching dan Sorting** pada praktikum Algoritma Pemrograman.

## Fitur

- Tambah data barang (kode, nama, stok, harga)
- Tampilkan seluruh data barang
- Urutkan data berdasarkan **kode** atau **harga** (Bubble Sort)
- Cari barang berdasarkan **kode** (Binary Search)
- Penanganan data kosong dan kode tidak ditemukan
- Validasi: kode kembar ditolak, stok tidak boleh negatif, harga harus lebih dari 0

## Struktur Repository

```
Mini-Project-Kelompok-6-ALPRO/
├── src/
│   └── inventori.cpp
├── docs/
│   ├── Penjelasan_Kode_Inventori.docx
│   ├── flowchart.png
│   └── test-case.md
├── .gitignore
└── README.md
```

## Cara Menjalankan

**Dev C++**
1. Buka `src/inventori.cpp`
2. Tekan `F11` (Compile & Run)

**Terminal (g++)**
```bash
g++ src/inventori.cpp -o inventori
./inventori        # Windows: inventori.exe
```

## Menu Program

```
========================================
        MINI PROJECT INVENTORI
========================================
1. Tambah Data Barang
2. Tampilkan Data Barang
3. Urutkan Berdasarkan Kode
4. Urutkan Berdasarkan Harga
5. Cari Barang Berdasarkan Kode
0. Keluar
========================================
```

## Struktur Data dan Modul

Data disimpan dalam empat array paralel (`kode[]`, `nama[]`, `stok[]`, `harga[]`) dengan kapasitas 50 barang. Data satu barang berada di indeks yang sama pada keempat array.

| Fungsi | Tugas | Algoritma |
|---|---|---|
| `tampilData` | Mencetak seluruh data | Iterasi |
| `tukar` | Menukar dua data di keempat array | Variabel sementara |
| `sortKode` | Mengurutkan menaik berdasarkan kode | Bubble Sort |
| `sortHarga` | Mengurutkan menaik berdasarkan harga | Bubble Sort |
| `linearSearch` | Cek kode kembar saat input | Linear Search |
| `binarySearch` | Mencari kode pada data terurut | Binary Search |

> Binary Search butuh data terurut, jadi menu 5 selalu mengurutkan data berdasarkan kode terlebih dahulu.

## Kompleksitas

| Algoritma | Kompleksitas |
|---|---|
| Bubble Sort | O(n²) |
| Linear Search | O(n) |
| Binary Search | O(log n) |

## Hasil Uji Performa (jumlah perbandingan)

| n | Bubble Sort | Linear Search | Binary Search |
|---|---|---|---|
| 100 | 4.950 | 100 | 7 |
| 500 | 124.750 | 500 | 9 |
| 1000 | 499.500 | 1000 | 10 |

## Test Case

| No | Skenario | Input | Hasil yang diharapkan | Status |
|---|---|---|---|---|
| 1 | Tampil saat data kosong | Menu 2 | "Data barang masih kosong." | Lulus |
| 2 | Urut kode saat kosong | Menu 3 | "Data barang masih kosong." | Lulus |
| 3 | Urut harga saat kosong | Menu 4 | "Data barang masih kosong." | Lulus |
| 4 | Cari saat kosong | Menu 5 | "Data barang masih kosong." | Lulus |
| 5 | Tambah data normal | B001, Buku Tulis, 20, 5000 | Data berhasil ditambahkan | Lulus |
| 6 | Kode kembar | B001 (sudah ada) | "Kode sudah ada. Data ditolak." | Lulus |
| 7 | Stok negatif | stok -1 | "Stok/harga tidak valid. Data ditolak." | Lulus |
| 8 | Harga 0 | harga 0 | "Stok/harga tidak valid. Data ditolak." | Lulus |
| 9 | Urut harga | 3 data acak | Harga menaik: 2500, 3000, 5000 | Lulus |
| 10 | Urut kode | B003, B001, B002 | B001, B002, B003 | Lulus |
| 11 | Cari kode ada | B003 | Data ditemukan | Lulus |
| 12 | Cari kode tidak ada | Z99 | "Kode barang tidak ditemukan." | Lulus |
| 13 | Menu tidak valid | 9 | "Pilihan menu tidak valid." | Lulus |

## Anggota Kelompok

| No | Nama | NIM | Tugas |
|---|---|---|---|
| 1 | [Syahrul Gymnastiar Usman] | [13020260198] | [Membuat fungsi-fungsi (tampil data, tukar data, sorting, searching) ] |
| 2 | [Ridwan Budi Firdaus] | [-] | [Fungsi main(): deklarasi array, menu utama ] |

## Catatan

- Kolom stok, harga, dan menu sebaiknya diisi angka.
- Kode barang tidak boleh mengandung spasi.
- Huruf besar dan kecil pada kode dianggap berbeda.
- Kapasitas maksimal 50 barang.

---
