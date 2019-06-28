Lakukan pengisian penduduk lepas (yang tidak ada nomor KK) di laman Penduduk. Untuk pergi ke laman Penduduk, klik tombol Penduduk > Penduduk.

<img src="https://cloud.githubusercontent.com/assets/249563/18110913/e191a40c-6f4d-11e6-8285-f63779d98d84.jpg" width="80%">

Halaman ini juga mendaftarkan semua penduduk di desa.

## Tambahkan Penduduk Lepas

Untuk menambah penduduk baru, klik tombol _Penduduk Pendatang_.

<img src="https://cloud.githubusercontent.com/assets/249563/18115402/be859a26-6f71-11e6-8705-140f0168f432.jpg" width="80%">

Isi alamat penduduk (Dusun/RW/RT) dan kemudian isi biodata penduduk. Data minimal yang harus diisi adalah:

* Nama
* NIK
* Agama
* Golongan Darah

Tabel berikut menjelaskan beberapa kolom isian di form ini.

|Kolom|Keterangan|
|-----|----------|
|Alamat|Alamat jalan atau perumahan. Contoh: 'Jl Melati Raya No. 6', 'Bintaro Jaya Blok C No. 5'|
|NIK|Nomor Induk Kependudukan. Apabila tidak diketahui, NIK dapat diisi dengan angka 0 (nol). Namun perlu diperhatikan, NIK 0 (yang jelas tidak unik) bisa menghasilkan data yang salah pada surat yang menampilkan data ayah/ibu/suami/istri. Untuk mencegah masalah ini, bisa menggunakan NIK-sementara berisi 16 angka (harus unik). |
|No. Akta Nikah (Buku Nikah)/Perkawinan|Bagi warga muslim, isikan No. Akta Nikah. Bagi warga non-muslim, isikan No. Akta Perkawinan|
|Akseptor KB|Pilih cara KB/alat kontrasepsi yang digunakan. Kolom isian ini hanya berlaku bagi penduduk dengan status kawin|

### Data KTP

Pengertian kolom _KTP el_ dan _Status Rekam_, adalah sebagai berikut:

1. Kedua kolom ini diisi berdasarkan data yang diperoleh dari Disdukcapil.
2. Tujuannnya supaya desa bisa mengetahui dan menampilkan status kepemilikan KTP sebagaimana ter-rekam di Disdukcapil.
3. Kedua kolom ini diupdate menggunakan data perbaikan/perubahan/status baru yg diperoleh dari Disdukcapil.
4. Isi kedua kolom ini tidak diisi secara otomatis oleh OpenSID
5. Kalau isi kedua kolom ini diperkirakan kadaluarsa dan perlu diupdate, desa akan meminta data terbaru dari Disdukcapil, sehingga isi kedua kolom ini akan selalu mencerminkan status perekaman KTP di Disdukcapil
6. data kolom _KTP el_ dan _Status Rekam_ bisa juga diupdate berdasarkan laporan langsung dari warga yg bersangkutan, berdasarkan bukti dokumentasi yang ditunjukkan pada operator.

Kolom _Wajib KTP_ tujuannya untuk memudahkan operator mengetahui warga mana saja yg sudah wajib KTP atau belum. Kolom ini tidak diisi manual, tetapi diisi secara otomatis oleh OpenSID berdasarkan umur dan status kawin masing2 penduduk.

Seorang penduduk bisa saja _Wajib KTP_ tetapi _KTP el_ dan _Status Rekam_ nya belum terisi atau isinya berbeda. Ini menunjukkan Disdukcapil perlu diberitahu dan data terbaru diperoleh dari mereka untuk warga tersebut. 

### Simpan Data

Sesudah data diisi, klik tombol _Simpan_ untuk menyimpan data penduduk itu.

<img src="https://cloud.githubusercontent.com/assets/249563/18115400/be7c6c12-6f71-11e6-8b47-151210b40a79.jpg" width="80%">

## Pindah Penduduk Ke Wilayah Lain Dalam Desa

Untuk mengganti alamat penduduk yang pindah ke tempat lain di desa, tekan tombol seperti terlihat di gambar berikut.

<img src="https://cloud.githubusercontent.com/assets/249563/18115401/be84c40c-6f71-11e6-84bb-169ab7e62cab.jpg" width="80%">

Isi Dusun, RW dan RT. Klik tombol _Pindah_ untuk menyimpan alamat baru penduduk itu.

## Ubah Biodata Penduduk

Untuk mengubah biodata seorang penduduk, klik tombol seperti terlihat di gambar berikut.

<img src="https://cloud.githubusercontent.com/assets/249563/18115404/be8b02c2-6f71-11e6-9753-efb6224ccd83.jpg" width="80%">

Setelah biodata diubah, klik tombol _Simpan_ untuk menyimpan perubahan itu.

<img src="https://cloud.githubusercontent.com/assets/249563/18116056/2ca73834-6f77-11e6-8556-9115e69a2a35.jpg" width="80%">

## Ubah Status Dasar Penduduk

_Status dasar_ penduduk menunjukkan apakah seorang masih warga desa, atau sudah pindah, meninggal atau dinyatakan hilang.

Untuk mengubah status dasar seorang penduduk, klik tombol seperti terlihat di gambar berikut.

<img src="https://cloud.githubusercontent.com/assets/249563/18115855/6bfcf5a2-6f75-11e6-86a0-f1efa9561ebc.jpg" width="80%">

Setelah status dasarnya diubah dan mengisi _Catatan Peristiwa_, klik tombol _Simpan_ untuk menyimpan perubahan itu.

