# Mini Project Inventori - Kelompok 6 ALPRO

Program manajemen data barang sederhana berbasis C++ (Dev C++), dibuat untuk **Modul 13: Mini Project Integrasi Searching dan Sorting** pada praktikum Algoritma Pemrograman.

## Fitur

- Tambah data barang (kode, nama, stok, harga)
- Tampilkan seluruh data barang
- Urutkan data berdasarkan **kode** atau **harga** (Bubble Sort)
- Cari barang berdasarkan **kode** (Binary Search)
- Penanganan data kosong dan kode tidak ditemukan
- Validasi: kode kembar ditolak, stok tidak boleh negatif, harga harus lebih dari 0

## Stepwise Refinement

### Level 0: Masalah Utama
Membuat program inventori barang dengan menu (tambah, tampil, urut, cari).

### Level 1: Langkah Utama
1. Siapkan data (array kode, nama, stok, harga, jumlah)
2. Ulangi tampilkan menu dan baca pilihan sampai pilihan = 0
3. Jalankan proses sesuai pilihan menu
4. Tampilkan pesan keluar

### Level 2: Rincian Proses per Menu
**Menu 1 - Tambah Data**
1. Jika jumlah >= 50, tolak (data penuh)
2. Input kode, jika sudah ada (linearSearch), tolak
3. Input nama, stok, harga
4. Jika stok < 0 atau harga <= 0, tolak
5. Simpan data ke array, jumlah bertambah 1

**Menu 2 - Tampilkan Data**
1. Jika jumlah = 0, tampilkan "Data barang masih kosong."
2. Jika tidak, tampilkan semua data dari indeks 0 sampai jumlah-1

**Menu 3 - Urutkan Kode / Menu 4 - Urutkan Harga**
1. Jika jumlah = 0, tampilkan pesan data kosong
2. Jika tidak, urutkan dengan Bubble Sort (sortKode / sortHarga)
3. Tampilkan hasil urutan

**Menu 5 - Cari Barang**
1. Jika jumlah = 0, tampilkan pesan data kosong
2. Urutkan data berdasarkan kode (syarat Binary Search)
3. Input kode yang dicari
4. Cari dengan Binary Search
5. Jika ketemu, tampilkan data; jika tidak, tampilkan "Kode barang tidak ditemukan."

### Level 3: Rincian Fungsi
**tukar(a, b)**
1. Simpan kode[a] ke variabel sementara
2. Isi kode[a] dengan kode[b], lalu kode[b] dengan variabel sementara
3. Ulangi langkah yang sama untuk nama, stok, dan harga

**sortKode / sortHarga (Bubble Sort)**
1. Ulangi i dari 0 sampai jumlah-2
2. Ulangi j dari 0 sampai jumlah-2-i
3. Jika data[j] > data[j+1], panggil tukar(j, j+1)

**linearSearch(target)**
1. Periksa kode dari indeks 0 sampai jumlah-1
2. Jika kode[i] = target, kembalikan i
3. Jika tidak ada yang cocok, kembalikan -1

**binarySearch(target)**
1. Set low = 0, high = jumlah-1
2. Selama low <= high, hitung mid = (low+high)/2
3. Jika kode[mid] = target, kembalikan mid
4. Jika kode[mid] < target, low = mid+1; jika tidak, high = mid-1
5. Jika tidak ketemu, kembalikan -1

## Pseudocode

### Program Utama
```
ALGORITMA Inventori
  DEKLARASI
    kode[50], nama[50] : string
    stok[50]           : integer
    harga[50]          : real
    jumlah, pilihan    : integer

  DESKRIPSI
    jumlah <- 0
    REPEAT
      TAMPILKAN menu (1-5, 0)
      BACA pilihan

      CASE pilihan OF
        1 : tambahData()
        2 : tampilData()
        3 : urutKode()
        4 : urutHarga()
        5 : cariBarang()
        0 : TAMPILKAN "Program selesai."
        OTHERWISE : TAMPILKAN "Pilihan menu tidak valid."
      END CASE
    UNTIL pilihan = 0
```

