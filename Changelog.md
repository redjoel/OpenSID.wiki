## v0.6 dan selanjutnya

Lihat isi setiap rilis langsung di https://github.com/eddieridwan/OpenSID/releases.

## v0.5.2 

Perbaikan beberapa masalah dan pindahkan file upload ke folder desa

Dalam rilis ini:

1. Masalah #58 sudah diperbaiki. Sekarang gambar kecil di daftar galeri akan ditampilkan pada waktu mengunggah foto yang namanya mengandung spasi.
1. Tombol share ke Google Plus telah ditambahkan pada artikel (fitur #46).
1. Simpan foto yang diupload untuk pengguna, artikel, dokumen dan gis di folder desa, supaya semua file desa terkumpul terpisah dari file SID inti (fitur #56)
1. Masalah #60 sudah diperbaiki. Sekarang apabila ada error mengunggah dokumen dengan jenis file yang tidak diizinkan, pengguna diberitahu.

## v0.5.1
Perbaikan beberapa masalah:

1. Masalah #20, ganti foto pada pengaturan pengguna sudah diperbaiki. Kalau ada kesalahan dalam pengisian form pengaturan pengguna, pengguna sekarang akan diberikan pesan kesalahan
1. Masalah #10 sudah diperbaiki, sekarang RW dengan tanda '-' tidak ditampilkan
1. Masalah #30 sudah diperbaiki, sekarang setelah memasukkan komentar, pengguna diberikan keterangan komentarnya sudah diterima dan akan dimoderasi
1. Masalah #29 sudah diperbaiki, daftar master analisis sekarang dapat diurut berdasarkan subyek analisis
1. Masalah #43 sudah diperbaiki. Button share di artikel sudah bisa dipakai, dan ditambahkan icon

## v0.5
* kelola logo di folder desa
* kelola arsip surat di folder desa
* pindahkan lokasi penglolaan surat cetak ke desa/surat/print
* kelola surat export di folder desa
* sediakan keterangan di folder desa-contoh

## v0.4.1
* kelola css khusus desa di folder desa (terpisah dari file release SID)
* menampilkan jenis file pada waktu error mencoba import excel memakai jenis file yang salah

## v0.4
* gabung kode OpenSID yang diperoleh dari https://www.facebook.com/groups/sisteminformasidesa/ (@Andi Anwar) pada tgl 30 Mei 2016
* pembetulan export surat ke format rtf di v0.3.1 diganti dengan cara asli dari CRI
* menambahkan script sql untuk migrasi database dari v0.3 ke v0.4

## v0.3.1

* membetulkan error sewaktu mengexport surat ke format rtf
* menghilangkan file sid304.sql yg tdk diperlukan lagi (dari versi SID 3.04 yg lama)

## v0.3

* menambahkan folder desa/views/surat, tempat menyimpan surat yang telah disesuaikan oleh desa sesuai kebutuhan
* menambahkan proses yang secara otomatis memakai surat desa di desa/views/surat kalau ada; dan kalau tidak memakai surat asli release SID di donjo-app/views/surat

## v0.2

* gabung kode SID 3.04 yang diunduh dari http://sid.web.id 24 Mei 2016
* lakukan perubahan yang telah dilakukan di v0.1 atas kode SID 20160521, pada SID 20160524

## v0.1

* install SID 3.04 yang diperoleh dari https://www.facebook.com/groups/sisteminformasidesa/ (@Ayi Sumarna) pada tgl 21 Mei 2016
* masukkan file konfigurasi database (db_donjo.php) ke dalam .gitignore. Ubah database.php untuk memakai konfigurasi database di db_donjo.php, kalau ada
* masukkan semua file dalam assets/images/logo ke dalam .gitignore, kecuali file logo default yang disediakan di release SID CRI
* sesuaikan keterangan di about.php
* buat helper baru untuk menampilkan nomor versi
* ubah footer.php untuk menampilkan nomor versi
* hilangkan nomor versi dari nav.php
* ganti tanggal copyright di copywright.tpl.php