# Modul Schematics BST 2025

# Daftar Isi


## Modul 0: Pengenalan

## Pengenalan Pemrograman
Pemrograman adalah proses untuk membuat program komputer yang dapat dieksekusi untuk menyelesaikan tugas tertentu. Proses ini menggabungkan logika dan kreativitas untuk menyusun instruksi agar komputer bisa memahami dan menjalankan perintah dari programmer.

Dalam dunia teknologi modern, pemrograman sangat penting, terutama dalam otomatisasi tugas untuk meringankan beban kerja manusia. Komputer membutuhkan bahasa khusus yang disebut **bahasa pemrograman**, yang memiliki *lexis* (kosakata) dan *syntax* (aturan penulisan).

Bahasa pemrograman tingkat rendah atau bahasa mesin menggunakan kode biner, namun penulisan langsung dalam kode biner sangat tidak praktis. Oleh karena itu, bahasa pemrograman tingkat tinggi diciptakan untuk memudahkan manusia berinteraksi dengan komputer. Contohnya adalah **Plankalkül**, yang dikembangkan pada tahun 1942–1945, serta bahasa pemrograman lainnya seperti Python, Java, dan C.

Kode yang ditulis dalam bahasa pemrograman disebut **source code**, yang kemudian diterjemahkan oleh **compiler** agar dapat dijalankan oleh komputer.

## Bahasa C
**Bahasa C** adalah bahasa pemrograman tingkat tinggi yang diciptakan oleh Dennis Ritchie di Bell Laboratories pada tahun 1972. C terkenal karena sintaksisnya yang mendekati bahasa manusia dan sangat efisien.

C banyak digunakan dalam pengembangan sistem operasi, khususnya UNIX, dan menjadi dasar bagi banyak bahasa pemrograman lainnya seperti C++, C#, Java, PHP, dan JavaScript. Bahasa C juga dikenal karena memberikan kontrol langsung terhadap memori, sehingga sangat cocok untuk pengembangan sistem operasi, embedded systems, serta perangkat lunak yang membutuhkan performa tinggi.

Meskipun telah berusia lebih dari 50 tahun, bahasa C tetap relevan dan banyak digunakan dalam pengembangan software yang membutuhkan kecepatan dan portabilitas, seperti pada sistem operasi Linux, Windows, dan MacOS, serta sistem database seperti MySQL dan PostgreSQL.

## Pengenalan Compiler
**Compiler** adalah perangkat lunak yang digunakan untuk menerjemahkan kode sumber yang ditulis dalam bahasa pemrograman tingkat tinggi menjadi bahasa mesin yang dapat dimengerti oleh komputer.

Compiler bekerja dengan cara mengkompilasi seluruh kode program sekaligus menjadi file executable yang siap dijalankan. Jika ada kesalahan dalam kode, compiler akan memberikan pesan error atau peringatan yang membantu programmer untuk memperbaikinya.

Dalam pemrograman modern, compiler biasanya terintegrasi dalam **IDE** (Integrated Development Environment), yang menyediakan berbagai fitur seperti penulisan kode, debugging, dan kompilasi dalam satu tempat. IDE yang populer untuk bahasa C antara lain Code::Blocks, Dev-C++, Eclipse CDT, dan Visual Studio.

Dengan menggunakan IDE, proses kompilasi dan pengujian kode menjadi lebih efisien karena programmer hanya perlu menekan tombol *Run* atau *Build*, tanpa harus menulis perintah kompilasi secara manual melalui terminal.


### Modul 1: Struktur Dasar C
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

### Modul 2: Control FLow (Percabangan & Perulangan)
1. Percabangan
    1. Percabangan If dan If-Else
    2. Percabangan Switch-Case
2. Perulangan
    1. Perulangan While
    2. Perulangan Do-While
    3. Perulangan For
    4. Perulangan Nested (Bersarang)
    5. Break dan Continue

### Modul 3: Array, String, dan Fungsi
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

### Modul 4: Pointer dan Struct

## Pointer

### Pengertian Pointer  
Pointer adalah variabel khusus yang menyimpan alamat memori dari variabel lain. Dalam bahasa C, pointer memungkinkan pengembang untuk mengakses dan memanipulasi data secara tidak langsung melalui alamat memori.

```c
int angka = 10;
int *penunjuk = &angka;
```

Pada contoh di atas, variabel `penunjuk` adalah pointer yang menyimpan alamat memori dari variabel `angka`.

### Deklarasi Variabel Pointer  
Pointer dideklarasikan dengan menggunakan tanda `*` setelah tipe data:

```c
int *ptr;      // pointer ke integer
float *fptr;   // pointer ke float
```

### Mengakses Nilai Melalui Pointer  
Untuk mengakses nilai yang disimpan di alamat memori, digunakan operator dereference `*`:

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

### Deklarasi Struct  
Struct adalah tipe data bentukan yang memungkinkan pengelompokan beberapa variabel dengan tipe berbeda ke dalam satu kesatuan.

```c
struct Mahasiswa {
    char nama[50];
    int umur;
    float ipk;
};
```

### Deklarasi Variabel Struct  
Setelah struct didefinisikan, variabel struct dapat dibuat sebagai berikut:

```c
struct Mahasiswa mhs1;
```

### Akses Anggota Struct  
Anggota struct dapat diakses menggunakan operator titik (`.`) untuk variabel biasa, atau operator panah (`->`) untuk pointer ke struct.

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

### Modul X: Instalasi C
1. Pengenalan MinGW
2. Instalasi MinGW
3. IDE untuk C