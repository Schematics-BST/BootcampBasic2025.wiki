# Daftar Isi
1. [Pengenalan MinGW](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-X:-Instalasi-C#1-pengenalan-mingw)
2. [Instalasi MinGW](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-X:-Instalasi-C#2-instalasi-mingw)
3. [IDE untuk C](https://github.com/Schematics-BST/BootcampBasic2025/wiki/Modul-X:-Instalasi-C#3-ide-untuk-c)

# 1. Pengenalan MinGW
MinGW adalah singkatan dari Minimalist GNU for Windows, yaitu sebuah kumpulan development tools (terutama compiler seperti GCC) yang memungkinkan kita untuk meng-compile program C, C++, dan bahasa lainnya di OS Windows

# 2. Instalasi MinGW
Berikut adalah langkah langkah installasi MinGW untuk OS Windows:
1. Unduh MinGW Setup Installer menggunakan link: https://sourceforge.net/projects/mingw/
2. Buka MinGW Installer yang sudah di unduh
3. Klik Install (Opsional: Ubah directory instalasi)
4. Setelah itu kalian akan di sambut dengan MinGW Installation Manager, disini disarankan agar kalian melakukan mark for installation di semua package
![image](https://github.com/user-attachments/assets/fe310a8b-7008-4d2c-88d4-c53cc819bf5b)

5. Lalu pergi ke tombol "Installation" di pojok kiri atas dan klik apply changes
![image](https://github.com/user-attachments/assets/2f7fd21c-dfde-49b1-b9f6-45156aa44885)
![image](https://github.com/user-attachments/assets/c1e40ec9-b7fc-4cc0-9fb0-b7b82a8d467e)

6. Setelah Installasi sudah terselesaikan, tutup installernya dan pergi ke directory MinGW


7. Masuk ke dalam folder bin di dalam directory MinGW (/MinGW/bin/), lakukan copy pada directorynya
8. Lakukan right click pada Windows logo pada taskbar dan click "System"
9. Kalian akan disambut dengan detail dari system, disini kalian click "Advanced System Settings"
10. Lalu klik ke tombol "Environment Variables"
11. Lalu klik "Path" pada kolom "System variables" dan klik edit
12. Klik New dan lakukan paste directory yang telah kalian copy

Video Tutorial Installasi MinGW
https://www.youtube.com/watch?v=sXW2VLrQ3Bs

# 3. IDE untuk C

Untuk membuat program menggunakan bahasa C, Anda memerlukan sebuah Integrated Development Environment (IDE) yang dapat mempermudah proses penulisan, kompilasi, dan debugging kode. Salah satu editor teks yang sangat populer dan dapat digunakan untuk pengembangan bahasa C adalah Visual Studio Code (VSCode) yang juga dapat digunakan sebagai IDE dengan menggunakan konfigurasi dan ekstensi yang diperlukan.

Berikut adalah langkah langkah Installasi Visual Studio Code untuk pemrograman menggunakan C:
1. Kunjungi situs resmi VSCode: https://code.visualstudio.com/
2. Unduh dan instal sesuai dengan sistem operasi yang digunakan
3. Buka VSCode, lalu buka Extensions (Ctrl+Shift+X)
4. Cari ekstensi "C/C++" yang dikembangkan oleh Microsoft dan install ekstensi tersebut

