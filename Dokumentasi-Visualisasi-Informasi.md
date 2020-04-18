**Visualisasi Informasi**

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus. Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

Proses pembuatan aplikasi laporan penjualan dengan tampilan seperti gambar dibawah ini.

![1](https://user-images.githubusercontent.com/55940240/79639236-06234c00-81bd-11ea-83eb-3bbcc0821ecf.PNG)

Untuk Apa Visualisasi Data?
Manfaat dari visualisasi data diantaranya adalah:

* Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus.
* Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses.
* Membantu pengguna untuk menentukan keputusan.

Framework yang digunakan pada visualisasi data ini adalah:

* Codeigniter v3.1.11 (PHP Framework)
* Uikit v3.4.0 (UI Framework)
* Google Charts (Visualization Framework)

**Instalasi Codeigniter**

Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP. Codeigniter dapat diperoleh dengan cara mengunduh di website resminya. Instalasi codeigniter dilakukan dengan cara:

1. Unduh file master Codeigniter v3.1.11

2. Extrak file CI dan letakkan folder CI pada folder htdocs Xampp. Nama folder yang kita gunakan adalah visin-gcharts.

3. Pastikan Xampp sudah berjalan dan akses melalui browser ke alamat localhost/visin-gcharts.

**Instalasi Uikit**

Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter. Berikut ini adalah langkah untuk mengintegrasikan Uikit kedalam Codeigniter:

1. Unduh Uikit dari web resmi. Versi yang kita gunakan adalah Uikit Versi 3.

2. Buat folder pada proyek Codeigniter dengan nama vendor. Simpan folder CSS dan JS dari Uikit kedalam folder ```vendor/uikit/```.

3. Setelah itu menambah helper url di autoload agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi seperti ```base_url()```.

![2](https://user-images.githubusercontent.com/55940240/79639809-8ac39980-81c0-11ea-94f5-d811b01585c5.PNG)

4. Buat file ``` application/views/visin.php ``` dan isi dengan kode berikut:

![3](https://user-images.githubusercontent.com/55940240/79639927-379e1680-81c1-11ea-94a8-6c49177b04b6.PNG)

5. Buat file ``` application/controllers/Visin.php ``` dan isi dengan kode dibawah ini. Fungsi ``` $this->load->view('visin'); ``` akan menampilkan view ke file ``` views/visin.php ```.

![3](https://user-images.githubusercontent.com/55940240/79639480-be9dbf80-81be-11ea-8b69-6c09e803d5dc.PNG)

6. Update file ``` application/config/routes.php ```. Cari baris kode yang berisi ``` $route['default_controller'] = 'welcome'; ``` dan ganti menjadi ``` $route['default_controller'] = 'visin'; ```. Ini akan membuat default controller mengarah ke Visin.php sehingga saat diakses melalui ``` browser localhost/visin-gcharts ``` maka akan mengarah ke halaman visin.

![5](https://user-images.githubusercontent.com/55940240/79640054-0eca5100-81c2-11ea-9a12-01731efdb252.PNG)

7. Kemudian buka ```localhost/visin-gcharts``` hasilnya akan seperti dibawah ini:

![6](https://user-images.githubusercontent.com/55940240/79640128-6cf73400-81c2-11ea-80e6-e3daa8ee11df.PNG)

**Instalasi Google Charts**

Google Charts merupakan framework visualisasi data. Berisi grafik-grafik yang dapat digunakan secara mudah untuk memvisualkan data. Google Charts tidak menyediakan file-file yang harus disimpan dalam file lokal kita, tapi menyediakan tautan librari yang dapat diintegrasikan kedalam proyek Codeigniter. Ikuti langkah berikut untuk memasang Google Charts kedalam Codeigniter.

1. Lampirkan tautan librari Javascript pada elemen head. Update file ``` application/views/visin.php ```:

![4](https://user-images.githubusercontent.com/55940240/79639603-6d420000-81bf-11ea-9191-1a71dc4c134f.PNG)

2. Buat sample grafik berikut ini untuk memeriksa apakah librari sudah berhasil diintegrasikan kedalam Codeigniter. Update file ``` application/views/visin.php ```:

![7](https://user-images.githubusercontent.com/55940240/79640165-a891fe00-81c2-11ea-8942-304a4c695d00.PNG)

3. Akses melalui ```localhost/visin-gcharts```. Yups! Visualisasi pertama kita berhasil ditampilkan:

![8](https://user-images.githubusercontent.com/55940240/79640189-d1b28e80-81c2-11ea-9c71-ea8e63689937.PNG)

**Menyiapkan Data dalam File JSON**

Studi kasus ini adalah menggunakan sumber data dari file JSON. Anda dapat memperoleh data tersebut di repostori [Github](https://github.com/faridsurya/dataset). Untuk menggunakan file JSON tersebut pada project Codeigniter, buat folder pada proyek Codeigniter ```visin-gcharts/assets``` dan letakkan file json di dalamnya.

**Membaca File JSON**

1. Update file application/controllers/Visin.php menjadi seperti berikut ini:

![9](https://user-images.githubusercontent.com/55940240/79640286-530a2100-81c3-11ea-80ca-ad8cc23dc579.PNG)

2. Untuk sementara kode ```$this->load->view('visin');``` dinonaktifkan terlebih dahulu untuk memeriksa apakah file json sudah berhasil dibaca. Pembacaan file json tersebut menggunakan fungsi ```file_get_contens()```. Buka browser utuk memastikan file berhasil terbaca.

![10](https://user-images.githubusercontent.com/55940240/79640314-82b92900-81c3-11ea-9258-b2e29b7b7986.PNG)

**Menentukan Layout Visualisasi**

Update file ```visin.php``` menjadi seperti kode berikut:

![11](https://user-images.githubusercontent.com/55940240/79640381-f22f1880-81c3-11ea-8c75-d9aa604d4122.PNG)

**Data Penjualan Berdasarkan Region**

**Algoritma Konversi**
Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi yang diharapkan. Ikuti algoritma berikut untuk membuatnya:

1. Buatlah variabel array C.
2. Lakukan perulangan untuk setiap data.
3. Jika belum terdapat region yang sama didalam C simpan variabel region dan unit.
4. Jika terdapat region yang sama dalam C maka jumlahkan unit.

Algoritma diatas kita konversi dalam PHP:

![12](https://user-images.githubusercontent.com/55940240/79640501-87321180-81c4-11ea-9a3a-6d3cbb2e2f52.PNG)

**Visualisasi**

1. Jika format data sudah sesuai maka selanjutnya adalah memvisualkan data menggunakan Google Charts. Pertama, pastikan kode pada file ```controllers/Visin.php``` adalah seperti berikut:

![13](https://user-images.githubusercontent.com/55940240/79640578-e5f78b00-81c4-11ea-843b-271404b321e6.PNG)

2. Selanjutnya update kode Javascript yang ada pada file ```view/visin.php``` menjadi seperti berikut ini:

![14](https://user-images.githubusercontent.com/55940240/79640619-13dccf80-81c5-11ea-8a62-f1ea5f08cf58.PNG)

3. Jalankan browser maka akan terlihat tampilan seperti berikut:

![15](https://user-images.githubusercontent.com/55940240/79640655-41c21400-81c5-11ea-8cde-09ae3fa3eb6b.PNG)

**Data Penjualan Berdasarkan Sales**

1. Untuk membuat visualisasi penjualan berdasarkan sales, update file ```controllers/Visin.php``` sehigga menjadi seperti berikut:

![16](https://user-images.githubusercontent.com/55940240/79640757-e2b0cf00-81c5-11ea-91a0-3d8be03a05e1.PNG)

2. Update juga file ```view/visin.php``` menjadi seperti kode berikut:

![17](https://user-images.githubusercontent.com/55940240/79640811-36bbb380-81c6-11ea-92bb-2c3d86fa1681.PNG)

3. Perubahan kode-kode diatas akan menghasilkan tampilan sebagai berikut:

![18](https://user-images.githubusercontent.com/55940240/79640821-4d620a80-81c6-11ea-9c51-0bd45dd41b91.PNG)

**Data Penjualan Berdasarkan Produk**

1. Update file ```controllers/Visin.php```:

![20](https://user-images.githubusercontent.com/55940240/79641157-5227be00-81c8-11ea-979b-4a9723327e11.PNG)

2. Update file views/visin.php

![22](https://user-images.githubusercontent.com/55940240/79641306-48528a80-81c9-11ea-9cae-33bb99ace028.PNG)

3. Tampilan hasil:

![23](https://user-images.githubusercontent.com/55940240/79641335-71731b00-81c9-11ea-988c-d35f22163e74.PNG)

**Data Penjualan Berdasarkan Bulan di Tahun Tertentu**

1. Update file ```controllers/Visin.php```:

![24](https://user-images.githubusercontent.com/55940240/79641475-5d7be900-81ca-11ea-9a6d-f5db6838a9ae.PNG)
![25](https://user-images.githubusercontent.com/55940240/79641476-5ead1600-81ca-11ea-8458-7d43aed433ff.PNG)

2. Selanjutnya, update juga file ```views/visin.php```:

![26](https://user-images.githubusercontent.com/55940240/79641584-062a4880-81cb-11ea-81a7-f7c6ec0f40a9.PNG)

3. Tampilan yang dihasilkan dari program diatas :

![27](https://user-images.githubusercontent.com/55940240/79641611-383baa80-81cb-11ea-9d17-740e903a0983.PNG)

**Data Penjualan Berdasarkan Penjualan di Tahun 2019-2020**

1. Update file ```controllers/Visin.php```:

![28](https://user-images.githubusercontent.com/55940240/79641781-2eff0d80-81cc-11ea-9423-3d5fc8712071.PNG)
![29](https://user-images.githubusercontent.com/55940240/79641783-30c8d100-81cc-11ea-840d-d065850a2a48.PNG)

2. Selanjutnya, update juga file ```views/visin.php```:

![31](https://user-images.githubusercontent.com/55940240/79641814-59e96180-81cc-11ea-8149-360bd4a48c5e.PNG)

3. Tampilan yang dihasilkan dari program diatas :

![30](https://user-images.githubusercontent.com/55940240/79641785-31616780-81cc-11ea-9c66-d4df59842859.PNG)