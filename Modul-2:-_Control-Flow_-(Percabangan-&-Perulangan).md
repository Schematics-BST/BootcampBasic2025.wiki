## Daftar Isi
* _Control Flow_
1. Percabangan
    1. Percabangan _if-else_
         * _if_
         * _if-else_
         * _if-else if_
         * _Nested if_
    2. Percabangan _Switch-Case_

2. Perulangan
    1. Perulangan _While_
    2. Perulangan _Do-While_
    3. Perulangan _For_
    4. _Nested looping_ (Perulangan bersarang)
    5. _Break_ dan _Continue_
    6. _Infinite Loop_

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


## 1.2. Switch-Case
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
*Pada bagian ini, jelaskan konsep perulangan (looping)*

## 2.1 Perulangan While
*Pada bagian ini, jelaskan cara kerja perulangan while dan berikan contoh penggunaannya*

## 2.2 Perulangan Do-While
*Pada bagian ini, jelaskan cara kerja perulangan Do-while dan berikan contoh penggunaannya*

## 2.3 Perulangan For
*Pada bagian ini, jelaskan cara kerja perulangan For dan berikan contoh penggunaannya*

## 2.4. Perulangan Nested (Bersarang)
*Pada bagian ini, jelaskan cara kerja perulangan Nested dan berikan contoh penggunaannya*

## 2.5 Break dan Continue
*Pada bagian ini, jelaskan apa itu break dan continue serta berikan contoh penggunaannya pada sebuah perulangan*

