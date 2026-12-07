# Penjelasan Detail 4 Fungsi Laporan di Program RealEstate

Dokumen ini menjelaskan **4 fungsi utama** yang ada di sistem pengelolaan inventaris dan penjualan properti. Setiap fungsi dijelaskan dengan **kode sumber, parameter, langkah eksekusi, dan contoh penggunaan**.

---

## 1. `void laporanNamaSales(ListParent L)`

### 1.1 Tujuan & Deskripsi

Menampilkan daftar **semua sales** beserta data pribadi mereka dan **jumlah properti yang belum terjual** yang mereka kelola.

### 1.2 Signature & Kontrak

```c
void laporanNamaSales(ListParent L)
```
- **Input**: `ListParent L` - Menampung seluruh daftar data sales yang berperan sebagai parent node dalam struktur hierarki. Setiap elemen dalam list ini merepresentasikan sebuah simpul utama (parent) yang dapat memiliki simpul turunan (child) di bawahnya, membentuk suatu pohon hierarki penjualan. List ini diharapkan telah tersusun sesuai urutan level atau hubungan induk-anak agar proses pencetakan dapat menampilkan struktur secara tepat dan rapi.

- **Output**: Secara langsung menampilkan hasil cetakan ke layar konsol (tanpa penyimpanan atau pemrosesan lebih lanjut). Fungsi akan mencetak representasi visual dari hierarki parent-child, misalnya dengan indentasi atau simbol tertentu, sehingga pengguna dapat memahami relasi antar simpul. Output ini bersifat sementara dan hanya ditampilkan saat fungsi dipanggil, tanpa disimpan ke file atau dikembalikan ke pemanggil.

- **Return**: `void` - Fungsi ini tidak mengembalikan nilai apapun ke pemanggilnya. Meskipun tidak mengembalikan data, fungsi ini tetap berguna untuk keperluan debugging, visualisasi sementara, atau pengecekan struktur hierarki secara langsung di konsol.

- **Side Effect**: Operasi bersifat read-only, hanya membaca dan menampilkan data list tanpa memodifikasi struktur atau isi list tersebut. Tidak ada perubahan yang dilakukan terhadap parameter masukan `ListParent L` maupun data global lainnya. Fungsi ini aman digunakan berulang kali tanpa mengubah keadaan sistem.

---

### 1.3 Parameter

| Parameter | Tipe | Kegunaan |
|-----------|------|----------|
| `L` | `ListParent` | List semua sales yang ada di sistem |

---

### 1.4 Kode Sumber Lengkap

```c
void laporanNamaSales(ListParent L) {
    addressParent P;
    addressChild C;
    int nomor = 1, jumlahProperti;

    if (isEmpty(L)) {
        err("Data Sales Masih Kosong");
        return;
    }

    printf("\n\t\t--- DAFTAR NAMA SALES ---");
    P = L.first;
    while (P != NULL) {              // LOOP 1: keliling semua SALES (parent)
        jumlahProperti = 0;
        C = P->firstChild;
        while (C != NULL) {          // LOOP 2: hitung PROPERTI (child) milik sales ini
            jumlahProperti++;
            C = C->nextChild;
        }

        printf("\n\n\t[-] Sales %d", nomor);
        printf("\n\t\tNIP                    : %s", P->dataParent.NIP);
        printf("\n\t\tNama                   : %s", P->dataParent.nama);
        printf("\n\t\tNomor Telepon          : %s", P->dataParent.nomorTelpon);
        printf("\n\t\tTotal Penjualan        : Rp %d", P->dataParent.totalPenjualan);
        printf("\n\t\tProperti Belum Terjual : %d", jumlahProperti);
        printf("\n\t");

        nomor++;
        P = P->nextParent;
    }
    printf("\n\n\tJumlah Sales : %d\n", countParent(L));
}
```

---

### 1.5 Langkah-Langkah Eksekusi Detail

#### Tahap 1: Guard - Cek List Kosong
```c
if (isEmpty(L)) {
    err("Data Sales Masih Kosong");
    return;
}
```
- Memeriksa apakah list sales kosong dengan mengecek panjang atau jumlah data di dalamnya.
- Jika list sales memang kosong / tidak ada data → maka tampilkan pesan error dengan warna merah (misal: "Data sales tidak ditemukan") → kemudian segera keluar dari fungsi tanpa menjalankan proses selanjutnya.

#### Tahap 2: Tampilkan Header
```c
printf("\n\t\t--- DAFTAR NAMA SALES ---");
```
Menampilkan judul laporan secara otomatis berdasarkan input pengguna pada formulir laporan. Judul ini diposisikan di bagian header laporan dan berfungsi sebagai identitas utama, memudahkan pengguna dalam mengidentifikasi isi laporan yang sedang dihasilkan atau dicetak.