Status _Hidup_ menunjukkan penduduk tersebut masih warga desa. Penduduk yang status dasarnya diubah menjadi _Mati_, _Hilang_ atau _Pindah_ tidak akan tampil lagi di laman Penduduk karena memang sudah bukan warga desa. Tetapi biodata mantan penduduk tersebut tidak hilang, dan bisa dilihat di _Log Penduduk_. Panduan fitur ini dapat dilihat di [Log Penduduk](Log-Penduduk).

## Hapus Penduduk

Untuk menghapus seorang penduduk, klik tombol pada baris penduduk tersebut seperti terlihat di gambar berikut. Klik _Ya_ untuk konfirmasi penduduk itu akan dihapus.

<img src="https://cloud.githubusercontent.com/assets/249563/18115853/6bf773ac-6f75-11e6-90f8-f1e28a207ea9.jpg" width="80%">

Apabila ada beberapa penduduk yang akan dihapus, bisa dilakukan sekaligus, mengikuti langkah berikut:

1. pilih penduduk yang akan dihapus dengan mencentang checkbox penduduk tersebut
1. klik tombol _Hapus_
1. klik _Ya_ untuk konfirmasi semua penduduk yang dipilih akan dihapus

Untuk jelasnya, lihat gambar berikut.

<img src="https://cloud.githubusercontent.com/assets/249563/18115854/6bfad0b0-6f75-11e6-9b5c-6b76f23b8739.jpg">

## Tampilkan Biodata Penduduk

Klik tombol seperti terlihat di gambar berikut untuk menampilkan biodata seorang penduduk.

<img src="https://cloud.githubusercontent.com/assets/249563/18115403/be87e63c-6f71-11e6-8a56-cbfc5d1da667.jpg" width="80%">

Biodata penduduk yang ditampilkan itu dapat di Edit atau di Cetak.

<img src="https://cloud.githubusercontent.com/assets/249563/18119051/336010b0-6f8b-11e6-865d-83cbf3c075e2.jpg" width="80%">

## Manajemen Dokumen Kelengkapan Penduduk

SID menyediakan fitur untuk melampirkan dokumen pada berkas seorang penduduk, seperti hasil scan Kartu Keluarga, KTP, kartu/surat peserta bantuan atau surat keterangan dari instansi lain. Pelampiran dokumen ini dapat membantu kantor desa mengetahui kelengkapan dokumen yang dimiliki warga, pada saat warga mengakses layanan dari kantor desa.

Klik tombol _Manajemen Dokumen_ untuk mengakses laman _Manajemen Dokumen Kelengkapan Penduduk_ seperti terlihat di gambar berikut. Petunjuk manajemen dokumen kelengkapan penduduk ada di [Manajemen Dokumen Kelengkapan Penduduk](Manajemen Dokumen Kelengkapan Penduduk).

[tampilan layar tombol Manajemen Dokumen]

## Mencari Data Penduduk

Data penduduk bisa dicari mempergunakan bagian dari nama penduduk. Masukkan nama yang dicari di kotak isian Cari seperti terlihat di gambar berikut. Klik tombol Cari untuk menampilkan penduduk yang namanya berisi nama yang dicari.

<img src="https://cloud.githubusercontent.com/assets/249563/18119052/33609cba-6f8b-11e6-81c6-c1320d5db972.jpg" width="80%">

## Memilah Data Penduduk

Data penduduk bisa difilter (dipilah) menurut status, tempat tinggal dan jenis kelamin penduduk. Pilih status, Dusun, RW, RT dan jenis kelamin dan data penduduk akan langsung dipilah untuk menampilkan penduduk sesuai dengan pilihannya.

<img src="https://cloud.githubusercontent.com/assets/249563/18119048/33578d82-6f8b-11e6-90a9-76ba6bba53aa.jpg" width="80%">

## Pencarian Data Penduduk Spesifik

Adakalanya diperlukan pencarian penduduk berdasarkan kriteria berbagai kombinasi biodata penduduk, misalnya umur, jenis kelamin, pekerjaan, status perkawinan, dsbnya. Pencarian spesifik seperti ini dibutuhkan, misalnya, untuk mencari penduduk yang akan dijadikan sasaran suatu program pemerintah.

Untuk melakukan pencarian spesifik, klik tombol _Pencarian Spesifik_. Isi kriteria yang dicari dan klik _Search_. Penduduk yang memenuhi kriteria tersebut akan ditampilkan.

<img src="https://cloud.githubusercontent.com/assets/249563/18120231/26bbeea0-6f91-11e6-8288-55cb1b35d9e5.jpg" width="80%">

Untuk membersihkan kriteria yang telah diisi, klik tombol _Bersihkan_. Setelah dibersihkan, semua penduduk akan ditampilkan kembali.

## Mencetak Data Penduduk

Untuk mencetak daftar semua penduduk, klik tombol _Cetak_ seperti terlihat di gambar berikut.

<img src="https://cloud.githubusercontent.com/assets/249563/18119050/3357d8d2-6f8b-11e6-8ca8-e6c6d59cecfd.jpg" width="80%">

Gambar berikut menunjukkan contoh hasil cetak.

<img src="https://cloud.githubusercontent.com/assets/249563/18119049/3357ac2c-6f8b-11e6-9460-3e6c3c315382.jpg" width="80%">

## Mengunduh Data Penduduk ke Excel

Untuk mengunduh data semua keluarga dalam format Excel, klik tombol _Excel_ seperti terlihat di gambar di atas.




