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

* ### <ins>Design UI/UX Halaman **_covercorausel_**  </ins>
Selanjutnya, 

 