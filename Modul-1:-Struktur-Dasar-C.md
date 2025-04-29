## Daftar Isi

1. [Struktur Umum](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#1-struktur-umum)
    1. [Contoh Program : "Hello World"](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#11-contoh-program--hello-world)
    2. [Struktur Program](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#12-struktur-program)
    3. [Komentar](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#13-komentar)
2. [Keyword](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#2-keyword)
3. [Identifier dan Variabel](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#3-identifier-dan-variabel)
    1. [Deklarasi dan Definisi Variabel](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#31-deklarasi-dan-definisi-variabel)
    2. [Pengisian Nilai pada Variabel](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#32-pengisian-nilai-variabel)
    3. [Inisialisasi Variabel](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#33-inisialisasi-variabel)
4. [Konstanta dan Literal](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#4-konstanta-dan-literal)
    1. [Bilangan Bulat dan Bilangan Real (Float)](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#41-bilangan-bulat-dan-bilangan-real)
    2. [Karakter](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#42-karakter)
    2. [String](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#43-string)
    4. [Mendefinisikan Variabel Konstan](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#44-mendefinisikan-variabel-konstanta)
5. [Input dan Output Dasar](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#5-input-dan-output-dasar)
    1. [Input](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#51-input)
    2. [Output](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#52-output)
6. [Operator](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#6-operator)
    1. [Operator Aritmatika](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#61-operator-aritmatika)
    2. [Operator Assignment](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#62-operator-assignment)
    3. [Operator Relasional](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#63-operator-relasional)
    4. [Operator Logika](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#64-operator-logika)
    5. [Operator Bitwise](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#65-operator-bitwise)
    6. [Operator Increment dan Decrement](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-1%3A-Struktur-Dasar-C/_edit#66-operator-increment-dan-decrement)

# 1. Struktur Umum
## 1.1. Contoh Program : "Hello World"  
Mari kita awali dengan membuat program paling sederhana dalam bahasa C, yaitu menampilkan "Hello World".  
```c
#include <stdio.h>  

int main()
{
    printf("Hello World\n");  
    return 0;  
}  
```

## 1.2. Struktur Program
### A. Header File  
Baris pertama disebut sebagai _preprocessor directive_. Dalam hal ini, yang dipakai adalah `#include` yang menyertakan file header `<stdio.h>`. File header ini merupakan **library** bawaan yang berisi fungsi-fungsi penting yang diperlukan oleh program. Berdasarkan kode sebelumnya, jika tidak menggunakan library `<stdio.h>`, maka kalimat **Hello World** tidak akan bisa dicetak karena `printf()` tidak dipahami oleh compiler.  

### B. Fungsi main()  
Merupakan fungsi utama yang harus ada dan dijalankan pertama kali. Pada kode sebelumnya, fungsi `main()` ditunjukkan pada baris ketiga sampai enam.  
```c
int main()
{
    printf("Hello, world!\n");  
    return 0;  
}
```  
* Baris ketiga menunjukkan nama dari fungsi dan **tipe return** (pengembalian) dari fungsi tersebut. Dalam hal ini, `int` merupakan tipe return yang dihasilkan oleh fungsi `main()`. Selain itu, terdapat `{` yang menandakan pembuka dari fungsi `main()`.  
* Baris keempat sampai enam merupakan **tubuh** dari fungsi `main()` yang memerintahkan untuk mencetak **"Hello World"** menggunakan fungsi `printf()` dan return 0. Terakhir, jangan lupa tutup bracket dengan `}` untuk menunjukkan akhir dari fungsi `main()`.  

### C. Whitespace  
Dapat diperhatikan pada kode sebelumnya bahwa baris kedua **kosong** (tidak terdapat karakter apapun). Hal ini disebut sebagai **whitespace** yang biasanya ditujukan agar kode lebih mudah dibaca (tertata). Terdapa tiga jenis whitespace :  
* **Space (spasi)**  
Marupakan karakter kosong biasa hasil dari menekan tombol spasi sekali. Fungsinya memisahkan token/elemen dalam kode. Misal pada baris ketiga yang memisahkan `int` dan `main`.  
* **Tab (tabulasi)**  
Biasanya ditulis dengan `\t` dan digunakan untuk indentasi (perataan blok kode) sehingga kode lebih terstruktur dan mudah dibaca. Contohnya penulisan `printf()` dan `return` yang menjorok ke dalam.  
* **New line (baris baru)**  
Merupakan hasil dari menekan tombol `enter` atau biasa ditulis `\n`. Dalam hal ini ditunjukkan pada baris kedua dan keempat.  

### D. Statement  
```c
printf("Hello, world!\n");  
return 0;  
```  
Terdapat dua jenis statement yang ditunjukkan pada kode sebelumnya, yaitu di baris 4 dan 5. Sebagian besar statement diakhiri oleh tanda baca titik-koma (`;`).
* Statement pada baris 4, menginstruksikan program untuk memanggil fungsi `printf()` yang terdapat pada library header `<stdio.h>` dan digunakan untuk mencetak output pada layar. Dalam hal ini, yang dicetak adalah **"Hello World\n"**. Tanda `\n` sendiri berperan sebagai new line.  
* Statement baris 5, disebut _return statement_. Perintah `return 0` sendiri berguna untuk mengakhiri program dan menandakan bahwa program berhasil dieksekusi.  

## 1.3. Komentar  
Komentar atau yang biasa disebut _comment_ merupakan bagian dari program yang **tidak akan dieksekusi**. Digunakan untuk mendeskripsikan program yang sedang dibuat agar bisa dipahami oleh programmer lainnya. Terdapat 2 jenis :  
* **Komentar Single-Line**  
```c  
// Ini adalah komentar single-line

// Fungsi untuk mencetak ke layar   
printf("Hello World\n");  
```  
Digunakan apabila hanya satu baris (_line_) yang tidak dieksekusi. Komentar ini diawali dengan simbol `//`. Semua karakter pada satu baris di belakang `//` akan diabaikan.  
* **Komentar Multi-Line**  
```c  
/* 
Ini adalah komentar multi-line
Semua yang berada di sini akan
diabaikan
*/
```  
Komentar ini berkebalikan dengan single-line, yaitu dapat bekerja pada lebih dari satu baris sehingga lebih efisien saat menulis banyak komentar. Pasangan simbol `/* ... */` digunakan untuk mengabaikan semua karakter di antara kedua simbol tersebut.

# 2. Keyword  
Keyword merupakan **kata khusus yang telah dipesan** (_reserved_) pada bahasa pemrograman. Kata-kata tersebut mempunyai makna sendiri bagi compiler dan menjadi bagian dari sintaks sehingga tidak dapat digunakan sebagai identifier. Berikut daftar keyword pada bahasa C :  

| Keyword   | Deskripsi |
|-----------|-----------|
| `auto`    | Menyatakan variabel lokal dengan penyimpanan otomatis (default di dalam fungsi) |
| `break`   | Keluar dari sebuah perulangan atau blok `switch` |
| `case`    | Menandai blok kode dalam pernyataan `switch` |
| `char`    | Tipe data untuk menyimpan satu karakter |
| `const`   | Menetapkan variabel atau parameter sebagai konstan (tidak bisa diubah) |
| `continue`| Melanjutkan ke iterasi berikutnya dalam sebuah perulangan |
| `default` | Menentukan blok kode default dalam `switch` jika tidak ada `case` yang cocok |
| `do`      | Digunakan bersama `while` untuk membuat perulangan do/while |
| `double`  | Tipe data floating point berdurasi ganda (biasanya 64 bit), bisa menyimpan angka pecahan |
| `else`    | Digunakan dalam pernyataan kondisional `if` |
| `enum`    | Mendeklarasikan tipe data enumerasi |
| `float`   | Tipe data floating point (biasanya 32 bit), bisa menyimpan angka pecahan |
| `for`     | Membuat perulangan `for` |
| `goto`    | Melompat ke baris kode yang ditandai label tertentu |
| `if`      | Membuat pernyataan kondisional |
| `int`     | Tipe data bilangan bulat (biasanya 32 bit) |
| `long`    | Menyatakan bilangan bulat berukuran minimal 32 bit (gunakan `long long` untuk memastikan 64 bit) |
| `return`  | Mengembalikan nilai dari suatu fungsi |
| `short`   | Mengurangi ukuran bilangan bulat menjadi 16 bit |
| `signed`  | Menyatakan bahwa `int` atau `char` bisa bernilai positif dan negatif (default-nya `int`) |
| `sizeof`  | Operator untuk mengetahui ukuran memori yang digunakan oleh variabel atau tipe data |
| `static`  | Menyatakan bahwa variabel dalam fungsi tetap menyimpan nilainya setelah fungsi selesai |
| `struct`  | Mendefinisikan sebuah struktur |
| `switch`  | Memilih salah satu dari banyak blok kode untuk dijalankan |
| `typedef` | Mendefinisikan alias (nama baru) untuk tipe data |
| `unsigned`| Menyatakan bahwa `int` atau `char` hanya menyimpan nilai positif (tanpa tanda), kapasitas ganda |
| `void`    | Menyatakan bahwa fungsi tidak mengembalikan nilai atau pointer tanpa tipe spesifik |
| `while`   | Membuat perulangan `while` |

# 3. Identifier dan Variabel  
### A. Identifier  
**Identifier** merujuk pada penamaan sebuah entitas, seperti pada variabel, funsi, struct, dan lainnya. Nama untuk identifier harus unik karena bersifat sebagai identitas sebuah entitas, sehingga tidak boleh ada dua entitas dengan nama identifier sama.  
Aturan penamaannya :  
* Identifier **bukan** merupakan keyword.  
* Hanya boleh terdiri dari huruf _lowercase, uppercase_, digit, dan simbol underscore (_).  
* Tidak boleh mengandung whitespace.  
* Harus dimulai dengan huruf atau simbol underscore. Tidak boleh dimulai dengan digit/angka.  
* Bersifat _case-sensitive_. Misal, `variable` berbeda dengan `VariaBle`.  

### B. Variabel  
![Ilustrasi Variabel](https://drive.google.com/uc?export=view&id=1GwEPnUCkPedzBAEkxTtyznLzxGTfvuBE)

**Variabel** adalah suatu tempat yang digunakan untuk menampung data atau nilai pada memori yang memiliki nilai yang dapat berubah-ubah selama program berjalan. Variabel menyimpan data/nilai dengan tipe data tertentu.  

## 3.1. Deklarasi dan Definisi Variabel  
Variabel sebelum dipakai harus dideklarasikan dan didefiniskan sebagai identitas untuk bisa dikenal. Perbedaan deklarasi dan definisi terletak pada penyimpana memorinya. Deklarasi akan memberi tahu compiler bahwa ada variabel dengan nama dan tipe data tertentu tetapi belum menyediakan memori untuk variabel tersebut (biasanya variabel tersebut ada di tempat lain). Sedangkan, definisi akan mengalokasikan memori saat variabel dinyatakan. Berikut sintaks untuk definisi :  
```  
<tipe_data> <identifier>  
```  
Misalnya, potongan kode ini mendeklarasikan variabel `x` yang bertipe data `int`. 
```
int x;
```  
Jika ingin mendeklarasikan lebih dari satu variabel dengan tipe data yang sama, gunakan operator (`,`).  
```
<tipe_data> <variabel1>, <variabel2>, ... dst;
```
Misal :  
```
int x, y, z;
```  

## 3.2. Pengisian Nilai Variabel  
Setelah dideklarasikan, variabel baru bisa diisi oleh sebuah nilai (_value_) dengan menggunakan operator _assignment_ (`=`).  
```
identifier_variabel = <nilai yang bersesuaian>
```  
Contoh :  
```
int x, y;
x = -5;
y = 10;
```  
Dalam hal ini, variabel x dan y akan mempunyai nilai masing-masing `-5` dan `10`.  

## 3.3. Inisialisasi Variabel  
**Inisialisasi variabel** adalah pendeklarasian dan pengisian nilai pada suatu variabel yang dilakukan dalam satu intruksi yang sama sekaligus. Inisialisasi berperan untuk memberikan nilai awal pada variabel tersebut.  
```
tipe_data identifier_variabel = <nilai yang bersesuaian>;
```
Contoh :  
```
int x = -5;
```  
Dalam hal ini, nilai `x` akan dideklarasikan sebagai `integer` dan nilai awalnya `-5`.  

# 4. Konstanta dan Literal  
**Konstanta** berarti suatu nilai yang tetap, tidak dapat berubah/diubah bahkan oleh program itu sendiri. **Literal** sendiri merupakan konstanta yang nilainya kita tulis secara eksplisit pada kode.  
| Jenis Literal        | Contoh                        | Tipe Default       |
|----------------------|-------------------------------|--------------------|
| **Bilangan bulat**    | `25`, `-100`, `0`, `300`       | `int`              |
| **Bilangan real (floating)** | `3.14`, `-45.67`, `0.001`, `1000.00` | `double`           |
| **Karakter**          | `'Z'`, `'9'`, `'!'`, `' '`     | `char`             |
| **String**            | `"Hello"`, `"123"`, `"world!"` | `const char[6]`    |  

## 4.1. Bilangan Bulat dan Bilangan Real  
Terdapat tiga cara untuk menuliskan literal dalam bilangan bulat, yaitu :  
* **Basis 10 (Desimal)**  
Ditulis seperti bilangan pada umumnya. Contohnya `500`, `-23`, dan lainnya.  
* **Basis 8 (Oktal)**  
Diawali dengan angka `0` yang kemudian diikuti dengan bilangan oktal. Contohnya `077`, `033`, `021`.  
* **Basis 16 (Heksadesimal)**  
Diawali dengan `0x` yang kemudian diikuti bilangan heksadesimal. Contohnya `0x7f`, `0x521`.
  
Sedangkan untuk literal yang menggunakan bilangan real (_floating_) dapat ditulis dengan menggunakan pemisah tanda titik (`.`) di antara bilangan bulat dan pecahannya. Contohnya, `2.341`, `-11.99`, `0.000112`.  

## 4.2. Karakter  
Literal jenis ini dapat ditulis dengan mengapitnya menggunakan tanda petik (`' ... '`). Misal karakter A ditulis sebagai `'A'`. Selain karakter biasa, ada juga karakter khusus yang memiliki fungsi khusus atau tidak dapat dituliskan secara langsung dalam bentuk aslinya yang disebut sebagai **escape sequence**. Berikut adalah beberapa escape sequence yang tersedia dalam C :  
| Escape Sequence | Karakter           |
|-----------------|--------------------|
| `\b`            | Backspace           |
| `\f`            | Form feed           |
| `\n`            | Newline (baris baru) |
| `\r`            | Return (kembali ke awal baris) |
| `\t`            | Tab horizontal      |
| `\v`            | Tab vertikal        |
| `\\`            | Backslash (`\`)     |
| `\'`            | Tanda petik tunggal (`'`) |
| `\"`            | Tanda petik dua (`"`) |
| `\?`            | Tanda tanya (`?`)    |
| `\0`            | Karakter null (`\0`) |  

## 4.3 String  
String digunakan untuk menyimpan **teks atau karakter**. Literal string diapit oleh tanda kutip (`" ... "`). Misalnya, `"Hello World"` pada `printf("Hello World")`. Bahasa C tidak memiliki tipe data string untuk membuat variabel string dengan mudah sehingga harus menggunakan array bertipe `char`.  

## 4.4. Mendefinisikan Variabel Konstanta  
Variabel dapat dibuat konstan nilainya agar tidak dapat berubah maupun diubah selama program berjalan dengan menggunakan dua cara :  
### A. Menggunakan Const  
Menambahkan keyword `const` saat pendefinisian variabel. Perlu diperhatikan bahwa definisi variabel konstan harus disertai inisialisasinya.
```c
const tipe_data nama_var = <nilai yang bersesuaian>
```  
Misalnya,  
```c  
const int    konstInt = 25;  
const double konstDouble = 25.88;  
```  
Segala bentuk perubahan yang dilakukan terhadap variabel konstan akan menyebabkan error.
```c
const int konstInt = 25;  
konsInt = 88// Error
```  

### B. Menggunakan #define
Cara lain dengan menggunakan _preprocessor directive_ `#define`.
```
#define nama <nilai yang bersesuaian>
```
Misalnya,  
```c
#define konstInt    25  
#define konstDouble 25.88  
  
int main()  
{  
    int    a = konstInt;  
    double b = konstDouble;  
}  
```  

# 5. Input dan Output Dasar  
Agar program menjadi interaktif, kita bisa membuatnya menerima input dari keyboard dan menampilkan output ke layar konsol. Untuk keperluan input dan output ini, kita menggunakan fungsi-fungsi yang disediakan dalam library `<stdio.h>` (standard input output).
## 5.1. Input  
Input atau masukan digunakan untuk **menerima data/nilai** dari user yang kemudian dimasukkan pada variabel untuk diproses. Untuk melakukan input dari keyboard, fungsi yang dipakai adalah `scanf()`. Kita menggunakan format specifier untuk menentukan jenis tipe data yang diinputkan, kemudian nilai input akan di-_assign_ pada variabel.  
```
scanf("<format string>", &var1, &var2, &var3, ... dst);
```
Contohnya, program di bawah ini akan menerima input berupa bilangan bulat (integer) yang disimpan pada variabel `n`, kemudian mencetak nilai variabel `n` dengan format `n bernilai = <nilai yang diinputkan>`.  
```c
#include <stdio.h>  
  
int main()   
{  
    int n;  
    scanf("%d", &n);  
    printf("n bernilai = %d", n);  
    return 0;  
} 
```  
Misalkan diinputkan `5`, maka outputnya akan menjadi :  
```
n bernilai = 5
```

## 5.2. Output  
### A. Fungsi `printf()` 
Untuk mencetak output pada layar, fungsi yang dipakai adalah `printf()`. Fungsi `printf()` dapat menerima string sebagai argumen. Dapat pula ditambahkan _escape sequence_ pada string. Misal :  
```c
#include <stdio.h>  
  
int main()   
{  
    printf("Ini adalah sebuah string\nAku adalah new-line\n\tAku adalah karakter \\tab");
    return 0;  
} 
```  
Outputnya,  
```
Ini adalah sebuah string
Aku adalah new-line
    Aku adalah karakter \\tab
```  
Memisahkan dua statement `printf()` pada baris berbeda bukan berarti akan mencetak pada baris berbeda juga. Contoh : 
```c
#include <stdio.h>  
  
int main()   
{  
    printf("Pikirmu aku akan");  
    printf("Berpindah baris?");  
    return 0;  
}  
```
Output :  
```
Pikirmu aku akanBerpindah baris?
```  

### B. Output dengan Format Specifier   
Untuk menampilkan nilai sebuah variabel, kita perlu memberikan argumen tambahan pada fungsi `printf()`. Argumen pertama dari `printf()` selalu berupa `string`. Jika ingin mencetak nilai variabel, kita bisa menambahkannya sebagai argumen kedua, ketiga, dan seterusnya dengan menggunakan **format specifier**. Setiap tipe data memiliki format specifiernya sendiri.  
``` 
printf(“<format string>”, var1, var2, var3, ... dst);
```
Misalnya, kita mempunyai dua variabel bertipe `int` dan `char` yakni `a = 5` dan `b = ‘Y’`. Kita hendak mencetak nilai dari a dan b dipisahkan oleh spasi, maka programnya seperti ini :  
```c
#include <stdio.h>  
  
int main()   
{  
    int  a = 5;  
    char b = 'Y';  
    printf("%d %c", a, b);  
    return 0;  
}
```
Output 
```
5 Y
```
Ilustrasinya seperti ini :  
![Ilustrasi Output](https://drive.google.com/uc?export=view&id=13moUZgVYeoXv5o2NQfn2t0w6Xt93jqvG)  
Dengan menggunakan format specifier yang sesuai dengan tipe data, kita bisa mencetak nilai dari variabel tersebut.
* Fungsi `printf()` di atas akan mencetak sebuah `string` yang berisi nilai dari dua variabel, di mana terdapat dua format specifier yang dipisahkan oleh spasi.
* **Format specifier pertama** merupakan milik tipe data `int` dan akan menampilkan nilai dari variabel pertama, yaitu `a`.
* **Format specifier kedua** untuk tipe data `char`, yang akan mencetak nilai dari variabel kedua, yaitu `b`.  
* Setiap format specifier akan mencocokkan dirinya dengan satu variabel, secara berurutan. Sehingga, kita bisa menuliskan beberapa format specifier di dalam string untuk mencetak banyak nilai sekaligus.
Misalnya :  
```c
printf("Nilai dari a = %d, dan b = '%c'", a, b);    
```
Output 
```
Nilai dari a = 5, dan b = ‘Y’
```

# 6. Operator  
**Operator** sendiri berarti sesuatu yang dapat melakukan operasi pada operan (variabel/nilai). Jenis-jenis operator diantaranya : 

## 6.1. Operator Aritmatika  
Aritmatika sendiri berarti **operasi matematika**, contohnya seperti penambahan, pengurangan, perkalian, pembagian, dan lainnya. Simbol-simbol yang digunakan dalam operator ini sebagai berikut.
| Simbol | Operasi                                | 
|--------|----------------------------------------|
| `+`    | Penjumlahan pada dua operan             |
| `-`    | Pengurangan pada dua operan             |
| `*`    | Perkalian pada dua operan               |
| `/`    | Pembagian pada dua operan               |
| `%`    | Menghitung sisa pembagian dua operan (modulo) |  

Contoh :  
```c
#include <stdio.h>

int main(){
    int a = 10;
    int b = 5;

    printf("Hasil a + b: %d\n", a + b);
    printf("Hasil a - b: %d\n", a - b);
    printf("Hasil a * b: %d\n", a * b);
    printf("Hasil a / b: %d\n", a / b);
    printf("Hasil a % b: %d\n", a % b);

}
```  
Output :  
```c
Hasil a + b: 15
Hasil a - b: 5
Hasil a * b: 50
Hasil a / b: 2
Hasil a b: 0
```

## 6.2. Operator Assignment  
Digunakan untuk melakukan **pengisian** (_assign_) sebuah nilai ke variabel. Simbol yang digunakan adalah tanda sama dengan (`=`).
Misalnya :  
```c
#include <stdio.h>

int main(){
    int x, y;  
    x = 2;  
    y = 3;  
    x = x + y;  
    y = x + x; 
    printf("Nilai x baru : %d\n", x);
    printf("Nilai y baru : %d\n", y);
} 
```
Output :  
```
Nilai x baru : 5
Nilai y baru : 10
```

## 6.3. Operator Relasional  
Operator ini digunakan untuk **memeriksa relasi dan membandingkan nilai** dari dua operan. Jika benar akan menghasilkan nilai `TRUE` (direpresentasikan dengan angka `1`) dan jika salah akan menghasilkan `FALSE` (`0`).  
| Operator                 | Simbol | Keterangan |
|---------------------------|--------|------------|
| Sama dengan               | `==`   | Memeriksa apakah kedua operan memiliki nilai yang sama. |
| Tidak sama dengan         | `!=`   | Memeriksa apakah kedua operan memiliki nilai yang tidak sama. |
| Lebih besar               | `>`    | Membandingkan apakah operan pertama lebih besar nilainya dari operan kedua. |
| Lebih kecil               | `<`    | Membandingkan apakah operan pertama lebih kecil nilainya dari operan kedua. |
| Lebih besar sama dengan   | `>=`   | Membandingkan apakah operan pertama lebih besar atau sama nilainya dari operan kedua. |
| Lebih kecil sama dengan   | `<=`   | Membandingkan apakah operan pertama lebih kecil atau sama nilainya dari operan kedua. |  

Contoh :  
```c
#include <stdio.h>

int main(){
    int a = 4;
    int b = 3;

    printf("a == b = %d\n", a == b);
    printf("a != b = %d\n", a != b);
    printf("a > b = %d\n", a > b);
    printf("a < b = %d\n", a < b);
    printf("a >= b = %d\n", a >= b);
    printf("a <= b = %d\n", a <= b); 
}
```
Output :  
```c
a == b = 0 // 4 = 3 (salah)
a != b = 1 // 4 ≠ 3 (benar)
a > b = 1 // 4 > 3 (benar)
a < b = 0 // 4 < 3 (salah)
a >= b = 1 //4 ≥ 3 (benar)
a <= b = 0 // 4 ≤ 3 (salah)
```  

## 6.4. Operator Logika  
Digunakan untuk **tes kondisi/ekspresi** apakah kondisi tersebut benar atau salah. Hanya akan menghasilkan nilai `TRUE` yang direpresentasikan dengan angka `1` jika benar dan `FALSE` oleh angka `0` jika salah. Operator-operator logika diantaranya sebagai berikut : 
| Operator      | Simbol | Keterangan |
|---------------|--------|------------|
| Logical NOT   | `!`    | Operator NOT digunakan untuk membalikkan kondisi, `TRUE` menjadi `FALSE` dan `FALSE` menjadi `TRUE`. |
| Logical AND   | `&&`   | Operator AND menghasilkan nilai `TRUE` jika **kedua** operan mempunyai nilai `TRUE`. |
| Logical OR    | `\|\|`   | Operator OR menghasilkan nilai `TRUE` jika **salah satu** operan mempunyai nilai `TRUE`. |  
Umumnya, operator ini digunakan bersamaan dengan operator relasional untuk melakukan tes pada ekspresi yang berhubungan dengan kebenaran suatu kondisi. Biasanya sering dipakai untuk percabangan.  
Contoh : 
```c
#include <stdio.h>

int main(){
    int a = 1; // true
    int b = 0; // false

    // logika NOT
    printf("!a = %d\n", !a);

    // logika AND
    printf("a && b = %d\n", a && b);

    // logika OR
    printf("a || b = %d\n", a || b);    
}
```
Output : 
```
!a = 0 
a && b = 0
a || b = 1
```

## 6.5. Operator Bitwise 
Digunakan untuk melakukan operasi pada dua operan dalam skala binary (basis 2). Di bawah ini adalah tabel perbedaan cara kerja operator bitwise :  
| Operator       | Simbol | Keterangan |
|----------------|--------|------------|
| AND            | `&`    | Mengevaluasi bit dari dua operan. Menghasilkan `1` apabila keduanya `1`, jika tidak menghasilkan `0`. |
| OR             | `\|`    | Mengevaluasi bit dari dua operan. Menghasilkan `1` apabila salah satu bit bernilai `1`, jika keduanya `0` maka hasil `0`. |
| XOR            | `^`    | Mengevaluasi bit dari dua operan. Menghasilkan `1` apabila bit pada kedua operan berbeda, `0` jika sama. |
| COMPLEMENT     | `~`    | Membalik semua nilai bit, dari `1` menjadi `0` dan `0` menjadi `1`. |
| SHIFT LEFT     | `<<`   | Menggeser bit ke kiri sebanyak `n` (operan kedua). |
| SHIFT RIGHT    | `>>`   | Menggeser bit ke kanan sebanyak `n` (operan kedua). |  

Contoh :  
```c
#include <stdio.h>

int main()
{
    int a = 5, b = 9;
    printf("a = %d, b = %d\n", a, b);

    printf("a & b = %d\n", a & b);
    printf("a | b = %d\n", a | b);
    printf("a ^ b = %d\n", a ^ b);
    printf("~a = %d\n", a = ~a);
    printf("b << 1 = %d\n", b << 1);
    printf("b >> 1 = %d\n", b >> 1);

    return 0;
}
```  
Output :  
```
a = 5, b = 9
a & b = 1
a | b = 13
a ^ b = 12
~a = -6
b << 1 = 18
b >> 1 = 4
```
**Penggunaan tiap operator bitwise :**  
* Bitwise AND
```
 5 = (0101)
 9 = (1001)
------------ &
 1 = (0001)
```
* Bitwise OR
```
 5 = (0101)
 9 = (1001)
------------ |
13 = (1101)
```
* Bitwise XOR
```
 5 = (0101)
 9 = (1001)
------------ ^
12 = (1100)
```
* Bitwise COMPLEMENT
```
 5 = (0101)
~5 = (1010) = -6 
```
* Bitwise SHIFT LEFT
```
     9 = (01001)
9 << 1 = (10010) = 18
```
* Bitwise SHIFT RIGHT
```
     9 = (01001)
9 >> 1 = (00100) = 4
```
## 6.6. Operator Increment dan Decrement
**Increment (++)** bertugas untuk menambah nilai dari suatu variabel sebanyak satu. Kebalikannya, **decrement (--)** bertugas untuk mengurangkan nilai variabel sebanyak satu. Terdapat dua cara penggunaanya : 
### A. Prefix  
Dengan cara meletakkan operator increment atau decrement di depan nama variabel. Cara kerjanya adalah menambah atau mengurangi nilai variabel sebanyak satu terlebih dahulu sebelum operan tersebut digunakan pada operasi lainnya pada sekuens instruksi yang sama. Misalnya : 
```c
int a, b;
a = 5;
b = ++a; // Nilai b sekarang adalah 6
a = --b; // Nilai a sekarang adalah 5
```
Dalam hal ini, instruksi `b = ++a` akan menyebabkan nilai `a` ditambahkan satu terlebih dahulu baru nilainya di-_assign_ ke variabel `b`.

### B. Postfix  
Postfix dapat dilakukan dengan meletakkan operator increment atau decrement di belakang nama variabel. Cara kerjanya, nilai variabel akan ditambah satu setelah operan digunakan pada operasi lainnya pada sekuens instruksi yang sama. Misalnya :  
```c
int a, b;
a = 5;
b = a++; // Nilai b sekarang adalah 5
a = b--; // Nilai a sekarang adalah 5
```
Dalam hal ini, instruksi `b = a++` akan menyebabkan nilai `a` di-_assign_ dahulu ke variabel `b`, kemudian baru ditambahkan satu. Akibatnya, variabel `b` akan mendapat nilai dari `a` sebelum terjadi penambahan.

