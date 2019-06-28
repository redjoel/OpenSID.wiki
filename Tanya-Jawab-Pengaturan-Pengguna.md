### T: Bagaimana cara mengatasi lupa password administrator?

**J:** Di phpmyadmin buka tabel user. Di baris 'admin' edit dan ganti password dengan text biasa menggunakan opsi _MD5_. Demi keamanan data SID, gunakan password yang sulit ditebak orang maupun program.

<img width="80%" alt="update-user-admin" src="https://user-images.githubusercontent.com/249563/32208744-922c8656-be58-11e7-8b53-e0873f481e3c.png">

<img width="80%" alt="md5-password-admin" src="https://user-images.githubusercontent.com/249563/32208743-91f0989e-be58-11e7-9649-83e0e30fc47f.png">

Untuk menghindari masalah lupa password administrator, bisa mengikuti langkah-langkah berikut:

* mempergunakan perangkat simpan password, seperti [KeePass](http://keepass.info/download.html)
* membuat akun administrator tambahan di SID. Akun administrator kedua ini bisa dipergunakan untuk masuk ke SID sebagai administrator untuk mengubah password akun dengan username 'admin'.