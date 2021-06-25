Dalam laporan progress pekan 5 ini, saya akan menjelaskan mengenai pembuatan UI Design untuk bagian CRUD , serta setengah proses pembuatan API untuk databasenya. Baiklah, untuk melihat apa saja yang saya lakukan pada progress pekan 5 ini, silahkan simak laporan saya berikut ini.

***

# Berikut adalah langkah-langkah progress pekan 5  yang saya lakukan untuk membuat aplikasi Fashion Online Store :
## 1. Proses Pembuatan  Design UI untuk bagian CRUD: 

***

  ###   <ins>a). Proses Pembuatan  Design UI Card untuk Melakukan Create/Penambahan Produk: </ins>
* Langkah pertama yang harus dilakukan adalah membuat UI design untuk menambahkan produk baru. Dimana nantinya, kita akan membuat design UI dalam bentuk card pada file _**addproduk.component.html**_ . Kemudian pada card tersebut nantinya akan ditambahkan _**matListAvatar**_ yang berfungsi membuat avatar didalam card yang dibuat. Kemudian didalam card yang kita buat akan ditambahkan 3 menu, yaitu menu Detail, Edit, dan Delete. Caranya adalah dengan membuka file _**addproduk.component.html**_ . Kemudian buatlah kode program seperti apa yang saya lakukan pada gambar yang terlampir dibawah ini:  

   ![52  addproduk html](https://user-images.githubusercontent.com/82657336/123454043-504a5d80-d60a-11eb-81c9-5f9cadb6e4d1.PNG)

   Kemudian untuk melakukan styling pada html, maka tambahkan kode program berikut ini, yang mana kode program tersebut dimasukkan ke dalam file _**addproduk.cpmponent.scss**_ :  

   ![52  addproduk scss](https://user-images.githubusercontent.com/82657336/123454270-92739f00-d60a-11eb-8992-c8469ea8c51a.PNG)


* Langkah selanjutnya adalah melihat output dari design yang telah kita buat . Untuk melihat hasil/output dari kode program yang di buat, jalankanlah aplikasi angular yang kita buat dengan cara mengetikkan kode berikut :

  `ng s --open` atau bisa juga `ng serve`

  Maka nanti, program akan menjalankan server :` http://localhost:4200` . Kemudian ketikkanlah _**http://localhost:4200/addproduk**_ maka nanti ia akan menampilkan hasil output seperti pada gambar berikut ini:

  ![52  addproduk output](https://user-images.githubusercontent.com/82657336/123456377-fa2ae980-d60c-11eb-8f00-960cb1e7b844.PNG)


***

###   <ins>b). Proses Pembuatan  Dialog Create/Penambahan Produk:</ins>
* Pada aplikasi ini kita akan menggunakan MatDialog untuk melakukan proses penambahan data baru. Untuk membuat tampilan dialog , bukalah file _**produkdetails.component.html**_ , kemudian tambahkan kode program seperti gambar berikut ini:

  ![53  produkdetails component html](https://user-images.githubusercontent.com/82657336/123456952-a240b280-d60d-11eb-8ccb-b55850f02f0a.PNG)

  ![53  produkdetails component html2](https://user-images.githubusercontent.com/82657336/123456961-a4a30c80-d60d-11eb-8e1d-abadbdf13789.PNG)

* Langkah berikutnya adalah masukkan kode program  di bagian file  _**addproduk.component.ts**_. Tujuannya adalah untuk memunculkan form dialogs penambahan data ketika _**button "Tambah Database Produk"**_ diklik, dimana nantinya fungsi formsdialog yang ditambahkan pada bagian file  _**addproduk.component.ts**_ akan diarahkan ke html _**ProdukdetailsComponent**_ , dimana html tersebut telah dibuat pada langkah diatasnya/langkah sebelumnya. Oleh sebab itu, pada bagian ini terdapat 2 penambahan kode program , diantaranya yaitu :   

    * Tambahkan kode program di bagian file  _**addproduk.component.ts**_ seperti yang saya blok pada gambar berikut ini :

      ![52  addproduk ts](https://user-images.githubusercontent.com/82657336/123458877-beddea00-d60f-11eb-822f-95cfc69f0b15.PNG) 
 
    * Tambahkan perintah (click)="buatProduk({},-1)" pada bagian _**button "Tambah Database Produk"**_ , yang mana button tersebut telah dibuat di bagian _**addproduk.component.html**_ . Tujuan dilakukan pemanggilan fungsi buatProduk() adalah untuk memunculkan fungsi formdialog yang dibuat di bagian _**addproduk.component.ts**_ .Berikut adalah gambar kode program yang harus ditambahkan : 

      ![52  addproduk html button](https://user-images.githubusercontent.com/82657336/123458986-e46af380-d60f-11eb-9f3d-ef15199b0896.PNG)

      Bukalah browser kemudian ketikkan _**http://localhost:4200/addproduk**_ , maka ketika tombol  _**button "Tambah Database Produk"**_ diklik akan muncul formsdialog seperti gambar berikut:

      ![52  addproduk output dialogforms](https://user-images.githubusercontent.com/82657336/123459469-84288180-d610-11eb-8fbe-9070c8096f6f.PNG)

      ![52  addproduk output dialogforms2](https://user-images.githubusercontent.com/82657336/123459477-868adb80-d610-11eb-940b-fe8cce998653.PNG)


***
###   <ins>c). Proses Pembuatan  Dialog Menu Isi Detail Produk : </ins>

Dialog _**isi detail produk**_  digunakan untuk menampilkan data produk secara detail. Proses untuk membuat dialog _**isi detail produk**_  ini sama seperti saat membuat dialog _**Create/Penambahan Produk**_ yang sebelumnya telah dibahas di bagian b. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut ini:


* Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal : 

  ![55 modul isi detail](https://user-images.githubusercontent.com/82657336/123459955-29435a00-d611-11eb-846a-e0d888149498.PNG)

* Kemudian, tambahkanlah kode HTML berikut ini pada file isidetail.component.html seperti pada gambar berikut ini : 

  ![55  isi detail html](https://user-images.githubusercontent.com/82657336/123460282-97881c80-d611-11eb-88d6-c9f284b52646.PNG)

  ![55  isi detail html2](https://user-images.githubusercontent.com/82657336/123460289-99ea7680-d611-11eb-9d95-40157ef344fb.PNG)

* Tambahkan fungsi  _**isidetailProduk()**_ untuk membuka dialog  pada file _**addproduk.component.ts**_ , sehingga nantinya ketika kita mengklik menu _**Detail**_ pada bagian cardnya, ia akan membuka komponen html pada bagian  _**IsidetailComponent**_ . Berikut adalah gambar kodingannya : 

  ![52  addproduk ts isidetailproduk](https://user-images.githubusercontent.com/82657336/123461428-509b2680-d613-11eb-9b70-39e312b24601.PNG)

* Kemudian panggil fungsi _**isidetailProduk()**_ melalui tombol menu DETAIL pada list menu di file _**addproduk.component.html**_ seperti gambar berikut ini: 

  ![52  addproduk html menu detail](https://user-images.githubusercontent.com/82657336/123461923-e3d45c00-d613-11eb-8bcc-b063e6182a8e.PNG)

* Bukalah browser lalu ketikkan  _**http://localhost:4200/addproduk**_ , setelah itu klik titik tiga di sebelah kanan lalu klik bagian _**Detail**_  maka akan muncul tampilan seperti gambar berikut ini: 

  ![52  addproduk output dialogforms isi detail produk](https://user-images.githubusercontent.com/82657336/123462272-4d546a80-d614-11eb-85d9-d1b1ecdda98c.PNG)

  ![52  addproduk output dialogforms isi detail produk2](https://user-images.githubusercontent.com/82657336/123462281-4f1e2e00-d614-11eb-9a8f-b1dfc5698e8e.PNG)

 
***
###   <ins>d). Proses Pembuatan  Dialog Konfirmasi Hapus Data : </ins>
Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini : 

* Langkah pertama yang harus dilakukan adalah membuat komponen delete produk menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular. Berikut adalah gambarnya :  

  ![56  modul deleteproduk](https://user-images.githubusercontent.com/82657336/123462742-e4b9bd80-d614-11eb-997f-c2d40227c434.PNG)

* Langkah selanjutnya, buatlah fungsi _**deleteProduk()**_ , dengan tujuan  untuk menampilkan dialog hapus . Caranya adalah dengan menambahkan kodingan seperti pada gambar berikut ini di bagian _**addproduk.component.ts**_ : 

  ![52  addproduk ts deleteProduk](https://user-images.githubusercontent.com/82657336/123463193-6dd0f480-d615-11eb-9051-0ac9ca7a0f70.PNG)

* Kemudian, tambahkan fungsi _**deleteProduk()**_ pada file  _**menu button "Delete" yang ada di addproduk.component.html**_ , tujuannya adalah untuk membuka dialog  pada file _**DeleteprodukComponent**_ , sehingga nantinya ketika kita mengklik menu _**Delete**_ pada bagian cardnya, ia akan membuka komponen html pada bagian  _**DeleteprodukComponent**_ .  Sehingga nanti aplikasi mampu memanggil tindakan hapus saat pengguna menekan tombol _**Delete**_.Berikut adalah gambar kodingannya : 

  ![52  addproduk html button delete](https://user-images.githubusercontent.com/82657336/123464817-85a97800-d617-11eb-80b2-31c19af47f53.PNG)


* Selanjutnya, buatlah fungsi _**konfirmasiDelete()**_ pada file _**deleteproduk.component.ts**_ ,  dengan tujuan  untuk  memberikan nilai true saat pengguna menekan tombol Ya, Hapus!. 

  ![56  deleteproduk ts](https://user-images.githubusercontent.com/82657336/123463848-37e04000-d616-11eb-8855-7eb1d3d51940.PNG)

* Lalu, buatlah kode program html pada file _**deleteproduk.component.html**_ , seperti gambar berikut ini :

  ![56  deleteproduk html](https://user-images.githubusercontent.com/82657336/123463908-4e869700-d616-11eb-9a94-921e412c47e2.PNG)

* Bukalah browser lalu ketikkan _**http://localhost:4200/addproduk**_, kemudian klik titik tiga disebelah kanan dan klik pada bagian _**Delete**_ maka akan muncul tampilan atau alert seperti gambar berikut ini : 

  ![56  output deleteproduk](https://user-images.githubusercontent.com/82657336/123465813-cf469280-d618-11eb-9324-0b8af2a7f9ff.PNG)

  Kondisional if(result == 'true') berfungsi untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka console (Ctrl+Shift+j) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output : _**Menghapus data**_ _**saat tombol YA, Hapus! diklik**_ maka semuanya sudah betul. Seperti yang ditunjukkan oleh gambar berikut ini :  

  ![56  output deleteproduk2](https://user-images.githubusercontent.com/82657336/123466159-349a8380-d619-11eb-8143-756001730715.PNG)


***

## 2. Proses Pembuatan  REST-API Menggunakan Framework Database CodeIgnitor 4: 

***

  ###   <ins>a). Persiapan Pembuatan API </ins>
Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk penyimpanan data secara online maka data-data tersebut harus tersedia pada server.

Angular menyediakan modul agar aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP.

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.

Berikut adalah langkah-langkahnya:

* Sebelum melakukan pembuatan API menggunakan Codeigniter 4 , pastikan pada PC/Komputer anda telah memiliki Apache web service, salah satunya yaitu bisa dengan menggunakan _**aplikasi XAMPP**_ , dimana aplikasi ini nantinya akan membantu dalam melakukan pembuatan web service . Jika aplikasi tersebut belum terpasang pada perangkat Anda, maka Anda dapat membaca panduan pada tautan : https://www.niagahoster.co.id/blog/cara-instal-xampp/ (jika membutuhkan).

* Langkah selanjutnya adalah membuat database pada aplikasi _**"MySQL"**_ database. Sebelum membuat database di aplikasi _**MySQL**_ nya, jangan lupa masuk ke control panel XAMPP, dengan tujuan untuk menyhalakan bagian module _**"APACHE"**_ dan _**"MySQL"**_. Setelah kedua module tersebut berhasil running, selanjutnya bukalah aplikasi _**"MySQL"**_ kemudian buatlah database baru , disini saya menamai database-nya sebagai fashionapps, setelah itu, buatlah tabel dengan nama _**admin**_ . Lakukan seperti langkah gambar berikut ini : 

  ![5  XAMPP](https://user-images.githubusercontent.com/82657336/123469370-2b131a80-d61d-11eb-9b04-773fa8f12aac.PNG)

  ![5 1 Tabel   Database sql](https://user-images.githubusercontent.com/82657336/123469377-2cdcde00-d61d-11eb-8092-184406a0322e.PNG)

* Selanjutnya, melalui browser bukalah phpMyAdmin dengan alamat _**localhost/phpmyadmin**_. Kemudian buatlah data sample seperti gambar berikut ini :  

  ![5 2 localhost php myadmin](https://user-images.githubusercontent.com/82657336/123471249-b392ba80-d61f-11eb-8a91-9d7127f350a1.PNG)

* Persiapan selanjutnya yang sangat diperlukan adalah si frameworknya. Framework PHP yang akan kita gunakan untuk membuat API adalah **"Framework Codeigniter 4"**_ . Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Untuk memulai project dengan **"Framework Codeigniter 4"**_ , pertama-tama unduhlah **"Framework Codeigniter 4"**_ di link : https://codeigniter.com/download . Jika sudah di download, kemudian ekstraklah dan  ubah nama folder sesuai yang anda inginkan, disini saya mengubahnya menjadi _**API**_ . Lalu pindahkanlah folder ke bagian _**folder htdocs pada XAMPP**_ : 

  ![5 3 Folder API](https://user-images.githubusercontent.com/82657336/123470645-e38d8e00-d61e-11eb-9efd-e0336ac58da7.PNG)


  Pastikan isi folder adalah seperti berikut ini:

  ![5 3 Folder API2](https://user-images.githubusercontent.com/82657336/123470650-e5efe800-d61e-11eb-8f38-a9b2459c68fb.PNG)