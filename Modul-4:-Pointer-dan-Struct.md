# Daftar Isi
1. Pointer
    1. Variabel Pointer
    2. Pointer Array dan Fungsi
2. Struct
    1. Deklarasi dan Variabel
    2. Array of Struct

# 1. Pointer
*pada bagian ini, tuliskan pengertian pointer secara umum.*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Alamat Memori***
    
*(Jelaskan tentang alamat memori yang dimiliki tiap variabel yang dapat diakses dengan menggunakan pointer)*

***B. Pengertian Pointer***

*(Jelaskan definisi pointer sebagai variabel yang dapat menyimpan alamat memori, dan sertakan contoh penggunaannya)*

## 1.1. Variabel Pointer

*pada bagian ini, tuliskan penjelasan tentang variable pointer*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Deklarasi Variabel***

*(Jelaskan cara mendeklarasikan pointer)*

***B. Inisialisasi dan Assignment***

*(Jelaskan bagaimana pointer dapat menyimpan alamat memori, serta berikan contoh sederhana-nya)*

***C. Operator Dereference***

*(Jelaskan bagaimana cara menggunakan operator dereference untuk mengakses value dari alamat memori yang ditunjuk oleh suatu pointer)*

***D. Double Pointer***

*(Jelaskan pengertian dan kegunaan double pointer, berikan juga contoh penggunaannya)*

## 1.2. Pointer Array dan Fungsi

*pada bagian ini, tuliskan penjelasan tentang bagaimana pointer dapat digunakan untuk memanipulasi array, serta penjelasan tentang bagaimana pointer dapat digunakan dalam fungsi.*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Pointer Array***

*(Jelaskan bagaimana cara mengetahui alamat memori dari suatu array. Berikan juga contoh penggunaan pointer untuk mengakses elemen pada array)*

***B. Pointer Fungsi***

*(Jelaskan bagaimana cara mengirim variabel ke dalam fungsi dengan menggunakan pointer dan berikan contoh penggunaannya. Selain itu, jelaskan juga tentang "Pass by Value" dan "Pass by Reference".)*

# 2. Struct
*pada bagian ini, tuliskan pengertian tentang struct secara umum*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Pengertian umum***

*(Jelaskan definisi tentang struct dan sertakan contoh deklarasi struct dan penggunaannya. Selain itu, jelaskan juga apa yang membedakan struct dengan array dan pointer)*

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


## Pointer

## Pengertian Pointer  
Pointer adalah variabel khusus yang menyimpan alamat memori dari variabel lain. Dalam bahasa C, pointer memungkinkan pengembang untuk mengakses dan memanipulasi data secara tidak langsung melalui alamat memori.

```c
int angka = 10;
int *penunjuk = &angka;
```

Pada contoh di atas, variabel penunjuk adalah pointer yang menyimpan alamat memori dari variabel angka.

## Deklarasi Variabel Pointer  
Pointer dideklarasikan dengan menggunakan tanda * setelah tipe data:

```c
int *ptr;      // pointer ke integer
float *fptr;   // pointer ke float
```

## Mengakses Nilai Melalui Pointer  
Untuk mengakses nilai yang disimpan di alamat memori, digunakan operator dereference *:

```c
int angka = 20;
int *ptr = &angka;

printf("%d\n", *ptr);  // Output: 20
```

## Pointer dan Array

Pointer sangat erat kaitannya dengan array. Nama array sebenarnya adalah pointer ke elemen pertamanya.

```c
int data[3] = {1, 2, 3};
int *ptr = data;

printf("%d\n", *(ptr + 1));  // Output: 2
```

## Pointer dan Fungsi

Pointer juga dapat digunakan sebagai parameter dalam fungsi, memungkinkan perubahan nilai variabel di luar fungsi.

```c
void ubahNilai(int *x) {
    *x = 50;
}

int main() {
    int a = 10;
    ubahNilai(&a);
    printf("%d\n", a);  // Output: 50
}
```

## Struct

## Deklarasi Struct  
Struct adalah tipe data bentukan yang memungkinkan pengelompokan beberapa variabel dengan tipe berbeda ke dalam satu kesatuan.

```c
struct Mahasiswa {
    char nama[50];
    int umur;
    float ipk;
};
```

## Deklarasi Variabel Struct  
Setelah struct didefinisikan, variabel struct dapat dibuat sebagai berikut:

```c
struct Mahasiswa mhs1;
```

## Akses Anggota Struct  
Anggota struct dapat diakses menggunakan operator titik (.) untuk variabel biasa, atau operator panah (->) untuk pointer ke struct.

```c
strcpy(mhs1.nama, "Andi");
mhs1.umur = 20;
mhs1.ipk = 3.75;
```

## Array dalam Struct

Struct dapat menyimpan array sebagai salah satu anggotanya. Hal ini umum digunakan untuk menyimpan data seperti nama, alamat, dan lain-lain.

```c
struct Buku {
    char judul[100];
    int tahunTerbit;
};
```

## Array of Struct

Struct juga dapat dideklarasikan sebagai array. Pendekatan ini memungkinkan penyimpanan data yang seragam secara terstruktur.

```c
struct Mahasiswa daftar[3];

strcpy(daftar[0].nama, "Budi");
daftar[0].umur = 21;
daftar[0].ipk = 3.4;
```
