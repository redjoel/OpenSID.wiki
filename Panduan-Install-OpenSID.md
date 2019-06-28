## Install di Windows menggunakan installer

Untuk rilis-rilis tertentu (lihat di catatan setiap rilis di https://github.com/OpenSID/OpenSID/releases), OpenSID menyediakan installer yang memudahkan proses menginstall awal OpenSID di Windows. 

Langkah yang perlu diikuti tergantung installer yang digunakan. Untuk v18.07, petunjuk untuk installer [OpenSID-18.07-VC9-installer.exe](https://drive.google.com/file/d/15BB0fAenMnSf8NigFeT8_LI7UpvQY4au/view) adalah sebagai berikut:

1. Unduh berkas installer melalui tautan [OpenSID-18.07-VC9-installer.exe](https://drive.google.com/file/d/15BB0fAenMnSf8NigFeT8_LI7UpvQY4au/view)
1. Jalankan installer <em>[installer].exe</em>

Informasi tambahan :
1. Web portal akses ke http://localhost
2. Akses halaman administrator web portal http://localhost/wp-admin
3. Akses OpenSID http://localhost/opensid
4. Username : admin | Password : sid304 (digunakan di Web Portal dan OpenSID).
5. Pastikan tidak ada xampp terinstall pada komputer anda sebelum menginstall aplikasi ini.

Perlu diperhatikan, data yang tampil berasal dari contoh yang disediakan di rilis OpenSID. Data tersebut perlu diganti dengan data untuk desa anda.

## Langkah install mempergunakan unduhan script
[Cek Video Tutorialnya disini](https://www.youtube.com/watch?v=C1pizsiMofk&list=PLrjg2CGJwZnA8tf9T60hSqh7ypB0xB9OT&index=6)
Panduan berikut ini memberi langkah menginstall OpenSID dengan mengunduh script OpenSID dari repository di Github. Langkah-langkah di bawah dapat dipakai untuk menginstall OpenSID pada sistem operasi Windows, Linux ataupun Apple Mac.

1. Siapkan server
1. Unduh script OpenSID
1. Buat folder _desa_
1. Buat database SID
1. Siapkan file konfigurasi database
1. Import data awal
1. Dapatkan Google API key and masukkan ke SID

### 1. Siapkan server

Perangkat lunak yang diperlukan:
* PHP 5.x, minimal 5.3.7 (disarankan PHP 7.x)
* Apache 2.x
* Mysql 5.x

    > Untuk pengguna linux, install: php-gd

Umumnya, untuk memudahkan, kebanyakan pengguna SID memakai XAMPP untuk menyiapkan server yang dibutuhkan.

Ikuti [Panduan Install XAMPP](Panduan-Install-XAMPP) untuk mengunduh dan menginstal XAMPP.

### 2. Unduh script OpenSID

Release OpenSID dapat diunduh dari laman release di https://github.com/opensid/opensid/releases.

Tentunya anda juga bisa saja men-download commit mana saja yang diinginkan dari https://github.com/opensid/opensid.

Untuk mengunduh dan memasang OpenSID ikuti [Panduan Unduh script OpenSID](Unduh-script-OpenSID).


### 3. Buat folder desa

Di direktori root di server anda (_htdocs_ kalau memakai XAMPP), disediakan folder <em>desa-contoh</em>. Buat folder _desa_ dan copy semua isi _desa-contoh_ ke folder _desa_. Folder _desa_ ini akan dipakai untuk menyimpan semua file yang diubah sesuai kebutuhan desa.

Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa).

### 4. Buat Database SID

Buat database Mysql mempergunakan perangkat phpmyadmin yang tersedia di server XAMPP anda.

Catat nama database, nama user and password yang anda pergunakan.
Untuk membuat database Mysql lihat langkah [Membuat Database SID](Membuat-Database).

### 5. Siapkan file konfigurasi database
Di folder _desa/config_, anda akan temukan file _database.php_. Ubah file ini dengan memasukkan nama database, nama user database dan password yang anda catat di langkah _buat database SID_ di atas. Tampak seperti gambar berikut:

<img src="https://cloud.githubusercontent.com/assets/20512335/17801703/311bb172-661e-11e6-95de-ac4cf2d2f1c0.png" width="80%">

### 6. Import data awal
Di folder _htdocs_ ada file <em>contoh_data_awal_[yyyymmdd].sql</em>. File ini berisi data contoh untuk aplikasi SID. Import data awal ini ke dalam database anda mempergunakan perangkat phpmyadmin yang tersedia di server XAMPP anda.

Ikuti [Panduan Import Data Awal](Import-Data-Awal) untuk melakukan _Import data_ awal ke dalam database SID.

Setelah contoh data awal selesai diimport, anda dapat mengakses modul Admin di http://localhost/index.php/siteman dengan menggunakan:
```
    Username: admin
    Password: sid304
```

### 7. Dapatkan Google API Key dan masukkan ke SID

> Perhatian. Di versi v18.06 (Juni 2018), semua peta menggunakan OpenStreetMap, dan Google API key tidak diperlukan lagi.

SID menyediakan berbagai fitur yang memakai fasilitas peta dari Google Maps. Untuk mempergunakan fasilitas Google tersebut, Google mengharuskan pemakai memiliki Google API Key.

Sebagai contoh, widget _Lokasi Kantor Desa_ di sidebar modul web tidak akan menampilkan peta apabila Google API Key belum terpasang.

Ikuti [Panduan Memasang Google API Key](Memasang-Google-API-Key) untuk mendapatkan Google API Key dan memasangnya di OpenSID.

## Langkah install GitHub Desktop
Panduan berikut ini memberi langkah menginstall OpenSID dengan melakukan Cloning script OpenSID dari repository di Github. Langkah-langkah di bawah dapat dipakai untuk menginstall OpenSID pada sistem operasi Windows, Linux ataupun Apple Mac.

1. Siapkan server
1. Buat folder 'opensid' di C:\xampp\htdocs
1. Pastikan memiliki Akses internet karena ini adalah instalasi Online
1. Downlload dan Install GitHub Desktop dari https://central.github.com/deployments/desktop/desktop/latest/win32
1. Copy Clone Url https://github.com/OpenSID/OpenSID.git
1. Buka Aplikasi GitHub Desktop yang sudah di instal tadi
1. Klik File >> Clone Repository (Ctrl+shift+O) >> Klik tab URL dan paste alamat url yang tadi di copy
1. Masukkan nama folder 'C:\xampp\htdocs\opensid' pada kolom isian local folder --> Pastikan **Folder harus Kosong**
1. Klik tombol biru Clone untuk mengkloning data dari github... Tunggu sampai selesai
1. Setelah selesai, Buka Folder Opensid lalu >>
1. Buat folder _desa_
1. Buat database SID
1. Siapkan file konfigurasi database
1. Import data awal

## Update Dengan GitHub
Untuk melakukan update Opensid dari gitHub, caranya cukup Gampang.
1. Buka Aplikasi Github Desktop
1. Pilih Repository OpenSID
1. Pastikan berada di branch 'master'
1. Klik tombol 'fetch origin' tunggu sampai selesai
1. OpenSID anda sudah terupdate
1. Login admin dan lakukan migrasi database
## Daftar Bacaan

* [Panduan Install OpenSID di Linux Ubuntu atau LinuxMint](Install-OpenSID-di-Linux-Ubuntu-LinuxMint)
* [Menginstall OpenSID dengan XAMPP di Ubuntu 16.04](http://wiki.samsul.web.id/linux/Menginstall.OpenSID.degan.XAMPP.di.Ubuntu.16.04)
* [Panduan penggunaan SID yang dikeluarkan CRI](https://drive.google.com/file/d/0B7LNzEl-w45qX0d4MWM0cE1WYmc/view)
* [Video: Instalasi SID Secara Lokal (Offline) di Linux](https://www.youtube.com/watch?v=rN37HvFT__0) oleh Ari Widodo