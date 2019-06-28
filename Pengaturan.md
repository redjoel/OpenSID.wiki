OpenSID menyediakan berbagai setting konfigurasi aplikasi untuk menyesuaikan aplikasi dengan kebutuhan desa. Misalnya, ada setting untuk menggantikan sebutan _desa_ dengan kata lain, misalnya _kampung_. Juga disediakan fitur untuk mengaktifkan/non-aktifkan modul-modul utama (seperti _Peta_, _Bantuan_ atau _Persil_) sesuai kebutuhan desa.

## Modul

Di modul Admin, admin dapat menentukan modul-modul mana saja yang ditampilkan di menu utama. Misalnya, apabila desa belum melakukan pengelolaan tanah desa, modul _Persil_, _Plan_ dan _Peta_ bisa di-non-aktifkan supaya tidak membingungkan pengguna. 

Setting modul dilakukan di halaman _Modul_. Untuk menampilkan halaman _Modul_, klik menu _Pengaturan_ > _Modul_ seperti terlihat di gambar berikut.

<img width="80%" alt="menu-pengaturan-modul" src="https://user-images.githubusercontent.com/33612251/58426657-b680f100-80cf-11e9-90cb-5aa8a2863b90.png">

<span>&nbsp;</span><br>
Untuk mengubah setting suatu modul, klik tombol _Ubah_ seperti ditunjukkan pada gambar berikut untuk menampilkan _Form Manajemen Modul_.

<img width="80%" alt="tombol-ubah-setting-modul" src="https://user-images.githubusercontent.com/33612251/58426711-e4fecc00-80cf-11e9-8dba-a3b5f1c4952a.png">

<span>&nbsp;</span><br>
Klik tombol _Aktif_ untuk mengaktifkan modul itu dan klik tombol _Tidak Aktif_ untuk me-nonaktifkan modul tersebut. Klik _Simpan_ untuk menyimpan setting yang dipilih.

<img width="80%" alt="aktif-nonaktifkan-modul" src="https://user-images.githubusercontent.com/33612251/58426788-22fbf000-80d0-11e9-950f-2051806b9644.png">

<span>&nbsp;</span><br>
Gambar berikut menunjukkan tampilan menu modul utama setelah modul _Pertanahan_, _Peta_ dan _SMS_ di-nonaktifkan.

<img width="80%" alt="tampilan-modul-setelah-dinonaktifkan" src="https://user-images.githubusercontent.com/33612251/58426893-79692e80-80d0-11e9-84df-0f386afeb7cc.png">


## Aplikasi

Di modul Admin, admin dapat menentukan setting aplikasi sesuai dengan kebutuhan desa. Misalnya, untuk menentukan sebutan wilayah desa (seperti _kampung_, _nagari_, dsbnya) atau untuk memilih tema yang akan digunakan untuk menampilkan website desa. 

Setting aplikasi dilakukan di halaman _Aplikasi_. Untuk menampilkan halaman _Aplikasi_, klik menu _Pengaturan_ > _Aplikasi_ seperti terlihat di gambar berikut.

<img width="80%" alt="navigasi-halaman-setting-aplikasi" src="https://user-images.githubusercontent.com/33612251/58426969-c5b46e80-80d0-11e9-99c9-ad64f866861e.png">

<span>&nbsp;</span><br>
Di halaman _Aplikasi_ setiap setting dapat diubah. Klik tombol _Simpan_ untuk menyimpan perubahan yang dibuat.

<img width="80%" alt="navigasi-halaman-setting-aplikasi" src="https://user-images.githubusercontent.com/33612251/58427058-0b713700-80d1-11e9-81e8-dcb09ab30f8f.png">

## Daftar Setting

