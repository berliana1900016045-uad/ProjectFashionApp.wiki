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

* Lalu, agar template material angular dapat terpanggil ketika melakukan pengkodingan, maka terlebih dahulu kita harus membuat folder bernama : _**" material "**_  di dalam folder src\app, tujuannya adalah agar kita tidak menyisipkan perintah import yang terlalu banyak dan berulang-ulang.., sebab kita sudah memasukkan modul-modul material desainnya. Kemudian di dalam folder _**" material "**_  ini, buatlah file khusus bernama _**" material.ts "**_ . Setelah itu isikanlah _**" material.ts "**_  dengan kodingan seperti gambar percobaan yang saya lakukan ini : 

  ![8 material ts](https://user-images.githubusercontent.com/82657336/121799429-3c8c1800-cc56-11eb-837a-6930be273d35.PNG)

  ![9  materail ts](https://user-images.githubusercontent.com/82657336/121799430-41e96280-cc56-11eb-9ff9-f223dddf3c06.PNG)


***

## 6. Membuat module: 
* Buatlah module sesuai dengan design aplikasi yang akan dibutuhkan. Pada design aplikasi yang saya buat disini terdapat 2 modul yang akan digunakan , yaitu : 

  - [x]  AppModule (sudah dibuat secara default)
  - [x]  saya membuat modul bernama  _**" fashionapp "**_ (FashionAppModule)

Berikut adalah caranya membuat module di angular: 
  * Untuk membuat module tersebut jalankan perintah berikut : 
    `ng g module fashionapp`

    Berikut adalah gambar hasil percobaan saya : 
    
    ![5 ng module](https://user-images.githubusercontent.com/82657336/121801194-4c105e80-cc60-11eb-94bd-5e5c33642582.PNG)

    Setelah berhasil membuat _**" modul fashionapp (fashionapp.module) "**_ , maka langkah selanjutnya adalah membuat komponen _**" fashionapp "**_. Caranya adalah dengan mengetikkan : `ng g c fashionapp/fashionapp` . 

    Sehingga, nantinya perintah diatas akan membuat komponen baru yang secara otomatis akan masuk kedalam modul _**" fashionapp "**_ . Sesuai dengan desain yang akan dibuat, maka saya membuat beberapa komponen yang terkandung didalamnya, yaitu : 

      * produk details ==> dengan cara mengetikkan kode : `ng g c fashionapp/produkdetails`
      * add produk  ==> dengan cara mengetikkan kode : `ng g c fashionapp/addproduk`
      * dashboar produk ==> dengan cara mengetikkan kode : `ng g c fashionapp/dashboard`

    Berikut adalah gambar hasil percobaan saya ketika mmebuat komponen _**" modul fashionapp (fashionapp.module) "**_ :

    ![5  fashionapps](https://user-images.githubusercontent.com/82657336/121801606-5895b680-cc62-11eb-9a95-0ec10358dc3a.PNG)

* Selanjutnya adalah membuat module dan komponen untuk halaman login, register, dan cover , dimana ketiga halaman tersebut akan dibungkus dalam satu folder yang bernama folder auth. 

  Berikut adalah caranya : 
     * Untuk membuat komponen halaman login, register, dan cover dalam auth, ikuti perintah berikut:  
        * halaman login ==> dengan cara mengetikkan kode : `ng g c auth/login`
        * halaman register ==> dengan cara mengetikkan kode : `ng g c auth/register`
        * halaman cover ==> dengan cara mengetikkan kode : `ng g c auth/cover`
 
       Berikut adalah gambar hasil percobaan saya ketika mmebuat komponen-komponen yang saya sebutkan diatas: 
       ![6 auth](https://user-images.githubusercontent.com/82657336/121802416-5897b580-cc66-11eb-8b81-45ac25043f16.PNG)

* Kemudian bukalah _**" app.module.ts"**_ untuk melakukan pengimportan MaterialDesign dari modul _**" materialts"**_  yang sebelumnya telah kita buat. 
  ![10 app module ts](https://user-images.githubusercontent.com/82657336/121802512-e673a080-cc66-11eb-8e13-7b1bde45a57b.PNG)


***

## 7. Pengaturan Router/Navigasi: 

* Pertama-tama, yang harus kita lakukan adalah menambahkan fungsi :` <router-outlet> </router-outlet>` 

  ![12  app componen html](https://user-images.githubusercontent.com/82657336/121803951-0f4b6400-cc6e-11eb-8450-23d6b26928cb.PNG)
  Tujuannya adalah agar semua peroutingan yang kita buat mampu terpanggil semuanya.

* Tahap berikutnya adalah mengatur routing untuk semua halaman. Caranya adalah dengan melakukan pengaturan beberapa kode program di dalam _**" app-routing.module.ts"**_ .Setiap aplikasi dijalankan maka sebenarnya secara default akan mengarah ke halaman cover. Hal ini dikarenakan saya mengatur komponen halaman cover sebagai container/halaman utama aplikasi.Sehingga dalam file tersebut harus dimasukkan yang digunakan sebagai sarana untuk menampilkan halaman-halaman lain. Oleh sebab itu, saya memasukkan fungsi berikut di dalam _**" app-routing.module.ts"**_  : 

  `{`
    `path: '',`
    `pathMatch:'full',`
    `redirectTo:'/cover'`
  `}`

  Halaman akan diarahkan ke path cover jika tidak ada path yang terdeteksi. Sementara itu, path cover ini akan mengarah ke komponen CoverComponent. Sehingga secara default halaman yang terbuka adalah halaman cover. Karena router ini dimasukkan dalam module AppModule maka itu artinya halaman cover.component.html akan ditampilkan didalam app.component.ts. 

  Berikut adalah gambar hasil percobaan saya lakukan: 
  ![11  app routing module ts](https://user-images.githubusercontent.com/82657336/121802715-05266700-cc68-11eb-9407-81dd3fe637e7.PNG)


***

## 8. Pembuatan bagian halaman cover sebagai halaman utama: 
* Pertama-tama, buka bagian _**" cover.component.html "**_ , kemudian tambahkan kode program seperti berikut ini :  

  ![13 bener coverr](https://user-images.githubusercontent.com/82657336/121804137-19ba2d80-cc6f-11eb-9753-403b44ba87f6.PNG)


***
## 9. Melihat Output:   
* Untuk melihat hasil/output dari kode program cover yang kita buat, jalankanlah aplikasi angular yang kita buat dengan cara mengetikkan kode berikut : 

  `ng s --open atau bisa juga ng serve `

  Maka nanti, program akan menjalankan server : `http://localhost:4200/cover` . Maka  akan muncul tampilan hasil outputnya . Berikut adalah gambar hasil output dari kodingan yang saya buat : 

  ![OUTPUT PEKAN 2](https://user-images.githubusercontent.com/82657336/121804401-72d69100-cc70-11eb-8113-4327e08699e9.PNG)




