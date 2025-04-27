# Daftar Isi
1. Array
    1. Deklarasi Array
    2. Dimensi Array
2. String
    1. Deklarasi dan Inisialisasi string
    2. Operasi Dasar String
3. Fungsi
    1. Deklarasi Fungsi
    2. Parameter dan Return Values
    3. Fungsi Rekursi

# 1. Array
Array merupakan jenis struktur data yang menampung elemen bertipe data sama secara sekuensial dengan ukuran (kapasitas) yang tetap (fixed-size). Bayangkanlah sebuah array sebagai sekumpulan elemen sejenis yang disusun secara berurutan pada satu identifier (nama). Array dapat berdimensi satu dan dua. Array memiliki panjang yang harus ditentukan di awal ketika pembuatan array. Array memiliki cache locality yang baik, sehingga kinerja operasi array lebih cepat.


## 1.1. Deklarasi Array

*pada bagian ini, tuliskan penjelasan tentang bagaimana cara mendeklarasikan dan menginisialisasi array. Berikan juga contoh bagaimana mengakses array dengan indeks dan cara mengubah value dari elemen pada array*
Array juga sama seperti variabel, perlu dideklarasikan terlebih dahulu sebelum bisa digunakan. Deklarasi array sama seperti variabel, hanya saja saat pendeklarasiannya perlu dituliskan ukurannya.
```
tipe_data identifier_array[size];
```
Kita juga bisa menginisialisasi elemen-elemen pada array setelah dideklarasikan. Sintaksnya adalah seperti berikut :
```
tipe_data identifier_array[size] = {elem1, elem2, elem3, ....}
```
Sebagai contoh nyata dalam pemrograman adalah sebagai berikut :
```
int main () 
{

  int a[10]; //Deklarasi Array
  
  int b[5] = {1, 2, 3, 4, 5}; //Inisialisasi Array

  return 0;
}
```

## 1.2. Dimensi Array

*pada bagian ini, tuliskan penjelasan tentang dimensi-dimensi yang dimiliki array*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Array 1 Dimensi***

*(Jelaskan pengertian tentang array 1 dimensi, serta berikan contoh penggunaannya)*

***B. Array 2 Dimensi***

*(Jelaskan pengertian tentang array 2 dimensi, serta berikan contoh penggunaanya)*

***C. Array Multdimensi***

*(Jelaskan pengertian tentang array yang memiliki lebih dari 2 dimensi, serta berikan contoh penggunaanya)*

# 2. String
*pada bagian ini, jelaskanlah lagi pengertian tentang string dan konsep string dalam pemrograman*

## 2.1. Deklarasi dan Inisialisasi string
*pada bagian ini, jelaskan dan berikan contoh deklarasi dan inisialisasi string*

## 2.2. Operasi Dasar String

*pada bagian ini, tuliskan macam-macam operasi dasar yang dapat dilakukan dengan string*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Input dan Output***

*(Jelaskan bagaimana cara membaca input string, dan bagaimana cara menampilkan output string tersebut.)*

***B. Operasi dengan string.h***

*(Jelaskan bagaimana cara menggunakan fungsi-fungsi bawaan C/C++ untuk memanipulasi string. Berikan beberapa contoh penggunaan dari fungsi-fungsi tersebut)*

# 3. Fungsi
*pada bagian ini, tuliskan penjelasan konsep fungsi serta keunggulan dari menggunakan fungsi*

## 3.1. Deklarasi Fungsi

*pada bagian ini, tuliskan penjelasan bagaimana cara mendeklarasikan sebuah fungsi. berikan contoh deklarasi fungsi, serta bagaimana kita dapat memanggil fungsi tersebut ke dalam `main()`*

## 3.2. Parameter dan Return Values

*pada bagian ini, tuliskan penjelasan bagaimana sebuah fungsi dapat menerima parameter dan mengembalikan suatu value*

*hal-hal yang harus disajikan dalam bagian ini adalah:*

***A. Parameter Fungsi***

*(Jelaskan bagaimana parameter digunakan dalam suatu fungsi. Berikan contoh sederhananya )*

***B. Return Values***

*(Jelaskan bagaimana suatu fungsi menghasilkan output dengan menggunakan `return` dan berikan contoh penggunaannya)*

## 3.3. Fungsi Rekursi

*pada bagian ini, tuliskan penjelasan dari konsep rekursi yang merupakan pemanggilan fungsi secara berulang / fungsi yang memanggil dirinya sendiri. berikan contoh penggunaan fungsi rekursif yang umum dijumpai*