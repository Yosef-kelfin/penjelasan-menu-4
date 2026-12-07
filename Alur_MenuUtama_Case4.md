# Alur Eksekusi Case 4: Menu Utama - Laporan Owner

Dokumen ini menjelaskan **secara detail** alur eksekusi sampai kembali ketika pengguna memilih menu utama ke-4 "Laporan Owner" di program Sistem Pengelolaan Inventaris dan Penjualan Properti.

---

## 1. Struktur Data yang Terkait

### 1.1 Variabel Global di main.c (Lines 10-19)

```c
ListParent L;           // List utama untuk semua Sales (Parent nodes)
ListTransaksi T;        // List untuk riwayat transaksi penjualan
addressParent salesDicari;   // Pointer untuk sales yang sedang diproses
addressChild propDicari;     // Pointer untuk properti yang sedang diproses
DataParent dataSales;        // Temporary data untuk input sales
DataChild dataProperti, dataPropBaru;  // Temporary data untuk properti
int menuUtama, pilihanSales, pilihProperti, pilihLaporan;  // Variabel untuk menu navigation
string nipBaru, nip;         // Variabel untuk NIP input
string noProp;               // Variabel untuk nomor properti input
```

### 1.2 Definisi Struktur Data (dari header.h)

#### ListTransaksi & NodeTransaksi

```c
typedef struct {
    string nomorProperti;     // ID properti yang terjual
    string jenis;             // "rumah" atau "tanah"
    string alamat;            // lokasi properti
    int harga;                // harga jual
    string nipSales;          // NIP sales penjual
    string namaSales;         // nama sales penjual
} DataTransaksi;

typedef struct tTransaksi *addressTransaksi;

typedef struct tTransaksi {
    DataTransaksi dataTransaksi;
    addressTransaksi nextTransaksi;
} NodeTransaksi;

typedef struct {
    addressTransaksi first;
} ListTransaksi;
```

#### ListParent & NodeParent

```c
typedef char string[100];
typedef struct tChild *addressChild;
typedef struct tParent *addressParent;

typedef struct {
    string NIP;
    string nama;
    string nomorTelpon;
    int totalPenjualan;
} DataParent;

typedef struct tChild {
    DataChild dataChild;
    addressChild nextChild;
} NodeChild;

typedef struct tParent {
    DataParent dataParent;
    addressParent nextParent;     // Pointer ke node parent berikutnya
    addressChild firstChild;      // Pointer ke head child list (properti)
} NodeParent;

typedef struct {
    addressParent first;          // Pointer ke head parent list
} ListParent;
```

### 1.3 Hubungan Antar Struktur Data untuk Case 4

```
Menu Utama Case 4: Laporan Owner
│
├── Memerlukan:
│   ├── L (ListParent) → untuk menampilkan nama sales, cek kekosongan
│   ├── T (ListTransaksi) → untuk laporan properti terjual
│   └── itemLaporan[] → array string untuk menu submenu
│
└── Menggunakan fungsi:
    ├── menuPanah() → untuk menampilkan menu dengan navigation
    ├── isEmpty() → untuk cek list kosong
    ├── findParent() → untuk cari sales by NIP
    ├── haveChild() → untuk cek ada tidaknya properti
    ├── countParent() → untuk hitung jumlah sales
    ├── printSalesDanProperti() → untuk tampilkan semua data
    ├── laporanNamaSales() → Case 1
    ├── laporanBelumTerjual() → Case 2
    ├── laporanJumlahJenis() → Case 3
    ├── laporanTotalPenjualan() → Case 4
    ├── adaTransaksiSales() → cek riwayat penjualan sales
    └── err(), getch(), system() → utility
```

### 1.4 Inisialisasi Data (Lines 26-27)

```c
inisialisasi(&L);           // Inisialisasi list parent (sales)
inisialisasiTransaksi(&T);  // Inisialisasi list transaksi
```

---

## 2. Menu Utama - Struktur Awal

### 1.1 Array Item Menu Utama (Line 21)

```c
char *itemUtama[] = {"Sales", "Properti", "Jual Properti", "Laporan Owner", "Exit"};
```

| Index | Item Menu | Fungsi |
|-------|-----------|--------|
| 1 | Sales | Mengelola data sales |
| 2 | Properti | Mengelola data properti |
| 3 | Jual Properti | Menjual properti |
| **4** | **Laporan Owner** | **Menampilkan berbagai laporan** |
| 5 | Exit | Keluar program |

> **Catatan**: Item menu terakhir ("Exit") selalu dikembalikan sebagai nilai 0 oleh fungsi `menuPanah()`.

---

### 1.2 Loop Menu Utama (Line 29-717)

