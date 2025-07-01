# Daftar Isi
1. [Pointer](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-4:-Pointer-dan-Struct#1-pointer)
    1. [Variabel Pointer](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-4:-Pointer-dan-Struct#11-variabel-pointer)
    2. [Pointer Array dan Fungsi](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-4:-Pointer-dan-Struct#12-pointer-array-dan-fungsi)
2. [Struct](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-4:-Pointer-dan-Struct#2-struct)
    1. [Deklarasi dan Variabel](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-4:-Pointer-dan-Struct#21-deklarasi-dan-variabel-struct)
    2. [Array of Struct](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-4:-Pointer-dan-Struct#22-array-of-struct)

# 1. Pointer
*Pointer adalah variabel khusus yang digunakan untuk menyimpan alamat memori dari variabel lain. Dengan menggunakan pointer, kita dapat mengakses data secara tidak langsung, sehingga menawarkan fleksibilitas tinggi dalam pemrograman.*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Alamat Memori***
    
*Dalam pemrograman C, setiap variabel yang dideklarasikan akan disimpan di lokasi tertentu di memori komputer. Lokasi ini disebut sebagai alamat memori. Setiap variabel memiliki alamat unik yang bisa diakses, dibaca, atau dimodifikasi.*

*Pointer berperan penting dalam mengakses alamat ini. Dengan menggunakan pointer, kita bisa mengetahui di mana sebuah variabel disimpan di memori, dan juga mengakses nilai variabel tersebut secara tidak langsung melalui alamatnya. Konsep ini menjadi dasar dalam manipulasi memori, efisiensi program, serta dalam teknik seperti *pass by reference* saat pemanggilan fungsi.*

Sebagai contoh, dengan operator `&` (address-of), kita dapat memperoleh alamat memori dari sebuah variabel:

```c
int angka = 10;
printf("Alamat memori angka: %p\n", &angka);
```

Pada contoh di atas, `&angka` menghasilkan alamat memori tempat variabel `angka` disimpan.



***B. Pengertian Pointer***

*Pointer adalah variabel yang digunakan untuk menyimpan alamat memori dari variabel lain. Dengan pointer, kita dapat mengakses dan memanipulasi data secara tidak langsung. Pointer memainkan peran penting dalam berbagai teknik pemrograman seperti manajemen memori, operasi array, dan komunikasi antar fungsi.*

Contoh penggunaan pointer:

```c
int angka = 10;
int *penunjuk = &angka;
```

`penunjuk` adalah pointer yang menyimpan alamat dari variabel `angka`.

## 1.1. Variabel Pointer

*Variabel pointer adalah variabel yang bertugas menyimpan alamat memori dari variabel lain. Berbeda dengan variabel biasa yang menyimpan nilai, pointer berisi lokasi tempat nilai itu berada. Ini memungkinkan kita untuk mengakses atau memodifikasi data secara tidak langsung melalui pointer tersebut.*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Deklarasi Variabel***

*Untuk mendeklarasikan sebuah pointer, gunakan tanda asterisk (`*`) di depan nama variabel saat deklarasi.*

Contoh:

```c
int *ptr;
char *ptrChar;
float *ptrFloat;
```

*Setiap pointer harus dideklarasikan dengan tipe data yang sesuai dengan data yang akan ditunjuk.*

***B. Inisialisasi dan Assignment***
*Pointer dapat diinisialisasi dengan menyimpan alamat dari sebuah variabel menggunakan operator `&`.*

Contoh:

```c
int nilai = 5;
int *ptr = &nilai;
```

`ptr` kini menyimpan alamat memori dari variabel `nilai`.


***C. Operator Dereference***

*Operator dereference (`*`) digunakan untuk mengakses atau memodifikasi nilai dari alamat memori yang ditunjuk oleh pointer.*

Contoh:

```c
int nilai = 10;
int *ptr = &nilai;

printf("Nilai melalui pointer: %d\n", *ptr);
```

Dalam contoh tersebut, `*ptr` mengakses nilai dari `nilai` melalui alamat memorinya.


***D. Double Pointer***

*Double pointer adalah pointer yang menunjuk ke pointer lain. Ini sering digunakan dalam kasus-kasus seperti alokasi memori dinamis atau manipulasi array multidimensi.*

Contoh:

```c
int angka = 5;
int *ptr = &angka;
int **ptr2 = &ptr;

printf("Nilai angka menggunakan double pointer: %d\n", **ptr2);
```

Di sini, `ptr2` menyimpan alamat dari `ptr`, dan `**ptr2` mengakses nilai dari `angka`.


## 1.2. Pointer Array dan Fungsi

*Pointer dalam bahasa C adalah variabel yang menyimpan alamat memori dari variabel lain. Dalam konteks array dan fungsi, pointer memberikan kontrol yang lebih besar atas data dan memungkinkan manipulasi langsung terhadap data tersebut tanpa membuat salinan dari data yang ada.*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Pointer Array***

*Pointer adalah variabel yang menyimpan alamat memori dari variabel lain. Dalam konteks array, pointer dapat digunakan untuk mengakses elemen-elemen dalam array dengan cara yang efisien.*

Array dalam bahasa C disimpan secara berurutan di memori, sehingga nama array itu sendiri adalah pointer yang menunjuk ke elemen pertama dari array. Untuk mengetahui alamat memori dari array, kita cukup menggunakan nama array tanpa indeksnya.

Contoh penggunaan pointer untuk mengakses elemen pada array:

```c
#include <stdio.h>

int main() {
    int angka[] = {1, 2, 3, 4, 5};
    int *ptr = angka;  

    printf("Alamat dari angka[0]: %p\n", ptr);  
    printf("Isi dari angka[0]: %d\n", *ptr);    
    printf("Isi dari angka[2]: %d\n", *(ptr + 2));  
    return 0;
}
```

Output:
```
Alamat dari angka[0]: 0x7ffeefbff5b0
Isi dari angka[0]: 1
Isi dari angka[2]: 3
```

*Pada contoh di atas, pointer `ptr` menunjuk ke alamat pertama dari array `angka`. Dengan menambahkan offset pada pointer (`ptr + 2`), kita bisa mengakses elemen lainnya dalam array.*


***B. Pointer Fungsi***

*Pointer juga bisa digunakan untuk mengirimkan variabel ke dalam fungsi, yang memungkinkan kita untuk memanipulasi data asli di luar fungsi (pass by reference).*

### Pass by Value vs Pass by Reference

- **Pass by Value**: Ketika variabel dikirim ke fungsi, nilai dari variabel tersebut disalin ke parameter fungsi, sehingga perubahan yang dilakukan di dalam fungsi tidak mempengaruhi variabel asli.
- **Pass by Reference**: Ketika variabel dikirim ke fungsi menggunakan pointer, fungsi dapat mengubah nilai variabel asli karena pointer menyimpan alamat memori dari variabel tersebut.

Contoh penggunaan pointer dalam fungsi:

```c
#include <stdio.h>

void tambahLima(int *ptr) {
    *ptr = *ptr + 5;  

int main() {
    int angka = 10;
    printf("Sebelum: %d\n", angka);
    
    tambahLima(&angka);  
    
    printf("Setelah: %d\n", angka); 

    return 0;
}
```

Output:
```
Sebelum: 10
Setelah: 15
```

*Pada contoh di atas, `tambahLima` mengubah nilai dari variabel `angka` dengan menggunakan pointer yang menunjuk ke alamat memori dari `angka` di fungsi `main`.*


# 2. Struct
*Struct adalah tipe data yang memungkinkan kita untuk mengelompokkan variabel dengan tipe data yang berbeda menjadi satu kesatuan. Setiap elemen dalam struct disebut sebagai **member** atau **field**. Struct berguna untuk mengorganisir data yang terkait.*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Pengertian umum***

*Struct (struktur) adalah tipe data bentukan yang memungkinkan pengelompokan beberapa variabel dari tipe data berbeda ke dalam satu kesatuan. Struct berguna untuk merepresentasikan objek yang memiliki banyak atribut.*

Contoh deklarasi dan penggunaan struct:

```c
struct Mahasiswa {
    char nama[50];
    int umur;
};

struct Mahasiswa mhs1;
```

Perbedaan Struct dengan Array dan Pointer:
- **Array** hanya menyimpan kumpulan data dengan tipe yang sama.
- **Pointer** hanya menyimpan alamat memori.
- **Struct** dapat mengelompokkan data dari berbagai tipe menjadi satu unit.


## 2.1. Deklarasi dan Variabel Struct

*Struct dalam bahasa C adalah tipe data yang memungkinkan kita untuk mengelompokkan beberapa variabel berbeda menjadi satu kesatuan. Ini sangat berguna ketika kita ingin menyimpan data yang memiliki hubungan logis satu sama lain, tetapi memiliki tipe yang berbeda.*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Deklarasi Struct***

*Deklarasi sebuah **struct** dilakukan dengan menggunakan kata kunci `struct`, diikuti dengan nama struct dan daftar anggotanya yang dapat memiliki tipe data berbeda.*

Berikut adalah cara untuk mendeklarasikan sebuah struct dalam bahasa C:

```c
struct NamaStruct {
    TipeData1 namaAnggota1;
    TipeData2 namaAnggota2;
};

***B. Variabel Struct***

Setelah mendeklarasikan sebuah struct, kita dapat membuat variabel dari struct tersebut dan mengakses anggotanya menggunakan operator titik (`.`).

### Cara Mendeklarasikan Variabel Struct

Deklarasi variabel struct mirip dengan deklarasi variabel biasa, tetapi setelah tipe struct, kita menambahkan nama variabelnya.

Contoh deklarasi variabel struct:

```c
struct Mahasiswa mhs1, mhs2;
```

### Mengakses Anggota Struct

Setelah mendeklarasikan variabel struct, kita dapat mengakses anggota struct menggunakan operator titik (`.`).

Contoh penggunaan:

```c
#include <stdio.h>

struct Mahasiswa {
    char nama[50];
    int umur;
    float ipk;
};

int main() {
    struct Mahasiswa mhs1;
    
   
    mhs1.umur = 20;
    mhs1.ipk = 3.75;
    
    printf("Umur: %d, IPK: %.2f\n", mhs1.umur, mhs1.ipk);
    
    return 0;
}
```

**Penjelasan:**
- `mhs1.umur` dan `mhs1.ipk` digunakan untuk mengakses anggota struct `umur` dan `ipk` dari variabel `mhs1`.


## 2.2. Array of Struct

*Pada bagian ini, kita akan membahas bagaimana penggunaan struct dan array dapat digabungkan untuk menyimpan banyak data dengan tipe yang sama secara lebih terorganisir.*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Penggunaan Array dalam Struct***

*Array bisa dideklarasikan sebagai anggota dari struct. Ini berguna ketika kita ingin satu entitas struct memiliki kumpulan data yang berbentuk array, misalnya array karakter untuk nama, array nilai, dan sebagainya.*
### Cara Deklarasi
Kita cukup mendeklarasikan array di dalam definisi struct seperti biasa.

Contoh Sederhana : 

```c
#include <stdio.h>

struct Mahasiswa {
    char nama[50];     
    int nilai[3];      
};

int main() {
    struct Mahasiswa mhs1 = {"Budi", {80, 85, 90}};

    printf("Nama: %s\n", mhs1.nama);
    printf("Nilai Ujian 1: %d\n", mhs1.nilai[0]);
    printf("Nilai Ujian 2: %d\n", mhs1.nilai[1]);
    printf("Nilai Ujian 3: %d\n", mhs1.nilai[2]);

    return 0;
}
```

**Penjelasan :**
- **Array di dalam struct** memudahkan kita mengelola data yang berkaitan langsung dengan satu entitas.
- `mhs1.nilai[0]`, `mhs1.nilai[1]`, dan `mhs1.nilai[2]` masing-masing menyimpan nilai ujian pertama, kedua, dan ketiga untuk `mhs1`.




***B. Penggunaan Struct dalam Array***

*Kita juga bisa membuat **array of struct**. Ini berguna untuk menyimpan banyak entitas struct dalam satu kumpulan data.*

Contoh Sederhana : 

```c
#include <stdio.h>

struct Mahasiswa {
    char nama[50];
    int umur;
    float ipk;
};

int main() {
    struct Mahasiswa daftar_mhs[3] = {
        {"Budi", 20, 3.75},
        {"Siti", 21, 3.90},
        {"Andi", 19, 3.65}
    };

    for (int i = 0; i < 3; i++) {
        printf("Mahasiswa ke-%d\n", i+1);
        printf("Nama: %s\n", daftar_mhs[i].nama);
        printf("Umur: %d\n", daftar_mhs[i].umur);
        printf("IPK: %.2f\n\n", daftar_mhs[i].ipk);
    }

    return 0;
}
```

**Penjelasan :**
- `daftar_mhs` adalah array dari struct `Mahasiswa` berisi tiga mahasiswa.
- Kita bisa mengakses setiap elemen array menggunakan indeks (`[i]`) dan mengakses anggota struct dengan operator titik (`.`).
- `daftar_mhs[i].nama` mengakses nama mahasiswa ke-i, dan seterusnya.





