# Penjelasan Fungsi Program RealEstate

Dokumen ini merangkum jawaban atas pertanyaan seputar project **Sistem Pengelolaan Inventaris dan Penjualan Properti** (bahasa C, struktur data multi-linked list parent–child).

---

## Daftar Isi

1. [Fungsi Menu Utama 4: Laporan Owner](#1-fungsi-menu-utama-4-laporan-owner)
2. [Fungsi-fungsi Menu Lainnya](#2-fungsi-fungsi-menu-lainnya)
3. [Penjelasan `insertTransaksi` dan `adaTransaksiSales`](#3-penjelasan-inserttransaksi-dan-adatransaksisales)
4. [Apakah 2 Fungsi Tersebut Bisa Dihapus?](#4-apakah-2-fungsi-tersebut-bisa-dihapus)
5. [Kenapa `laporanNamaSales` Punya 2 `while` Loop?](#5-kenapa-laporannamasales-punya-2-while-loop)
6. [Penjelasan Detail `laporanBelumTerjual`](#6-penjelasan-detail-laporanbelumterjual)
7. [Bedah Lengkap Isi Fungsi `laporanBelumTerjual`](#7-bedah-lengkap-isi-fungsi-laporanbelumterjual)

---

## 1. Fungsi Menu Utama 4: Laporan Owner

Menu utama 4 adalah submenu **Laporan Owner** yang menampilkan berbagai laporan terkait penjualan properti dan statistik sales.

### Item menu laporan

```c
char *itemLaporan[] = {"Daftar Nama Sales", "Properti Belum Terjual per Jenis",
                       "Jumlah Properti Tersedia per Jenis", "Properti Terjual", "Kembali"};
```

### Case 1: Laporan Nama Sales

```c
case 1: {
    system("cls");
    laporanNamaSales(L);
    break;
}
```

**Fungsi yang dipanggil:** `laporanNamaSales(L)` — menampilkan daftar seluruh sales beserta data dan jumlah properti yang belum terjual.

### Case 2: Laporan Properti Belum Terjual per Jenis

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

    // Input NIP Sales (validasi + opsi batal)
    // Input Jenis Properti (rumah/tanah, validasi + opsi batal)

    laporanBelumTerjual(L, T, nip, dataProperti.jenis);
    break;
}
```

**Deskripsi:** Menampilkan properti yang belum terjual berdasarkan NIP sales dan jenis properti (rumah/tanah).

**Fungsi yang dipanggil:**
- `isEmpty(L)` — cek list sales kosong
- `printSalesDanProperti(L)` — tampilkan semua sales dan propertinya
- `findParent(L, nip)` — cari sales berdasarkan NIP
- `laporanBelumTerjual(L, T, nip, jenis)` — hasilkan laporan properti belum terjual

### Case 3: Laporan Jumlah Properti Tersedia per Jenis

```c
case 3: {
    system("cls");
    laporanJumlahJenis(L);
    break;
}
```

**Fungsi yang dipanggil:** `laporanJumlahJenis(L)` — menghitung dan menampilkan jumlah properti per jenis (tanah/rumah) untuk semua sales.

### Case 4: Laporan Properti Terjual

```c
case 4: {
    system("cls");
    laporanTotalPenjualan(T);
    break;
}
```

**Fungsi yang dipanggil:** `laporanTotalPenjualan(T)` — menampilkan seluruh riwayat transaksi penjualan dari list transaksi.

### Case 0: Kembali

Kembali ke menu utama.

### Ringkasan Menu Laporan

| Item Menu | Fungsi Utama | Data yang Dihitung |
|-----------|--------------|--------------------|
| Daftar Nama Sales | `laporanNamaSales()` | Semua sales + jumlah properti |
| Properti Belum Terjual per Jenis | `laporanBelumTerjual()` | Properti aktif per sales & jenis |
| Jumlah Properti Tersedia per Jenis | `laporanJumlahJenis()` | Statistik rumah/tanah belum terjual |
| Properti Terjual | `laporanTotalPenjualan()` | Semua transaksi penjualan |
| Kembali | — | Kembali ke menu utama |

---

## 2. Fungsi-fungsi Menu Lainnya

### Menu Utama 1: Sales (Parent)

```c
char *itemSales[] = {"Tambah Sales", "Ubah Sales", "Hapus Sales", "Lihat Semua Sales", "Kembali"};
```

| Aksi | Fungsi yang Dipanggil |
|------|-----------------------|
| Tambah Sales | `findParent()` (cek duplikat NIP), `insertLastParent()` |
| Ubah Sales | `printAllParent()`, `updateParent()` |
| Hapus Sales | `haveChild()`, `pindahProperti()`, `deleteAtParent()` |
| Lihat Semua Sales | `printAllParent()`, `countParent()` |

### Menu Utama 2: Properti (Child)

```c
char *itemProperti[] = {"Tambah Properti", "Ubah Properti", "Hapus Properti", "Kembali"};
```

| Aksi | Fungsi yang Dipanggil |
|------|-----------------------|
| Tambah Properti | `findParent()`, `findChild()`, `cekPropertiTerdaftar()`, `inputHarga()`, `insertLastChild()` |
| Ubah Properti | `printSalesDanProperti()`, `findChild()`, `updateChild()` |
| Hapus Properti | `printSalesDanProperti()`, `findChild()`, `deleteAtChild()` |

### Menu Utama 3: Jual Properti

| Aksi | Fungsi yang Dipanggil |
|------|-----------------------|
| Jual Properti | `printSalesDanProperti()`, `findParent()`, `haveChild()`, `findChild()`, `jualProperti()` |

### Ringkasan Seluruh Fungsi Utama

| Menu | Aksi | Fungsi Utama |
|------|------|--------------|
| Menu 1 (Sales) | Tambah | `insertLastParent()` |
| | Ubah | `updateParent()` |
| | Hapus | `deleteAtParent()`, `pindahProperti()` |
| | Lihat | `printAllParent()`, `countParent()` |
| Menu 2 (Properti) | Tambah | `insertLastChild()` |
| | Ubah | `updateChild()` |
| | Hapus | `deleteAtChild()` |
| | Internal | `findParent()`, `findChild()`, `haveChild()` |
| Menu 3 (Jual) | Jual | `jualProperti()` |
| Menu 4 (Laporan) | Laporan | `laporanNamaSales()`, `laporanBelumTerjual()`, `laporanJumlahJenis()`, `laporanTotalPenjualan()` |

---

## 3. Penjelasan `insertTransaksi` dan `adaTransaksiSales`

### 3.1 `bool insertTransaksi(ListTransaksi *T, DataTransaksi dataBaru)`

**Deskripsi:** Menambahkan data transaksi penjualan ke dalam list riwayat transaksi.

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

**Penjelasan:**
- Menerima pointer ke `ListTransaksi` (`T`) dan `DataTransaksi` (`dataBaru`).
- Alokasi memori node transaksi baru.
- Jika list kosong, node jadi elemen pertama; jika tidak, traversal ke akhir lalu tambah.
- Return `true` bila berhasil, `false` bila alokasi memori gagal.

**Struktur `DataTransaksi`:**

```c
typedef struct {
    string nomorProperti;
    string jenis;
    string alamat;
    int harga;
    string nipSales;
    string namaSales;
} DataTransaksi;
```

### 3.2 `bool adaTransaksiSales(ListTransaksi T, string nipSales)`

**Deskripsi:** Memeriksa apakah suatu sales punya riwayat transaksi penjualan.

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

**Penjelasan:**
- Menerima list transaksi (`T`) dan string NIP sales (`nipSales`).
- Traversal seluruh node list transaksi.
- Membandingkan `nipSales` dengan `Tr->dataTransaksi.nipSales` memakai `strcmp()`.
- Return `true` bila match ditemukan, `false` bila tidak ada.

**Kegunaan:** Dipakai di `laporanBelumTerjual` untuk membedakan status: sales yang seluruh propertinya sudah terjual vs sales yang belum pernah punya properti.

### Ringkasan Perbedaan

| Aspek | `insertTransaksi` | `adaTransaksiSales` |
|-------|-------------------|---------------------|
| Tujuan | Menambah data transaksi | Mengecek keberadaan transaksi |
| Parameter | Pointer list (`*T`), data baru | List (`T`), string NIP |
| Return | `true`/`false` (berhasil/gagal memori) | `true`/`false` (ada/tidak ada) |
| Operasi | Insert di akhir list | Search / traversal |
| Kegunaan | Saat properti terjual | Cek status laporan / validasi |

Keduanya saling melengkapi: `insertTransaksi` mencatat riwayat penjualan, `adaTransaksiSales` memeriksa riwayat tersebut.

---

## 4. Apakah 2 Fungsi Tersebut Bisa Dihapus?

**Ya, secara teknis bisa dihapus**, tetapi dengan catatan penting.

### Fungsi yang dimaksud
- `insertTransaksi` (source.c lines 108-130)
- `adaTransaksiSales` (source.c lines 132-142)

### Di mana dipakai?

- `adaTransaksiSales` dipanggil di `laporanBelumTerjual()` (lines 748-751) untuk membedakan pesan:
  - *"Semua properti sales ini sudah terjual"* — jika ada transaksi
  - *"Sales ini belum memiliki properti"* — jika tidak ada transaksi sama sekali
- `insertTransaksi` dipanggil di `jualProperti()` (line 596) untuk menyimpan transaksi penjualan.

### Konsekuensi jika dihapus

- `jualProperti` tidak lagi menyimpan transaksi ke list riwayat.
- `laporanBelumTerjual` tidak bisa membedakan sales yang pernah jual vs belum pernah jual.
- `laporanTotalPenjualan` tidak punya data transaksi → tidak bisa menampilkan laporan.

### Alternatif

Logikanya bisa di-inline langsung ke `jualProperti`, tetapi **disarankan tetap dipertahankan** karena:
1. Modularitas (single responsibility).
2. Memudahkan debugging dan testing.
3. Memisahkan logika insert vs search.

**Kesimpulan:**
- **Bisa dihapus**, tetapi mengurangi fitur penting (riwayat transaksi, perbedaan status sales, laporan penjualan).
- **Saran:** biarkan tetap ada kecuali fitur riwayat transaksi memang tidak dibutuhkan.

---

## 5. Kenapa `laporanNamaSales` Punya 2 `while` Loop?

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

Dua `while` tersebut **bukan duplikasi**, melainkan **dua level loop** yang wajib ada karena struktur datanya adalah **multi-linked list (parent–child)**.

### Loop 1 (luar) — menelusuri daftar Sales

```c
while (P != NULL) {
    ...
    P = P->nextParent;
}
```

Berjalan mengelilingi **semua sales** (`nextParent`). Satu sales = satu baris laporan.

### Loop 2 (dalam) — menghitung properti milik sales yang sedang diproses

```c
while (C != NULL) {
    jumlahProperti++;
    C = C->nextChild;
}
```

Berjalan mengelilingi **anak (properti)** dari sales yang ditunjuk `P` (`P->firstChild` → `nextChild`). Tujuannya menghitung **"Properti Belum Terjual"** untuk sales tersebut.

### Analogi

Seperti daftar kelas, lalu untuk **setiap kelas** ingin diketahui **berapa muridnya**:

```
for setiap SALES (loop 1):
    hitung PROPERTI milik sales itu (loop 2)
    tampilkan: nama sales + jumlah properti
```

### Kenapa tidak digabung satu loop?

Karena `nextParent` dan `nextChild` adalah **dua rantai berbeda**:

| Loop | Menelusuri | Pointer |
|------|-----------|---------|
| Luar | Semua sales | `nextParent` |
| Dalam | Properti milik 1 sales | `nextChild` |

Satu loop hanya bisa menelusuri satu dimensi. Untuk "masuk" ke anak setiap parent dengan benar, dibutuhkan loop bersarang.

### Catatan

Variabel `jumlahProperti` **harus di-reset ke 0** di awal setiap iterasi outer loop (sudah benar di baris 693). Bila lupa reset, hitungan akan menumpuk dari sales sebelumnya.

**Kesimpulan:** Dua `while` adalah representasi langsung struktur **parent–child bertingkat** — loop luar untuk sales, loop dalam untuk menghitung properti tiap sales. Pola sama dipakai di `laporanJumlahJenis`.

---

## 6. Penjelasan Detail `laporanBelumTerjual`

```c
void laporanBelumTerjual(ListParent L, ListTransaksi T, string nipSales, string jenis)
```

**Tujuan:** Menampilkan daftar properti **milik satu sales tertentu** yang **belum terjual** dan **berjenis tertentu** (rumah/tanah), beserta jumlah dan total harganya.

### Parameter

| Parameter | Tipe | Kegunaan |
|-----------|------|----------|
| `L` | `ListParent` | List semua sales (mencari sales & menelusuri propertinya) |
| `T` | `ListTransaksi` | Riwayat penjualan (dipakai **hanya** untuk membedakan alasan saat hasil kosong) |
| `nipSales` | `string` | NIP sales yang dilaporkan |
| `jenis` | `string` | Jenis properti yang difilter (`"rumah"` / `"tanah"`, case-insensitive) |

### Langkah demi langkah

#### 1. Cari sales berdasarkan NIP

```c
P = findParent(L, nipSales);
if (P == NULL) {
    err("Data Sales Tidak Ditemukan");
    return;
}
```

`findParent` menelusuri list parent sampai NIP cocok. Jika tidak ada, tampilkan error dan keluar. Jika ada, `P` menunjuk sales tersebut.

#### 2. Cetak header

```c
printf("\n\t--- PROPERTI (%s) MILIK %s YANG BELUM TERJUAL ---", jenis, P->dataParent.nama);
```

Menampilkan judul laporan berisi jenis dan nama sales.

#### 3. Inisialisasi akumulator

```c
C = P->firstChild;
while (C != NULL) { ... }
```

- `jumlah` = 0 → menghitung berapa properti yang lolos filter
- `totalHarga` = 0 → menjumlahkan harga properti yang lolos filter
- `nomor` = 1 → nomor urut tampilan
- `C` mulai dari anak pertama sales (`P->firstChild`)

#### 4. Loop menelusuri properti (child)

```c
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
```

- **`strcmpi`** = perbandingan string **case-insensitive**. `"Rumah"`, `"RUMAH"`, `"rumah"` dianggap sama.
- Hanya properti yang **jenisnya cocok** yang dicetak dan dihitung.
- Properti berjenis lain **dilewati** (tetap ditelusuri, tapi tidak dicetak/dihitung).
- `C = C->nextChild` memajukan pointer ke properti berikutnya.

#### 5. Cetak ringkasan

```c
printf("\n\n\tJumlah Properti %s Belum Terjual : %d", jenis, jumlah);
printf("\n\tTotal Harga                      : Rp %d", totalHarga);
```

Menampilkan berapa properti yang lolos filter dan total harganya (hanya jenis terpilih).

#### 6. Logika khusus saat hasil kosong (`jumlah == 0`)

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

Ketika tidak ada properti yang ditampilkan, **alasan kosongnya dibedakan** menjadi 3 kemungkinan:

| Kondisi | Pesan |
|---------|-------|
| Sales **tidak punya properti** sama sekali (`!haveChild(P)`) **dan belum pernah** ada transaksi | *"Sales ini belum memiliki properti"* |
| Sales **tidak punya properti** lagi (`!haveChild(P)`) **tapi pernah** ada transaksi | *"Semua properti sales ini sudah terjual"* |
| Sales **masih punya properti**, tapi **tidak ada yang berjenis** `jenis` | *"Tidak ada properti X yang belum terjual"* |

Di sinilah `T` (list transaksi) dan `adaTransaksiSales` dipakai — **hanya untuk membedakan alasan** antara "belum pernah punya properti" vs "semua properti sudah laku terjual".

### Konsep kunci: "Belum terjual" = masih ada di child list

Fungsi ini **tidak** punya flag/status `terjual`. "Belum terjual" direpresentasikan **secara implisit**: ketika properti dijual, `jualProperti()` memanggil `deleteAtChild()` sehingga node properti **dihapus dari child list**. Maka:

> Apa pun yang **masih ada** di rantai `P->firstChild` → `nextChild` = **belum terjual**.

Itulah sebabnya laporan cukup menelusuri child list dan memfilter jenis.

### Alur pemanggilan dari menu

Di `main.c` (case 2 menu Laporan, lines 635-684):
1. Cek list sales tidak kosong (`isEmpty`).
2. Tampilkan semua sales + properti (`printSalesDanProperti`).
3. Minta `nipSales` → validasi dengan `findParent`.
4. Minta `jenis` → divalidasi harus `rumah`/`tanah` (case-insensitive).
5. Panggil `laporanBelumTerjual(L, T, nip, dataProperti.jenis)`.

### Catatan teknis

- **`strcmpi`** adalah fungsi non-standar C (umumnya tersedia di Windows/MSVC). Portabilitas ke Linux perlu dicek.
- **`harga` bertipe `int`** (`%d`) → untuk harga sangat besar bisa berisiko overflow. Aman untuk nilai wajar.
- **`totalHarga`** hanya menjumlah **jenis yang difilter**, bukan seluruh properti.
- Kompleksitas: **O(n)** dengan `n` = jumlah properti sales tersebut (satu traversal). `findParent` sendiri **O(m)** dengan `m` = jumlah sales (rekursif). Total **O(m + n)**.

---

## 7. Bedah Lengkap Isi Fungsi `laporanBelumTerjual`

Bagian ini membedah **seluruh badan fungsi** baris demi baris, bukan hanya cara memanggilnya dari `main`.

### 7.1 Signature & kontrak

```c
void laporanBelumTerjual(ListParent L, ListTransaksi T, string nipSales, string jenis)
```

**Kontrak:** diberi list sales, list transaksi, satu NIP, dan satu jenis properti → cetak semua properti **milik sales itu**, yang **jenisnya cocok**, dan **belum terjual**, lengkap dengan nomor urut, alamat, harga, jumlah, dan total harga. **Tidak mengembalikan nilai** (`void`) dan **tidak mengubah data** (read-only).

### 7.2 Deklarasi variabel lokal

```c
addressParent P;                             // pointer ke node sales terpilih
addressChild C;                              // pointer untuk menelusuri properti
int jumlah = 0, totalHarga = 0, nomor = 1;   // akumulator & penomoran
```

- **`P`** → menampung hasil `findParent`; jadi pintu masuk ke rantai properti lewat `P->firstChild`.
- **`C`** → kursor yang bergerak sepanjang rantai `nextChild` saat menelusuri properti.
- **`jumlah`** = berapa properti yang lolos filter (bukan total semua properti).
- **`totalHarga`** = penjumlahan harga properti yang lolos filter saja.
- **`nomor`** = nomor urut 1, 2, 3… untuk tampilan.

### 7.3 Cari sales & guard

```c
P = findParent(L, nipSales);
if (P == NULL) {
    err("Data Sales Tidak Ditemukan");
    return;
}
```

**`findParent`** (source.c 166-175) adalah pencarian **rekursif** di list parent:

```c
addressParent findParent(ListParent L, string nipSales) {
    ListParent temp;
    if (isEmpty(L)) return NULL;
    if (strcmp(L.first->dataParent.NIP, nipSales) == 0) return L.first;
    temp.first = L.first->nextParent;
    return findParent(temp, nipSales);
}
```

Cara kerja: list kosong → `NULL`; NIP di kepala cocok → kembalikan node itu; selain itu maju ke `nextParent` lewat `temp.first` lalu rekursi.

Kalau `P == NULL` → tulis error merah via `err()` dan **langsung `return`**. Guard ini mencegah **segfault** karena `P` akan di-dereference di baris berikutnya.

### 7.4 Cetak header

```c
printf("\n\t--- PROPERTI (%s) MILIK %s YANG BELUM TERJUAL ---", jenis, P->dataParent.nama);
```

Aman karena `P` dijamin tidak `NULL`. Menampilkan jenis yang diminta dan nama sales (`P->dataParent.nama`).

### 7.5 Traversal properti + filter jenis

```c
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
```

- **`C = P->firstChild;`** → mulai dari anak pertama. Kalau belum punya properti, `P->firstChild == NULL` → loop tidak jalan.
- **`while (C != NULL)`** → traversal linked list child murni.
- **`strcmpi(...) == 0`** → perbandingan **case-insensitive**: `"rumah"`, `"Rumah"`, `"RUMAH"` semua cocok. Kalau pakai `strcmp`, `"Rumah"` ≠ `"rumah"` → filter bisa salah.
- **Isi `if` (hanya bila jenis cocok):** cetak `nomor`/`nomorProperti`/`alamat`/`harga`, lalu `jumlah++`, `totalHarga += harga`, `nomor++`.
- Properti yang **jenisnya tidak cocok** → blok `if` dilewati; tetap ditelusuri, tapi tidak dicetak/dihitung.
- **`C = C->nextChild;`** ada di **luar** `if` (di dalam `while`) → selalu maju, sehingga traversal berhenti tepat saat `C == NULL` (bukan infinite loop).

### 7.6 Ringkasan

```c
printf("\n\n\tJumlah Properti %s Belum Terjual : %d", jenis, jumlah);
printf("\n\tTotal Harga                      : Rp %d", totalHarga);
```

`totalHarga` hanya menjumlah **jenis yang difilter**, bukan total semua properti.

### 7.7 Membeda-bedakan alasan "kosong"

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
printf("\n");
```

Blok ini hanya masuk bila **tidak ada properti yang lolos filter** (`jumlah == 0`).

**`haveChild`** (source.c 145-151):

```c
bool haveChild(addressParent sales) {
    if (sales == NULL) return false;
    if (sales->firstChild != NULL) return true;
    return false;
}
```

→ `true` jika sales masih punya minimal satu properti.

**`adaTransaksiSales`** (source.c 132-142):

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

→ `true` jika ada satu transaksi dengan `nipSales` yang sama.

**Tabel keputusan:**

| `jumlah == 0` | `haveChild(P)` | `adaTransaksiSales` | Pesan |
|:-:|:-:|:-:|---|
| ya | false | false | "Sales ini belum memiliki properti" |
| ya | false | true | "Semua properti sales ini sudah terjual" |
| ya | true | — | "Tidak ada properti X yang belum terjual" |

Logikanya: kalau `haveChild` **false** (child list kosong), ada dua kemungkinan — belum pernah punya properti (tidak ada transaksi) atau semua sudah terjual (ada transaksi). Kalau `haveChild` **true** (masih ada properti tapi tidak berjenis `jenis`), berarti propertinya ada tapi jenisnya lain.

Inilah **satu-satunya** pemakaian `T` di fungsi ini — untuk membedakan alasan kosong.

### 7.8 Konsep inti: "belum terjual" = masih ada di child list

Fungsi ini **tidak** menyimpan status `terjual`. Saat properti dijual, `jualProperti()` (source.c 571-602) memanggil **`deleteAtChild()`** yang **menghapus node properti dari child list**. Maka:

> Properti yang **masih ada** di rantai `P->firstChild → nextChild` = **belum terjual**. Properti yang sudah dijual **tidak ada lagi** di rantai itu.

Itulah sebabnya cukup menelusuri child list + filter jenis, tanpa flag apa pun.

### 7.9 Contoh penelusuran (worked example)

Data sales **Budi** (`NIP = 25001`), child list:

| Node | nomorProperti | jenis | alamat | harga |
|------|---------------|-------|--------|-------|
| C1 | P01 | rumah | Jl. A | 500.000.000 |
| C2 | P02 | tanah | Jl. B | 200.000.000 |
| C3 | P03 | **Rumah** | Jl. C | 750.000.000 |
| C4 | P04 | tanah | Jl. D | 150.000.000 |

Panggil `laporanBelumTerjual(L, T, "25001", "rumah")`:

1. `findParent` → ketemu node Budi, `P` ≠ NULL.
2. Header: `--- PROPERTI (rumah) MILIK Budi YANG BELUM TERJUAL ---`
3. Traversal:
   - C1 `rumah` → cocok → cetak `[1] P01 …`, `jumlah=1`, `total=500jt`, `nomor=2`
   - C2 `tanah` → tidak cocok → skip
   - C3 `Rumah` → **cocok** (strcmpi) → cetak `[2] P03 …`, `jumlah=2`, `total=1.250.000.000`, `nomor=3`
   - C4 `tanah` → skip
   - `C = NULL` → berhenti
4. Ringkasan: `Jumlah Properti rumah Belum Terjual : 2`, `Total Harga : Rp 1250000000`
5. `jumlah != 0` → blok pesan kosong tidak dijalankan.

### 7.10 Sifat & catatan teknis

- **Read-only:** tidak memodifikasi `L`, `T`, maupun data node.
- **Case-insensitive** karena `strcmpi` (umumnya Windows/MSVC; portabilitas Linux perlu dicek).
- **`harga` bertipe `int`** (`%d`) → harga sangat besar berisiko overflow (aman untuk nilai wajar).
- **Kompleksitas waktu:** `findParent` **O(m)** (m = jumlah sales, rekursif) + traversal child **O(n)** (n = jumlah properti sales itu) → total **O(m + n)**. `adaTransaksiSales` hanya dipanggil saat hasil kosong, **O(k)** (k = jumlah transaksi).
- **Ruang:** **O(1)** tambahan (hanya pointer & counter), di luar ruang stack rekursi `findParent`.
