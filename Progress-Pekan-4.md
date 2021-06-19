Pada progress pekan 4 ini, saya akan membuat 2 halaman baru, yaitu halaman untuk **_katalog-produk_** dan **_halaman dashboard_** . Karena pada pekan sebelumnya , yaitu pada laporan progress pekan 3 saya telah membuat halaman **_login_** dan **_halaman register_**, maka pada pekan 4 ini saya akan melanjutkan pembuatan laporannya  untuk membuat halaman bagian **_katalog-produk_** dan **_halaman dashboard_** . Nah, sebelum saya melanjutkan pembuatan progressnya, untuk melihat atau mengingat kembali progress pekan 3 kemarin, saya akan memasukkan tautan link progress pekan 3 , berikut adalah tautan linknya : https://github.com/berliana1900016045-uad/ProjectFashionApp/wiki/Progress-Pekan-3

Sebelum dilanjutkan untuk menjelaskan bagaimana cara saya membuat bagian halaman **_katalog-produk_** dan **_halaman dashboard_** pada progress pekan 4 ini, sebelumnya saya akan memberikan sedikkit gambaran terlebih dahulu. Jadi, pada bagian halaman **_login_** disana terdapat tombol **_Button LOGIN_**, nah konsepnya : ketika user sudah melakaukan register dan melakukan login, maka  ia akan diarahkan untuk masuk ke bagian halaman **_katalog-produk_** , dimana pada bagian halaman tersebut terdapat gambar-gambar produk, dan dibawah gambar produknya tertulis visi misi dari si toko tersebut (**_Fashion Online Store_**) . Lalu di bagian ini juga akan terdapat sebuah button bertuliskan "NEXT" , dimana ketika user mengklik button tersebut maka user akan diarahkan ke bagian **_halaman dashboard_** . Kira-kira seperti itulah sedikit gambaran apa yang akan dilakukan pada progress pekan 4 kali ini.

Baiklah, untuk melihat apa saja yang saya lakukan untuk membuat **_halaman katalog-produk_** dan **_halaman dashboard_** pada progress pekan 4 ini, silahkan simak laporan saya berikut ini.

***

# Berikut adalah langkah-langkah progress pekan 4  yang saya lakukan untuk membuat aplikasi Fashion Online Store :
## 1. Proses Pembuatan Halaman **_covercorausel_** (seperti katalog produk): 
* ### <ins>Pembuatan Komponen </ins>
Pertama-tama sebelum kita masuk ke bagian pembuatan kode program, hal yang perlu dipersiapkan adalah komponen-komponen untuk meletakkan kode program untuk membuat bagian **_halaman katalog-produk_** nantinya. Adapun untuk membuat komponen-komponen **_halaman katalog-produk_** tersebut, kita akan memasukkannya ke dalam folder/module auth yang sebelumnya pada pekan 2 telah kita buat. Dan disini saya menamai **_halaman katalog-produk_** dengan nama : **_covercorausel_**. Sehingga, kali ini untuk membuat komponen **_halaman covercorausel_** cukup mengetikkan perintah berikut ini di command prompt-nya: 

` ng g c auth/covercorausel `

Berikut adalah gambar hasil percobaan yang saya lakukan: 

