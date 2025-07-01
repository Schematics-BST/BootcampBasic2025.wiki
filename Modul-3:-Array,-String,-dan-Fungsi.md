# Daftar Isi
1. [Array](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-3:-Array,-String,-dan-Fungsi#1-array)
    1. [Deklarasi Array](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-3:-Array,-String,-dan-Fungsi#11-deklarasi-array)
    2. [Dimensi Array](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-3:-Array,-String,-dan-Fungsi#12-dimensi-array)
2. [String](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-3:-Array,-String,-dan-Fungsi#2-string)
    1. [Deklarasi dan Inisialisasi string](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-3:-Array,-String,-dan-Fungsi#21-deklarasi-dan-inisialisasi-string)
    2. [Operasi Dasar String](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-3:-Array,-String,-dan-Fungsi#22-operasi-dasar-string)
3. [Fungsi](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-3:-Array,-String,-dan-Fungsi#3-fungsi)
    1. [Deklarasi Fungsi](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-3:-Array,-String,-dan-Fungsi#31-deklarasi-fungsi)
    2. [Parameter dan Return Values](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-3:-Array,-String,-dan-Fungsi#32-parameter-dan-return-values)
    3. [Fungsi Rekursi](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-3:-Array,-String,-dan-Fungsi#32-parameter-dan-return-values)

# 1. Array
Array merupakan jenis struktur data yang menampung elemen bertipe data sama secara sekuensial dengan ukuran (kapasitas) yang tetap (fixed-size). Bayangkanlah sebuah array sebagai sekumpulan elemen sejenis yang disusun secara berurutan pada satu identifier (nama). Array dapat berdimensi satu dan dua. Array memiliki panjang yang harus ditentukan di awal ketika pembuatan array. Array memiliki cache locality yang baik, sehingga kinerja operasi array lebih cepat.


## 1.1. Deklarasi Array

### A. Deklarasi Array
Array juga sama seperti variabel, perlu dideklarasikan terlebih dahulu sebelum bisa digunakan. Deklarasi array sama seperti variabel, hanya saja saat pendeklarasiannya perlu dituliskan ukurannya.
```
tipe_data identifier_array[size];
```
### B. Inisialisasi Array
Kita juga bisa menginisialisasi elemen-elemen pada array setelah dideklarasikan. Sintaksnya adalah seperti berikut :
```
tipe_data identifier_array[size] = {elem1, elem2, elem3, ....}
```
Sebagai contoh nyata dalam pemrograman adalah sebagai berikut :

```C 
int main()
{
    int a[10]; // Deklarasi Array

    int b[5] = {1, 2, 3, 4, 5}; // Inisialisasi Array

    return 0;
}
```
### C. Mengakses dan Mengubah VALUE dari Elemen dalam Array
Seperti yang telah disebutkan sebelumnya, array disimpan secara berurutan dalam blok memori. Pengaksesan elemen array dapat dilakukan dengan menuliskan pengenal array yang dikombinasikan dengan operator subskrip [] yang berisi indeks elemen yang akan diakses.

<img src="https://media.geeksforgeeks.org/wp-content/uploads/20230302091959/Arrays-in-C.png" width=60% height=60%>

Array menggunakan pengindeksan berbasis nol, yang berarti elemen pertama dalam array diberi alamat sebagai indeks ke-0 (bukan yang ke-1), dan elemen terakhir diberi alamat sebagai indeks ke-(N-1) (di mana N adalah panjang array). Elemen-elemen di dalam array dapat diperlakukan seperti variabel, kita dapat menetapkan nilai padanya, melakukan operasi aritmatika, dll.

Contoh:

```C 
int main () 
{
  int a[10]; // Array declaration
  
  int b[5] = {1, 2, 3, 4, 5}; // Array initialization
  
  a[0] = 50; // Akses Elemen Array di Index 0 yaitu 1 dan menggantinya dengan 50
  a[1] = 20; // Akses Elemen Array di Index 1 yaitu 2 dan menggantinya dengan 20
  
  printf("%d %d\n", a[0], a[1]); // Cetak Elemen Array di Index 0 dan 1
  
  return 0;
}
```
Mengapa kita memerlukan array? Misalkan kita perlu memasukkan 1000 data, kita tidak perlu mendeklarasikan 1000 variabel yang berbeda (a1 hingga a1000). Sebagai gantinya, kita dapat mendeklarasikan 1 pengidentifikasi array dengan kapasitas 1000.

Contoh program tanpa array:
```C
int main () {

  int a, b, c, d, e; // Declaration of 5 integer variables
  
  scanf("%d %d %d %d %d", &a, &b, &c, &d, &e);
  
  printf("First %d\n", a);
  printf("Second %d\n", b);
  printf("Third %d\n", c);
  printf("Fourth %d\n", d);
  printf("Fifth %d\n", e);
  return 0;

}
```
Bayangkan kita tidak hanya memasukkan 5 data, melainkan 1000 data, bagaimana kita mendeklarasikan semuanya dalam variabel dan kemudian mencetaknya? Maka dari itulah array digunakan. Dan caranya adalah sebagai berikut :
```C 
int main () 
{
	int a[5], i; 
	for(i = 0; i < 5; i++) {
		scanf("%d", &a[i]); //Input array
	}

	for(i = 0; i < 5; i++) {
		prinf("Number-%d is %d\n", i+1, a[i]; // Output array
	}

	return 0;

}
```

## 1.2. Dimensi Array

### A. Array 1 Dimensi

Sebuah array dikatakan berdimensi satu apabila tiap elemennya hanya menyimpan satu data/objek. Contoh-contoh pada penjelasan sebelumnya merupakan array satu dimensi.
```C
int main()
{
	int arr[5];
	arr[0] = 4;
	arr[1] = 2;
	arr[2] = 3;
	return 0;
}
```
Dibawah ini merupakan ilustrasi dari *Array 1 Dimensi* :

![This is an alt text.](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiUlMoeZno2jw8jskH8t7gkHv9zf8FJbQI3mVGV8WQVyuwJRhnBoHfpoYxZo2_FURHMDfsovo-pyELetM1nUs_R-rRhUYGOCaOn6km5F0Y3dtx17RJNkhvy_AdDF6dR1KV8YIOqqYxlcPXw/s400/12.png "1 Dimensi")

Dibawah ini merupakan salah satu contoh penggunaannya dalam pemrograman :
```C
#include <stdio.h>

int main() {
  // Deklarasi dan inisialisasi array integer dengan ukuran 5
  int angka[5] = {10, 20, 30, 40, 50};

  // Akses elemen array
  printf("Nilai elemen pertama: %d\n", angka[0]);
  printf("Nilai elemen ketiga: %d\n", angka[2]);

  // Mengubah nilai elemen array
  angka[1] = 25;
  printf("Nilai elemen kedua setelah diubah: %d\n", angka[1]);

  // Perulangan untuk mengakses semua elemen array
  printf("Semua nilai array: ");
  for (int i = 0; i < 5; i++) {
    printf("%d ", angka[i]);
  }
  printf("\n");

  return 0;
}
```

### B. Array 2 Dimensi

Array dua dimensi dalam C adalah array yang disusun dalam bentuk tabel dengan baris dan kolom. Elemen-elemen dalam array ini diakses menggunakan dua indeks, satu untuk baris dan satu lagi untuk kolom. Deklarasi array 2D, misalnya untuk menyimpan nilai integer, dilakukan dengan menentukan jumlah baris dan kolom, seperti int arr[3][4]. Ini akan membuat array dengan 3 baris dan 4 kolom, atau 12 elemen.

```C
int main () 
{
	int matrix[5][6];
	matrix[2][3] = 100;
	matrix[1][4] = 200;
	return 0;
}
```
Dibawah ini merupakan ilustrasi dari *Array 2 Dimensi*:

![This is an alt text.](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEggLO8r8xHopMf2-MTGRTinYtuqTviBPfDs5d8Hhq80ThVK-GLO0EDpjLAre2sHQhcUjeFH4F9e4rZpn6CYuk80PxR8C01p8c1PcRRtReIWV9Sz7cQhOLYlB3BLZmldUHwzXwbWJwhPzDeg/s400/22.png "2 Dimensi")

Dibawah ini merupakan salah satu contoh penggunaannya dalam pemrograman :
```C
#include <stdio.h>

int main() {
  // Deklarasi array 2D
  int arr[3][4];

  // Inisialisasi (contoh)
  arr[0][0] = 1;
  arr[0][1] = 2;
  arr[1][0] = 3;
  arr[1][1] = 4;

  // Menggunakan loop bersarang untuk menampilkan isi array
  for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 4; j++) {
      printf("arr[%d][%d] = %d\n", i, j, arr[i][j]);
    }
  }

  return 0;
}
```

### C. Array Multdimensi

Array multidimensi di bahasa C, terutama yang lebih dari dua dimensi, adalah cara untuk menyimpan data dalam format yang lebih kompleks. Array ini dapat dianggap sebagai array dari array, dan setiap array dapat memiliki dimensi sendiri. Untuk contoh, array tiga dimensi dapat direpresentasikan sebagai array dari array dua dimensi, atau array dari array dari array satu dimensi. 

```C
int main() {
  int array3D[2][3][4] = {
    { {1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12} },
    { {13, 14, 15, 16}, {17, 18, 19, 20}, {21, 22, 23, 24} }
  };
  return 0;
}
```
Dibawah ini ilustrasi dari *Array Multidimensi*:

<img src="https://polinema-programming.github.io/12/images/12-03.png" width=50% height=50%>

Dibawah ini merupakan salah satu contoh penggunaannya dalam pemrograman :
```C
#include <stdio.h>

int main() {
  // Array 3D: 2 "papan" (layer), masing-masing dengan 3 baris dan 4 kolom
  int array3D[2][3][4] = {
    { {1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12} },
    { {13, 14, 15, 16}, {17, 18, 19, 20}, {21, 22, 23, 24} }
  };

  // Akses elemen array
  printf("Elemen pada lapisan 0, baris 1, kolom 2: %d\n", array3D[0][1][2]); // Output: 7
  printf("Elemen pada lapisan 1, baris 0, kolom 3: %d\n", array3D[1][0][3]); // Output: 16

  // Perulangan untuk mencetak seluruh array 3D
  printf("\nSemua elemen dalam array 3D:\n");
  for (int i = 0; i < 2; i++) {
    for (int j = 0; j < 3; j++) {
      for (int k = 0; k < 4; k++) {
        printf("%d ", array3D[i][j][k]);
      }
      printf("\n");
    }
    printf("\n");
  }
  return 0;
}
```

# 2. String
Secara umum, string merupakan kumpulan dari satu atau lebih karakter (Array karakter). Spesifik pada bahasa C, string didefinisikan sebagai kumpulan karakter yang diakhiri oleh karakter null ('\0'). Misalkan string "Dasar", pada bahasa C direpresentasikan sebagai kumpulan karakter 'D', 'a', 's', 'a', 'r', dan '\0'. 

## 2.1. Deklarasi dan Inisialisasi string
Pada bahasa C, string direpresentasikan oleh array bertipe char. Contoh pendeklarasian sekaligus inisialisasi string.
```C
#include <stdio.h>

int main () 
{  
	char str[] = "Halo"; 
	return 0;
}
```
Contoh di atas akan mendeklarasikan string bernama str dengan kapasitas 5 karakter, di mana `str[0] = 'H'`, `str[1] = 'a'`, `str[2] = 'l'`, `str[3] = 'o'`, dan `str[4] = '\0'`. Perhatikan bagaimana str[4] sama dengan karakter '\0' (karakter null), meskipun dalam string literal str tidak ada karakter seperti itu. Dalam C, karakter null digunakan untuk menandai akhir string .

Sedangkan untuk deklarasi saja tanpa inisialisasi kita harus menyertakan ukuran stringnya seperti berikut :
```C
#include <stdio.h>

int main () {
  char array[10];
  
  return 0;
}
```
Contoh di atas akan mendeklarasikan sebuah string yang disebut array yang dapat berisi maksimal 10 karakter, diindeks 0 hingga 9, termasuk karakter null di akhir.

## 2.2. Operasi Dasar String

Dalam pemrograman C, ada beberapa operasi dasar yang dapat dilakukan pada string, termasuk input, output, dan manipulasi. Operasi input menggunakan fungsi `scanf()` untuk membaca string dari pengguna atau file, sementara operasi output menggunakan fungsi `printf()` untuk menampilkan string ke layar. Untuk manipulasi string, terdapat fungsi-fungsi seperti `strcpy()`, `strcat()`, `strlen()`, `strcmp()`, dan fungsi-fungsi lainnya untuk menyalin, menggabungkan, menghitung panjang, membandingkan, dan mencari karakter atau substring dalam string. 

### A. Input dan Output

Seperti variable pada umumnya string juga dapat menerima input dari user dan dapat dicetak. Untuk menerima input string dari user, kita dapat menggunakan `scanf` atau `gets`. Perintah `scanf` akan membaca inputan string dari user dan berhenti ketika ada whitespace ataupun interupsi dari pengguna. Sedangkan `gets` akan membaca satu baris kumpulan karakter hingga enter atau interupsi dari pengguna.

Berikut adalah contoh penerimaan input dengan `scanf` serta menampilkan outputnya:
```C
#include <stdio.h>

int main () {
  
	char arr[10];
		scanf("%s", arr);
		printf("%s\n", arr);
	return 0;

}
```
Berikut adalah contoh penerimaan input dengan `gets` serta menampilkan outputnya:
```C
#include <stdio.h>

int main () {
  
	char arr[100];
		gets(arr);
		printf("%s\n", arr);
        return 0;

}
```
Selain itu perintah `gets` juga dapat digantikan dengan `scanf` dengan format seperti berikut:
```C
#include <stdio.h>

int main(){
    char arr[100];
    scanf ("%[^\n]", arr);
    printf("%s\n",arr);
    return 0;
}
```



### B. Operasi dengan `string.h`

Dalam C, ada pustaka yang dibuat untuk mengakomodasi pengguna dalam pemrosesan string. Pustaka tersebut disimpan dalam berkas header <string.h>. Jadi, untuk mengakses pustaka tersebut, kita perlu menambahkan praprosesor:

```
#include <string.h>
```

Berikut ini adalah fungsi-fungsi yang ada di `string.h`, dikelompokkan menurut fungsinya dalam pemrosesan string (diambil dari [www.cplusplus.com](http://www.cplusplus.com/) ):

* Penyalinan
  * `memcpy`(Salin blok memori)
  * `memmove`(Pindahkan blok memori)
  * `strcpy`(Salin string)
  * `strncpy`(Salin karakter dari string)
* Rangkaian
  * `strcat`(Menggabungkan string)
  * `strncat`(Tambahkan karakter dari string)
* Perbandingan
  * `memcmp`(Bandingkan dua blok memori)
  * `strcmp`(Bandingkan dua string)
  * `strcoll`(Bandingkan dua string menggunakan lokal)
  * `strncmp`(Bandingkan karakter dua string)
  * `strxfrm`(Ubah string menggunakan lokal)
* Mencari
  * `memchr`(Temukan karakter di blok memori)
  * `strchr`(Temukan kemunculan pertama karakter dalam string)
  * `strcspn`(Dapatkan rentang hingga karakter dalam string)
  * `strpbrk`(Temukan karakter dalam string)
  * `strrchr`(Temukan kemunculan terakhir karakter dalam string)
  * `strspn`(Dapatkan rentang set karakter dalam string)
  * `strstr`(Temukan sub-string)
  * `strtok`(Membagi string menjadi token)
* Lainnya
  * `memset`(Isi blok memori)
  * `strerror`(Dapatkan penunjuk ke string pesan kesalahan)
  * `strlen`(Dapatkan panjang string)

Berikut beberapa fungsi dan penjelasannya.

### `strcpy`
```C
char * strcpy ( char * destination, const char * source );
```
Fungsi `strcpy` ini digunakan untuk menyalin satu string ke string lain.

Contoh penggunaan:
```C
#include <stdio.h>
#include <string.h>

int main () {
  
	char a[] = "Halo";
	char b[10];
	
	// Copy string a to string b
	strcpy(b, a);
	
	printf("%s\n", b);
	
	return 0;

}
```

### `strcat`
```C
char * strcat ( char * destination, const char * source );
```
Fungsi `strcat` ini digunakan untuk menggabungkan string ke akhir string lainnya.

Contoh penggunaan:

```C
#include <stdio.h>
#include <string.h>

int main () {
  
	char a[] = "Halo";
	char b[] = " Kawan";
	char c[20];
	
	// Copy string a ke string b
	strcpy(c, a);
	
	// Tempelkan string b ke akhir string c
	strcat(c, b);
	
	printf("%s\n", c);
	
	return 0;

}
```
### `strcmp`
```C
int strcmp ( const char * str1, const char * str2 );
```
Fungsi `strcmp` ini digunakan untuk membandingkan string dengan string lainnya. Nilai yang dikembalikan oleh fungsi ini bisa berupa nilai negatif, 0, atau positif. Jika fungsi ini mengembalikan nilai negatif , maka `str1` memiliki urutan leksikografis yang lebih rendah daripada `str2` . Jika mengembalikan nilai positif , maka `str1` memiliki urutan leksikografis yang lebih besar. Jika mengembalikan 0 , maka `str1` sama dengan `str2`.

Contoh penggunaan:
```C
#include <stdio.h>
#include <string.h>

int main () {
  
    char a[] = "Halo";
	char b[] = "Hai";
	char c[] = "Halo";
	
	if(strcmp(a, b) == 0) printf("String a is the same as b\n");
	else printf("String a is not the same as b\n");
	
	if(strcmp(a, c) == 0) printf("String a is the same as c\n");
	else printf("String a is not the same as c\n");
	
	return 0;

}
```

### `strlen`
```C
size_t strlen ( const char * str );
```
Fungsi `strlen` ini digunakan untuk mendapatkan panjang suatu string.

Contoh penggunaan:
```C
#include <stdio.h>
#include <string.h>

int main () {
  
	char a[] = "Halo";
	
	printf("The length of string a is %d\n", strlen(a));
	
	return 0;

}
```


# 3. Fungsi
### A. Pengenalan Fungsi
Fungsi adalah sebuah kumpulan statement untuk melakukan tugas spesifik, yang bisa membutuhkan input ataupun tidak, untuk menghasilkan output yang sesuai.

Secara umum, fungsi dibedakan menjadi dua, yakni fungsi *Standard Library* dan fungsi yang dibuat pengguna. Fungsi *Standard Library* adalah fungsi bawaan yang telah disertakan dalam library standar, misal fungsi `printf()`, `scanf()` yang ada di dalam *library* <stdio.h>. Sedangkan fungsi yang dibuat oleh pengguna *(user-defined)* adalah fungsi yang sengaja dibuat oleh pengguna untuk memenuhi keperluan pengguna dalam membuat program.

### B. Tujuan Fungsi
Tujuan dibuatnya fungsi secara umum adalah untuk membuat program menjadi lebih modular. Fungsi digunakan ketika ingin menjalankan serangkaian perintah secara berulang kali, terkadang dengan input yang berbeda, dengan tujuan **tidak mengulang penulisan kode berkali-kali**, serta apabila nantinya program mengalami bug akan mempermudah proses perbaikan.

## 3.1. Deklarasi Fungsi

### A. Pendefinisian Fungsi dan Pemanggilan Fungsi
Sebelum fungsi dapat digunakan dan bisa dipanggil, perlu dilakukan pendefinisan terlebih dahulu. Pendefinisian ditujukan untuk mendefinisikan apa yang fungsi tersebut lakukan ketika fungsi tersebut dipanggil.

Untuk memanggil fungsi, dilakukan dengan menulis nama fungsinya diikuti dengan tanda (). Apabila fungsi tersebut memiliki parameter maka di dalam tanda () dituliskan nilai/variabel/objek untuk dijadikan yang kita sebut dengan argumen dan dipisahkan tiap argumen dengan operator ,. Argumen-argumen yang dimasukkan harus sesuai dengan tipe data parameter fungsinya (**Parameter** akan dibahas setelah ini).

Berikut adalah sintaks untuk melakukan pendefinisan fungsi:
```
<return_type> <nama_fungsi>(<parameter1>, <parameter2>, ...)
{
    statement;
    statement;
    ...
    ...
    ...
}
```
Kemudian dibawah ini adalah salah satu  contoh deklarasi fungsi, serta bagaimana kita dapat memanggil fungsi tersebut ke dalam `main()`

```C
void cetak()
{
    printf("Aku Sebuah Fungsi\n");
}
 
int main()
{
    cetak();
    return 0;
}
```

### B. Prototype Fungsi
Selain menggunakan pendefisian langsung seperti cara sebelumnya, fungsi juga dapat dibuat dengan prototipe. **Prototipe fungsi** (atau biasa disebut *interface* fungsi) adalah deklarasi dari sebuah fungsi tanpa definisinya. Deklarasi sebuah fungsi berisi return type, nama fungsi, dan parameter yang terlibat. Dan biasanya dipakai jika kita ingin agar fungsi `main()` selalu diatas demi mudahnya debugging/troubleshooting.

Untuk menuliskan prototipe fungsi, sintaksnya sebagai berikut:
```
// Deklarasi
<return_type> <nama_fungsi>(<parameter1>, <parameter2>, ...);
```

Contoh kode program menggunakan prototipe fungsi adalah sebagai berikut (prototipe ada diatas `main()` dan `main()` ada diatas fungsi fungsi yang sudah di prototipe:

```C
// Prototipe Fungsi
void cetak();
 
int main()
{
    cetak();
    return 0;
}
 
// Definisi Fungsi cetak()
void cetak()
{
    printf("Aku Sebuah Fungsi\n");
}
```

## 3.2. Parameter dan Return Values

### A. Parameter Fungsi

Parameter pada fungsi bersifat layaknya input yang diberikan kepada sebuah fungsi. Jumlah parameter pada sebuah fungsi bisa dibuat sebanyak-banyaknya sesuai kebutuhan.

Penulisan parameter fungsi sama dengan pendefinisian variabel dan tiap parameter dipisahkan oleh operator (,).

```
<tipe_data> <nama_parameter_1> , <tipe_data> <nama_parameter_2>, ...
```
Contoh penggunaannya dalam pemrograman adalah sebagai berikut:
```C
#include <stdio.h>

void cetak(char str[]) {
    printf("%s\n", str);
}

void jumlah(int a, int b) {
    int hasil = a + b;
    printf("%d\n", hasil);
}

int main() {
    // Contoh penggunaan fungsi cetak
    cetak("Hello, World!");

    // Contoh penggunaan fungsi jumlah
    jumlah(5, 7);

    return 0;
}
```
Dalam kode diatas ketika fungsi `cetak()` dipanggil di `main()` dengan parameter "Hello, World!" maka fungsi `cetak()` akan mengambil hasil passing-nya dan mencetaknya menggunakan `printf()`. Lalu ketika fungsi `jumlah()` dipanggil dengan parameter 5,7 maka fungsi `jumlah()` akan menjumlahkan kedua angka itu lalu mencetak hasil penjumlahannya.

### B. Return Values

Jika kita menginginkan fungsi yang kita jalankan menghasilkan sebuah nilai atau sederhananya menghasilkan sebuah output, kita bisa menambahkan keyword `return` dan mendefinisikan return type dari fungsi tersebut. Fungsi yang memiliki return type bukan `void` pasti memiliki *return value*. Nilai yang dikembalikan oleh fungsi tersebut memiliki tipe data yang bersesuaian dengan return type-nya.

Saat menemui statement `return` pada fungsi, maka fungsi tersebut akan berhenti dari titik dimana `return` tersebut terdapat, kemudian kembali ke bagian kode yang memanggil fungsi tersebut.

Misal kita ingin mendapatkan hasil dari penjumlahan dua bilangan menggunakan fungsi bernama `jumlah()`.
```C
#include <stdio.h>
 
int jumlah(int a, int b);
 
int main()
{
    int x = 2, y = 3, hasil;
    hasil = jumlah(x, y);
    printf("%d\n", hasil);
    return 0;
}
 
int jumlah(int a, int b)
{
    int hasil = a;
    hasil += b;
    return hasil;
}
```
Dalam kode diatas fungsi `main()` melakukan passing parameter ke fungsi `jumlah()' kemudian setelah adanya operasi arimatik di `jumlah()` nilai `hasil` akan di `return` ke `main()` dan disimpan pada variable `hasil` yang ada di `main()` langkah selanjutnya adalah mencetak value yang sudah disimpan tadi di fungsi `main()` juga.

## 3.3. Fungsi Rekursi

### A. Pengenalan Rekursi
Rekursi merujuk kepada definisi suatu hal yang dilakukan secara berulang-ulang.

![This is an alt text.](https://camo.githubusercontent.com/5a6b3a57236833b3e568d8a38d6b150e26620aa31e96c4087b9f3916df351da1/68747470733a2f2f6d69726f2e6d656469756d2e636f6d2f6d61782f3731392f312a79332d374468314449736d355574394f5a6a6d5854672e6a706567 "rek")

Gambar diatas juga merupakan salah satu representasi definisi dari rekursi. Di dalam dunia pemrograman istilah rekursi digunakan untuk menggambarkan fungsi yang bersifat rekursif.

Fungsi yang bersifat rekursif adalah fungsi yang memanggil dirinya sendiri didalam fungsi tersebut. Perhatikan contoh program di bawah:
```C
#include <stdio.h>
 
void rekursi(int n)
{
    printf("%d\n", n);
    rekursi(n+1);       // memanggil dirinya sendiri
}
 
int main()
{
    rekursi(1);
    return 0;
}
```
Fungsi `rekursi()` merupakan fungsi yang bersifat rekursif karena didalamnya memanggil fungsi `rekursi()` itu sendiri.

### B. Recursive Case dan Base Case
Program sebelumnya akan terus mencetak tanpa henti karena fungsi tersebut tidak tahu kapan dirinya harus berhenti untuk memanggil dirinya sendiri. Karena dari itu kita perlu base case pada sebuah fungsi rekursif.

*Base Case* adalah sebuah kasus atau kondisi yang kita berikan kepada sebuah fungsi rekursif untuk berhenti memanggil dirinya lagi atau disebut juga terminating condition.

*Recursive Case* adalah kasus dimana sebuah fungsi diharuskan untuk memanggil dirinya sendiri, dalam kata lain sebuah fungsi tersebut belum mencapai base case-nya.

Kita ambil contoh fungsi rekursif untuk memangkatkan suatu bilangan bulat. Didefinisikan perpangkatan sebuah bilangan a pangkat m sebagai `power(a, m)`, berarti dapat dituliskan:

$power(a, m)=a\times a\times a\times \cdots (m-kali)$

Atau dapat didefinisikan sebagai fungsi rekursif:

$power(a, m)=a\times power(a,m-1)$

Dengan base case-nya adalah:

$power(a, 0)= 1$

Dapat diperhatikan bahwa base case dari fungsi `power(a, m)` adalah ketika `power(a, 0)` yang menghasilkan 1. Ketika sudah mencapai *base case*, maka **tidak perlu melakukan pemanggilan fungsi itu lagi**.
```C
#include <stdio.h>
 
int power(int a, int m)
{
    if (m == 0) return 1;       // base case
    return (a * power(a, m-1)); // recursive case
}
 
int main()
{
    printf("%d\n", power(2,3));
    return 0;
}
```
Dalam kode diatas ketika ingin mengetahui alurnya adalah sebagai berikut:
1. Program mulai di fungsi `main()`.
2. Panggil `power(2, 3)`:
  * Karena m = 3 bukan 0, lanjut ke kasus rekursif → hitung 2 * `power(2, 2)`.
3. Panggil `power(2, 2)`:
  * Karena m = 2 bukan 0, lanjut → hitung 2 * `power(2, 1)`.
4. Panggil `power(2, 1)`:
  * Karena m = 1 bukan 0, lanjut → hitung 2 * `power(2, 0)`.
5. Panggil `power(2, 0)`:
  * Karena m = 0, base case tercapai → kembalikan 1.
6. Kembali ke tumpukan rekursi (call stack):
  * `power(2, 1)` mengembalikan 2 * 1 = 2.
  * `power(2, 2)` mengembalikan 2 * 2 = 4.
  * `power(2, 3)` mengembalikan 2 * 4 = 8.

Fungsi `main()` mencetak 8 ke layar.

Contoh lain yang sering ditemui dan dapat diselesaikan dengan fungsi rekursif ini adalah Barisan bilangan *Fibbonacci* :
```C
#include <stdio.h>

// Fungsi rekursif untuk menghitung suku ke-n dari deret Fibonacci
int fibonacci(int n) {
  if (n <= 1) {
    return n; // Kasus dasar: F(0) = 0, F(1) = 1
  } else {
    return fibonacci(n - 1) + fibonacci(n - 2); // Panggil dirinya sendiri dengan n-1 dan n-2
  }
}

int main() {
  int n;
  printf("Masukkan jumlah suku deret Fibonacci yang ingin ditampilkan: ");
  scanf("%d", &n);

  if (n <= 0) {
    printf("Jumlah suku harus positif.\n");
    return 1;
  }

  printf("Deret Fibonacci: ");
  for (int i = 0; i < n; i++) {
    printf("%d ", fibonacci(i));
  }
  printf("\n");

  return 0;
}
```