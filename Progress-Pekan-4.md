Pada progress pekan 4 ini, saya akan membuat 2 halaman baru, yaitu halaman untuk **_katalog-produk_** dan **_halaman dashboard_** . Karena pada pekan sebelumnya , yaitu pada laporan progress pekan 3 saya telah membuat halaman **_login_** dan **_halaman register_**, maka pada pekan 4 ini saya akan melanjutkan pembuatan laporannya  untuk membuat halaman bagian **_katalog-produk_** dan **_halaman dashboard_** . Nah, sebelum saya melanjutkan pembuatan progressnya, untuk melihat atau mengingat kembali progress pekan 3 kemarin, saya akan memasukkan tautan link progress pekan 3 , berikut adalah tautan linknya : https://github.com/berliana1900016045-uad/ProjectFashionApp/wiki/Progress-Pekan-3

Sebelum dilanjutkan untuk menjelaskan bagaimana cara saya membuat bagian halaman **_katalog-produk_** dan **_halaman dashboard_** pada progress pekan 4 ini, sebelumnya saya akan memberikan sedikkit gambaran terlebih dahulu. Jadi, pada bagian halaman **_login_** disana terdapat tombol **_Button LOGIN_**, nah konsepnya : ketika user sudah melakaukan register dan melakukan login, maka  ia akan diarahkan untuk masuk ke bagian halaman **_katalog-produk_** , dimana pada bagian halaman tersebut terdapat gambar-gambar produk, dan dibawah gambar produknya tertulis visi misi dari si toko tersebut (**_Fashion Online Store_**) . Lalu di bagian ini juga akan terdapat sebuah button bertuliskan "NEXT" , dimana ketika user mengklik button tersebut maka user akan diarahkan ke bagian **_halaman dashboard_** . Kira-kira seperti itulah sedikit gambaran apa yang akan dilakukan pada progress pekan 4 kali ini.

Baiklah, untuk melihat apa saja yang saya lakukan untuk membuat **_halaman katalog-produk_** dan **_halaman dashboard_** pada progress pekan 4 ini, silahkan simak laporan saya berikut ini.

***

# Berikut adalah langkah-langkah progress pekan 4  yang saya lakukan untuk membuat aplikasi Fashion Online Store :
## 1. Proses pembuatan halaman login : 
* ### <ins>Pembuatan komponen </ins>
Pertama-tama sebelum kita masuk ke bagian pembuatan kode program, hal yang perlu dipersiapkan adalah komponen-komponen untuk meletakkan kode program untuk membuat bagian **_halaman katalog-produk_** nantinya. Adapun untuk membuat komponen-komponen **_halaman katalog-produk_** tersebut, kita akan memasukkannya ke dalam folder/module auth yang sebelumnya pada pekan 2 telah kita buat. Dan disini saya menamai **_halaman katalog-produk_** dengan nama : **_covercorausel_**. Sehingga, kali ini untuk membuat komponen **_halaman katalog-produk_** cukup mengetikkan perintah berikut ini di command prompt-nya: 

` ng g c auth/covercorausel `

Berikut adalah gambar hasil percobaan yang saya lakukan: 

