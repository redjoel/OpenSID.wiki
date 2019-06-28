Kalau perubahan yang dilakukan memerlukan perubahan database, perubahan tersebut perlu dimasukkan ke dalam script migrasi di berkas `donjo-app/models/database_model.php`. Sesudah dimasukkan ke berkas ini, perubahan database itu bisa dilakukan melalui menu _Database > Migrasi DB_.

Langkah-langkah menambah script migrasi database dijelaskan berikut ini.

1. Cari setting variabel `$versionMigrate`. Cek apakah sudah ada migrasi ke versi berikutnya. Kalau belum ada, tambahkan, seperti terlihat di gambar berikut.

<img width="889" alt="spesifikasi-migrasi" src="https://user-images.githubusercontent.com/249563/39964890-b75c3590-56d1-11e8-9d55-e18a4b9e0d36.png">

2. Cari method `_migrasi_db_cri()`. Di akhir method ini, cek apakah sudah ada panggilan ke migrasi versi berikutnya. Kalau belum ada, tambahkan, seperti terlihat di gambar berikut.

<img width="897" alt="panggil-migrasi" src="https://user-images.githubusercontent.com/249563/39964889-b726d1c0-56d1-11e8-9412-232c198fcf3e.png">

3. Cari method untuk migrasi ke versi berikutnya. Kalau belum ada, tambahkan, seperti terlihat di gambar berikut.

<img width="885" alt="method-migrasi" src="https://user-images.githubusercontent.com/249563/39964888-b6ea01dc-56d1-11e8-9003-63d3a330be05.png">

4. Di dalam method itu masukkan perubahan database yang diperlukan. Pastikan script perubahan database itu bisa dijalankan berulang-ulang dengan aman. Lihat contoh lainnya di berkas `database_model.php`.
