## Daftar Isi

1. Struktur Umum
    1. Contoh Program : "Hello World"
    2. Struktur Program
    3. Komentar
2. Keyword
3. Identifier dan Variabel
    1. Deklarasi dan Definisi Variabel
    2. Pengisian Nilai pada Variabel
    3. Inisialisasi Variabel 
4. Konstanta dan Literal
    1. Bilangan Bulat dan Bilangan Real (Float)
    2. Karakter
    2. String
    4. Mendefinisikan Variabel Konstan
5. Input dan Output
    1. Input
    2. Output
6. Operator
    1. Operator Aritmatika
    2. Operator Assignment
    3. Operator Relasional
    4. Operator Logika
    5. Operator Bitwise
    6. Operator Increment dan Decrement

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
***Inisialisasi variabel*** adalah pendeklarasian dan pengisian nilai pada suatu variabel yang dilakukan dalam satu intruksi yang sama sekaligus. Inisialisasi berperan untuk memberikan nilai awal pada variabel tersebut.  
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
*Pada bagian ini jelaskanlah string secara singkat dan berikanlah contoh sederhana implementasinya (contoh: string "hello world' pada printf("hello world")* 
## 4.4. Mendefinisikan Variabel Konstanta  
Variabel dapat dibuat konstan nilainya agar tidak dapat berubah maupun diubah selama program berjalan dengan menggunakan dua cara :  
* **Menggunakan Const**  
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

* **Menggunakan #define**  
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
*Jelaskanlah apa itu Input dan Output dalam pemrograman C*
## 5.1. Input
*Jelaskanlah Input menggunakan scanf() dan berikanlah contoh program menggunakan scanf()*
## 5.2. Output
*Jelaskanlah Output menggunakan printf() dan berikanlah contoh program menggunakan printf()*

# 6. Operator
*Jelaskanlah apa itu Operator, pada semua subbab dibawah berikanlah penjelasan jenis operator dan berikanlah contoh*
## 6.1. Operator Aritmatika  
| Simbol | Operasi                                | 
|--------|----------------------------------------|
| `+`    | Penjumlahan pada dua operan             |
| `-`    | Pengurangan pada dua operan             |
| `*`    | Perkalian pada dua operan               |
| `/`    | Pembagian pada dua operan               |
| `%`    | Menghitung sisa pembagian dua operan (modulo) |  

*Jelaskanlah apa saja yang termasuk operator Aritmatika dan berikan satu program penggunaan semua operator aritmatika sebagai contoh (buatlah sesederhana mungkin dan berikan outputnya)*
## 6.2. Operator Assignment
*Jelaskanlah apa saja yang termasuk operator Assignment dan berikan satu program penggunaan semua operator Assignment sebagai contoh (buatlah sesederhana mungkin dan berikan outputnya)*
## 6.3. Operator Relasional  
| Operator                 | Simbol | Keterangan |
|---------------------------|--------|------------|
| Sama dengan               | `==`   | Memeriksa apakah kedua operan memiliki nilai yang sama. |
| Tidak sama dengan         | `!=`   | Memeriksa apakah kedua operan memiliki nilai yang tidak sama. |
| Lebih besar               | `>`    | Membandingkan apakah operan pertama lebih besar nilainya dari operan kedua. |
| Lebih kecil               | `<`    | Membandingkan apakah operan pertama lebih kecil nilainya dari operan kedua. |
| Lebih besar sama dengan   | `>=`   | Membandingkan apakah operan pertama lebih besar atau sama nilainya dari operan kedua. |
| Lebih kecil sama dengan   | `<=`   | Membandingkan apakah operan pertama lebih kecil atau sama nilainya dari operan kedua. |

*Jelaskanlah apa saja yang termasuk operator Relasional dan berikan satu program penggunaan semua operator Relasional sebagai contoh (buatlah sesederhana mungkin dan berikan outputnya)*
## 6.4. Operator Logika  
| Operator      | Simbol | Keterangan |
|---------------|--------|------------|
| Logical NOT   | `!`    | Operator NOT digunakan untuk membalikkan kondisi, `TRUE` menjadi `FALSE` dan `FALSE` menjadi `TRUE`. |
| Logical AND   | `&&`   | Operator AND menghasilkan nilai `TRUE` jika **kedua** operan mempunyai nilai `TRUE`. |
| Logical OR    | `\|\|`   | Operator OR menghasilkan nilai `TRUE` jika **salah satu** operan mempunyai nilai `TRUE`. |  

*Jelaskanlah apa saja yang termasuk operator Logika dan berikan satu program penggunaan semua operator Logika sebagai contoh (buatlah sesederhana mungkin dan berikan outputnya)*
## 6.5. Operator Bitwise  
| Operator       | Simbol | Keterangan |
|----------------|--------|------------|
| AND            | `&`    | Mengevaluasi bit dari dua operan. Menghasilkan `1` apabila keduanya `1`, jika tidak menghasilkan `0`. |
| OR             | `\|`    | Mengevaluasi bit dari dua operan. Menghasilkan `1` apabila salah satu bit bernilai `1`, jika keduanya `0` maka hasil `0`. |
| XOR            | `^`    | Mengevaluasi bit dari dua operan. Menghasilkan `1` apabila bit pada kedua operan berbeda, `0` jika sama. |
| COMPLEMENT     | `~`    | Membalik semua nilai bit, dari `1` menjadi `0` dan `0` menjadi `1`. |
| SHIFT LEFT     | `<<`   | Menggeser bit ke kiri sebanyak `n` (operan kedua). |
| SHIFT RIGHT    | `>>`   | Menggeser bit ke kanan sebanyak `n` (operan kedua). |  

*Jelaskanlah apa saja yang termasuk operator Bitwise dan berikan satu program penggunaan semua operator Bitwise sebagai contoh (buatlah sesederhana mungkin dan berikan outputnya)*
## 6.6. Operator Increment dan Decrement
*Jelaskanlah apa saja yang termasuk operator Increment-Decrement dan berikan satu program penggunaan semua operator Increment-Decrement sebagai contoh (buatlah sesederhana mungkin dan berikan outputnya)*