#### Tahap 3: Inisialisasi Pointer
```c
P = L.first;
```
- `P` merupakan variabel pointer yang digunakan untuk menelusuri setiap elemen dalam list `Parent`, yaitu struktur data yang menyimpan data penjualan (`sales`). Pointer ini memungkinkan akses berurutan ke setiap node dalam list, dimulai dari node pertama (head) hingga node terakhir (tail), dengan mengikuti alamat yang ditunjuk. Pada setiap iterasi, nilai `P` diperbarui ke alamat node berikutnya hingga mencapai NULL yang menandai akhir list. Dengan cara ini, operasi seperti pencarian, pembacaan, atau pemrosesan data penjualan dapat dilakukan secara terstruktur dan efisien.

#### Tahap 4: Loop Utama - Menelusuri Semua Sales

| Langkah | Kode | Penjelasan |
|---------|------|------------|
| 4.1 | `while (P != NULL)` | Loop luar untuk setiap sales |
| 4.2 | `jumlahProperti = 0;` | Reset counter setiap sales baru |
| 4.3 | `C = P->firstChild;` | Arahkan `C` ke properti pertama sales `P` |

#### Tahap 5: Loop Bersarang - Hitung Properti

```c
while (C != NULL) {
    jumlahProperti++;
    C = C->nextChild;
}
```

| Langkah | Penjelasan |
|---------|------------|
| 5.1 | `jumlahProperti++` → setiap properti ditemukan = +1 |
| 5.2 | `C = C->nextChild` → pindah ke properti berikutnya |
| 5.3 | Ulangi sampai `C == NULL` (akhir rantai) |

#### Tahap 6: Tampilkan Data Sales

```c
printf("\n\n\t[-] Sales %d", nomor);
printf("\n\t\tNIP                    : %s", P->dataParent.NIP);
printf("\n\t\tNama                   : %s", P->dataParent.nama);
printf("\n\t\tNomor Telepon          : %s", P->dataParent.nomorTelpon);
printf("\n\t\tTotal Penjualan        : Rp %d", P->dataParent.totalPenjualan);
printf("\n\t\tProperti Belum Terjual : %d", jumlahProperti);
```

#### Tahap 7: Pindah ke Sales Berikutnya

```c
nomor++;
P = P->nextParent;
```

#### Tahap 8: Tampilkan Total Sales Akhir

```c
printf("\n\n\tJumlah Sales : %d\n", countParent(L));
```

---

### 1.6 Struktur Data yang Dipakai

```c
/* Dari header.h */
typedef char string[100];
typedef struct tChild *addressChild;
typedef struct tParent *addressParent;

typedef struct {
    string nomorProperti;
    string jenis; // (tanah / rumah)
    string alamat;
    int harga;
} DataChild;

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

/* Riwayat penjualan */
typedef struct {
    string nomorProperti;
    string jenis;
    string alamat;
    int harga;
    string nipSales;
    string namaSales;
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

---

### 1.7 Kompleksitas

| Jenis | Nilai | Penjelasan |
|-------|-------|------------|
| Waktu | **O(n + m)** | n = jumlah sales, m = total properti semua sales |
| Ruang | **O(1)** | Hanya beberapa variabel penghitung |

---

### 1.8 Contoh Penggunaan dengan Data Nyata

**Data:**
| NIP | Nama | Properti |
|-----|------|----------|
| 25001 | Andi | P01 (rumah), P02 (tanah), P03 (rumah) |
| 25002 | Budi | P04 (rumah) |

**Output yang Diharapkan:**
```
--- DAFTAR NAMA SALES ---

[-] Sales 1
	NIP                    : 25001
	Nama                   : Andi
	Nomor Telepon          : 0812345678
	Total Penjualan        : Rp 0
	Properti Belum Terjual : 3

[-] Sales 2
	NIP                    : 25002
	Nama                   : Budi
	Nomor Telepon          : 0898765432
	Total Penjualan        : Rp 0
	Properti Belum Terjual : 1

