## Struktur Tema

OpenSID menyediakan dua tema penampilan web:

1. Tema _default_, dan
2. Tema _hadakewa_ (tema ini responsif).

Setting tema yang akan digunakan dijelaskan di [Panduan Konfigurasi Aplikasi](Panduan-Konfigurasi-Aplikasi), lihat bagian <em>Setting web_theme</em>. Jika setting ini dikosongkan, yang akan ditampilkan adalah tema _default_.

Pada SID inti (berkas asli rilis unduhan), berkas tema ada di folder _themes_. Style/css masing-masing tema ada di:

1. Style/css tema _default_ ada di folder _themes/default/css_, dan
2. Style/css tema _hadakewa_ ada di folder _themes/hadakewa/css_.

Di masing-masing folder tersebut bisa ditemukan berkas berikut:

1. _first.css_ yang mengubah style yang ada di _assets/front/css/first.css_, dan
2. _default.css_ yang mengubah style yang ada di _assets/front/css/default.css_.

Kedua berkas tersebut berisi setting css yang terpenting untuk menentukan penampilan modul Web.

## Folder _desa/css_

OpenSID menyediakan folder khusus _desa/css_ untuk menyimpan css yang mengubah penampilan web SID sesuai dengan kebutuhan desa. Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa). 

Untuk mengubah penampilan masing-masing tema, letakkan berkas css di:

1. untuk tema _default_, letakkan di folder _desa/css/default_, dan
2. untuk tema _hadakewa_, letakkan di folder _desa/css/hadakewa_.

Pada masing-masing folder ini, letakkan perubahan css di berkas sebagai berikut:

1. berkas _desa-default.css_. Script css di dalam berkas ini secara otomatis akan menggantikan setting css yang sama di berkas _themes/[tema]/default.css_ dan di _assets/front/css/default.css_.
2. berkas _desa-web.css_. Script css di dalam berkas ini secara otomatis akan menggantikan setting css yang sama di file _themes/[tema]/first.css_ dan di _assets/front/css/first.css_.

Script css yang dimasukkan ke dalam kedua file tersebut hanya perlu mencakup style yang akan diubah saja. Tidak perlu menyalin keseluruhan style yang ada di file _default.css_ ataupun _first.css_.

## Contoh CSS

Rilis OpenSID menyediakan contoh di folder _desa-contoh_. Apabila anda belum membuat folder _desa_, anda dapat men-copy keseluruhan folder _desa-contoh_ ke folder _desa_.

Di dalam folder _desa-contoh_ disediakan contoh perubahan css di folder _css/default_ dan di folder _css/hadakewa_. 
Sebagai contoh, di berkas _css/hadakewa/desa-web.css_, bisa ditemukan css berikut:

```
body{
  background: url(images/img1.jpg) no-repeat center fixed;
}

#topsection{
  background: url(images/bg_header.jpg);
}
```

Script css ini akan secara otomatis menggantikan setting css yang sama di file _first.css_. Penampilan situs web akan menampilkan latar belakang memakai gambar _img1.jpg_ (yang disimpan di folder _css/hadakewa/images_) sesuai setting di atas.

Background header juga akan secara otomatis menggunakan gambar <em>bg_header.jpg</em> (yang disimpan di folder _css/hadakewa/images_) sesuai setting di atas.

## Tema Ubahan Desa

Bagi yang ingin menyusun tema sendiri atau menggunakan tema yang di-share oleh pegiat OpenSID, dapat melakukan dengan menggunakan folder desa/themes. Buat sub-folder, misalnya desa/themes/tema-saya. Masukkan di sub-folder itu semua berkas yang diperlukan untuk menampilkan modul web, termasuk css yang diinginkan.

Penyusunan berkas tema bisa menggunakan folder themes/default atau themes/hadakewa sebagai contoh.

Aktifkan tema ubahan desa di halaman Pengaturan dengan memasukkan tema dengan prefix "desa/",
misalnya "desa/tema_saya", di mana sub-folder desa/themes/tema-saya berisi berkas tema 'tema_saya'.

Sebagai contoh, anda dapat mengunduh tema _batudaa_ dari https://github.com/batudaa/batudaa-theme/releases, dan menyalin folder _batudaa_ di unduhan itu ke folder _desa/themes_. Di halaman Pengaturan > Setting Aplikasi, pilihan tema _desa/batudaa_ akan muncul di setting <em>web_theme</em>.

Jika diperlukan anda dapat mengubah sendiri script di _desa/themes/batudaa_ sesuai kebutuhan. Perubahan yang dilakukan di folder ini tidak akan tertimpa pada waktu mengupgrade ke rilis OpenSID baru.

## Buat Issue Jika Perlu

Jika ada kustomisasi tema yang diinginkan tetapi tidak bisa dilakukan melalui css di folder desa/css, sebaiknya anda buat issue di https://github.com/eddieridwan/OpenSID/issues untuk diterapkan oleh pegiat OpenSID. Petunjuk membuat issue ada di [[Pengelolaan-Masalah-dan-Permintaan-Perbaikan-SID]].

## Menggunakan WordPress

Selain menggunakan modul Web yang disediakan OpenSID, desa dapat juga mengembangkan web desa memakai WordPress dan menggunakan WPSID-shortcode untuk menampilkan data dari database penduduk di OpenSID. Dengan menggunakan WordPress, desa bebas menyesuaikan penampilan web desa sesuai dengan kemampuan WordPress. 

Tetapi, tentunya pengguna WordPress tidak bisa langsung memanfaatkan perubahan modul web yang disediakan di rilis OpenSID baru, dan harus melalukan perubahan script menggunakan rilis WPSID-shortcode yang baru. Yaitu, desa yang menggunakan WordPress akan bergantung pada pegiat yang menyusun web desa -- atau minimal pada programmer yang mengerti pemrograman WordPress.

Petunjuk penggunaan WPSID-shortcode ada di [[Integrasikan-OpenSID-dan-SID-ke-web-Wordpress]].
