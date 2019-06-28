## Backup

Proses _backup_ adalah proses membuat salinan data untuk menjaga kejadian kerusakan pada data SID. Kantor desa perlu menugaskan seorang staf untuk melakukan _backup_ secara rutin. Dianjurkan _backup_ dilakukan sedikitnya setiap minggu. File hasil _backup_ sebaiknya disimpan terpisah dari server SID, seperti di server cadangan. Ini untuk menjaga terjadinya kerusakan _hard drive_ di server SID.

_Backup_ yang perlu dilakukan secara rutin adalah:

1. Membuat salinan seluruh database SID, yang berisi data penduduk, daftar surat keluar, komentar web, analisis dsbnya
1. Membuat salinan folder _desa_, yang berisi semua file ubahan desa, termasuk template surat, gambar galeri, arsip surat, dsbnya

Berikut ini dijelaskan cara untuk membuat salinan seluruh database SID.

Untuk melakukan _Backup_ masuk ke laman tersebut dengan menekan _Database_ > _Backup/Restore_ > _Download_. Tampak seperti gambar berikut:

<img src="https://cloud.githubusercontent.com/assets/20512335/18682889/9188fd9e-7fa0-11e6-81ec-28bd22149109.png" width="80%">

## Restore

Lakukan _restore_ database SID apabila terjadi kerusakan pada database SID yang ada, sehingga perlu dikembalikan ke status pada saat dilakukan _backup_ terakhir.

_Restore_ ini berfungsi untuk mengembalikan data _backup_ database SID ke dalam bentuk dan format aslinya. _Restore_ menggantikan seluruh isi database, sehingga data yang ada sebelumnya akan terhapus.

Untuk melakukan _Restore_, klik tombol _Choose File_ setelah itu cari data yang sudah di _backup_ sebelumnya, lalu pilih data tersebut dan klik _Open_. Tampak seperti gambar berikut:

<img src="https://cloud.githubusercontent.com/assets/20512335/18683687/d52dfbc8-7fa3-11e6-9d1e-0cf055724621.png" width="80%">


Apabila data _Backup_ sudah masuk ke sistem, selanjutnya klik tombol _Restore_.

<img src="https://cloud.githubusercontent.com/assets/20512335/18684813/2a5b0b3c-7fa8-11e6-9cc2-2bda92cfc560.png" width="80%">


_Catatan_:
* _Backup_ Data sebaiknya dilakukan 1 kali seminggu.
* Data yang di _Restore_ berformat _sql_.