Jumlah Sales : 2
```

---

## 2. `void laporanBelumTerjual(ListParent L, ListTransaksi T, string nipSales, string jenis)`

### 2.1 Tujuan & Deskripsi
Menampilkan daftar properti yang dimiliki oleh sales tertentu, yang mencakup properti dengan status belum terjual dan termasuk dalam jenis tertentu, baik itu rumah maupun tanah. Daftar ini dilengkapi dengan informasi jumlah unit properti yang tersedia serta total harga dari seluruh properti tersebut, sehingga memberikan gambaran lengkap mengenai inventaris properti yang masih dimiliki oleh sales tersebut.

### 2.2 Signature & Kontrak

```c
void laporanBelumTerjual(ListParent L, ListTransaksi T, string nipSales, string jenis)
```

---

### 2.3 Parameter

| Parameter | Tipe | Kegunaan |
|-----------|------|----------|
| `L` | `ListParent` | List semua sales untuk mencari sales dan propertinya |
| `T` | `ListTransaksi` | Riwayat penjualan untuk membedakan status kosong |
| `nipSales` | `string` | NIP sales yang dilaporkan |
| `jenis` | `string` | Jenis properti ("rumah" / "tanah", case-insensitive) |

---

### 2.4 Kode Sumber Lengkap

```c
void laporanBelumTerjual(ListParent L, ListTransaksi T, string nipSales, string jenis) {
    addressParent P;
    addressChild C;
    int nomor = 1, jumlah = 0, totalHarga = 0;

    P = findParent(L, nipSales);
    if (P == NULL) {
        err("Data Sales Tidak Ditemukan");
        return;
    }

    printf("\n\t--- PROPERTI (%s) MILIK %s YANG BELUM TERJUAL ---", jenis, P->dataParent.nama);

    C = P->firstChild;
    while (C != NULL) {
        if (strcmpi(C->dataChild.jenis, jenis) == 0) {
            printf("\n\t[%d] Id        : %s", nomor, C->dataChild.nomorProperti);
            printf("\n\t    Alamat    : %s", C->dataChild.alamat);
            printf("\n\t    Harga     : Rp %d", C->dataChild.harga);
            jumlah++;
            totalHarga += C->dataChild.harga;
            nomor++;
        }
        C = C->nextChild;
    }

    printf("\n\n\tJumlah Properti %s Belum Terjual : %d", jenis, jumlah);
    printf("\n\tTotal Harga                      : Rp %d\n", totalHarga);

    if (jumlah == 0) {
        if (!haveChild(P)) {
            if (adaTransaksiSales(T, nipSales))
                printf("\n\n\t[!] Semua properti sales ini sudah terjual");
            else
                printf("\n\n\t[!] Sales ini belum memiliki properti");
        } else {
            printf("\n\n\t[!] Tidak ada properti %s yang belum terjual", jenis);
        }
    }
}
```

---

### 2.5 Langkah-Langkah Eksekusi Detail

#### Tahap 1: Cari Sales Berdasarkan NIP

```c
P = findParent(L, nipSales);
if (P == NULL) {
    err("Data Sales Tidak Ditemukan");
    return;
}
```

**findParent()** adalah fungsi rekursif yang menelusuri list `nextParent` sampai menemukan NIP yang cocok.

#### Tahap 2: Tampilkan Header Laporan

```c
printf("\n\t--- PROPERTI (%s) MILIK %s YANG BELUM TERJUAL ---", jenis, P->dataParent.nama);
```

#### Tahap 3: Inisialisasi Variabel

```c
int nomor = 1, jumlah = 0, totalHarga = 0;
addressChild C = P->firstChild;
```

#### Tahap 4: Traversal Semua Properti

```c
while (C != NULL) {
    if (strcmpi(C->dataChild.jenis, jenis) == 0) {
        // Tampilkan properti
        jumlah++;
        totalHarga += C->dataChild.harga;
        nomor++;
    }
    C = C->nextChild;
}
```

| Langkah | Penjelasan |
|---------|------------|
| 4.1 | `strcmpi(A, B)` → perbandingan case-insensitive ("Rumah" == "rumah") |
| 4.2 | Hanya properti dengan jenis yang **sama persis** yang ditampilkan |
| 4.3 | Setiap properti yang lolos filter → cetak ID, Alamat, Harga |

#### Tahap 5: Tampilkan Ringkasan

```c
printf("\n\n\tJumlah Properti %s Belum Terjual : %d", jenis, jumlah);
printf("\n\tTotal Harga                      : Rp %d\n", totalHarga);
```

#### Tahap 6: Penanganan Kasus Kosong

```c
if (jumlah == 0) {
    if (!haveChild(P)) {
        if (adaTransaksiSales(T, nipSales))
            printf("\n\n\t[!] Semua properti sales ini sudah terjual");
        else
            printf("\n\n\t[!] Sales ini belum memiliki properti");
    } else {
        printf("\n\n\t[!] Tidak ada properti %s yang belum terjual", jenis);
    }
}
```

**Logika penbedaan pesan:**
| Kondisi | Pesan |
|---------|-------|
| Sales tidak punya properti & belum pernah terjual | "Sales ini belum memiliki properti" |
| Sales tidak punya properti & pernah ada transaksi | "Semua properti sales ini sudah terjual" |
| Sales punya properti tapi tidak berjenis yang diminta | "Tidak ada properti X yang belum terjual" |

---

### 2.6 Konsep Kunci: "Belum Terjual"

Properti yang **belum terjual** adalah yang masih ada di rantai `P->firstChild`. Saat properti **terjual**, fungsi `jualProperti()` memanggil `deleteAtChild()` sehingga nodenya **dihapus** dari list.

---

### 2.7 Kompleksitas

| Jenis | Nilai | Penjelasan |
|-------|-------|------------|
| Waktu | **O(n)** | n = jumlah properti sales tersebut |
| Ruang | **O(1)** | Hanya beberapa variabel penghitung |

---

## 3. `void laporanJumlahJenis(ListParent L)`

### 3.1 Tujuan & Deskripsi

Menghitung dan menampilkan **berapa banyak properti jenis tanah dan rumah** yang dimiliki **setiap sales**, serta total keseluruhan.

### 3.2 Signature & Kontrak

```c
void laporanJumlahJenis(ListParent L)
```

---

### 3.3 Parameter

| Parameter | Tipe | Kegunaan |
|-----------|------|----------|
| `L` | `ListParent` | List semua sales |

---

### 3.4 Kode Sumber Lengkap

```c
void laporanJumlahJenis(ListParent L) {
    addressParent P;
    addressChild C;
    int nomor = 1;
    int tanah = 0, rumah = 0;
    int totalTanah = 0, totalRumah = 0;

    if (isEmpty(L)) {
        err("Data Sales Masih Kosong");
        return;
    }

    printf("\n\t--- JUMLAH PROPERTI PER JENIS ---");
    P = L.first;
    while (P != NULL) {
        tanah = 0;
        rumah = 0;
        C = P->firstChild;
        while (C != NULL) {
            if (strcmpi(C->dataChild.jenis, "tanah") == 0)
                tanah++;
            else if (strcmpi(C->dataChild.jenis, "rumah") == 0)
                rumah++;
            C = C->nextChild;
        }

        printf("\n\n\t---[%d]---", nomor);
        printf("\n\tNama  : %s", P->dataParent.nama);
        printf("\n\tTanah : %d", tanah);
        printf("\n\tRumah : %d", rumah);
        printf("\n\tTotal : %d", tanah + rumah);

        totalTanah += tanah;
        totalRumah += rumah;
        P = P->nextParent;
        nomor++;
    }

    printf("\n\n\t=== TOTAL PROPERTI SEMUA SALES ===");
    printf("\n\t[-] Tanah : %d", totalTanah);
    printf("\n\t[-] Rumah : %d", totalRumah);
    printf("\n\t[-] Total : %d\n", totalTanah + totalRumah);
}
```

---

### 3.5 Langkah-Langkah Eksekusi Detail

#### Tahap 1: Guard - Cek List Kosong
```c
if (isEmpty(L)) {
    err("Data Sales Masih Kosong");
    return;
}
```

#### Tahap 2: Tampilkan Header
```c
printf("\n\t--- JUMLAH PROPERTI PER JENIS ---");
```

#### Tahap 3: Inisialisasi Variabel
```c
int tanah = 0, rumah = 0;
int totalTanah = 0, totalRumah = 0;
P = L.first;
```

#### Tahap 4: Loop Utama - Setiap Sales

```c
while (P != NULL) {
    tanah = 0; rumah = 0;  // RESET setiap sales
    C = P->firstChild;
    // ... hitung tanah & rumah
    P = P->nextParent;
    nomor++;
}
```

**Penting**: `tanah = 0; rumah = 0;` harus di-reset di **awal** setiap iterasi!

#### Tahap 5: Loop Bersarang - Hitung Jenis

```c
while (C != NULL) {
    if (strcmpi(C->dataChild.jenis, "tanah") == 0)
        tanah++;
    else if (strcmpi(C->dataChild.jenis, "rumah") == 0)
        rumah++;
    C = C->nextChild;
}
```

#### Tahap 6: Tampilkan Statistik Per Sales

```c
printf("\n\n\t---[%d]---", nomor);
printf("\n\tNama  : %s", P->dataParent.nama);
printf("\n\tTanah : %d", tanah);
printf("\n\tRumah : %d", rumah);
printf("\n\tTotal : %d", tanah + rumah);
```

#### Tahap 7: Akumulasi Total Keseluruhan

```c
totalTanah += tanah;
totalRumah += rumah;
```

#### Tahap 8: Tampilkan Total Akhir

```c
printf("\n\n\t=== TOTAL PROPERTI SEMUA SALES ===");
printf("\n\t[-] Tanah : %d", totalTanah);
printf("\n\t[-] Rumah : %d", totalRumah);
printf("\n\t[-] Total : %d\n", totalTanah + totalRumah);
```

---

### 3.6 Kompleksitas

| Jenis | Nilai | Penjelasan |
|-------|-------|------------|
| Waktu | **O(n + m)** | n = jumlah sales, m = total properti |
| Ruang | **O(1)** | Hanya beberapa counter integer |

---

## 4. `void laporanTotalPenjualan(ListTransaksi T)`

### 4.1 Tujuan & Deskripsi

Menampilkan **riwayat semua transaksi penjualan** yang pernah terjadi, termasuk ID properti, jenis, alamat, harga, serta data sales (nama + NIP).

### 4.2 Signature & Kontrak

```c
void laporanTotalPenjualan(ListTransaksi T)
```

- **Input**: `ListTransaksi T` - List riwayat semua transaksi
- **Output**: Langsung mencetak ke layar konsol
- **Return**: `void`

---

### 4.3 Parameter

| Parameter | Tipe | Kegunaan |
|-----------|------|----------|
| `T` | `ListTransaksi` | List riwayat transaksi penjualan |

---

### 4.4 Struktur Data Transaksi (dari header.h)

```c
/* DataTransaksi - lengkap dengan semua field */
typedef struct {
    string nomorProperti;     // ID properti yang terjual
    string jenis;             // "rumah" atau "tanah"
    string alamat;            // lokasi properti
    int harga;                // harga jual
    string nipSales;          // NIP sales penjual
    string namaSales;         // nama sales penjual
} DataTransaksi;

