# Daftar Isi
1. Pointer
    1. Variabel Pointer
    2. Pointer Array dan Fungsi
2. Struct
    1. Deklarasi dan Variabel
    2. Array of Struct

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
    int *ptr = angka;  // pointer menunjuk ke elemen pertama array

    printf("Alamat dari angka[0]: %p\n", ptr);  // Menampilkan alamat elemen pertama
    printf("Isi dari angka[0]: %d\n", *ptr);    // Menampilkan isi elemen pertama
    
    // Mengakses elemen lain menggunakan pointer
    printf("Isi dari angka[2]: %d\n", *(ptr + 2));  // Mengakses angka[2] menggunakan pointer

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
    *ptr = *ptr + 5;  // Mengubah nilai yang ada di alamat memori yang ditunjuk oleh ptr
}

int main() {
    int angka = 10;
    printf("Sebelum: %d\n", angka);
    
    tambahLima(&angka);  // Mengirimkan alamat memori dari angka
    
    printf("Setelah: %d\n", angka);  // Nilai angka berubah karena pass by reference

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

*pada bagian ini, tuliskan penjelasan mendalam tentang deklarasi struct dan bagaimana menggunakannya dalam program yang akan dibuat*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Deklarasi Struct***

*(Jelaskan bagaimana cara mendeklarasikan struct dan berikan contohnya)*

***B. Variabel Struct***

*(Jelaskan bagaimana cara mendeklarasikan variabel struct dan cara untuk mengakses anggotanya. Berikan juga contoh pembuatan struct yang sederhana)*

## 2.2. Array of Struct

*pada bagian ini, tuliskan penjelasan tentang bagaimana struct dapat digunakan dengan array untuk menyimpan data dengan tipe yang sama*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Penggunaan Array dalam Struct***

*(Jelaskan bagaimana cara mendeklarasikan array sebagai bagian dalam struct. Berikan juga contoh penggunaan array di dalam struct secara sederhana)*

***B. Penggunaan Struct dalam Array***

*(Jelaskan bagaimana cara membuat array dari struct untuk menyimpan banyak data dengan tipe yang sama dan bagaimana cara menginisialisasi elemen dari Array of Struct. Berikan juga implementasi program sederhana dari penggunaan Array of Struct)*