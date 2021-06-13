# Berikut adalah langkah-langkah progress yang saya lakukan untuk membuat aplikasi Fashion Online Store :
## 1. Penginstallan software-software yang dibutuhkan untuk membuat aplikasi : 
Sebelum memulai untuk proses pembuatan aplikasi, pertama-tama hal yang perlu disiapkan adalah melakukan penginstallan NodeJS, npm, composer, dan yang terpenting adalah Angular pada pc/komputer. Untuk mengecek apakah sudah benar-benar berhasil terinstall ataukah belum, kita bisa mengeceknya dengan cara mengetikkan di cmd berupa : 

    * node -v (untuk mengecek penginstallan node js), npm -v (untuk mengecek penginstallan npm), composer (untuk mengecek penginstallan composer) . 

_**Dan berikut adalah hasil percobaannya :**_  
![0  installan](https://user-images.githubusercontent.com/82657336/121773851-f462ec00-cba8-11eb-841c-c0b9c8f83b32.PNG)


    * ng --version (untuk mengecek instalasi angular) . 
_**Dan berikut adalah hasil percobaannya :**_ 
 ![0  installan2](https://user-images.githubusercontent.com/82657336/121773848-f2009200-cba8-11eb-913a-c654649524bd.PNG)

***

## 2. Membuat project angular baru :  
* Setelah semua software yang dibutuhkan berhasil terinstall, maka langkah selanjutnya adalah melakukan pembuatan project angular baru, dengan cara mengetikkan pada cmd berupa : 

      * ng ng new Fashion-Apps
  Setelah itu, nantinya saat akan proses pembuatan project , akan muncul pertanyaan = 
  1. Pertanyaan pertama yang akan muncul adlaah : **Do you want to enforce type stricker and checking bundles budgets in the workspace?** (y/N) maka pilih saja y . 
  2. **Would you like to add Angular routing?** (y/N) maka ketik y lalu enter. Tujuannya adalah untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.
  3. Kemudian akan muncul pertanyaan selanjutnya, yaitu : **Which stylesheet format would you like to use?** Maka, saran saya adalah pilihlah yang SCSS untuk lebih mempermudah dalam melakukan pembuatan pengaturan style desain menggunakan.

     Berikut adalah gammbar hasil pembuatan project angular yang saya lakukan : 
![1](https://user-images.githubusercontent.com/82657336/121774546-18283100-cbad-11eb-9525-6701fbe81d42.PNG)


***
## 3. Membuka project angular yang berhasil dibuat : 
* Setelah berhasil membuat project angular baru, kemudian masuklah ke folder instalasi project aplikasi angular. Disini saya akan masuk ke folder : 

      *   D:\TUGAS KULIAH UAD\TEKWEB LANJUT\PROJECT TEKWEB BERLIN\ProjectFashionApp\Fashion-Apps

  ![0  folder](https://user-images.githubusercontent.com/82657336/121798600-7575be00-cc51-11eb-91f0-6ad609695c9f.PNG)



* Lalu jalankan server project dengan mengetikkan :

        `ng s --open atau bisa juga ng serve `
  lalu ketik y seperti pada gambar berikut =

  ![3](https://user-images.githubusercontent.com/82657336/121798676-df8e6300-cc51-11eb-92f5-dffae9bd250e.PNG)


***

## 4. Memahami struktur isi angular : 
* Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita harus paham struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut.
    * app-routing-module.ts untuk mengatur navigasi.
    * app.component.css untuk membuat style desain user interface
    * app.component.html untuk membuat desain user interface.
    * app.component.spec.ts
    * app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
    * app.module.ts adalah file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.


***

## 5. Memasang template: 
* Sebelum kita masuk ke dalam pembuatan kode program untuk membuat aplikasi, terlebih dahulu kita harus menginstall material design angular, tujuannya adalah agar tampilan aplikasi kita lebih menarik, sebab di material design angular telah menyediakan beberapa components yang dapat menunjang dalam melakukan pembuatan aplikasi nantinya . 

  Untuk melakukan penginstallan, pertama-tama masuklah ke web material angular yaitu : http://material.angular.io/ 
  
  Setelah itu,  mulailah pengisntallan material angular dengan cara masuk ke folder instalasi project angular yang sebelumnya telah dibuat, lalu ketikkan perintah berikut ke dalam cmd:  

  `ng add @angular/material`

  Maka, nanti akan tampil pilihan tema prebuilt seperti percobaan yang saya lakukan ini :  

  ![4](https://user-images.githubusercontent.com/82657336/121799204-f2566700-cc54-11eb-8257-e4b68abf51d5.PNG)

* Lalu, agar template material angular dapat terpanggil ketika melakukan pengkodingan, maka terlebih dahulu kita harus membuat folder bernama : _**" material "**_  di dalam folder src\app. Kemudian di dalam folder _**" material "**_  ini, buatlah file _**" material.ts "**_ . Setelah itu isikanlah _**" material.ts "**_  dengan kodingan seperti gambar percobaan yang saya lakukan ini : 

  ![8 material ts](https://user-images.githubusercontent.com/82657336/121799429-3c8c1800-cc56-11eb-837a-6930be273d35.PNG)

  ![9  materail ts](https://user-images.githubusercontent.com/82657336/121799430-41e96280-cc56-11eb-9ff9-f223dddf3c06.PNG)


***

## 6. Membuat module: 
* Buatlah module sesuai dengan design aplikasi yang akan dibutuhkan. Pada design aplikasi yang saya buat disini terdapat 2 modul yang akan digunakan , yaitu : 

  - [x]  AppModule (sudah dibuat secara default)
  - [x]  saya membuat modul bernama  _**" fashionapp "**_ (FashionAppModule)


