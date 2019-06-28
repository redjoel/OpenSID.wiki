## Laman Widget

<img src="https://cloud.githubusercontent.com/assets/249563/17466325/f2903d9c-5d3f-11e6-840b-1f66d4e194de.jpg" width="80%">

Seperti terlihat di gambar di atas, _widget_ adalah tampilan persegi empat di _sidebar_ yang menyediakan fitur-fitur seperti _Layanan Mandiri_, _Arsip Artikel_, _Lokasi Kantor Desa_, dan sebagainya.

Pengelolaan _widget_ dilakukan di laman Widget. Untuk ke laman Widget, klik <em>Admin Web > Widget</em>, seperti terlihat di gambar berikut.

![daftar widget](https://user-images.githubusercontent.com/35319600/45592016-39bc4580-b98c-11e8-9e45-040736b89c13.jpg)

Ada tiga jenis widget:

1. **Sistem**, widget yang disediakan sistem. Widget sistem tidak bisa diubah atau dihapus.
1. **Statis**, widget yang dibuat pengguna, yang penerapannya mempergunakan script PHP, seperti halnya widget sistem.
1. **Dinamis**, widget yang dibuat pengguna, yang penerapannya sebagai script HTML.

## Menambah Widget

Untuk menambah widget, klik tombol _Tambah Widget Baru_, seperti terlihat di gambar berikut.

![tambah widget](https://user-images.githubusercontent.com/35319600/45592027-b8b17e00-b98c-11e8-8d81-52c5c36fbc44.jpg)

### Widget Dinamis

Untuk menambahkan widget _dinamis_, pilih jenis widget _dinamis_ dan isi form yang ditampilkan dengan script HTML yang diperlukan. Klik _Simpan_ untuk menyimpan script yang telah diisi itu.

![form widget dinamis](https://user-images.githubusercontent.com/35319600/45592062-85232380-b98d-11e8-9497-46e77cde71a0.jpg)

Script HTML widget _dinamis_ disimpan di database SID. Di <em>contoh_data_awal_[tgl].sql</em> yang ada di rilis OpenSID, disediakan contoh widget _dinamis_. Pelajari widget itu untuk melihat contoh script HTMl untuk menampilkan widget.

### Widget Statis

Sebelum menambahkan widget _statis_ di laman Widget, file script PHP yang menampilkan widget itu perlu dibuat dulu. File script file itu perlu disimpan di folder _desa/widget_.

Setelah file script PHP untuk widget tersebut selesai disusun, masukkan nama file script tersebut ke form isian seperti terlihat di gambar berikut.

![form widget dinamis](https://user-images.githubusercontent.com/35319600/45592062-85232380-b98d-11e8-9497-46e77cde71a0.jpg)


Contoh script PHP widget _sistem_ (bentuknya serupa dengan widget _statis_) dapat dilihat di folder <em>donjo-app/views/widgets</em>.

## Aktifkan/Non-aktifkan Widget

Untuk meng-aktifkan atau non-aktifkan suatu widget, klik tombol seperti terlihat di gambar berikut.

![status widget](https://user-images.githubusercontent.com/35319600/45592122-5c9c2900-b98f-11e8-84c4-b8cbfbfaed68.jpg)

Widget yang aktif akan ditampilkan di _sidebar_ website desa.

## Mengubah Urutan Penampilan Widget

Widget yang aktif akan ditampilkan di _sidebar_ web dengan urutan seperti tampak di laman Widget. Masing-masing widget bisa dinaikkan atau diturunkan dalam urutan ini dengan menekan tombol seperti terlihat di gambar berikut.

![urutan widget](https://user-images.githubusercontent.com/35319600/45592141-da603480-b98f-11e8-8245-28536ee6e946.jpg)

## Mengubah Widget

Untuk mengubah isi suatu widget, klik tombol seperti terlihat di gambar berikut.

![ubah isian widget](https://user-images.githubusercontent.com/35319600/45592177-97529100-b990-11e8-9125-13fb435eb092.jpg)

### Mengubah Widget Dinamis

Di form yang ditampilkan, lakukan perubahan yang diinginkan dan klik _Simpan_ untuk menyimpan perubahan tersebut.

![](https://user-images.githubusercontent.com/35319600/45583977-aa645300-b8f5-11e8-8414-edb8c3da48e6.jpg)
contoh widget dinamis peta google

### Mengubah Widget Statis

Perubahan penampilan widget statis dilakukan di file script PHP untuk widget yang bersangkutan. Widgetnya disimpan di folder _desa/widget_. Apabila nama file scriptnya berubah, perubahan itu perlu dilakukan juga di form berikut. Klik _Simpan_ untuk menyimpan perubahan tersebut.

![widget statis](https://user-images.githubusercontent.com/35319600/45913554-d8e6ae80-be5e-11e8-8fc6-7d6d0aa4c0c8.jpg)

### Mengubah Widget Sistem

Widget sistem tidak untuk diubah (tidak ada menu ubah untuk widget sistem di Admin Web > Widget).

Perhatikan bahwa semua widget sistem jenis statis, yaitu ada script php-nya. Apabila anda ingin menyesuaikan widget yang disediakan sistem, misalnya widget _Komentar_, caranya dengan membuat salinannya:

1. Copy _views/widgets/komentar.php_ ke _desa/widgets/komentar.php_
1. Ubah file _desa/widgets/komentar.php_ sesuai kebutuhan
1. Buat widget statis baru, mengikuti panduan di atas, dengan memasukkan nama file widget 'komentar.php'
1. Non-aktifkan widget sistem _Komentar_
1. Aktifkan widget baru anda dan sesuaikan urutannya menurut kebutuhan

## Menghapus Widget

Untuk menghapus suatu widget, klik tombol seperti terlihat di gambar berikut. Di dialog yang ditampilkan, klik _Ya_ untuk konfirmasi widget akan dihapus. Widget sistem tidak bisa dihapus.

![hapus widget](https://user-images.githubusercontent.com/35319600/45913588-8c4fa300-be5f-11e8-8a71-7198c5468000.jpg)

Beberapa widget dapat dihapus sekaligus, dengan mencentang widget yang akan dihapus, dan kemudian menekan tombol _Hapus_, seperti terlihat di gambar berikut. Di dialog yang tampil, klik _Ya_ untuk konfirmasi. Widget sistem tidak akan terhapus.
![hapus widget pilihan](https://user-images.githubusercontent.com/35319600/45913613-fbc59280-be5f-11e8-936a-5d9e38038abb.jpg)

## Mencari Widget

Untuk mencari widget berdasarkan judul dan isinya, masukkan kata yang dicari ke dalam kotak isian seperti terlihat di gambar berikut, dan klik _Cari_. Widget yang judul atau isinya berisi kata yang dicari akan ditampilkan.

![pencarian](https://user-images.githubusercontent.com/35319600/45913655-c3728400-be60-11e8-86b6-b5155ea3db9c.jpg)

## Memilah Widget

Daftar widget bisa dipilah berdasarkan status aktif atau non-aktif. Untuk memilah daftar widget, pilih status yang diinginkan seperti terlihat di gambar berikut. Widget dengan status yang dipilih akan ditampilkan.

![status widget](https://user-images.githubusercontent.com/35319600/45913673-354acd80-be61-11e8-96d5-aa66e6ee8439.jpg)
## Pengaturan Widget

Bagi widget sistem yang dapat diubah settingnya oleh pengguna, kolom _Aksi_ di halaman Widget menampilkan tombol _Admin_ yang bila di-klik akan membuka halaman pengaturan widget yang bersangkutan.

![pengaturan widget](https://user-images.githubusercontent.com/35319600/45913686-98d4fb00-be61-11e8-9139-3b2778052abc.jpg)



Sebagai contoh, pada widget _Media Sosial_, tombol _Admin_ akan membuka halaman pengaturan tautan untuk masing-masing jenis media sosial yang akan tampil di widget _Media Sosial_.

Contoh lainnya, untuk widget _Sinergi Program_, petunjuk halaman pengaturannya ada di [[Pengaturan Sinergi Program]].

