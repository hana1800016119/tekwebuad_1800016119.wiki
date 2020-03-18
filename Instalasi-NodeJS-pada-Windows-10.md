**1. Ulasan **

Node.js adalah perangkat lunak yang didesain untuk mengembangkan aplikasi berbasis web dan ditulis dalam sintaks bahasa pemrograman JavaScript. Bila selama ini kita mengenal JavaScript sebagai bahasa pemrograman yang berjalan di sisi client / browser saja, maka Node.js ada untuk melengkapi peran JavaScript sehingga bisa juga berlaku sebagai bahasa pemrograman yang berjalan di sisi server, seperti halnya PHP, Ruby, Perl, dan sebagainya. Node.js dapat berjalan di sistem operasi Windows, Mac OS X dan Linux tanpa perlu ada perubahan kode program. Node.js memiliki pustaka server HTTP sendiri sehingga memungkinkan untuk menjalankan server web tanpa menggunakan program server web seperti Apache atau Nginx.

**Kelebihan Memakai Node.js**
1. Node.js menggunakan bahasa pemrograman JavaScript yang diklaim sebagai bahasa pemrograman yang paling populer dan banyak dikenal oleh masyarakat luas
2. Node.js mampu menangani ribuan koneksi bersamaan dengan penggunaan resource minimum untuk setiap prosesnya
3. Node.js sangat diandalkan terutama untuk membuat aplikasi real-time
4. Node.js adalah project open source, sehingga siapapun dapat melihat struktur kode dan juga dapat berkontribusi untuk pengembangannya
5. Penggunaan JavaScript di sisi server dan juga client meminimalisir ketidakcocokan antar dua sisi lingkungan pemrograman, seperti terkait komunikasi data yang mana menggunakan struktur JSON yang sama di kedua sisi, validasi form yang sama yang dapat dijalankan di sisi server dan client, dan sebagainya.
6. Database NoSQL seperti MongoDB dan CouchDB mendukung langsung Javascript sehingga interfacing dengan database ini akan jauh lebih mudah.
7. Node.js memakai V8 yang selalu mengikuti perkembangan standar ECMAScript (nama standar resmi dari JavaScript, Namun JavaScript yang lebih dikenal dalam implementasinya), sehingga tidak perlu ada kekhawatiran bahwa browser tidak mendukung fitur-fitur di Node.js.

**2. Ekosistem Sistem Operasi** 
![image](https://user-images.githubusercontent.com/62321033/76933837-9cdfbd00-6920-11ea-887a-5e95a495bc01.png)

**3. Instalasi Node.JS**
Langkah 1 : Download Node.JS
Untuk Download Node.JS Saya Menggunakan Windows Installer(.msi) 64-bit
Link download Node.JS terdapat di website resmi Node.Js : https://nodejs.org/en/download/

![image](https://user-images.githubusercontent.com/62321033/76934798-660aa680-6922-11ea-9d59-11da3c953e72.png)
Gambar 1.1

Langkah 2 : Install Node.JS
Setelah Download selesai jalankan file Node.JS Installer(.msi)

![image](https://user-images.githubusercontent.com/62321033/76934833-7f135780-6922-11ea-94a9-c4fb1c480e52.png)
Gambar 2.1.1

![image](https://user-images.githubusercontent.com/62321033/76934899-a2d69d80-6922-11ea-81cd-e201256121cc.png)
Gambar 2.1.2

2. Pilih Direktori untuk menyimpan Node.JS

![image](https://user-images.githubusercontent.com/62321033/76935051-f6e18200-6922-11ea-9798-7f2c8c5a580a.png)
Gambar 2.2

3. Sesampainya di Custom Step Pembaca alangkah baiknya memahami
bahwa Installer Node.JS melakukan pengesetan otomatis Path NPM/Node pada environment variable Windows.

![image](https://user-images.githubusercontent.com/62321033/76935163-3019f200-6923-11ea-8fc2-f0ac20d39324.png)
Gambar 2.3

4. Next, Kemudian pilih Install dan Run Administrator

![image](https://user-images.githubusercontent.com/62321033/76935235-52137480-6923-11ea-9c9b-5059bc290db9.png)
Gambar 2.4

5. Tunggu hingga Installasi selesai dan tekan finish.

![image](https://user-images.githubusercontent.com/62321033/76935268-65264480-6923-11ea-8b34-79f645e5fd35.png)
Gambar 2.5

6. Cek Installasi Node.JS

Untuk cek Installasi Node.JS telah terpasang dengan sempurna di Windows, Pembaca hanya cukup membuka CMD (Command Line) Windows dan mengetikkan perintah
**node -v**
**# OR**
**npm -v**
kemudian Enter, seperti gambar berikut :

![image](https://user-images.githubusercontent.com/62321033/76935524-d6fe8e00-6923-11ea-9b26-327ecab917f5.png)
Gambar 2.6

Jika hasil command seperti tampilan diatas, maka instalasi Node.JS sudah berhasil.

**4. Nodejs dan NPM yang Berhasil Dipasang**

![image](https://user-images.githubusercontent.com/62321033/76935885-876c9200-6924-11ea-82e9-98492f8cb049.png)