/* NodeTransaksi - pointer dan node */
typedef struct tTransaksi *addressTransaksi;

typedef struct tTransaksi {
    DataTransaksi dataTransaksi;
    addressTransaksi nextTransaksi;
} NodeTransaksi;

/* ListTransaksi - header list */
typedef struct {
    addressTransaksi first;
} ListTransaksi;
```

---

### 4.5 Kode Sumber Lengkap

```c
void laporanTotalPenjualan(ListTransaksi T) {
    addressTransaksi Tr;
    int jumlah = 0;
    int totalHarga = 0;
    int nomor = 1;

    if (T.first == NULL) {
        err("Belum Ada Properti yang Terjual");
        return;
    }

    printf("\n\t--- PROPERTI YANG SUDAH TERJUAL ---");

    Tr = T.first;                       // mulai dari node pertama
    while (Tr != NULL) {
        printf("\n\n\t[%d] ID      : %s ", nomor, Tr->dataTransaksi.nomorProperti);
        printf("\n\t    Jenis   : %s ", Tr->dataTransaksi.jenis);
        printf("\n\t    Alamat  : %s ", Tr->dataTransaksi.alamat);
        printf("\n\t    Harga   : Rp %d ", Tr->dataTransaksi.harga);
        printf("\n\t    Sales   : %s (%s)", Tr->dataTransaksi.namaSales, Tr->dataTransaksi.nipSales);
        jumlah++;
        totalHarga += Tr->dataTransaksi.harga;
        Tr = Tr->nextTransaksi;
        nomor++;
    }

    printf("\n\n\tJumlah Properti Terjual  : %d", jumlah);
    printf("\tTotal Harga Penjualan    : Rp %d\n", totalHarga);
}
```

---

### 4.6 Langkah-Langkah Eksekusi Detail

#### Tahap 1: Inisialisasi Variabel

```c
addressTransaksi Tr;
int jumlah = 0, totalHarga = 0, nomor = 1;
```

#### Tahap 2: Guard - Cek List Kosong

```c
if (T.first == NULL) {
    err("Belum Ada Properti yang Terjual");
    return;
}
```

#### Tahap 3: Tampilkan Header

```c
printf("\n\t--- PROPERTI YANG SUDAH TERJUAL ---");
```

#### Tahap 4: Traversal Semua Transaksi

```c
Tr = T.first;
while (Tr != NULL) {
    // Tampilkan data transaksi
    // Update akumulasi
    Tr = Tr->nextTransaksi;
    nomor++;
}
```

**Setiap iterasi menampilkan:**

| Data | Kode Output |
|------|-------------|
| Nomor Urut | `printf("\n\n\t[%d] ID : %s ", nomor, ...)` |
| ID Properti | `...` |
| Jenis | `printf("\n\t    Jenis   : %s ", ...)` |
| Alamat | `printf("\n\t    Alamat  : %s ", ...)` |
| Harga | `printf("\n\t    Harga   : Rp %d ", ...)` |
| Sales | `printf("\n\t    Sales   : %s (%s)", nama, NIP)` |

#### Tahap 5: Akumulasi Data

```c
jumlah++;
totalHarga += Tr->dataTransaksi.harga;
```

#### Tahap 6: Tampilkan Ringkasan Akhir

```c
printf("\n\n\tJumlah Properti Terjual  : %d", jumlah);
printf("\tTotal Harga Penjualan    : Rp %d\n", totalHarga);
```

---

### 4.7 Kompleksitas

| Jenis | Nilai | Penjelasan |
|-------|-------|------------|
| Waktu | **O(n)** | n = jumlah transaksi di list |
| Ruang | **O(1)** | Hanya beberapa variabel penghitung |

---

### 4.8 Contoh Penggunaan

**Data Transaksi:**
| nomorProperti | jenis | alamat | harga | namaSales | nipSales |
|---------------|-------|--------|-------|-----------|----------|
| P01 | rumah | Jl. A | 500000000 | Andi | 25001 |
| P02 | tanah | Jl. B | 300000000 | Budi | 25002 |
| P03 | rumah | Jl. C | 750000000 | Andi | 25001 |

**Output:**
```
--- PROPERTI YANG SUDAH TERJUAL ---

 [1] ID      : P01 
     Jenis   : rumah 
     Alamat  : Jl. A 
     Harga   : Rp 500000000 
     Sales   : Andi (25001)

 [2] ID      : P02 
     Jenis   : tanah 
     Alamat  : Jl. B 
     Harga   : Rp 300000000 
     Sales   : Budi (25002)

 [3] ID      : P03 
     Jenis   : rumah 
     Alamat  : Jl. C 
     Harga   : Rp 750000000 
     Sales   : Andi (25001)

