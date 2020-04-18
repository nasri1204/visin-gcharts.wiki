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

![2](https://user-images.githubusercontent.com/55940240/79639809-8ac39980-81c0-11ea-94f5-d811b01585c5.PNG)

**Instalasi Uikit**

Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter. Berikut ini adalah langkah untuk mengintegrasikan Uikit kedalam Codeigniter:

1. Unduh Uikit dari web resmi. Versi yang kita gunakan adalah Uikit Versi 3.

2. Buat folder pada proyek Codeigniter dengan nama vendor. Simpan folder CSS dan JS dari Uikit kedalam folder ```vendor/uikit/```.

3. Setelah itu menambah helper url di autoload agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi seperti ```base_url()```.

4. Buat file ``` application/views/visin.php ``` dan isi dengan kode berikut:
![3](https://user-images.githubusercontent.com/55940240/79639927-379e1680-81c1-11ea-94a8-6c49177b04b6.PNG)

5. Buat file ``` application/controllers/Visin.php ``` dan isi dengan kode dibawah ini. Fungsi ``` $this->load->view('visin'); ``` akan menampilkan view ke file ``` views/visin.php ```.
![3](https://user-images.githubusercontent.com/55940240/79639480-be9dbf80-81be-11ea-8b69-6c09e803d5dc.PNG)

6. Update file ``` application/config/routes.php ```. Cari baris kode yang berisi ``` $route['default_controller'] = 'welcome'; ``` dan ganti menjadi ``` $route['default_controller'] = 'visin'; ```. Ini akan membuat default controller mengarah ke Visin.php sehingga saat diakses melalui ``` browser localhost/visin-gcharts ``` maka akan mengarah ke halaman visin.

**Instalasi Google Charts**

Google Charts merupakan framework visualisasi data. Berisi grafik-grafik yang dapat digunakan secara mudah untuk memvisualkan data. Google Charts tidak menyediakan file-file yang harus disimpan dalam file lokal kita, tapi menyediakan tautan librari yang dapat diintegrasikan kedalam proyek Codeigniter. Ikuti langkah berikut untuk memasang Google Charts kedalam Codeigniter.
1. Lampirkan tautan librari Javascript pada elemen head. Update file ``` application/views/visin.php ```:
![4](https://user-images.githubusercontent.com/55940240/79639603-6d420000-81bf-11ea-9191-1a71dc4c134f.PNG)

2. Buat sample grafik berikut ini untuk memeriksa apakah librari sudah berhasil diintegrasikan kedalam Codeigniter. Update file ``` application/views/visin.php ```:



