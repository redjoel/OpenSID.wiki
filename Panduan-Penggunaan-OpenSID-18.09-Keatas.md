# Persiapan

Panduan ini berasumsi OpenSID sudah di-instal di komputer lokal dengan URL http://localhost/OpenSID, dan contoh data awal sudah diimpor. Kalau OpenSID terinstal di lokasi atau server lain, sesuaikan URL dengan lokasi tempat OpenSID terinstal. Misalnya, jika terinstal di hosting dengan domain _desaku.desa.id_, maka gunakan URL http://desaku.desa.id.

Setelah menginstal OpenSID ([[Panduan Install OpenSID]]), dan sebelum memasukkan data desa sebenarnya, pelajari dulu penggunaan OpenSID memakai contoh data awal. Untuk mempelajari fitur OpenSID ikuti panduan ini.

Kalau sudah siap untuk memasukkan data desa sebenarnya, ikuti [panduan menyiapkan data desa](Menyiapkan-Data-Desa) untuk menyiapkan data desa dan merencanakan penerapan OpenSID untuk mendukung layanan dan administrasi desa.

# Komponen OpenSID

OpenSID terdiri dari dua komponen:

* Komponen Web
* Komponen Administrasi

## Komponen Web

Komponen Web menampilkan website desa, untuk publikasi informasi desa kepada publik dan tempat warga dapat mengakses layanan desa melalui internet.

Yang menggunakan Komponen Web (website desa) adalah:

* publik yang mengakses melalui internet untuk mendapatkan informasi tentang desa
* warga yang mengakses melalui internet untuk mendapatkan informasi desa dan layanan mandiri

Website desa diakses melalui URL http://localhost/OpenSID/index.php/first.

Gambar berikut menunjukkan penampilan website menggunakan tema _default_.

![komponen-web](https://user-images.githubusercontent.com/249563/45572506-8b49cf00-b8bd-11e8-9726-088da7db27ee.jpg)

Petunjuk menggunakan website desa ada di [[Panduan Komponen Web]].

## Komponen Administrasi

Komponen Administrasi digunakan oleh perangkat desa untuk:

* mengelola data desa
* mendukung layanan administrasi desa
* memberi layanan pada warga 
* mengelola konten website desa

Komponen Administrasi bisa diakses melalui URL http://localhost/OpenSID/index.php/siteman. 

URL tersebut juga dapat diakses melalui tautan atau tombol di tampilan website desa, seperti terlihat di gambar-gambar berikut.

![tema-default-ke-admin](https://user-images.githubusercontent.com/249563/45572507-8be26580-b8bd-11e8-82be-f91a84d01357.jpg)

![tema-hadakewa-ke-admin](https://user-images.githubusercontent.com/249563/45572509-8be26580-b8bd-11e8-83bc-45a6b4108289.jpg)

URL tersebut akan menampilkan halaman login seperti terlihat di gambar berikut.

![form-login](https://user-images.githubusercontent.com/249563/45572503-8ab13880-b8bd-11e8-8f48-02793960edcf.jpg)

Isi username dan password anda dan klik tombol _Login_. Username administrator awal adalah 'admin' dengan password default 'sid304'.

Setelah login, halaman muka Komponen Administrasi akan ditampilkan, seperti terlihat di gambar berikut.

![komponen-administrasi](https://user-images.githubusercontent.com/249563/45572505-8b49cf00-b8bd-11e8-9d82-6493ee85fb77.jpg)

Panduan menggunakan Komponen Administrasi ada di [[Panduan Komponen Administrasi]].