Jumlah Properti Terjual  : 3
Total Harga Penjualan    : Rp 1500000000
```

---

## Penutup

Keempat fungsi laporan ini **bersifat read-only** dan **tidak mengubah data**. Mereka bekerja dengan struktur data **multi-linked list parent→child** serta **list transaksi terpisah** untuk melacak riwayat penjualan.

Kompleksitas semua fungsi berada dalam **O(n)** untuk data yang diketahui, dengan ruang tambahan hanya **O(1)** karena menggunakan variabel penghitung lokal.

---

## 5. `bool insertTransaksi(ListTransaksi *T, DataTransaksi dataBaru)`

### 5.1 Tujuan & Deskripsi

Menambahkan **data transaksi penjualan**, yang mencakup detail seperti properti yang terjual, harga akhir, informasi pembeli, dan tanggal transaksi, ke dalam list riwayat transaksi. Proses ini dijalankan setiap kali properti berhasil terjual untuk memastikan semua pencatatan penjualan terdokumentasi dengan baik, memudahkan pelacakan kinerja penjualan, serta mendukung kebutuhan audit dan analisis bisnis di masa depan.

### 5.2 Signature & Kontrak

```c
bool insertTransaksi(ListTransaksi *T, DataTransaksi dataBaru)
```

- **Input**: Pointer ke `ListTransaksi` (yang merepresentasikan head atau node awal dari linked list transaksi) serta satu buah struktur `DataTransaksi` baru yang berisi informasi transaksi seperti ID, jumlah, tanggal, atau tipe transaksi  
- **Output**: Mengembalikan `true` apabila proses penambahan transaksi ke dalam list berhasil dilakukan, dan `false` apabila terjadi kegagalan alokasi memori (misalnya memori heap tidak mencukupi untuk membuat node baru)  
- **Return**: Nilai boolean (`true` atau `false`) sebagai indikator keberhasilan atau kegagalan operasi

---
### 5.3 Parameter
| Parameter | Tipe | Kegunaan |
|-----------|------|----------|
| `T` | `ListTransaksi *` | Pointer ke list transaksi (untuk modifikasi) |
| `dataBaru` | `DataTransaksi` | Data transaksi yang akan ditambahkan 
---


### 5.4 Kode Sumber Lengkap

```c
bool insertTransaksi(ListTransaksi *T, DataTransaksi dataBaru) {
    addressTransaksi baru, temp;

    baru = (addressTransaksi)malloc(sizeof(NodeTransaksi));
    if (baru == NULL) {
        err("Alokasi Memori Gagal");
        return false;
    }

    baru->dataTransaksi = dataBaru;
    baru->nextTransaksi = NULL;

    if (T->first == NULL) {
        T->first = baru;
    } else {
        temp = T->first;
        while (temp->nextTransaksi != NULL) {
            temp = temp->nextTransaksi;
        }
        temp->nextTransaksi = baru;
    }
    return true;
}
```

---

### 5.5 Langkah-Langkah Eksekusi Detail

#### Tahap 1: Alokasi Memori untuk Node Baru

```c
addressTransaksi baru, temp;