![19 corausel](https://user-images.githubusercontent.com/82657336/122632841-8a45cc00-d0ff-11eb-9f7e-14a00652502b.PNG)


* ### <ins>Peroutingan/Navigasi </ins>
Selanjutnya, hal yang harus kita lakukan adalah melakukan pembuatan routing terlebih dahulu, agar nantinya ketika tombol _**" button LOGIN pada bagian halaman login "**_  diclick, ia mampu mengarahkannya ke bagian  halaman **_covercorausel_**.  Untuk membuat konsep routing tersebut caranya adalah dengan menambahkan kode di bagian _**" app-routing.module.ts"**_ berupa :

     {
    path: 'login',
    component:LoginComponent}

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
Pertama-tama, lakukanlah pengimportan **_BoostrapMaterial_** di " app.module.ts" dari modul **_ material.ts_** yang sebelumnya telah kita buat.

![44 2 app modul ts untuk boostrap](https://user-images.githubusercontent.com/82657336/122634867-f8dc5700-d10a-11eb-94b1-94f0ab232ba2.PNG)

Setelah itu, untuk membuat design UI pada halaman **_covercorausel_**, tambahkanlah kode program seperti yang saya lakukan pada gambar berikut ini di bagian **_covercorausel.component.html_** :

![45  covercorausel html](https://user-images.githubusercontent.com/82657336/122634958-583a6700-d10b-11eb-9d61-640d848c646d.PNG)

![45  covercorausel html2](https://user-images.githubusercontent.com/82657336/122634961-5bcdee00-d10b-11eb-8b80-9be8c914d3d7.PNG)

![45  covercorausel html3](https://user-images.githubusercontent.com/82657336/122634964-5ffa0b80-d10b-11eb-8a67-91232640195c.PNG)


* ### <ins>Melihat Output halaman **_covercorausel_**</ins>
Untuk melihat hasil/output dari kode program halaman **_covercorausel_** yang di buat, jalankanlah aplikasi angular yang kita buat dengan cara mengetikkan kode berikut : 

  `ng s --open `  atau bisa juga `ng serve`

Maka nanti, program akan menjalankan server : `http://localhost:4200` . Sehingga, ketika kita mengklik _**" Button LOGIN di bagian halaman cover "**_ , ia nantinya akan langsung diarahkan atau dinavigasikan ke bagian _**" http://localhost:4200/login "**_ , kemudian ketika kita mengklik _**" Button LOGIN di bagian halaman login "**_ , ia nantinya akan langsung diarahkan atau dinavigasikan ke bagian _**" http://localhost:4200/covercorausel "**_ yang kita buat.

Maka tampilan hasil output  dari kodingan halaman **_covercorausel_**  yang saya buat adalah seperti ini : 

![OUTPUT CORAUSEL1](https://user-images.githubusercontent.com/82657336/122635197-c3386d80-d10c-11eb-81f9-be69b619f56d.PNG)

![OUTPUT CORAUSEL2](https://user-images.githubusercontent.com/82657336/122635204-c7648b00-d10c-11eb-9c80-2900f0c6e0bc.PNG)

![OUTPUT CORAUSEL3](https://user-images.githubusercontent.com/82657336/122635214-d0edf300-d10c-11eb-9ef3-cdfc2051b759.PNG)

![OUTPUT CORAUSEL4](https://user-images.githubusercontent.com/82657336/122635216-d4817a00-d10c-11eb-8fc9-43a69a22fca7.PNG)


***

## 2. Proses Pembuatan Halaman Fashionapp/Dashboard : 
* ### <ins>Pembuatan komponen </ins>
Pertama-tama sebelum kita masuk ke bagian pembuatan kode program, hal yang perlu dipersiapkan adalah komponen-komponen untuk meletakkan kode program untuk membuat bagian **_halaman dashboard_** nantinya. Pada bagian dashboard ini konsepnya saya akan membuat seperti children/memiliki anak turunannya. 

Sehingga, pertama-tama yang harus dilakukan adalah dengan membuat sebuah modul yang akan dijadikan sebagai induknya. Disini saya akan membuat module dengan nama : **_fashionapp_** . Untuk membuat module tersebut jalankan perintah berikut :

`ng g module fashionapp`

Berikut adalah gambar hasil percobaan saya :

![5 ng module](https://user-images.githubusercontent.com/82657336/121801194-4c105e80-cc60-11eb-94bd-5e5c33642582.PNG)

Setelah berhasil membuat " modul fashionapp (fashionapp.module) " , maka langkah selanjutnya adalah membuat komponen " fashionapp ". Caranya adalah dengan mengetikkan : `ng g c fashionapp/fashionapp` . Sehingga, nantinya perintah diatas akan membuat komponen baru yang secara otomatis akan masuk kedalam modul " fashionapp " dan nantinya ia akan memperbaharui module " fashionapp "  yang sebelumnya telah dibuat . Sesuai dengan desain yang akan dibuat, maka saya membuat beberapa komponen yang terkandung didalamnya, yaitu : 

    * produk details ==> dengan cara mengetikkan kode : `ng g c fashionapp/produkdetails`
    * add produk  ==> dengan cara mengetikkan kode : `ng g c fashionapp/addproduk`
    * dashboard produk ==> dengan cara mengetikkan kode : `ng g c fashionapp/dashboard`

Berikut adalah gambar hasil percobaan saya ketika membuat komponen _**" modul fashionapp (fashionapp.module) "**_ :

![5  fashionapps](https://user-images.githubusercontent.com/82657336/121801606-5895b680-cc62-11eb-9a95-0ec10358dc3a.PNG)



* ### <ins>Peroutingan/Navigasi </ins>
Selanjutnya, hal yang harus kita lakukan adalah melakukan pembuatan routing terlebih dahulu, agar nantinya ketika tombol _**" button NEXT pada bagian halaman covercorausel "**_  diclick, ia mampu mengarahkannya ke bagian  halaman **_fashionapp_**.  Pembuatan konsep routing kali ini saya akan menggunakan loadchildren, tujuannya adalah agar semua anak turunan dari induk module fashionapp bisa terpanggil dan dibungkus dalam satu kesatuan. Untuk membuat routing tersebut, caranya adalah dengan menambahkan kode di bagian _**" app-routing.module.ts"**_ berupa :

     {
    path: 'fashionapp',
    loadChildren:()=>import('./fashionapp/fashionapp.module').then(mod=>mod.FashionappModule)}

Lakukanlah seperti gambar hasil percobaan yang saya lakukan:

-Note : Tambahkan seperti apa yang saya blok pada gambar berikut ini 
![40 app routing fashionapp module  ts2](https://user-images.githubusercontent.com/82657336/122635751-d8fb6200-d10f-11eb-81bd-6032f46b8648.PNG)

![40 app routing fashionapp module ts](https://user-images.githubusercontent.com/82657336/122635757-dac52580-d10f-11eb-980f-ef9626b57f0b.PNG)

Kemudian, pada bagian _**" fashionapp.module.ts"**_ tambahkanlah Routes yang berguna untuk melakukan pemanggilan terhadap seluruh anak turunan yang akan digunakan, sehingga nantinya ketika diarahkan/dinavigasikan children dari module _**" fashionapp.module**_ bisa work/terpanggil semuanya . Lakukanlah seperti apa yang saya lakukan pada gambar berikut ini :  

![41  fashion app modul ts](https://user-images.githubusercontent.com/82657336/122635944-d5b4a600-d110-11eb-893f-ad93dd05d6b7.PNG)

Setlah itu, pada bagian _**" covercorausel.component.html"**_ tambahkanlah router link yang mengarah ke halaman **_fashionapp_**, seperti apa yang saya blok pada gambar berikut ini :  

![41  cover corausel mengarah ke fashion app](https://user-images.githubusercontent.com/82657336/122636323-e36b2b00-d112-11eb-84d0-16861aae15d0.PNG)

Maka nantinya, ketika _**" button NEXT pada bagian halaman covercorausel "**_  diclick, nanti akan memunculkan output seperti gambar berikut ini:

![42  OUTPUT fashion app modul ts](https://user-images.githubusercontent.com/82657336/122636381-3218c500-d113-11eb-80d2-050b1c90376c.PNG)


* ### <ins>Design UI/UX Halaman **_fashionapp_** </ins>
Untuk membuat design UI pada halaman **_fashionapp_**, tambahkanlah kode program seperti yang saya lakukan pada gambar berikut ini di bagian **_fashionapp.component.html_** :

![42  UI,UX fashionapp component html](https://user-images.githubusercontent.com/82657336/122636451-9045a800-d113-11eb-9c4f-1464f73802e5.PNG)

![42  UI,UX fashionapp component html2](https://user-images.githubusercontent.com/82657336/122636454-920f6b80-d113-11eb-9e96-8f4579a1ab51.PNG)

Selanjutnya, tambahkanlah kode program seperti yang saya lakukan pada gambar berikut ini di bagian **_fashionapp.component.scss_** :

![42  UI,UX fashionapp component scss](https://user-images.githubusercontent.com/82657336/122636479-afdcd080-d113-11eb-87d3-5d9377db2a9d.PNG)


Setelah itu, tambahkanlah kode program seperti yang saya lakukan pada gambar berikut ini di bagian **_fashionapp.component.ts_** :

Tujuannya adalah agar router link yang dimasukkan pada bagian **_fashionapp.component.html_** ketika diclick ia bisa mengarahkan/menavigasikan sesuai dengan router link yang dipanggil

![42  UI,UX fashionapp component ts](https://user-images.githubusercontent.com/82657336/122636560-2083ed00-d114-11eb-82f7-e7245c8fcff8.PNG)

![42  UI,UX fashionapp component ts2](https://user-images.githubusercontent.com/82657336/122636564-224db080-d114-11eb-84e8-968490d9afc1.PNG)


* ### <ins>Melihat Output halaman **_fashionapp_**</ins>
Untuk melihat hasil/output dari kode program halaman **_fashionapp_** yang di buat, jalankanlah aplikasi angular yang kita buat dengan cara mengetikkan kode berikut : 

  `ng s --open `  atau bisa juga `ng serve`

Maka nanti, program akan menjalankan server : `http://localhost:4200` . Sehingga, ketika kita mengklik _**" Button LOGIN di bagian halaman cover "**_ , ia nantinya akan langsung diarahkan atau dinavigasikan ke bagian _**" http://localhost:4200/login "**_ , kemudian ketika kita mengklik _**" Button LOGIN di bagian halaman login "**_ , ia nantinya akan langsung diarahkan atau dinavigasikan ke bagian _**" http://localhost:4200/covercorausel "**_ yang kita buat. Selanjutnya, ketika kita mengklik _**" Button NEXT di bagian halaman covercorausel "**_ , ia nantinya akan langsung diarahkan atau dinavigasikan ke bagian _**" http://localhost:4200/fashionapp "**_ 

Maka tampilan hasil output  dari kodingan halaman **_fashionapp_**  yang saya buat adalah seperti ini : 

![OUTPUT FASHION APP](https://user-images.githubusercontent.com/82657336/122636718-e2d39400-d114-11eb-9dda-37193ee66d57.PNG)

***

Pada progress pekan 4 ini, bagian dashboard/produk nya belum saya isi apa-apa, dikarenakan saya masih memahami dan mencari cara agar tampilannya bisa sesuai dengan aplikasi store/penjualan. Jadi untuk progress pekan 4 ini cukup sekian, dan untuk progress pekan 5 saya akan mencoba untuk menambahkan API pada project aplikasi yang saya buat.


***
