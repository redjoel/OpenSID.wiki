## T: Mengapa di edit artikel, layar kosong ditampilkan pada waktu menyisipkan media?

** J: **Periksa setting PHP sudah lengkap seperti terlihat di gambar berikut. Library Reponsive Filemanager yg digunakan untuk mengunggah media memerlukan setting `mbstring` dicentang.

![setting-php](https://user-images.githubusercontent.com/249563/58090124-a8882780-7c1a-11e9-94aa-6517f566d6a0.jpg)


## T: Mengapa foto perangkat desa, gambar artikel atau gambar galeri tidak bisa disimpan?
**J: ** Semua foto unggahan disimpan di folder desa. Untuk itu semua sub-folder desa harus lengkap dan harus mempunyai _permission_ 755 atau minimal 751. Untuk melacak masalah ini, lakukan:

1. Periksa semua subfolder desa lengkap. Lihat panduan [[Folder-Desa]]
2. Periksa permission untuk folder desa dan setiap subfoldernya adalah 755 atau minimal 751

Kalau subfolder desa sudah lengkap dan yakin permissionnya sudah betul, tapi masih mengalami masalah, silakan tanyakan di forum https://www.facebook.com/groups/OpenSID/.

Untuk mengubah permission suatu folder, bisa menggunakan menu File Manager di cPanel, seperti terlihat di gambar berikut.

![ubah-permission](https://user-images.githubusercontent.com/249563/51230648-dc291b80-19b4-11e9-93a4-334a2bd1df17.jpg)


## T: Bagaimana caranya mengatasi error seperti berikut di log file?
![strict-error](https://user-images.githubusercontent.com/249563/42353326-1fe2f76a-8103-11e8-81c3-5a6fe9d333da.jpg)
Atau tampil error seperti berikut:
![strict-mode](https://user-images.githubusercontent.com/249563/44009797-9df18c82-9ef1-11e8-8522-33c37aab68f8.jpg)
**J: ** Error seperti ini bisa diabaikan dengan mengubah setting mysql/mariadb supaya tidak menggunakan _strict mode_. Cari file my.ini atau my.cnf dan hapus setting sql-mode "STRICT_TRANS_TABLES" . Lihat https://stackoverflow.com/questions/15438840/mysql-error-1364-field-doesnt-have-a-default-values ....

Atau bisa juga di phpmyadmin: tab "More" -> "Variables" -> cari sql mode, dan hapus.

## T: Bagaimana menghapus artikel bawaan OpenSID yang di gambar berikut?

![artikel-kategori-salah](https://user-images.githubusercontent.com/249563/35851512-d99598a8-0b5a-11e8-886c-2f5a2e4a631f.jpg)

- http://opensid/index/first/artikel/87<br>
- http://opensid/index/first/artikel/86<br>
- http://opensid/index/first/artikel/84<br>
- http://opensid/index/first/artikel/40<br>

**J:** Artikel-artikel tersebut adalah peninggalan contoh data awal dari SID CRI 3.04, yang memiliki <em>id_kategori</em> yang tidak ada di tabel _kategori_, sehingga tidak bisa dihapus menggunakan menu Admin Web > Artikel.

Sebaiknya, sebelum mengisi data desa sebenarnya, hapus dulu data contoh menggunakan menu Database > Backup/Restore > Kosongkan DB.

Cara lain adalah dengan menghapus artikel tersebut di tabel _artikel_ langsung menggunakan phpMyadmin.

Di rilis v2.10, artikel-artikel tersebut akan dihapus dari contoh data awal.

## T: Mengapa error seperti berikut pada waktu mencetak surat?

<img width="777" alt="htaccess-surat" src="https://user-images.githubusercontent.com/249563/32979298-b9b43366-cca6-11e7-91a9-8d8bf2abe8da.png">

**J:** Error ini terjadi pada instalasi yang mengaktifkan .htaccess untuk menghilangkan _index.php_ dari url, supaya bisa mengakses menu dengan url seperti _http://desasaya.desa.id/penduduk_. Gejalanya: semua menu berhasil diakses, kecuali menu _Cetak Surat_. Error ini disebabkan adanya folder _surat_ yang namanya sama dengan _controller/surat_ (untuk mengakses menu _Cetak Surat_) ===== DAN anda tidak menggunakan script contoh htaccess yang disediakan di berkas _htaccess.txt_.

Seperti dijelaskan di panduan https://github.com/OpenSID/OpenSID/wiki/Panduan-Konfigurasi-Aplikasi, untuk menghilangkan _index.php_ gunakan script yang disediakan di _htaccess.txt_. Terutama script berikut, yang diperlukan untuk mengatasi error ini:

```
# Prevent index dirs
RewriteCond $1 ^(surat)
RewriteRule ^(.*)$ index.php/$1 [L,QSA]
```

Tambahkan script di atas di berkas _.htaccess_ sebelum _rewrite rules_ utama (lihat di contoh _htaccess.txt_).

## T: Mengapa artikel statis muncul di artikel dinamis?

**J:** Sejak versi pasca-2.5.1, daftar _Artikel Terkini_ di beranda web tidak hanya menampilkan artikel dinamis, tetapi juga artikel statis (karena artikel statis baru juga penting ditonjolkan pada pengunjung). Artikel di daftar _Artikel Terkini_ diurut berdasarkan tanggal muat, yang terbaru di atas.

Masalah yang timbul biasanya jika pengguna menggunakan contoh data awal dari v2.5 atau sebelumnya, dan pengguna tidak mengosongkan database sebelum mengisi data desa. Data contoh tersebut berisi contoh artikel statis peninggalan dari SID 3.04, termasuk dengan kategori 1006, 1004 , 1003 (mewakili widget), dan 1001. Periksa tabel _artikel_ menggunakan phymyadmin. Kalau artikel-artikel ini tidak diperlukan, sebaiknya dihapus saja. 

Di contoh data awal v2.5.1 dan seterusnya, semua artikel kategori 1006, 1004, 1003 dan 1001 sudah dihapus.

## T: Error import menggunakan phpmyadmin

<img width="80%" title="phpmyadmin-import-error" src="https://user-images.githubusercontent.com/249563/30526619-bf15469e-9c5c-11e7-86dd-47db30ab9176.jpg">

**J:** Error ini biasanya terjadi di server hosting pada waktu mengimport data yang diexport menggunakan phpmyadmin di server lokal. Untuk mengatasi masalah ini, hapus script `DEFINER='root'@'localhost'`. Error terjadi karena di hosting account 'root'@'localhost' tidak ada.

Cara lain adalah dengan menggunakan fitur backup/restore yang disediakan oleh OpenSID. Masalah ini tidak akan terjadi jika menggunakan fitur yang dijelaskan di https://github.com/eddieridwan/OpenSID/wiki/Backup-dan-Restore.

## T: Browser di hosting menampilkan pesan "Tidak aman". Bagaimana cara menghilangkan?

<img width="80%" title="tangkapan layar 2017-06-04 22 32 43" src="https://cloud.githubusercontent.com/assets/25834335/26833389/7d5ceea2-4afc-11e7-964b-db0a9d0b5beb.png">

**J**: Pesan ini terjadi pada hosting yang tidak menyediakan _SSL_, yaitu yang tidak menyediakan akses melalui protocol _https_. Ini berarti, semua komunikasi antara browser dengan server SID tidak ter-enkripsi, sehingga potensial dapat dibaca oleh hacker yang mencegat jalur komunikasi tersebut. Untuk mencegah kelemahan ini, dan untuk lebih mengamankan data SID, sebaiknya desa menggunakan hosting yang menyediakan _SSL_. 

Pada saat memilih hosting (misalnya lihat daftar hosting di [[Panduan Menginstall SID di Hosting Web]]), tanyakan apakah mereka menyediakan SSL.

Untuk mengaktifkan _https_ pada hosting yang menyediakan _SSL_, lihat panduan [[Akses Aman (HTTPS) SSL]].

## T: Error 404: Not Found, sedangkan yang muncul di address bar browser anda berbentuk http://mulyajaya.next/surat (yaitu, tidak ada 'index.php')

**J**: Error ini umumnya terjadi di SID online, yaitu di hosting CPanel. Di server hosting di folder root (biasanya _htdocs_) sering ada berkas _htaccess.txt_. Ini akan menyebabkan server OpenSID mencoba mengaktifkan penghilangan _index.php_ dari URL (lihat [Panduan Konfigurasi Aplikasi](Panduan-Konfigurasi-Aplikasi)). 

Tetapi jika server hosting tidak mengizinkan penggunaan _.htaccess_, maka anda akan mengalami error di mana halaman yang anda tuju, misalnya _http://mulyajaya.next/index.php/surat_, tidak ditemukan, sedangkan yang muncul di address bar browser anda adalah _http://mulyajaya.next/surat_ (yaitu, tidak ada 'index.php'). 

Jika ini terjadi, anda perlu menghapus file _.htaccess_ tersebut. Biasanya pada File Manager CPanel, anda perlu mengaktifkan dulu setting untuk menampilkan 'hidden' file (berkas yang namanya mulai dengan titik, seperti _.htaccess_), supaya bisa hapus.

## T: Setelah upload logo di halaman Identitas Desa, mengapa logo tidak tampil?

**J**: Yakinkan folder _desa/logo_ telah dibuat. Folder ini digunakan untuk tempat menyimpan berkas logo yang diunggah. Apabila folder ini tidak ada, berkas logo tidak akan tersimpan.

Seperti dijelaskan di [Panduan Install OpenSID](Panduan-Install-OpenSID), folder _desa_ perlu dibuat. Struktur dan kegunaan folder desa dijelaskan di [Folder Desa](Folder-Desa). Panduan itu juga menjelaskan folder _desa-contoh_ yang dapat digunakan untuk membuat folder desa.

Cara mudah untuk membuat folder _desa_ adalah dengan mengganti nama folder _desa-contoh_ menjadi _desa_. Tetapi perlu diperhatikan, _desa-contoh_ berisi berkas contoh yang perlu diubah sesuai dengan kebutuhan desa.

## T: Sesudah install, mengapa laman Database tidak bisa tampil?

<img src="https://cloud.githubusercontent.com/assets/249563/18076850/d4f9d6be-6eb3-11e6-8073-27ba40e81eb4.png" width="80%">

**J**: Kemungkinan besar ini disebabkan server SID memakai versi PHP 7 yang belum sepenuhnya di-support OpenSID. Cek versi PHP dengan menampilkan menu _Pengaturan > Info Sistem_. Lebih aman memakai XAMPP 5.x seperti yang ditunjukkan di [Panduan Install XAMPP](Panduan-Install-XAMPP).

Apabila masalah ini dialami di hosting cPanel, pilihan anda:

1. minta bantuan admin hosting untuk mengubah versi PHP di server anda, atau
1. pindah ke hosting yang mendukung versi PHP yang dibutuhkan.

## T: Sesudah upgrade, ada error database

<img src="https://cloud.githubusercontent.com/assets/249563/20457895/c505ee0a-aefa-11e6-9e3e-bc59b0f02307.jpg" width="80%">

Error seperti ini (tidak persis) disebabkan adanya migrasi yang belum dijalankan. Solusinya:

1. Pergi ke modul Administrasi: http://localhost/index.php/siteman. Navigasi ke _Database > Migrasi DB_.
1. Jalankan _Migrasi Database ke OpenSID [versi-terkini]_. Proses ini akan menjalankan semua migrasi, kalau dibutuhkan.

<img src="https://cloud.githubusercontent.com/assets/249563/21634690/2b44745e-d2ad-11e6-9519-c2ce1b482f1f.jpg" width="80%">

## T: Saya memakai SID CRI asli dan mengikuti rilis OpenSID untuk mengambil perubahan yang saya perlukan. Untuk bug fix kenapa OpenSID tidak buat _patch_ saja daripada rilis penuh?

**J**: _Patch_ umumnya dipergunakan untuk perbaikan darurat di antara rilis penuh. Misalnya _patch_ digunakan pada operating system untuk memperbaiki kerawanan _security_ karena memang waktu di antara rilis operating system tidak cepat. Walaupun demikian, setiap _patch_ tetap kemudian akan masuk ke dalam rilis berikutnya.

Tetapi, di konteks SID, sangat jarang dibutuhkan penambalan darurat, karena cukup mudah untuk membuat rilis penuh. Pemakaian _patch_ juga memerlukan penguasaan teknis yang lebih tinggi, karena pengguna harus mengetahui file-file apa saja yang perlu diganti.

Penggunaan pola _patching_ yang selama ini memang umum dipakai oleh pegiat SID menimbulkan kerancuan kumpulan script yang dipergunakan. _Patch_ diperoleh dari berbagai sumber, sehingga apabila terjadi kesulitan, tidak mudah untuk melaporkan masalah yang dialami. Sumber masalah tidak jelas karena memakai script dari berbagai versi dan sumber, dan tidak jelas script apa saja yang ikut berperan dalam menimbulkan masalah tersebut.

OpenSID muncul antara lain untuk mengatasi kerancuan versi SID tersebut. OpenSID sengaja menjaga keutuhan versi, dan sengaja dirancang agar mudah untuk meng-upgrade suatu versi secara penuh, sehingga akan sangat jarang memerlukan _patch_. OpenSID juga bertujuan untuk mengurangi sejauh mungkin tingkat penguasaan teknis yang diperlukan pengguna.

## T: Pada rilis OpenSID terakhir, script mana yang diubah? Takut kalau upgrade hasil editing saya hilang.

**J**: Untuk mengupgrade OpenSID, harus dilakukan secara keseluruhan, tidak bisa memilih file. Perubahan yang dilakukan biasanya mencakup beberapa file dan tidak akan jalan apabila hanya sebagian file saja yang diambil.

OpenSID dirancang supaya mudah diupgrade, asal perubahan yang dibuat oleh pengguna hanya dilakukan di folder _desa_. Pengguna dianjurkan tidak melakukan perubahan script di file SID inti (semua file selain yang di folder _desa_), karena akan hilang pada waktu mengupgrade, dan perlu diulangi lagi.

Sekiranya pengguna memerlukan perubahan pada script SID inti, sebaiknya membuat akun di http://github.com dan mendaftarkan perubahan yang diinginkan di [[https://github.com/eddieridwan/OpenSID/issues]] untuk ditambahkan oleh pegiat OpenSID pada rilis berikutnya. Kalau pengguna mempunyai script yang ingin ditambahkan, silakan dilampirkan juga.

Panduan mengupgrade OpenSID ada di [[Panduan-Update-OpenSID]].