baru = (addressTransaksi)malloc(sizeof(NodeTransaksi));
if (baru == NULL) {
    err("Alokasi Memori Gagal");
    return false;
}
```

| Langkah | Penjelasan |
|---------|------------|
| 1.1 | `malloc(sizeof(NodeTransaksi))` → alokasikan memori seukuran node transaksi |
| 1.2 | Cast hasil `malloc` ke `addressTransaksi` |
| 1.3 | Jika `baru == NULL` → alokasi gagal (memori habis) → tampilkan error → **RETURN FALSE** |

#### Tahap 2: Inisialisasi Data Node Baru

```c
baru->dataTransaksi = dataBaru;
baru->nextTransaksi = NULL;
```

- Menyalin data transaksi yang diberikan ke dalam node, yaitu dengan mengisi field-field node seperti ID transaksi, tanggal, jumlah nominal, dan informasi relevan lainnya sesuai struktur data yang telah ditetapkan
- Pointer `nextTransaksi` diinisialisasi dengan nilai `NULL`, menandakan bahwa node ini tidak menunjuk ke node lain dan akan menjadi node terakhir dalam linked list, sehingga posisinya berada di akhir antrian transaksi

#### Tahap 3: Sisipkan Node ke List

```c
if (T->first == NULL) {
    T->first = baru;
} else {
    temp = T->first;
    while (temp->nextTransaksi != NULL) {
        temp = temp->nextTransaksi;
    }
    temp->nextTransaksi = baru;
}
```

| Kondisi | Langkah |
|---------|---------|
| **List Kosong** (`T->first == NULL`) | Node baru menjadi elemen pertama → langsung `T->first = baru` |
| **List Tidak Kosong** | Traversal ke akhir list → hubungkan node terakhir ke node baru |

#### Tahap 4: Return Keberhasilan

```c
return true;
```

---

### 5.6 Struktur Data yang Dipakai

```c
/* DataTransaksi - lengkap dengan semua field */
typedef struct {
    string nomorProperti;     // ID properti yang terjual
    string jenis;             // "rumah" atau "tanah"
    string alamat;            // lokasi properti
    int harga;                // harga jual
    string nipSales;          // NIP sales penjual
    string namaSales;         // nama sales penjual
} DataTransaksi;