![19 corausel](https://user-images.githubusercontent.com/82657336/122632841-8a45cc00-d0ff-11eb-9f7e-14a00652502b.PNG)


* ### <ins>Peroutingan/Navigasi </ins>
Selanjutnya, hal yang harus kita lakukan adalah melakukan pembuatan routing terlebih dahulu, agar nantinya ketika tombol _**" button LOGIN pada bagian halaman login "**_  diclick, ia mampu mengarahkannya ke bagian  halaman **_covercorausel_**.  Untuk membuat konsep routing tersebut caranya adalah dengan menambahkan kode di bagian _**" app-routing.module.ts"**_ berupa :

     {
    `path: 'login',
    `component:LoginComponent`}

Lakukanlah seperti gambar hasil percobaan yang saya lakukan:
-Note : Tambahkan seperti apa yang saya blok pada gambar berikut ini 

![44 1 app routing cover corausel](https://user-images.githubusercontent.com/82657336/122633568-7bf9af00-d103-11eb-9a4a-0f8c46a99078.PNG)

Kemudian, pada bagian _**" login.component.html"**_ tambahkanlah router link yang mengarah ke halaman **_covercorausel_**, seperti apa yang saya blok pada gambar berikut ini :  

![44 2 router link corausel di login html](https://user-images.githubusercontent.com/82657336/122633661-eca0cb80-d103-11eb-9386-f032dc47f139.PNG)

* ### <ins>Peng-installan Boostrap Angular </ins>
   * Untuk membuat design ui pada halaman **_covercorausel_** kita membutuhkan penggunaan boostrap angular. Maka dari itu, sebelum menambahkan kodingan pada bagian _**" covercorausel.component.html"**_ , terlebih dahulu kita harus melakukan penginstallan boostrap angular. Tujuannya adalah agar kita bisa memakai ksemua components boostrap yang tersedia untuk angular yang dapat menunjang dalam melakukan pembuatan halaman **_covercorausel_**.

     Untuk melakukan penginstallan, pertama-tama masuklah ke web  **_Boostrap Angular_** yaitu : 
     https://ng-bootstrap.github.io/#/home

     Setelah itu, mulailah pengisntallan **_Boostrap Angular_** dengan cara masuk ke folder instalasi project angular yang sebelumnya telah dibuat, lalu ketikkan perintah berikut ke dalam cmd:

      ` ng add @ng-bootstrap/ng-bootstrap `

     Maka, nanti akan tampil proses penginstallan  **_Boostrap Angular_**  seperti percobaan yang saya lakukan berikut ini :

       ![43  Install boostrap](https://user-images.githubusercontent.com/82657336/122633957-8452e980-d105-11eb-96f7-e9b33d986b43.PNG)

   *  Setelah bootstrap terinstall, kita perlu memberi tahu Angular kita agar ia bisa mengenali bootstrap yang kita install. Untuk itu kita harus menuju ke file  **_angular.json_**   kemudian di styles array kita bisa menambahkan css bootstrap agar bisa digunakan di dalam project kita. Bootstrap yang sudah terinstall sendiri akan berada di dalam folder node_modules/bootstrap,  maka dari itu pada bagian styles **_angular.json_** harus menambahkan : 

      `"../node_modules/bootstrap/dist/css/bootstrap.min.css"` 

      Fungsi diatas akan memanggil style bootstrap yang sudah diminified. Seperti yang saya lakukan berikut ini : 

       ![43 1 Install boostrap angular json](https://user-images.githubusercontent.com/82657336/122634250-4e166980-d107-11eb-9996-993a34dac745.PNG)

      Kemudian, jangan lupa juga untuk menambahkan bootstrap js ke dalam project kita, di bagian array scripts  **_angular.json_** , dimana kita harus memasukkan fungsi :  

      `"../node_modules/bootstrap/dist/js/bootstrap.min.js"`

      Fungsi diatas akan memanggil memanggil js bootstrapnya. Seperti yang saya lakukan berikut ini : 

      ![43 1 Install boostrap angular json ke 2](https://user-images.githubusercontent.com/82657336/122634252-4f479680-d107-11eb-9f5e-733af603dd4c.PNG)

   * Lalu, agar template **_Boostrap Angular_** dapat terpanggil ketika melakukan pengkodingan, maka terlebih dahulu kita harus menambahkan file baru didalam folder " material " bernama " Boostrap.ts ". Dimana folder " material "tersebut terletak di folder src\app, tujuannya adalah agar kita tidak menyisipkan perintah import yang terlalu banyak dan berulang-ulang.., sebab kita sudah memasukkan modul-modul material boostrapnya. Setelah itu isikanlah **_Boostrap.ts_** dengan kodingan seperti gambar percobaan yang saya lakukan ini :

     ![44  Boostrap ts](https://user-images.githubusercontent.com/82657336/122634686-c847ed80-d109-11eb-9403-095b3e04bf74.PNG)


* ### <ins>Design UI/UX Halaman **_covercorausel_** </ins>
   * Pertama-tama, lakukanlah pengimportan **_BoostrapMaterial_** di " app.module.ts" dari modul **_ material.ts_** yang sebelumnya telah kita buat.

   ![44 2 app modul ts untuk boostrap](https://user-images.githubusercontent.com/82657336/122634867-f8dc5700-d10a-11eb-94b1-94f0ab232ba2.PNG)

   * Setelah itu, untuk membuat design UI pada halaman **_covercorausel_**, tambahkanlah kode program seperti yang saya lakukan pada gambar berikut ini di bagian **_covercorausel.component.html_** :

     ![45  covercorausel html](https://user-images.githubusercontent.com/82657336/122634958-583a6700-d10b-11eb-9d61-640d848c646d.PNG)

     ![45  covercorausel html2](https://user-images.githubusercontent.com/82657336/122634961-5bcdee00-d10b-11eb-8b80-9be8c914d3d7.PNG)

     ![45  covercorausel html3](https://user-images.githubusercontent.com/82657336/122634964-5ffa0b80-d10b-11eb-8a67-91232640195c.PNG)


 