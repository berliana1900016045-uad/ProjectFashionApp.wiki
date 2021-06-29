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
    Pertama-tama , aturlah terlebih dahulu koneksi untuk ke databasenya. Tujuannya adalah agar database yang sebelumnya telah kita buat melalui _**"MySQL"**_ bisa terhubung dengan framewok _**"CodeIgniter4"**_ ini. Caranya adalah buka file _**app/config/database.php**_ , kemudian pada bagian _**database sesuaikanlah dengan nama database yang kamu buat**_ , setelah itu ubahlah _**username menjadi : "root"**_ , dan ubah pula bagian _**hostname agar menjadi : "localhost"**_ . Ubahlah menjadi percobaan yang saya lakukan pada gambar berikut ini : 


  * ### Melakukan Konfigurasi Database 
  * ### Melakukan Konfigurasi Database 
  * ### Melakukan Konfigurasi Database 
