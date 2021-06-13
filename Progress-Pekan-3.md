Pekan 3 merupakan lanjutan progress dari pekan 2. Berikut saya masukkan tautan progress pekan 2 untuk melihatnya : https://github.com/berliana1900016045-uad/ProjectFashionApp/wiki/Progress-Pekan-2

Karena sebelumnya pada pekan 2 saya sudah membuat bagian halaman cover, dengan output sebagai berikut : 

![OUTPUT PEKAN 2](https://user-images.githubusercontent.com/82657336/121804401-72d69100-cc70-11eb-8113-4327e08699e9.PNG)

Maka, pada laporan progress pekan 3 ini saya akan menjelaskan mengenai bagaimana cara membuat bagian halaman login dan register.

***

# Berikut adalah langkah-langkah progress pekan 3 yang saya lakukan untuk membuat aplikasi Fashion Online Store :
## 1. Proses pembuatan halaman login : 
* ### <ins>Peroutingan/Navigasi </ins>
Pertama-tama kita harus membuat routing terlebih dahulu, agar nantinya tombol _**" button LOGIN "**_  pada bagian halaman cover dapat mengarah ke halaman login . Caranya adalah dengan menambahkan kode di bagian _**" app-routing.module.ts"**_ : 

` {`
    `path: 'login',`
    `component:LoginComponent`
  `},`


Berikut adalah gambar hasil percobaan saya lakukan: 

![11  app routing module ts](https://user-images.githubusercontent.com/82657336/121805870-4f631480-cc77-11eb-9333-eea85da32923.PNG)

Setelah menambahkan peroutingan untuk bagian login, maka langkan selanjutnya adalah membuat design ui untuk halaman login.


* ### <ins>Design UI Halaman Login</ins>
Untuk membuat design ui pada halaman login, tambahkanlah kode program seperti yang saya lakukan pada gambar berikut ini di bagian _**" login.component.html "**_ : 

![16 login bener](https://user-images.githubusercontent.com/82657336/121808010-de285f00-cc80-11eb-8001-fb531613aa9b.PNG)


![16 login bener2](https://user-images.githubusercontent.com/82657336/121808014-e08ab900-cc80-11eb-97b7-a4f723dc76d6.PNG)


Setelah itu, tambahkan kode program berikut ini di bagian _**" login.component.ts "**_

![17 login2](https://user-images.githubusercontent.com/82657336/121808074-26e01800-cc81-11eb-8808-285da29b01d4.PNG)

* ### <ins>Melihat Output halaman LOGIN</ins>
Untuk melihat hasil/output dari kode program halaman LOGIN yang di buat, jalankanlah aplikasi angular yang kita buat dengan cara mengetikkan kode berikut : 

  `ng s --open atau bisa juga ng serve `
Maka nanti, program akan menjalankan server : `http://localhost:4200/login` . Sehingga, ketika kita mengklik _**" Button LOGIN di bagian halaman cover "**_ , ia nantinya akan langsung diarahkan atau dinavigasikan ke bagian _**" http://localhost:4200/login "**_ , karena pada bagian  _**" cover.component.html "**_  pada bagian buttonnya telah dimasukkan `routerLink="/login" ` dan pada bagian _**" app-routing.module.ts"**_ juga telah ditambahkan: 

` {`
    `path: 'login',`
    `component:LoginComponent`
  `},`



Maka tampilan hasil outputnya  dari kodingan halaman LOGIN yang saya buat adalah seperti ini : 

![login](https://user-images.githubusercontent.com/82657336/121808600-6e67a380-cc83-11eb-9f3f-d885beffe44f.PNG)

***

## 2. Proses pembuatan halaman Register : 
* ### <ins>Peroutingan/Navigasi </ins>
Pertama-tama kita harus membuat routing terlebih dahulu, agar nantinya tombol _**" button REGISTER "**_  pada bagian halaman cover dapat mengarah ke halaman register . Caranya adalah dengan menambahkan kode di bagian _**" app-routing.module.ts"**_ berupa : 

`  {
    path: 'register',
    component: RegisterComponent
  },`


Berikut adalah gambar hasil percobaan saya lakukan: 

![11  app routing module ts](https://user-images.githubusercontent.com/82657336/121805870-4f631480-cc77-11eb-9333-eea85da32923.PNG)

Setelah menambahkan peroutingan untuk bagian register, maka langkan selanjutnya adalah membuat design ui untuk halaman register.

* ### <ins>Design UI Halaman Register</ins>
Untuk membuat design ui pada halaman register, tambahkanlah kode program seperti yang saya lakukan pada gambar berikut ini di bagian _**" register.component.html "**_ : 

![18 register](https://user-images.githubusercontent.com/82657336/121808699-f77eda80-cc83-11eb-923d-06a9da7e5ac3.PNG)



Setelah itu, tambahkan kode program berikut ini di bagian _**" register.component.ts "**_ : `hide:boolean=true;`. Tujuannya adalah agar icon hide pada password tidak error ketika dilakukan running di server localhost/4200/register. Berikut adalah gambar hasil percobaan saya : 

![18 register2](https://user-images.githubusercontent.com/82657336/121808785-5b090800-cc84-11eb-9bcd-1b62561a1fd2.PNG)


* ### <ins>Melihat Output halaman REGISTER</ins>
Untuk melihat hasil/output dari kode program halaman REGISTER yang di buat, jalankanlah aplikasi angular yang kita buat dengan cara mengetikkan kode berikut : 

  `ng s --open atau bisa juga ng serve `

Maka nanti, program akan menjalankan server : `http://localhost:4200/register` . Sehingga, kita mengklik _**" Button REGISTER di bagian halaman cover "**_ , ia nantinya akan langsung diarahkan atau dinavigasikan ke bagian _**" http://localhost:4200/register "**_ , karena pada bagian  _**" cover.component.html "**_  pada bagian buttonnya telah dimasukkan `routerLink="/register" ` dan pada bagian _**" app-routing.module.ts"**_ juga telah ditambahkan: 

` {`
    `path: 'register',`
    `component:RegisterComponent`
  `},`



Maka tampilan hasil output dari kodingan halaman REGISTER  yang saya buat adalah seperti ini : 

![REGISTER](https://user-images.githubusercontent.com/82657336/121808889-c226bc80-cc84-11eb-81fc-bc926b8ce185.PNG)


***


Untuk progress pekan 3 saya cukupkan sampai disini dahulu, tadinya saya ingin sekalian mengupload bagian dashboard tapi kodingannya belum selesai, jadi hal tersebut akan saya lanjutkan di laporan minggu depan