```c
do {
    menuUtama = menuPanah("SISTEM PENGELOLAAN INVENTARIS DAN PENJUALAN PROPERTI", itemUtama, 5);

    switch (menuUtama) {
        case 1: /* MENU SALES */
            // ... kode untuk menu sales
            break;

        case 2: /* MENU PROPERTI */
            // ... kode untuk menu properti
            break;

        case 3: /* JUAL PROPERTI */
            // ... kode untuk jual properti
            break;

        case 4: // LAPORAN OWNER
            do {
                pilihLaporan = menuPanah("MENU LAPORAN", itemLaporan, 5);

                switch (pilihLaporan) {
                    case 1: { /* Laporan Nama Sales */ ... }
                    case 2: { /* Laporan Properti Belum Terjual per Jenis */ ... }
                    case 3: { /* Laporan Jumlah Properti Tersedia per Jenis */ ... }
                    case 4: { /* Laporan Properti Terjual */ ... }
                    case 0: { /* Kembali ke menu utama */ break; }
                    default: { err("Pilihan Tidak Tersedia"); break; }
                }
                if (pilihLaporan != 0)
                    getch(); // pause, kecuali saat "Kembali"
            } while (pilihLaporan != 0);
            break;

        case 0: // Keluar program
            break;

        default:
            err("Menu Tidak Tersedia");
            getch();
            break;
    }
} while (menuUtama != 0);
```

---

## 2. Kedalaman Menu (Menu Hierarchy)

```
Menu Utama
│
├── 1. Sales
│   ├── Tambah Sales
│   ├── Ubah Sales
│   ├── Hapus Sales
│   ├── Lihat Semua Sales
│   └── Kembali (0)
│
├── 2. Properti
│   ├── Tambah Properti
│   ├── Ubah Properti
│   ├── Hapus Properti
│   └── Kembali (0)
│
├── 3. Jual Properti
│   └── (Langsung proses penjualan)
│
├── 4. Laporan Owner
│   ├── Daftar Nama Sales (1)
│   ├── Properti Belum Terjual per Jenis (2)
│   ├── Jumlah Properti Tersedia per Jenis (3)
│   ├── Properti Terjual (4)
│   └── Kembali (0) ← Kembali ke Menu Utama
│
└── 5. Exit (0)
```

---

## 3. Case 4: Laporan Owner - Eksekusi Lengkap

### 3.1 Tahap Masuk Case 4

**Input Pengguna:**
- Gunakan **arrow keys** untuk pilih item ke-4 "Laporan Owner"
- Tekan **Enter** untuk konfirmasi

**Return nilai:**
- `menuUtama = 4` → masuk ke `case 4:` di switch

### 3.2 Kode Eksekusi Case 4 (Lines 625-707)

```c
case 4: // LAPORAN OWNER
    do {                                                // Line 626
        pilihLaporan = menuPanah("MENU LAPORAN", itemLaporan, 5);  // Line 627

        switch (pilihLaporan) {                         // Line 629
            case 1: { /* Laporan Nama Sales */ ... }   // Lines 630-634
            case 2: { /* Laporan Properti Belum Terjual per Jenis */ ... }  // Lines 635-684
            case 3: { /* Laporan Jumlah Properti Tersedia per Jenis */ ... } // Lines 685-689
            case 4: { /* Laporan Properti Terjual */ ... } // Lines 690-694
            case 0: { /* Kembali ke menu utama */ break; } // Lines 695-696
            default: { err("Pilihan Tidak Tersedia"); break; } // Lines 699-702
        }
        if (pilihLaporan != 0)
            getch(); // pause, kecuali saat "Kembali"  // Lines 704-705
    } while (pilihLaporan != 0);  // Line 706
    break;  // Line 707
```

---

## 4. Menu Laporan - Item List

```c
char *itemLaporan[] = {"Daftar Nama Sales", "Properti Belum Terjual per Jenis",
                       "Jumlah Properti Tersedia per Jenis", "Properti Terjual", "Kembali"};
```

| Pilihan | Nama Item | Fungsi yang Dipanggil |
|---------|-----------|------------------------|
| 1 | Daftar Nama Sales | `laporanNamaSales(L)` |
| 2 | Properti Belum Terjual per Jenis | `laporanBelumTerjual(L, T, nip, jenis)` |
| 3 | Jumlah Properti Tersedia per Jenis | `laporanJumlahJenis(L)` |
| 4 | Properti Terjual | `laporanTotalPenjualan(T)` |
| 0 (ESC) | Kembali | `break` → kembali ke menu utama |

---

## 5. Alur Eksekusi untuk Setiap Pilihan Laporan

### 5.1 Case 1: Laporan Nama Sales

```c
case 1: {
    system("cls");
    laporanNamaSales(L);
    break;
}
```