/* NodeTransaksi - pointer dan node */
typedef struct tTransaksi *addressTransaksi;

typedef struct tTransaksi {
    DataTransaksi dataTransaksi;
    addressTransaksi nextTransaksi;
} NodeTransaksi;

/* ListTransaksi - header list */
typedef struct {
    addressTransaksi first;
} ListTransaksi;
```

---

### 5.7 Kompleksitas

| Jenis | Nilai | Penjelasan |
|-------|-------|------------|
| Waktu | **O(n)** | n = jumlah node di list (traversal ke akhir) |
| Ruang | **O(1)** | Hanya 2 pointer tambahan |

---

### 5.8 Contoh Penggunaan

```c
// Saat properti terjual
DataTransaksi transaksiBaru;
strcpy(transaksiBaru.nomorProperti, "P01");
strcpy(transaksiBaru.jenis, "rumah");
strcpy(transaksiBaru.alamat, "Jl. Merdeka 1");
transaksiBaru.harga = 500000000;
strcpy(transaksiBaru.nipSales, "25001");
strcpy(transaksiBaru.namaSales, "Andi");

if (insertTransaksi(&T, transaksiBaru)) {
    printf("Transaksi berhasil disimpan!\n");
} else {
    printf("Gagal menyimpan transaksi.\n");
}
```

---

## 6. `bool adaTransaksiSales(ListTransaksi T, string nipSales)`

### 6.1 Tujuan & Deskripsi

Memeriksa apakah seorang sales memiliki riwayat transaksi penjualan atau tidak. Pemeriksaan ini penting untuk membedakan status sales dalam laporan, seperti sales yang sudah aktif bertransaksi dengan yang belum memiliki catatan penjualan. Dengan mengetahui status ini, laporan dapat menyajikan data yang lebih akurat mengenai aktivitas dan performa masing-masing sales, sehingga memudahkan analisis serta evaluasi dalam pengambilan keputusan.

### 6.2 Signature & Kontrak

```c
bool adaTransaksiSales(ListTransaksi T, string nipSales)
```

Fungsi ini digunakan untuk memverifikasi apakah seorang sales dengan NIP tertentu memiliki transaksi dalam daftar yang disediakan, biasanya untuk keperluan validasi atau pelaporan. 
- **Input**: Daftar transaksi yang berisi seluruh data penjualan, termasuk informasi seperti tanggal transaksi, nama produk, jumlah pembelian, dan harga, serta NIP sales yang akan diperiksa keberadaannya dalam daftar transaksi tersebut untuk menentukan apakah terdapat catatan penjualan yang terkait dengan NIP yang dimaksud.
- **Output**: Menghasilkan nilai `true` jika NIP sales tersebut ditemukan memiliki setidaknya satu transaksi yang tercatat dalam daftar, yang berarti terdapat satu atau lebih entri penjualan yang terkait dengan NIP tersebut. Sebaliknya, menghasilkan nilai `false` jika tidak ditemukan adanya transaksi sama sekali yang terkait dengan NIP sales, menandakan bahwa NIP tersebut tidak memiliki catatan penjualan dalam daftar yang diberikan.
- **Return**: Mengembalikan nilai boolean yang secara jelas dan tegas mengindikasikan hasil pengecekan, yaitu `true` apabila NIP sales teridentifikasi memiliki transaksi, atau `false` apabila tidak terdapat transaksi, sehingga memudahkan proses pengambilan keputusan atau validasi data penjualan.

---

### 6.3 Parameter

| Parameter | Tipe | Kegunaan |
|-----------|------|----------|
| `T` | `ListTransaksi` | List transaksi untuk pencarian |
| `nipSales` | `string` | NIP sales yang akan dicek |

---

### 6.4 Kode Sumber Lengkap

```c
bool adaTransaksiSales(ListTransaksi T, string nipSales) {
    addressTransaksi Tr;

    Tr = T.first;
    while (Tr != NULL) {
        if (strcmp(Tr->dataTransaksi.nipSales, nipSales) == 0)
            return true;
        Tr = Tr->nextTransaksi;
    }
    return false;
}
```

---

### 6.5 Langkah-Langkah Eksekusi Detail

#### Tahap 1: Inisialisasi Pointer

```c
addressTransaksi Tr;
Tr = T.first;
```

- `Tr` adalah pointer untuk menelusuri list transaksi

#### Tahap 2: Traversal Setiap Transaksi

```c
while (Tr != NULL) {
    if (strcmp(Tr->dataTransaksi.nipSales, nipSales) == 0)
        return true;
    Tr = Tr->nextTransaksi;
}
```

| Langkah | Penjelasan |
|---------|------------|
| 2.1 | Loop selama `Tr` tidak `NULL` |
| 2.2 | Bandingkan NIP transaksi dengan `nipSales` menggunakan `strcmp()` (case-sensitive) |
| 2.3 | Jika cocok → **RETURN TRUE** langsung (optimasi) |
| 2.4 | Jika tidak cocok → `Tr = Tr->nextTransaksi` untuk transaksi berikutnya |

#### Tahap 3: Tidak Ditemukan

```c
return false;
```

Jika loop selesai tanpa menemukan kecocokan → kembalikan `false`

---

### 6.6 Struktur Data yang Dipakai

Same dengan `insertTransaksi` (list transaksi).

---

### 6.7 Kompleksitas

| Jenis | Nilai | Penjelasan |
|-------|-------|------------|
| Waktu | **O(n)** | n = jumlah transaksi di list (pencarian linear) |
| Ruang | **O(1)** | Hanya 1 pointer lokal |

---

### 6.8 Penggunaan dalam `laporanBelumTerjual`

Fungsi ini digunakan untuk **membedakan ketiga kondisi** saat tidak ada properti yang ditampilkan:

```c
if (jumlah == 0) {
    if (!haveChild(P)) {
        if (adaTransaksiSales(T, nipSales))
            printf("Semua properti sales ini sudah terjual");
        else
            printf("Sales ini belum memiliki properti");
    } else {
        printf("Tidak ada properti %s yang belum terjual", jenis);
    }
}
```

| Kondisi | `adaTransaksiSales` | Hasil |
|---------|---------------------|-------|
| Sales tidak punya properti & belum pernah jual | `false` | "Sales ini belum memiliki properti" |
| Sales tidak punya properti & sudah pernah jual | `true` | "Semua properti sales ini sudah terjual" |

---

### 6.9 Contoh Penggunaan

```c
// Cek apakah sales 25001 pernah jual properti
if (adaTransaksiSales(T, "25001")) {
    printf("Sales 25001 sudah melakukan transaksi sebelumnya\n");
} else {
    printf("Sales 25001 belum pernah menjual\n");
}
```

---

## Penutup

Keempat fungsi laporan ini **bersifat read-only** dan **tidak mengubah data**. Mereka bekerja dengan struktur data **multi-linked list parent→child** serta **list transaksi terpisah** untuk melacak riwayat penjualan.

Kompleksitas semua fungsi berada dalam **O(n)** untuk data yang diketahui, dengan ruang tambahan hanya **O(1)** karena menggunakan variabel penghitung lokal.