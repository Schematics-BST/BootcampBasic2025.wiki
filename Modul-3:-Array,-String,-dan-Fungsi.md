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