**Alur:**
1. Pertama-tama, bersihkan layar dengan memanggil perintah `system("cls")`. Langkah ini penting untuk memastikan bahwa layar menampilkan antarmuka yang bersih dan baru, tanpa gangguan dari sisa-sisa output sebelumnya, sehingga memberikan pengalaman visual yang rapi kepada pengguna.
2. Selanjutnya, panggil prosedur `laporanNamaSales(L)`. Prosedur ini akan menelusuri seluruh data sales yang tersimpan dalam list L, kemudian menampilkan informasi lengkap dari setiap entri sales, termasuk properti-properti seperti nama sales, ID unik, serta data penjualan terkait, guna memberikan laporan yang komprehensif.
3. Setelah prosedur selesai, jalankan perintah `break` untuk segera keluar dari blok switch saat ini. Dengan demikian, eksekusi tidak akan berlanjut ke kasus lain yang tidak diinginkan, menjaga alur program tetap sesuai dengan pilihan yang dibuat pengguna.
4. Alur di atas diulangi dengan kembali ke menu laporan, dan proses pembersihan layar serta pemanggilan prosedur laporan terus berjalan secara siklis. Perulangan ini berlangsung hingga pengguna memilih opsi untuk kembali, yaitu dengan memasukkan angka 0 sebagai pilihan keluar dari sistem laporan.
---

### 5.2 Case 2: Laporan Properti Belum Terjual per Jenis

```c
case 2: {
    system("cls");
    bool isValid, batal = false;

    if (isEmpty(L)) {
        err("Data Sales Masih Kosong");
        break;
    }

    printf("\n\t\t--- DAFTAR PROPERTI BELUM TERJUAL ---\n");
    printSalesDanProperti(L);
    printf("\n");

    /* Loop Input NIP Sales */
    do {
        isValid = true;
        printf("\tNIP Sales (kosongkan untuk batal) : ");
        fflush(stdin);
        gets(nip);
        if (strcmp(nip, "") == 0) {
            batal = true;
        } else if (findParent(L, nip) == NULL) {
            err("Data Sales Tidak Ditemukan");
            isValid = false;
        }
    } while (!isValid);
    if (batal) {
        err("Laporan Dibatalkan");
        break;
    }

    /* Loop Input Jenis Properti */
    do {
        isValid = true;
        printf("\tJenis Properti (rumah/tanah, kosongkan untuk batal) : ");
        fflush(stdin);
        gets(dataProperti.jenis);
        if (strcmp(dataProperti.jenis, "") == 0) {
            batal = true;
        } else if (strcmpi(dataProperti.jenis, "rumah") != 0 && strcmpi(dataProperti.jenis, "tanah") != 0) {
            err("Jenis Harus Rumah atau Tanah");
            isValid = false;
        }
    } while (!isValid);
    if (batal) {
        err("Laporan Dibatalkan");
        break;
    }

    laporanBelumTerjual(L, T, nip, dataProperti.jenis);
    break;
}
```

**Alur Detail:**

1. **Clear screen** – Hapus seluruh tampilan antarmuka untuk memulai sesi baru (memastikan layar bersih dari data sebelumnya).
2. **Cek sales tidak kosong** (`isEmpty(L)`) – Verifikasi apakah daftar sales (`L`) memiliki entri; jika kosong, proses dihentikan untuk mencegah error.
3. **Tampilkan semua data sales & properti** (`printSalesDanProperti(L)`) – Menampilkan daftar lengkap seluruh sales beserta properti yang terdaftar (termasuk status terjual/belum).
4. **Input NIP sales** (dengan validasi + opsi batal) – Meminta pengguna memasukkan NIP sales; jika format salah atau tidak ditemukan, muncul pesan error. Pengguna dapat memilih batal (kembali ke menu utama).
5. **Input jenis properti** (dengan validasi rumah/tanah + opsi batal) – Meminta pengguna memilih jenis properti (rumah atau tanah) yang akan dilaporkan; jika input tidak sesuai, tampilkan peringatan. Opsi batal tersedia.
6. **Panggil `laporanBelumTerjual()`** – Eksekusi fungsi untuk menghasilkan laporan properti yang belum terjual berdasarkan NIP sales dan jenis properti yang dipilih; hasil laporan ditampilkan di layar (misalnya daftar properti dengan status "belum terjual", total unit, atau ringkasan).

---

### 5.3 Case 3: Laporan Jumlah Properti Tersedia per Jenis

```c
case 3: {
    system("cls");
    laporanJumlahJenis(L);
    break;
}
```

**Alur:**
1. Hapus seluruh tampilan pada layar (clear screen) untuk memberikan ruang bersih sebelum menampilkan data. Langkah ini penting untuk memastikan antarmuka pengguna tetap rapi dan bebas dari gangguan visual dari proses sebelumnya, sehingga informasi yang akan disajikan dapat terlihat dengan jelas tanpa tercampur dengan teks atau output lain yang mungkin masih tersisa di layar.