|Setting|Keterangan|Default|
| ---   | ---      | ---   |
|admin_title|Setting ini menentukan judul yang muncul di tab pada halaman _browser_ saat menampilkan modul Administrasi.|Sistem Informasi Desa|
|current_version|Setting ini menentukan Versi Rilis dari OpenSID.|Sesuai Versi|
|dashboard_program_bantuan|Setting ini menentukan Jenis Program bantuan yang ditampilkan di dashboard OpenSID|1|
|enable_track|Setting ini untuk menentukan apakah akan mengirim data nama dan lokasi desa ke server Tracker OpenSID. Data yang dikirim ditampilkan di http://tracksid.bangundesa.info/| Ya |
|google_key|** Perhatian. Mulai versi v18.06 (Juni 2018) semua peta menggunakan OpenStreetMap, dan Google API Key tidak diperlukan lagi.** Masukkan Google API Key yang diperoleh dari Google. API Key ini diperlukan untuk menampilkan peta di modul web. Panduan memperoleh Google API Key ada di [Panduan Memasang Google API Key](Memasang-Google-API-Key).||
|libreoffice_path|Apabila server SID memakai sistem operasi Windows dan LibreOffice terpasang, masukkan di sini path ke program LibreOffice di server SID. LibreOffice dibutuhkan untuk menampilkan surat dalam format PDF, bukun RTF. Petunjuk lebih lanjut ada di [Panduan Mencetak Surat](Panduan-Mencetak-Surat). Kosongkan apabila libreoffice tidak terpasang di server SID.||
|login_title|Setting ini menentukan judul yang muncul di tab pada halaman _browser_ saat menampilkan laman login ke modul Administrasi (http://localhost/index.php/siteman).|OpenSID|
|offline_mode|Setting ini menyediakan tiga pilihan yang menentukan apakah website desa bisa diakses atau tidak: <br>1. <em>Web bisa diakses publik</em> <br>2. <em>Web dan peta hanya bisa diakses admin/operator/redaksi</em>. Setting ini bermanfaat bagi desa yang masih dalam tahap menyiapkan materi website, dan belum siap untuk disajikan ke publik <br> 3. <em>Web dan peta non-aktif sama sekali</em>. Setting ini dapat digunakan desa yang belum mempunyai rencana sama sekali untuk menyediakan akses ke/dari internet melalui OpenSID.|Web bisa diakses publik|
|panjang_nomer_surat|Setting ini menentukan panjang judul surat|null|
|penomoran_surat|Setting ini untuk menentukan urutan nomor surat yang diisi otomatis di form surat. Ada tiga pilihan: (1) Nomor berurutan untuk masing-masing surat masuk dan keluar; dan untuk semua surat layanan. (2) Nomor berurutan untuk masing-masing surat masuk dan keluar; dan untuk setiap surat layanan dengan jenis yang sama. (3) Nomor berurutan untuk keseluruhan surat layanan, masuk dan keluar. |Pilihan (2)|
|sebutan_camat|Masukkan setting ini untuk mengubah sebutan camat yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _kepala distrik_ apabila ingin menampilkan kata _kepala distrik_ untuk menggantikan _camat_ di aplikasi|camat|
|sebutan_desa|Masukkan setting ini untuk mengubah sebutan desa yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _kampung_ apabila ingin menampilkan kata _kampung_ untuk menggantikan _desa_ di aplikasi.|desa|
|sebutan_dusun|Masukkan setting ini untuk mengubah sebutan dusun yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _jorong_ apabila ingin menampilkan kata _jorong_ untuk menggantikan _dusun_ di aplikasi.|dusun|
|sebutan_kabupaten|Masukkan setting ini untuk mengubah sebutan kabupaten yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _kota_ apabila ingin menampilkan kata _kota_ untuk menggantikan _kabupaten_ di aplikasi|kabupaten|
|sebutan_kabupaten_singkat|Masukkan setting ini untuk mengubah sebutan kabupaten singkat yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _kota_ apabila ingin menampilkan kata _kota_ untuk menggantikan _kab._ di aplikasi|kab.|
|sebutan_kecamatan|Masukkan setting ini untuk mengubah sebutan kecamatan yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _distrik_ apabila ingin menampilkan kata _distrik_ untuk menggantikan _kecamatan_ di aplikasi|kecamatan|
|sebutan_kecamatan_singkat|Masukkan setting ini untuk mengubah sebutan kecamatan singkat yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _dis._ apabila ingin menampilkan kata _dis._ untuk menggantikan _kec._ di aplikasi|kec.|
|sebutan_singkatan_kadus|Masukkan setting ini untuk mengubah sebutan kepala dusun yang akan ditampilkan di lembar disposisi pada halaman _Surat Masuk_|kawil|
|sumbar_gambar_slider|Pilih setting untuk menentukan gambar yang akan ditampilkan di slider besar di modul Web|Gambar utama artikel terbaru|
|timezone|Pilih zona waktu sesuai dengan lokasi desa|Asia/Jakarta|
|tombol_cetak_surat|Tentukan apakah di form surat, akan ditampilkan tombol Cetak surat langsung kalau templatenya tersedia. |Tidak|
|warna_tema_admin|Tentukan warna dasar tema komponen Admin |skin-purple|
|website_title|Setting ini menentukan judul yang muncul di tab pada halaman _browser_ (misalnya Chrome/Firefox) saat menampilkan modul Web.|Website Desa nama-desa|
|website_title|Setting ini menentukan judul yang muncul di tab pada halaman _browser_ (misalnya Chrome/Firefox) saat menampilkan modul Web.|Website Desa nama-desa|
|web_artikel_per_page|Setting ini menentukan jumlah artikel yang kelihatan di front end.|5|
|web_theme| Setting ini untuk menentukan tema penampilan web yang akan digunakan. Saat ini, selain tema _default_ yang tersedia adalah tema _hadakewa_ yang dikembangkan oleh Happy Agung untuk Desa Hadakewa|default|

## Pengguna
Untuk mengakses menu pengaturan pengguna, klik pengaturan > Pengguna. Selengkapnya tentang [[pengguna]]

## Database
Untuk mengakses menu pengaturan Database, klik pengaturan > database. Selengkapnya tentang [[database]]

## Info Sistem
Untuk mengakses menu pengaturan pengguna, klik pengaturan > info system. Selengkapnya tentang [[info system]]
