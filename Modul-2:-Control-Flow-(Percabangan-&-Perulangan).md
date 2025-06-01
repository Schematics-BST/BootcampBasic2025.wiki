## Daftar Isi
* [_Control Flow_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#control-flow)
1. [Percabangan](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#1-percabangan)
    1. [Percabangan _if-else_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#11-percabangan-if-else)
         * [_if_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#if)
         * [_if-else_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#if-else)
         * [_if-else if_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#if-else-if)
         * [_Nested if_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#nested-if)
    2. [Percabangan _Switch-Case_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#12-switch-case)

2. [Perulangan](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#2-perulangan)
    1. [Perulangan _While_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#21-perulangan-while)
    2. [Perulangan _Do-While_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#22-perulangan-do-while)
    3. [Perulangan _For_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#23-perulangan-for)
    4. [_Nested looping_ (Perulangan bersarang)](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#24-nested-looping-perulangan-bersarang)
    5. [_Break_ dan _Continue_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#25-break-dan-continue)
         * [_Break_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#break)
         * [_Continue_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#countinue)
    6. [_Infinite Loop_](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-2:-Control-Flow-(Percabangan-&-Perulangan)#26-infinite-loop)

# _Control FLow_
_Control Flow_ adalah cara kita mengatur jalan pernyataan, instruksi, dan pemanggilan fungsi suatu program. Tanpa _control flow_, program kita hanya bergerak / dieksekusi baris per baris dari atas ke bawah saja (**_sequential_**). Tetapi dengan _control flow_, kamu bisa mengubah urutan ini berdasarkan kondisi tertentu atau melakukan pengulangan. _Control flow_ pada bahasa C ada 2, yaitu percabangan (**_selection_**) dan perulangan (**_repetition_**).

# 1. Percabangan
Percabangan memungkinkan kita untuk menentukan kode manakah yang akan kita eksekusi berdasarkan suatu kondisi. Percabangan di bahasa C secara umum terbagi menjadi 2, yaitu `if-else` dan `switch.`

## 1.1. Percabangan _if-else_
Pada percabangan _if-else_, akan dibagi lagi menjadi 3 bagian. Yaitu `if`, `if-else`, dan `if-else if`.

### _if_
Sintaks yang digunakan dalam percabangan menggunakan `if` adalah sebagai berikut.
```c
if (<Ekspresi/Kondisi>) {
    // Kode yang akan dieksekusi jika kondisi tersebut benar
}
```
Cara kerja percabangan `if` yaitu memeriksa dan mengevaluasi suatu kondisi untuk menentukan apakah instruksi selanjutnya dalam _bracket_ akan dijalankan atau tidak oleh program.
   * Jika kondisi tersebut bernilai **TRUE (1)**, kode yang di dalam _bracket_ akan **dieksekusi**.
   * Sebaliknya jika kondisi tersebut bernilai **FALSE (0)**, kode yang di dalam bracket **tidak akan dieksekusi**.

Contoh:

Bayangkan sebuah pertunjukan yang **hanya akan dimulai**, jika penonton **lebih dari 50 orang**.

Pada kasus ini terdapat kondisi: 

   * **Jika penonton lebih dari 50 orang**, maka pertunjukan akan dimulai.
```c
#include <stdio.h>
int main()
{
    int penonton;
    penonton = 65; // jumlah penonton
    if (penonton > 50) //jika penonton lebih dari 50
    {
        // Apa yang perlu dilakukan ketika kondisi terpenuhi?
        printf("Pertunjukan akan dimulai!\n");
    }
}
```

Output
```c
Pertunjukan akan dimulai!
```

### _if-else_
Sintaks yang digunakan dalam percabangan menggunakan `if-else `adalah sebagai berikut.
```c
if (<Ekspresi/Kondisi>) {
    // Kode yang akan dieksekusi jika kondisi tersebut benar
} else {
    // Kode yang akan dieksekusi jika kondisi tersebut salah
}
```
Cara kerja percabangan `if-else` yaitu memeriksa kondisi dalam `if`.
   * Jika kondisi tersebut bernilai **TRUE (1)**, Program akan **menjalankan kode di dalam _bracket_** `if`.
   * Sebaliknya jika kondisi tersebut bernilai **FALSE (0)**, kode di bawah `else` lah **yang akan dijalankan**.

Contoh:

Bayangkan **nilai minimal kelulusan** pada mata pelajaran Matematika **adalah 75**. Apabila **nilai melebihi atau sama dengan 75**, maka **lulus**, dan apabila nilai **kurang dari 75**, maka **tidak lulus**.

Sehingga dari kasus tersebut, didapat dua alternatif kondisi.

   * Apabila **nilai >= 75**, maka **lulus**
   * Apabila **nilai < 75**, maka **tidak lulus**
```c
#include <stdio.h>
int main()
{
    int nilai;
    nilai = 50; // nilai yang akan diperiksa
    if (nilai >= 75) // jika nilai lebih besar atau sama dengan 75
    {
        printf("Lulus\n"); // kode yang akan dieksekusi jika kondisi benar
    } else { // jika nilai kurang dari 75
        printf("Tidak Lulus\n"); // kode yang akan dieksekusi jika kondisi salah
    }
}
```

Output:
```c
Tidak Lulus
```


### _if-else if_
Sintaks yang digunakan dalam percabangan menggunakan `if-else if` adalah sebagai berikut
```c
if (<Ekspresi/Kondisi 1>) {
   // Kode yang akan dieksekusi jika kondisi pertama benar
}else if (<Ekspresi/Kondisi 2>) {
   // Kode yang akan dieksekusi jika kondisi kedua benar
} else { // (if needed)
  // Kode yang akan dieksekusi jika kondisi sebelumnya salah
}
```
Cara kerja percabangan `if-else if` yaitu memeriksa kondisi dalam `if`, `else-if`, baru kemudian `else` sebagai _default_.
   * Jika kondisi tersebut bernilai **TRUE (1)**, Program akan **menjalankan kode di dalam bracket** `if`.
   * Apabila **kondisi pertama tidak memenuhi**, maka ia akan **memeriksa kondisi di dalam** `else-if`, apabila bernilai **TRUE (1)**, maka ia akan **menjalankan perintah dalam _bracket_ tersebut**, **apabila tidak** maka ia akan **menjalankan sequence selanjutnya**.
   * Apabila kita menyediakan statement else diakhir, maka ketika seluruh kondisi `if` dan `else-if` tidak memenuhi atau **FALSE (0)**, maka secara otomatis ia akan **menjalankan perintah di dalam** `else` **tersebut**.

Contoh:

Misalnya sistem penilaian ujian Matematika **memiliki kategori sebagai berikut**:
   * Nilai **>= 90** mendapat predikat **"Sangat Baik"**
   * Nilai **>= 75** mendapat predikat **"Baik"**
   * Nilai **>= 60** mendapat predikat  **"Cukup"**
   * Nilai **< 60** mendapat predikat **"Kurang"**
```c
#include <stdio.h>
int main()
{
    int nilai = 70; // nilai yang akan diperiksa

    if (nilai >= 90) {
        printf("Sangat Baik\n");
    } else if (nilai >= 75) {
        printf("Baik\n");
    } else if (nilai >= 60) {
        printf("Cukup\n");
    } else {
        printf("Kurang\n");
    }

    return 0;
}
```

Output:
```
Cukup
```


### _Nested if_
Percabangan juga dapat dibuat secara bersarang (membuat percabangan di dalam percabangan lain), tentu saja menyesuaikan kebutuhan. Sintaks yang digunakan dalam percabangan `nested if` adalah sebagai berikut.
```c
if (<Kondisi 1>) {
    // Kode yang akan dieksekusi jika kondisi 1 benar
    if (<Kondisi 2>) {
        // Kode yang akan dieksekusi jika kondisi 2 juga benar
    } else {
        // Kode yang akan dieksekusi jika kondisi 2 salah
    }
} else {
    // Kode yang akan dieksekusi jika kondisi 1 salah
}
```
Cara kerja `nested if` yaitu memeriksa kondisi pertama.
   * Jika kondisi pertama bernilai **TRUE (1)**, maka akan **lanjut memeriksa kondisi kedua yang ada di dalamnya.**
   * Jika kondisi kedua juga bernilai **TRUE (1)**, maka program **akan menjalankan kode di dalam blok** `if` **kedua**.
   * Namun jika kondisi kedua bernilai **FALSE (0)**, maka **blok** `else` **dari kondisi kedua yang akan dijalankan**.
   * Jika kondisi pertama bernilai **FALSE (0)**, maka **langsung masuk ke blok** `else` **dari kondisi pertama, tanpa memeriksa kondisi kedua.**

Contoh:

Bayangkan seorang siswa dinilai kelulusannya berdasarkan dua syarat:
   1. Nilai minimal 75.
   2. Kehadiran minimal 80%.

Maka, dapat disimpulkan: 

   * Jika **nilai dan kehadiran memenuhi**, maka dinyatakan **"Lulus"**.
   * Jika **nilai memenuhi tapi kehadiran tidak**, maka **"Tidak Lulus karena kehadiran kurang"**.
   * Jika **nilai tidak memenuhi**, langsung **"Tidak Lulus karena nilai kurang"**.
```c
#include <stdio.h>
int main()
{
    int nilai = 80;       // nilai yang akan diperiksa
    int kehadiran = 75;   // persentase kehadiran

    if (nilai >= 75) { // jika nilai memenuhi syarat
        if (kehadiran >= 80) { // jika kehadiran juga memenuhi
            printf("Lulus\n");
        } else {
            printf("Tidak Lulus karena kehadiran kurang\n");
        }
    } else {
        printf("Tidak Lulus karena nilai kurang\n");
    }
    return 0;
}
```
	
Output:
```c
Tidak Lulus karena kehadiran kurang
```


## 1.2. Percabangan _Switch-Case_
Selain penggunaan _statement_ `if` untuk memilih diantara banyak alternatif, terdapat pula _statement_ `switch` yang memiliki fungsi yang sama, untuk memilih diantara banyak alternatif berdasarkan sebuah kondisi. Kondisi pada _statement_ `switch` berisi ekspresi yang dapat menggunakan sebuah variabel tunggal bertipe `int` atau `char` yang akan diperiksa nilainya di setiap _blok case_.
Sintaks untuk `Switch-Case` adalah sebagai berikut:
```c
switch(ekspresi) {
    case ekspresi-konstan:
        statement;
        break;
    case ekspresi-konstan:
        statement;
        break;  
    /* Anda bisa memiliki jumlah case sebanyak mungkin */
    /* Anda harus mengakhiri blok kode Switch-Case dengan "default",
       yaitu bagian kode yang akan dieksekusi jika tidak ada case yang memenuhi */
    default:
        statement;
}
```

Setiap blok `case` harus ditambahkan statement `break`, karena apabila tidak maka ia akan tetap menjalankan blok `case` di bawahnya hingga bertemu `break` lain atau pada akhir blok `switch`.
Contoh:
```c
#include <stdio.h>
int main()
{
    char platNomor;
    printf("Masukkan huruf awal plat nomor anda: ");
    scanf("%c", &platNomor);

    switch(platNomor)
    {
        case 'L':
            printf("Surabaya");
            break;
        case 'B':
            printf("Jakarta");
            break;
        case 'D':
            printf("Bandung");
            break;
        case 'N':
            printf("Malang/Lumajang");
            break;
        default:
            printf("Karakter plat nomor tidak diketahui");
    }
    return 0;
}
```
Dalam contoh di atas, **ekspresi** yang digunakan adalah **PlatNomor**, di mana **case-case** nya adalah huruf plat nomor tersebut, L, B, D, N, dan sebagainya.

Dengan contoh input:
```c
L
```
maka akan didapatkan output:
```c
Surabaya
```


# 2. Perulangan
Perulangan atau _looping_ memungkinkan kita untuk mengeksekusi potongan kode berulang-ulang hingga mencapai suatu kondisi. Ada 3 jenis perulangan dalam bahasa C, yaitu `while`, `do - while`, dan `for`.


## 2.1 Perulangan _While_
Perulangan `while` adalah bentuk perulangan yang paling sederhana. Sintaksnya adalah sebagai berikut.
```c
//initial value misal, i = 0
while (<Ekspresi/Kondisi>) {
    // Potongan kode yang ingin dieksekusi
    .
    // increment/decrement; misalnya, i++
}
```

Cara kerja perulangan `while` mirip dengan `if`. Jika pada `if` potongan kode akan dieksekusi sekali saja apabila ekspresi/kondisi bernilai **TRUE**, pada `while` potongan kode akan **terus dieksekusi** hingga ekspresi/kondisi menghasilkan **FALSE**.

Contoh:
```c
#include <stdio.h>
int main()
{
    int i = 0;
    while (i < 5)
    {
        printf("Hello World! ke-%d \n",i);
        i++;
    }
    return 0;
}
```
Output:
```c
Hello World! ke-0 
Hello World! ke-1 
Hello World! ke-2 
Hello World! ke-3 
Hello World! ke-4
```

Sehingga pada contoh di atas:

   * Pada awalnya, variabel `i` bernilai 0.
   * Sequence selanjutnya adalah `while`, dan `i` bernilai kurang dari 5 **(TRUE)**, maka kode didalam _while_ akan dijalankan, yakni print `Hello world ke-i`.
   * Setelah melakukan print hello world, variabel `i` akan di-_increment_, dan kembali ke _statement_ `while` untuk memeriksa apakah `i` masih kurang dari 5 setelah di-_increment_
   * Karena setelah `i` di-_increment_ nilainya masih 1 dan kurang dari 5, maka `while` akan dijalankan lagi hingga `i` bernilai 5 yang berarti tidak memenuhi kondisi `while`.

## 2.2 Perulangan _Do-While_
Sintaks dari perulangan `do–while` adalah sebagai berikut.
```c
do {
    // Potongan kode yang dieksekusi.
    .
    // increment/decrement
} while (<Ekspresi/Kondisi>)
```

Cara kerja dari perulangan `do–while` mirip dengan perulangan `while`. Hanya saja, pada perulangan `do–while`, potongan kode **dijamin akan dieksekusi tepat satu kali** sebelum mengevaluasi ekspresi/kondisi.

Contoh:
```c
#include <stdio.h>
int main()
{
    int i = 1;
    do {
        printf("%d ", i);
        i++;
    } while (i <= 5);
    return 0;
}
```

Maka program akan melakukan **eksekusi setidaknya satu kali** sebelum melakukan evaluasi ekspresi pada _bracket_ `while`. Dan output yang dihasilkan adalah:
```c
1 2 3 4 5 
```

## 2.3 Perulangan For
Perulangan `for` merupakan perulangan paling rumit namun paling umum digunakan di antara perulangan lainnya. Sintaks-nya adalah sebagai berikut.
```c
for (init_statement; kondisi/ekspresi; end_statement) {
    //  Potongan kode yang dieksekusi
}
```

Cara kerjanya adalah sebagai berikut:

   * Bagian `init_statement` digunakan untuk inisialisasi variabel yang akan digunakan dalam perulangan. Bagian ini hanya dijalankan sekali saja pada saat awal perulangan.
   * Selanjutnya `kondisi/ekspresi` yang akan dievaluasi. Jika menghasilkan **TRUE**, maka akan mengeksekusi potongan kode. Jika menghasilkan **FALSE**, maka perulangan berhenti.
   * Setelah potongan kode selesai dieksekusi, akan mengeksekusi bagian `end_statement`. Biasanya bagian ini digunakan sebagai **increment/decrement**.
   * Lalu akan mengevaluasi ekspresi/kondisi lagi, dan begitu seterusnya.

Contoh:
```c
#include <stdio.h>
int main()
{
    int i;
    //    init;condition; increment
    for (i = 0; i < 10  ; i++) {
        printf("Hello World!\n");
    }
}
```

Berdasarkan sintaks program tersebut:

   1. Awalnya `i` bernilai 0
   2. `for` statement akan memeriksa nilai `i` apakah kurang dari 10
   3. Apabila **TRUE** maka jalankan kode dalam `for` _block_, yakni **print hello world**
   4. Setelah _command_ dalam `for` _block_ selesai dijalankan, maka variabel `i` akan di-_increment_, dan diperiksa lagi.
   5. Apabila `i` kurang dari 10, maka _command_ dalam block dieksekusi, apabila tidak maka `for` _loop_ akan berhenti.

## 2.4. _Nested looping_ (Perulangan bersarang)
Selain pada percabangan, _nested_ atau bersarang juga **bisa digunakan** dalam perulangan. `Nested looping` artinya adalah perulangan di dalam perulangan, atau dengan kata lain, yaitu satu perulangan berada di dalam blok perulangan lainnya. Struktur umum dari `nested loop` dengan menggunakan perulangan `for` adalah sebagai berikut:
```c
for (<inisialisasi luar>; <kondisi luar>; <update luar>) {
    for (<inisialisasi dalam>; <kondisi dalam>; <update dalam>) {
        // Kode yang dijalankan untuk setiap kombinasi dari perulangan luar dan dalam
    }
}
```
Cara kerjanya:

Perulangan **luar berjalan sekali**, lalu perulangan **dalam akan berjalan penuh** (sampai selesai). Setelah itu, perulangan **luar lanjut ke langkah berikutnya**, dan perulangan **dalam akan diulang lagi dari awal**. Proses ini **terus berulang sampai kondisi perulangan luar tidak terpenuhi**.

Contoh:

Misalnya kita ingin mencetak **pola kotak angka sebanyak 3 baris dan 4 kolom**. Maka, perulangan **luar digunakan untuk baris**, dan perulangan **dalam untuk kolom**.
Sintaks yang digunakan:
```c
#include <stdio.h>
int main()
{
    int baris, kolom;
    for (baris = 1; baris <= 3; baris++) {
        for (kolom = 1; kolom <= 4; kolom++) {
            printf("%d ", kolom);
        }
        printf("\n"); // pindah ke baris baru setelah 1 baris selesai
    }
    return 0;
}
```
Output:
```c
1 2 3 4 
1 2 3 4 
1 2 3 4 
```
Penjelasan:

   * Perulangan luar (baris) yang berfungsi untuk mencetak new line akan berjalan 3 kali.
   * Setiap kali perulangan baris berjalan satu kali, perulangan dalam (kolom) akan berjalan 4 kali.
   * Hasilnya adalah pola berbentuk kotak angka sebanyak 3 baris dan 4 kolom.


## 2.5 _Break_ dan _Continue_
Keyword `break` dan `continue` digunakan untuk **mengendalikan (kontrol)** alur pada perulangan. Berikut penjelasannya.

### _Break_
Kata kunci `break` digunakan untuk **menghentikan perulangan** secara paksa, bahkan **jika kondisi loop masih bernilai TRUE**. Apabila perintah `break` pada suatu perulangan dijalankan, maka perulangan tersebut akan **dihentikan (secara paksa) dari titik dimana perintah** `break` **muncul**.  Struktur umum yang digunakan pada break.
```c
for (...) {
    if (<kondisi>) {
        break; // keluar dari perulangan
    }
}
```
Contoh:

Misalnya kita ingin **mencetak angka dari 1 sampai 10**, tapi **berhenti** jika angka mencapai **5**.

SIntaks yang digunakan:
```c
#include <stdio.h>
int main()
{
    int i;
    for (i = 1; i <= 10; i++) {
        if (i == 5) {
            break; // hentikan perulangan jika i sama dengan 5
        }
        printf("%d ", i);
    }
    return 0;
}
```
Output 
```c
1 2 3 4 
```
Program berhenti secara paksa disaat i=5.


### _Countinue_
Kebalikan dari perintah `break`, perintah `continue` digunakan untuk **melanjutkan perulangan**. Pada perulangan, apabila menemui perintah `continue`, maka perintah-perintah dibawah continue akan **diabaikan dan kembali akan mengevaluasi ekspresi/kondisi**. Sedangkan pada perulangan `for` akan langsung mengeksekusi bagian `end_statement` kemudian mengevaluasi ekspresi/kondisi. Berikut struktur dasar dari `continue` menggunakan perulangan `for`.
```c
for (...) {
    if (<kondisi>) {
        continue; // lewati iterasi ini, lanjut ke yang berikutnya
    }
    // kode di sini tidak akan dijalankan jika continue dipicu
}
```

Contoh:

Misalnya kita ingin **mencetak angka dari 1 sampai 5**, tapi **melewati angka 3**.

Sintaks yang digunakan:
```c
#include <stdio.h>
int main()
{
    for (int i = 1; i <= 5; i++) {
        if (i == 3) {
            continue; // lewati angka 3
        }
        printf("%d ", i);
    }
    return 0;
}
```
Output:
```c
1 2 4 5 
```
Dikarenakan `continue` pada saat **i = 3**.

## 2.6 _Infinite Loop_
`Infinite loop` adalah kasus di mana **perulangan tidak akan pernah berhenti**. Hal ini terjadi **karena perulangan tidak akan pernah menemui kondisi yang membuatnya berhenti**. Contoh di bawah akan menghasilkan infinite loop.
```c
#include <stdio.h>
int main()
{
    int i;
    for (i = 1; i <= 100; i--) {
        printf("%d", i); // Perulangan tak akan pernah berhenti
    }
}
```

Program tersebut akan mencetak angka dari 1 menurun terus tanpa henti karena menggunakan perulangan `for (i = 1; i <= 100; i--)`, di mana nilai `i` di-_decrement_ (terus berkurang), sehingga kondisi `i <= 100` selalu terpenuhi. Akibatnya, perulangan tidak pernah berhenti dan menciptakan `infinite loop`.