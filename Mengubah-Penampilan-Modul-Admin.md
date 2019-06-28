## Folder _desa/css_

OpenSID menyediakan folder khusus _desa/css_ untuk menyimpan css yang mengubah penampilan halaman modul Admin sesuai dengan kebutuhan desa. Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa). 

Untuk mengubah penampilan halaman modul Admin, letakkan perubahan css di berkas sebagai berikut:

1. berkas _desa/css/siteman.css_. Script css di dalam berkas ini secara otomatis akan menggantikan setting css yang sama di style di berkas css lainnya yang digunakan halaman modul Admin.

> Perhatian. Saat ini, hanya penampilan halaman login (/siteman) yang dapat diubah.

## Contoh CSS

Rilis OpenSID menyediakan contoh di folder _desa-contoh_. Apabila anda belum membuat folder _desa_, anda dapat men-copy keseluruhan folder _desa-contoh_ ke folder _desa_.

Di dalam folder _desa-contoh_ disediakan contoh perubahan css halaman _login_ di _css/siteman.css_ Sebagai contoh, di berkas _css/siteman.css_, bisa ditemukan css berikut:

```
body.login{
  background: url(images/img1.jpg) no-repeat center fixed; /*gambar background */
}
```
Script css ini akan menampilkan latar belakang halaman _login_ memakai gambar _img1.jpg_ (yang disimpan di folder _css/hadakewa/images_) sesuai setting di atas.

## Buat Issue Jika Perlu

Jika ada kustomisasi halaman modul Admin yang diinginkan tetapi tidak bisa dilakukan melalui css di folder desa/css, sebaiknya anda buat issue di https://github.com/eddieridwan/OpenSID/issues untuk diterapkan oleh pegiat OpenSID. Petunjuk membuat issue ada di [[Pengelolaan-Masalah-dan-Permintaan-Perbaikan-SID]].
