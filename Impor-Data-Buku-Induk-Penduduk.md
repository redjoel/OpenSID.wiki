## Fitur Impor BIP

Buku Induk Penduduk (BIP) yang diperoleh dari Disdukcapil dalam format Excel dapat diimpor langsung ke dalam database SID melalui fitur _Import BIP_. Fitur _Import BIP_ ini umumnya dipakai untuk memasukkan data penduduk awal, pada saat mulai menerapkan SID di desa.

Perlu diperhatikan, bahwa data BIP hanya berisi data layanan pada Disdukcapil, dan belum tentu mencerminkan keadaan penduduk terkini di desa. Misalnya, data BIP tidak akan berisi penduduk yang belum memiliki KTP atau NIK.

Fitur _Import BIP_ dapat mengimpor data penduduk dalam format:

1. BIP 2012, atau
1. BIP 2016

<img src="https://cloud.githubusercontent.com/assets/249563/20334057/1a4c15b0-ac1c-11e6-9c5a-8c51d5f20951.jpg" width="80%">
<img src="https://cloud.githubusercontent.com/assets/249563/20334111/7ed48f94-ac1c-11e6-942d-114065812793.jpg" width="80%">

Untuk menampilkan laman _Import BIP_ di modul Administrasi, klik _Database > Import BIP_, seperti gambar di bawah ini.

<img src="https://cloud.githubusercontent.com/assets/249563/20333583/4fd8990a-ac18-11e6-990d-2eefb8caad9f.jpg" width="80%">

## Syarat Data

Laman itu menampilkan petunjuk pengisian data penduduk pada file BIP yang akan diimpor. Penjelesan itu juga memberikan tautan contoh berkas BIP 2012 dan BIP 2016. Tautan itu ditunjukkan pada gambar di atas.

> **Fitur _Import BIP_ hanya mengenal Excel format 2003 (Excel 97-2004 Workbook, berakhiran .xls). Apabila berkas BIP yang akan diimport tidak dalam format itu, maka perlu disimpan (_Save As_) dulu ke dalam format itu.**

> **Format semua cell tanggal, seperti tanggal lahir, di berkas Excel BIP perlu diubah menjadi dd/mm/yyyy (misalnya 23/07/1964). Apabila dibiarkan dalam format dd/mm/yy (misalnya 23/07/64), tanggal tersebut tidak akan terimpor dengan benar.**

## Proses Import

Setelah berkas selesai disiapkan, klik tombol _Choose File_ untuk memilih berkas BIP yang akan diimport.

<img src="https://cloud.githubusercontent.com/assets/249563/20333582/4fd50af6-ac18-11e6-81ed-a1f13c102d39.jpg" width="80%">

Setelah memilih berkas BIP yang akan diimport, maka akan muncul tampilan seperti gambar di bawah ini:

<img src="https://cloud.githubusercontent.com/assets/249563/20333580/4fd3f9ea-ac18-11e6-90cb-20f3fbe1aa5b.jpg" width="80%">

Apabila data penduduk yang ada dalam database SID ingin dihapus dulu sebelum mengimport yang baru, centang _checkbox_ yang ditunjukkan pada gambar di bawah. Jangan dicentang apabila data yang diimport akan ditambahkan pada data penduduk yang sudah ada.

<img src="https://cloud.githubusercontent.com/assets/249563/20333581/4fd43752-ac18-11e6-9d03-f466dfa45eb3.jpg" width="80%">

Klik tombol _Import_ untuk mengimport berkas pilihan anda. Lamanya proses import ini tergantung jumlah data yang diimport, kemampuan perangkat komputer serta kecepatan jaringan internet (apabila instalasi SID ada di server hosting).

## Perhatian

Bila data yang diimport akan ditambahkan (yaitu data yang ada tidak dihapus dulu), maka ketentuan berikut berlaku:

* Apabila di database sudah ada penduduk dengan NIK sama, maka data penduduk tersebut akan di-update dengan data yang diimport
* Pada waktu mengupdate data penduduk yang sudah ada, kolom data (misalnya Nama Ibu) tidak akan diupdate apabila kolom data tersebut kosong di baris berkas BIP yang sedang diimport. Yaitu, hanya kolom data yang berisi yang akan diupdate.

Apabila anda mengalami masalah pada waktu _Import BIP_, coba lihat lihat laman [Error Import Excel](Error-Import-Excel). Laman itu menjelaskan error yang sering dialami dan cara menanganinya.