### Menu 1: Tambah Data
```
PROSEDUR tambahData
  IF jumlah >= 50 THEN
    TAMPILKAN "Data barang sudah penuh."
    RETURN
  END IF

  BACA kodebaru
  IF linearSearch(kodebaru) != -1 THEN
    TAMPILKAN "Kode sudah ada. Data ditolak."
    RETURN
  END IF

  BACA namabaru, stokbaru, hargabaru
  IF stokbaru < 0 OR hargabaru <= 0 THEN
    TAMPILKAN "Stok/harga tidak valid. Data ditolak."
    RETURN
  END IF

  kode[jumlah]  <- kodebaru
  nama[jumlah]  <- namabaru
  stok[jumlah]  <- stokbaru
  harga[jumlah] <- hargabaru
  jumlah <- jumlah + 1
  TAMPILKAN "Data barang berhasil ditambahkan."
```

### Menu 2: Tampil Data
```
PROSEDUR tampilData
  IF jumlah = 0 THEN
    TAMPILKAN "Data barang masih kosong."
    RETURN
  END IF

  FOR i <- 0 TO jumlah-1
    TAMPILKAN "Data ke-", i+1
    TAMPILKAN kode[i], nama[i], stok[i], harga[i]
  END FOR
```

### Menu 3 dan 4: Urutkan Data
```
PROSEDUR urutKode / urutHarga
  IF jumlah = 0 THEN
    TAMPILKAN "Data barang masih kosong."
  ELSE
    sortKode() / sortHarga()
    TAMPILKAN "Data berhasil diurutkan."
    tampilData()
  END IF
```

### Menu 5: Cari Barang
```
PROSEDUR cariBarang
  IF jumlah = 0 THEN
    TAMPILKAN "Data barang masih kosong."
    RETURN
  END IF

  sortKode()                    // syarat binary search
  BACA carikode
  posisi <- binarySearch(carikode)

  IF posisi != -1 THEN
    TAMPILKAN "DATA DITEMUKAN"
    TAMPILKAN kode[posisi], nama[posisi], stok[posisi], harga[posisi]
  ELSE
    TAMPILKAN "Kode barang tidak ditemukan."
  END IF
```

### Fungsi Pendukung
```
PROSEDUR tukar(a, b)
  temp <- kode[a]  ; kode[a]  <- kode[b]  ; kode[b]  <- temp
  temp <- nama[a]  ; nama[a]  <- nama[b]  ; nama[b]  <- temp
  temp <- stok[a]  ; stok[a]  <- stok[b]  ; stok[b]  <- temp
  temp <- harga[a] ; harga[a] <- harga[b] ; harga[b] <- temp
```
```
PROSEDUR sortKode / sortHarga   // Bubble Sort
  FOR i <- 0 TO jumlah-2
    FOR j <- 0 TO jumlah-2-i
      IF kode[j] > kode[j+1] THEN        // sortHarga: harga[j] > harga[j+1]
        tukar(j, j+1)
      END IF
    END FOR
  END FOR
```
```
FUNGSI linearSearch(target) -> integer
  FOR i <- 0 TO jumlah-1
    IF kode[i] = target THEN
      RETURN i
    END IF
  END FOR
  RETURN -1
```
```
FUNGSI binarySearch(target) -> integer
  low  <- 0
  high <- jumlah-1

  WHILE low <= high
    mid <- (low + high) DIV 2
    IF kode[mid] = target THEN
      RETURN mid
    ELSE IF kode[mid] < target THEN
      low <- mid + 1
    ELSE
      high <- mid - 1
    END IF
  END WHILE
  RETURN -1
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
| 1 | [Syahrul Gymnastiar Usman] | [13020260198] | [Membuat fungsi-fungsi (tampil data, tukar data, sorting, searching), dan switch-case (tambah data, validasi input, pemanggilan fungsi) ] |
| 2 | [Ridwan Budi Firdaus] | [-] | [Fungsi main(): deklarasi array, menu utama ] |

## Catatan

- Kolom stok, harga, dan menu sebaiknya diisi angka.
- Kode barang tidak boleh mengandung spasi.
- Huruf besar dan kecil pada kode dianggap berbeda.
- Kapasitas maksimal 50 barang.

---
