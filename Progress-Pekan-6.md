Dalam laporan progress pekan 6 ini, saya akan menjelaskan mengenai cara melakukan pembuatan restAPI sebagai salah satu bentuk backend databasenya , dimana pada pembuatan restApi ini saya memanfaatkan penggunaan framework CodeIgniter 4 dalam bahasa PHP, sehingga nantinya ketika restAPI yang dibuat bisa berjalan dengan baik kita bisa melakukan fungsi CRUD pada project aplikasi yang saya buat. Baiklah, untuk melihat apa saja yang saya lakukan pada progress pekan 6 ini, silahkan simak laporan saya berikut ini.

***
# Berikut adalah langkah-langkah progress pekan 6  yang saya lakukan untuk membuat aplikasi Fashion Online Store :
## 1. Proses Pembuatan  Rest API sebagai Backend Databasenya: 

***

  ###   <ins>a).Pembuatan Database dan Tabel : </ins>
Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk penyimpanan data secara online maka data-data tersebut harus tersedia pada server.

Angular menyediakan modul agar aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP.

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.

Berikut adalah langkah-langkahnya:

* Sebelum melakukan pembuatan API menggunakan Codeigniter 4 , pastikan pada PC/Komputer anda telah memiliki Apache web service, salah satunya yaitu bisa dengan menggunakan _**aplikasi XAMPP**_ , dimana aplikasi ini nantinya akan membantu dalam melakukan pembuatan web service . Jika aplikasi tersebut belum terpasang pada perangkat Anda, maka Anda dapat membaca panduan pada tautan : https://www.niagahoster.co.id/blog/cara-instal-xampp/ (jika membutuhkan).

