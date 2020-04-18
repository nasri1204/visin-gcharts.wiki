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
2. Buat folder pada proyek Codeigniter dengan nama vendor. Simpan folder CSS dan JS dari Uikit kedalam folder ``` vendor/uikit/ ```.
3. Buka file ``` application/config/autoload.php ``` dan cari baris kode ``` $autoload['helper']=array() ```. Update menjadi ``` $autoload['helper']=array('url') ``` agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi seperti 
``` base_url() ```.
4. Buat file ``` application/views/visin.php ``` dan isi dengan kode berikut:
![2](https://user-images.githubusercontent.com/55940240/79639457-8e562100-81be-11ea-9553-1ac4c41676ef.PNG)
5. Buat file ``` application/controllers/Visin.php ``` dan isi dengan kode dibawah ini. Fungsi ``` $this->load->view('visin'); ``` akan menampilkan view ke file ``` views/visin.php ```.
![3](https://user-images.githubusercontent.com/55940240/79639480-be9dbf80-81be-11ea-8b69-6c09e803d5dc.PNG)