2. Panggil prosedur `laporanJumlahJenis(L)` yang akan memproses dan menampilkan statistik lengkap setiap jenis dari data yang tersimpan dalam struktur `L`. Prosedur ini bekerja dengan melakukan iterasi terhadap seluruh elemen data di dalam `L`, mengelompokkan data berdasarkan jenisnya, kemudian menghitung jumlah kemunculan masing-masing jenis. Hasilnya mencakup rincian jumlah per-jenis yang telah dihitung sebelumnya, seperti nama jenis beserta frekuensinya, yang ditampilkan dalam format tabel atau daftar yang terstruktur agar mudah dipahami oleh pengguna.

3. Setelah laporan selesai ditampilkan, keluar dari blok `switch` untuk melanjutkan ke bagian kode selanjutnya atau kembali ke menu utama. Dengan demikian, program akan berhenti memproses instruksi dalam kasus ini dan kembali ke titik kontrol utama, memungkinkan pengguna untuk memilih opsi lain atau menjalankan fungsi tambahan tanpa ada sisa eksekusi yang tidak diinginkan.

---

### 5.4 Case 4: Laporan Properti Terjual

```c
case 4: {
    system("cls");
    laporanTotalPenjualan(T);
    break;
}
```

**Alur:**
1. Clear screen
2. Panggil `laporanTotalPenjualan(T)` → tampilkan riwayat semua transaksi
3. Keluar dari switch

---

### 5.5 Case 0: Kembali ke Menu Utama

```c
case 0: {
    break;
}
```

**Alur:**
- Pengguna tekan **ESC** atau pilih item terakhir "Kembali"
- `pilihLaporan == 0` → langsung `break` dari switch
- Loop `do...while (pilihLaporan != 0)` berakhir

---

## 6. Pause Layar Setelah Setiap Laporan

```c
if (pilihLaporan != 0)
    getch(); // pause, kecuali saat "Kembali"
```

| Kondisi |aksi |
|---------|-----|
| `pilihLaporan != 0` (1-4) | Program menahan sampai user tekan tombol |
| `pilihLaporan == 0` (Kembali) | Tidak ada pause → langsung kembali ke menu utama |

---

## 7. Pengembalian ke Menu Utama

```c
} while (pilihLaporan != 0);
break;
```

- Loop submenu berjalan sampai user pilih "Kembali" (ESC)
- Setelah keluar loop → `break` keluar dari `case 4:`
- Kembali ke **menu utama** yang mana sedang dalam loop utama (`do...while (menuUtama != 0)` di baris 717)

---

## 8. Ringkasan Alur Case 4 di Main.c

| Tahap | Aksi | Kode/Tempat | Hasil |
|-------|------|-------------|-------|
| 1 | Pilot menu utama ke-4 | Line 30 (`menuPanah(...)`) | `menuUtama = 4` → masuk `case 4:` |
| 2 | Masuk submenu laporan | Line 627 (`menuPanah("MENU LAPORAN", ...)`) | `pilihLaporan = 1/2/3/4/0` |
| 3 | Pilih laporan (1-4) | Lines 630-694 | Jalankan fungsi laporan |
| 4 | Pause layar | Lines 704-705 | Tunggu input (kecuali kembali) |
| 5 | Loop sampai Kembali | Line 706 | `do...while (pilihLaporan != 0)` |
| 6 | Kembali ke menu utama | Line 707 (`break`) | Kembali ke `main()` loop utama |

---

## 9. Perbedaan: Case 4 Menu Utama vs Case 4 Submenu

| Aspek | Case 4 Menu Utama | Case 4 Submenu Laporan |
|-------|------------------|------------------------|
| **Lokasi kode** | `main.c` lines 625-707 | `main.c` lines 690-694 |
| **Fungsi utama** | Mengatur submenu laporan (navigation hub) | `laporanTotalPenjualan(T)` langsung |
| **Input pengguna** | Pilih submenu + pilih item laporan | Langsung pilih item laporan |
| **Output** | Menu navigasi ke 5 laporan | Laporan penjualan langsung |
| **Struktur kontrol** | `do...while` + `switch` bersarang | Hanya pemanggilan fungsi |

---

## 10. Catatan Penting

1. **ESC untuk Kembali**: Di semua submenu, pengguna dapat menekan **ESC** untuk kembali ke level sebelumnya.
2. **Data Read-Only**: Semua laporan bersifat **read-only** (tidak mengubah data).
3. **Navigation Flow**:
   - Menu Utama → Laporan Owner → Submenu Laporan → Pilih Laporan → Pause → Kembali → Menu Utama → Exit