* Langkah selanjutnya adalah membuat database pada aplikasi _**"MySQL"**_ database. Sebelum membuat database di aplikasi _**MySQL**_ nya, jangan lupa masuk ke control panel XAMPP, dengan tujuan untuk menyhalakan bagian module _**"APACHE"**_ dan _**"MySQL"**_. Setelah kedua module tersebut berhasil running, selanjutnya bukalah aplikasi _**"MySQL"**_ kemudian buatlah database baru , disini saya menamai database-nya sebagai _**fashionapps**_, setelah itu, buatlah tabel dengan nama _**admin**_ . Lakukan seperti langkah gambar berikut ini : 

  ![5  XAMPP](https://user-images.githubusercontent.com/82657336/123469370-2b131a80-d61d-11eb-9b04-773fa8f12aac.PNG)

  ![5 1 Tabel   Database sql](https://user-images.githubusercontent.com/82657336/123764892-6cdae400-d8ef-11eb-9a7c-2dc180b00b82.PNG)

* Selanjutnya, melalui browser bukalah phpMyAdmin dengan alamat _**localhost/phpmyadmin**_. Kemudian buatlah data sample seperti gambar berikut ini :  

  ![5 2 localhost php myadmin](https://user-images.githubusercontent.com/82657336/123471249-b392ba80-d61f-11eb-8a91-9d7127f350a1.PNG)


***
###   <ins>b).Proses Pembuatan Rest Api Menggunakan Framework CodeIgniter4  </ins>
* Persiapan selanjutnya yang sangat diperlukan adalah si frameworknya. Framework PHP yang akan kita gunakan untuk membuat API adalah **"Framework Codeigniter 4"**_ . Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Untuk memulai project dengan **"Framework Codeigniter 4"**_ , pertama-tama unduhlah **"Framework Codeigniter 4"**_ di link : https://codeigniter.com/download . Downloadlah seperti yang ada pada gambar berikut ini : 

  ![5 0 CI4](https://user-images.githubusercontent.com/82657336/123766000-7749ad80-d8f0-11eb-9c73-d0580f1acb89.PNG)


  Jika sudah di download, kemudian ekstraklah dan  ubah nama folder sesuai yang anda inginkan, disini saya mengubahnya menjadi _**API**_ . Lalu pindahkanlah folder ke bagian _**folder htdocs pada XAMPP**_ : 

  ![5 3 Folder API](https://user-images.githubusercontent.com/82657336/123766896-44ec8000-d8f1-11eb-9219-e5636d1285ab.PNG)

  Pastikan isi folder , dan pastikan isi folder adalah seperti gambar berikut ini:

  ![5 3 Folder API2](https://user-images.githubusercontent.com/82657336/123766907-474eda00-d8f1-11eb-895d-0238307b625c.PNG)

* Selanjutnya, kita akan masuk ke dalam tahap pengaturan si framework CI4 yang sebelumnya telah kita download . Caranya adalah : buka terlebih dahulu software/aplikasi source code. Disini saya menggunakan software _**"Visual Studio Code"**_ .  Lalu, ikutilah langkah-langkah berikut untuk melakukan pengaturan rest Api pada framework _**"CodeIgniter4"**_ .

  * ### Melakukan Konfigurasi Database 
    Pertama-tama , aturlah terlebih dahulu koneksi untuk ke databasenya. Tujuannya adalah agar database yang sebelumnya telah kita buat melalui _**"MySQL"**_ bisa terhubung dengan framewok _**"CodeIgniter4"**_ ini. Caranya adalah buka file _**app/config/database.php**_ , kemudian temukan kode seperti gambar berikut ini:

    ![5 4 database php](https://user-images.githubusercontent.com/82657336/123769208-3f903500-d8f3-11eb-9b04-70a15669ce69.PNG)


     Setelah itu, lakukanlah beberapa pengubahan, diantaranya yaitu: 
      * Pada bagian _**database sesuaikanlah dengan nama database yang kamu buat**_ .
      * Setelah itu ubahlah _**username menjadi : "root"**_ ,
      * Dan ubah pula bagian _**hostname agar menjadi : "localhost"**_ . 
    
     Ubahlah seperti percobaan yang saya lakukan pada gambar berikut ini : 

     ![5 4 database php2](https://user-images.githubusercontent.com/82657336/123769219-41f28f00-d8f3-11eb-83fc-b86e75226082.PNG)


  * ### Melakukan Penanganan Ketika Terjadi Error
    Selanjutnya, ini adalah salah satu bagian yang penting! Supaya nantinya kita memiliki interface yang baik untuk menangani error, temukanlah file env pada root project, kemudian rename (ganti nama) menjadi _**.env**_ dan open file tersebut. Kemudian temukan kode berikut ini:

    ![5 5 env](https://user-images.githubusercontent.com/82657336/123770150-3ce20f80-d8f4-11eb-9617-2dd3bde34fd6.PNG)

    Lalu ubahlah bagian _**" CI_ENVIRONMENT = production "**_  menjadi ; 
    _**" CI_ENVIRONMENT = development "**_ , dan jangan lupa hapuslah tanda **#** agar perubahan bisa dibaca oleh program , sehingga nantinya kita bisa mengetahui error pada saat proses koneksi. Tujuan diubah menjadi ke mode development adalah karena mode ini akan membantu kita dalam mempermudah melacak error saat Anda membangun project. Lakukan seperti gambar berikut ini: 

    ![5 5 env bnr](https://user-images.githubusercontent.com/82657336/123770566-95b1a800-d8f4-11eb-963d-8467ed02befd.PNG)


  * ### Melakukan Pembuatan File Model 
    Buat sebuah file model pada folder _**"app/Models"**_ . Disini saya membuat file model dengan nama _**FashionappsModel**_ . Lalu ketikkanlah kode program berikut ini, tapi dengan syarat : **harus disesuaikan dengan nama tabel dan isi tabel yang telah dibuat sebelumnya** .  Berikut adalah gambar kode program file model _**FashionappsModel**_ : 
 
    ![5 6 fashionapps model php](https://user-images.githubusercontent.com/82657336/123772555-20df6d80-d8f6-11eb-825e-5aa59caee861.PNG)

  * ### Melakukan Pembuatan File Controller
    Selanjutnya, buatlah sebuah file controller bernama _**produk.php**_ pada folder _**app/Controllers**_. Pada restful api ini nantinya akan dibuat fungsi **get/produk, get/produk/{id}, post/produk, put/produk/{id}, dan delete/produk/{id}** . Berikut adalah gambar kode program untuk file controller  _**"produk.php"**_: 

    ![5 7 produk php](https://user-images.githubusercontent.com/82657336/123773762-15d90d00-d8f7-11eb-98c4-dc6057370ce5.PNG)

    ![5 7 produk php2](https://user-images.githubusercontent.com/82657336/123773780-183b6700-d8f7-11eb-88af-bf2a8cfeeeb5.PNG)

    ![5 7 produk php3](https://user-images.githubusercontent.com/82657336/123773791-196c9400-d8f7-11eb-867a-5ed9245f4fd2.PNG)

    ![5 7 produk php4](https://user-images.githubusercontent.com/82657336/123773800-1a9dc100-d8f7-11eb-8bf6-87758e63738d.PNG)

  * ### Melakukan Konfigurasi Routes
    Langkah terakhir dari pembuatan rest API yang tidak kalah pentingnya yaitu melakukan sedikit konfigurasi pada file Routes.php yang terdapat pada folder _**"app/Config/Routes.php"**_ . Temukan kode program berikut : 

    ![5 8 routes php](https://user-images.githubusercontent.com/82657336/123774357-8718c000-d8f7-11eb-9b7b-41feb9544082.PNG)

    Kemudian, ubahlah menjadi : _**$routes->resource('produk');**_  , seperti yang ditunjukkan oleh gambar berikut ini : 

    ![5 8 routes php bener](https://user-images.githubusercontent.com/82657336/123774373-8c760a80-d8f7-11eb-9da4-4146a9f9b586.PNG)


***

###   <ins>c).Melakukan Testing Rest Api Yang Sudah Dibuat Menggunakan Framework CodeIgniter4  </ins>
Sebelum melakukan testing bukalah CMD terlebih dahulu, lalu masuk ke dalam folder :` C:\xampp\htdocs\resttapii`
. Kemudian ketikkan perintah : `php spark serve` untuk menjalankan CI4 dan mendeteksi error pada isi kodingan di restapi. Maka nanti akan muncul tampilan seperti gambar berikut ini : 

![5 8 php spark serve](https://user-images.githubusercontent.com/82657336/123779800-bf6ecd00-d8fc-11eb-9ef6-cb3f407d834a.PNG)

Kemudian, lakukanlah pengecekan apakah rest API yang telah kita buat telah tersambung dengan databasenya ataukah belum. Caranya adlaah dengan mengetikkan di browser berupa : `localhost:8080/produk` . Kemudian, jika muncul tampilan seperti gambar dibawah ini , maka tandanya kita berhasil melakukan koneksi antara rest API dengan database yang kita buat. Berikut adalah gambarnya :  

![5 9 ouput produk](https://user-images.githubusercontent.com/82657336/123779808-c1d12700-d8fc-11eb-9ca5-597c3d6872a8.PNG)

Selanjutnya kita akan melakukan testing untuk menguji coba API yang telah kita buat. Sebenarnya ada banyak tools yang dapat digunakan untuk melakukan testing API, tapi pada laporan kali  ini, saya menggunakan aplikasi/software _**POSTMAN**_ . Jika belum memiliki aplikasinya, kita bisa mendownloadnya di link berikut ini : https://www.postman.com/downloads/ . Jika anda scroll ke bawah, terdapat banyak pilihan yang bisa didownload, tapi sesuaikan saja dengan versi PC yang digunakan :
 
![5 8 postman](https://user-images.githubusercontent.com/82657336/123780995-f0033680-d8fd-11eb-84ef-d669341aa736.PNG)

Setelah berhasil di download, kemudian lakukanlah penginstallan aplikasi/software _**POSTMAN**_ tersebut.

Setelah itu, lakukanlah sesuai dengan langkah-langkah berikut ini untuk melakukan uji coba/testing rest Api yang kita buat, apakah ia sudah bisa melakukann fungsi/method _**GET, POST, PUT, DELETE**_  . 

### Berikut adalah langkah-langkah untuk melakukan testing rest API di aplikasi/software _**POSTMAN**_ :  

* ### Get All Product (GET)
  Pertama kita akan menampilkan seluruh isi database dengan menggunakan _**methode GET **_. Ketikan URL berikut pada kolom URL Postman : 

  https://localhost:8080/produk .

  Lalu, pilih _**method GET**_ , kemudian _**klik tombol Send**_ . Maka nanti akan terlihat hasilnya seperti gambar dibawah ini :
  
  ![6 0 postman get](https://user-images.githubusercontent.com/82657336/123782165-3a38e780-d8ff-11eb-95a7-ac25de0d033b.PNG)

  Apabila muncul tampilan seperti gambar diatas dengan status berhasil maka fungsi **GET** berhasil digunakan. Pada gambar diatas dapat dilihat bahwa EndPoint untuk **GET Semua Data Produk** berjalan dengan baik .

* ### Get Single Product (GET)
  Kedua , kita akan menampilkan data dari database sesuai id yang dipilih dengan menggunakan _**methode GET**_ .  Karena di langkah sebelumnya isi table databasenya hanya satu data, maka kita bisa menambahkannya 1-2 data baru lagi guna untuk mengetes koneksi. Ketikan URL berikut pada kolom URL Postman : 

  https://localhost:8080/produk/3
  Lalu , pilih _**method POST**_ , _**klik tombol Send**_ . Maka nanti akan terlihat hasilnya seperti gambar dibawah ini :

  ![6 0 postman get produk yg ke 2](https://user-images.githubusercontent.com/82657336/123782158-37d68d80-d8ff-11eb-9d00-233e06965dac.PNG)

  Apabila muncul tampilan seperti gambar diatas dengan status berhasil maka fungsi **GET** berhasil digunakan. Pada gambar diatas dapat dilihat bahwa EndPoint untuk **GET Single Produk** berjalan dengan baik.

  **Perhatian:** Harap ketika melakukan pemasukkan id mohon disesuaikan dengan data yang Anda miliki!


* ### Create New Product (POST)
  Ketiga, kita akan membuat postingan baru ke dalam database dengan  cara menggunakan _**methode POST**_ . Ketikan URL berikut pada kolom URL Postman : 

  https://localhost:8080/produk 

  Lalu, pilih method _**" POST => Body => form-urlencoded => Masukan KEY dan VALUE => dan klik Send "**_ . Maka nanti akan terlihat hasilnya seperti gambar dibawah ini :

  ![6 1 postman post](https://user-images.githubusercontent.com/82657336/123784031-37d78d00-d901-11eb-8764-95789d4dab09.PNG)

  ![6 1 postman post respon](https://user-images.githubusercontent.com/82657336/123784040-3a39e700-d901-11eb-9334-20a99663b3de.PNG)


   Apabila muncul tampilan seperti gambar diatas dengan _** status/response berupa 201 dan message: Data Saved**_ maka fungsi **PUT** berhasil digunakan dan data berhasil tersimpan di database. 

   Kemudian, untuk mengeceknya, apakah proses penambahan data tersebut benar-benar tersimpan didatabase ataukah tidak, kita bisa membukanya di link :  http://localhost/phpmyadmin/ . Lalu lihatlah , seperti yang ada pada gambar berikut ini : 

  ![6 1 postman post output di database](https://user-images.githubusercontent.com/82657336/123784770-fa273400-d901-11eb-8486-a4a66aeceefa.PNG)

   Dapat dilihat, bahwa dari gambar diatas telah terjadi penambahan data , dimana penambahan data tersebut berada pada baris ke empat.


* ### Update Product (PUT)
  Keempat, kita akan menampilkan data setelah di update dengan _**methode PUT**_ . Sebelum melakukan _**methode PUT**_  , saya akan memperlihatkan terlebih dahulu, bagian mana yang akan dialkukan peng-updatean/pembaharuan. Bagian yang saya stabilo warna kuning pada gambar dibawah ini adalah bagian yang akan saya lakukan _**methode PUT**_  untuk diedit : 

  ![6 2 bahan untuk update](https://user-images.githubusercontent.com/82657336/123785980-5dfe2c80-d903-11eb-82ee-b07f8d58fdd5.PNG)

  Lalu, barulah kita masuk ke proses testing untuk _**methode PUT**_ . Caranya adalah : Ketikan URL berikut pada kolom URL Postman : 
  
  https://localhost:8080/produk/3  

  Kemudian _**pilih method PUT => Body => form-urlencoded => Masukan KEY dan VALUE => dan klik Send**_ . Maka akan muncul tampilan seperti berikut dengan mengupdate data yang ber _**id = 3**_ dibagian _**"dikirim_dari"**_ : 

  ![6 2 postman put atau update](https://user-images.githubusercontent.com/82657336/123786405-d7961a80-d903-11eb-9ac3-4c7198fc9177.PNG)

  Apabila muncul tampilan  _**status/response berupa 200 dan message: Data Update**_ maka fungsi **PUT** berhasil digunakan dan data berhasil terupdate di database sesuai dengan id product yang di update. Seperti gambar response yang ada dibawah ini : 

  ![6 2 postman put atau update response](https://user-images.githubusercontent.com/82657336/123786605-16c46b80-d904-11eb-97ea-5f4c96fb06e6.PNG)

   Kemudian, untuk mengeceknya, apakah proses update data tersebut benar-benar tersimpan didatabase ataukah tidak, kita bisa mengeceknya dengan cara:

    * **Melakukan  _methode GET_**

      ![6 2 bahan setelah diupdate](https://user-images.githubusercontent.com/82657336/123786785-4b382780-d904-11eb-9f2c-c57cabed386a.PNG)

    * **Membuka di link :  http://localhost/phpmyadmin/ .** Lalu lihatlah , seperti yang ada pada gambar berikut ini : 

      ![6 2 bahan setelah diupdate database](https://user-images.githubusercontent.com/82657336/123786704-3196e000-d904-11eb-9f99-28d04feb7f51.PNG)

* ### Delete Product (DELETE)
  Terakhir kita akan melakukan proses penghapusan data dan memunculkan data setelah di hapus dengan menggunakan _**method DELETE**_ . Sebelum melakukan _**methode DELETE**_  , saya akan memperlihatkan terlebih dahulu, bagian mana yang akan dilakukan penghapusan/deleting. Bagian yang saya stabilo warna kuning pada gambar dibawah ini adalah bagian yang akan saya lakukan _**methode DELETE**_  untuk dihapus dari tabel yang ada dalam _**database "fashionapps"**_ : 

  ![6 3 bahan untuk di delete](https://user-images.githubusercontent.com/82657336/123789394-4de84c00-d907-11eb-8a22-eaac1548c626.PNG)

  Lalu, barulah kita masuk ke proses testing untuk _**methode DELETE**_ . Caranya adalah : Ketikan URL berikut pada kolom URL Postman : 
  
  https://localhost:8080/produk/3  

  Kemudian _**pilih method DELETE => dan klik Send**_ . Maka akan muncul tampilan seperti berikut ini : 

  ![6 3 postman delete](https://user-images.githubusercontent.com/82657336/123789708-a91a3e80-d907-11eb-9840-f93fac9c6e41.PNG)

   Apabila muncul tampilan  _**status/response berupa 200 dan message: Data Deleted**_ maka fungsi **DELETED** berhasil digunakan dan data berhasil dihapus di database sesuai dengan id product yang di pilih. Kemudian, untuk mengeceknya, apakah proses delete data tersebut benar-benar berhasil dan terhapus didatabase ataukah tidak, kita bisa mengeceknya dengan cara: Membuka di link :  http://localhost/phpmyadmin/ . Lalu lihatlah : 

  ![6 3 output delete](https://user-images.githubusercontent.com/82657336/123790914-0e226400-d909-11eb-9d0a-2ef79fe1c9a9.PNG)

  Berdasarkan gambar dari database diatas , dapat dilihat bahwa kita telah berhasil melakukan fungsi _**methode DELETE**_ , hal ini dikarenakan didalam tabel tersebut sudah berkurang satu data ,dimana data yang dihapus adalah data yang ber _**id = 3**_.


***

## 2. Proses Pembuatan  CRUD Dalam Project Aplikasi Book Catalogue Fashion Online Store: 

***

  ###   <ins>a).Mengatur Koneksi HTTP Angular </ins>
Angular 


