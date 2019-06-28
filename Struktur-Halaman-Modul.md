Halaman ini menjelaskan fitur yang umum ditemukan pada setiap halaman modul. Dijelaskan di sini supaya tidak perlu diulang pada panduan masing-masing modul.

![unsur-halaman-modul](https://user-images.githubusercontent.com/249563/45582155-6752b180-b8ee-11e8-90ed-7a1151d53e47.jpg)

Halaman Modul terdiri dari beberapa bagian, sebagai berikut:

* Header, di bagian atas halaman
* Panel Proses Data Tabel, yang ada di atas _Tabel Data_
* _Tabel Data_
* _Panel Paginasi_, di bawah _Tabel Data_

Masing-masing bagian dijelaskan berikut ini, dengan memperhatikan gambar di atas.

## Header

Bagian Header berisi:

* _Judul_ halaman, yang menerangkan data yang ditampilkan
* _Jejak_, yang terdiri dari serangkaian tautan, sesuai dengan posisi halaman ini di struktur menu. Klik tautan di _Jejak_ untuk navigasi ke halaman terkait.

## Panel Proses Data Tabel

Panel ini berisi:
* _Panel Tombol_
* _Panel Penyaring_
* _Kotak Pencarian_

### Panel Tombol

_Panel Tombol_ berisi sekumpulan tombol yang melakukan proses tertentu terkait data yang ditampilkan di _Tabel Data_. Perhatikan Panel Tombol di gambar di atas. Tombol-tombol berikut umum ditemukan di banyak modul:

* _Cetak_, untuk menampilkan laporan terkait _Tabel Data_. Laporan yang ditampilkan dapat dicetak apabila perlu.
* _Unduh_, untuk mengunduh laporan terkait _Tabel Data_ dalam format Excel.
* _Aksi Data Terpilih_; klik tombol ini untuk memilih aksi yang dapat dilakukan pada baris data yang dipilih pada _Tabel Data_.

### Panel Penyaring

Panel in berisi berbagai unsur data yang dapat digunakan untuk menyaring data yang ditampilkan di _Tabel Data_. Tiap tombol penyaring dapat diklik untuk memilih unsur data yang akan ditampilkan untuk menyaring _Tabel Data_. Kalau beberapa unsur data dipilih, maka data yang ditampilkan akan sesuai dengan setiap unsur data penyaring yang dipilih.

Di gambar di atas, terlihat ada empat tombol penyaring, di mana dua unsur data terpilih, yaitu 'KK Aktif' dan dusun 'Kerandangan'. Jadi di contoh tersebut, data Keluarga yang ditampilkan di _Tabel Data_ adalah 'KK Aktif' di dusun 'Kerandangan'.

### Kotak Pencarian

Isi teks di _Kotak Pencarian_ dan klik tombol _Cari_ untuk menampilkan data di _Tabel Data_ yang berisi teks tersebut. Kolom data yang dicari berbeda-beda untuk setiap _Tabel Data_, tetapi umumnya mencari di kolom data yang berisi teks, seperti kolom nama, judul atau isi.

## Tabel Data

_Tabel Data_ umumnya merupakan bagian utama dari halaman suatu modul. Beberapa unsur _Tabel Data_ berikut dijelaskan lebih rinci di bawah:

* Kolom _Pilih Data_
* _Tombol Aksi_
* Mengurut kolom
* Tautan data

### Kolom Pilih Data

Di pinggir kiri _Tabel Data_ sering terlihat kotak yang bisa dicentang pada setiap baris. Data yang dicentang adalah data terpilih yang kemudian dapat diproses oleh aksi yang dipilih pada tombol _Aksi Data Terpilih_ pada _Panel Proses Data Tabel_ (lihat penjelasan di atas).

### Tombol Aksi

Contoh kumpulan _Tombol Aksi_ dapat dilihat di gambar di bawah. Di contoh itu terlihat ada lima _Tombol Aksi_ pada setiap baris data. Apabila diklik, aksi tersebut akan dilakukan pada baris data yang bersangkutan.

![tombol-aksi-umum](https://user-images.githubusercontent.com/249563/45463986-86bcd380-b762-11e8-93e1-e9146ff7b982.jpg)

Ada beberapa _Tombol Aksi_ yang umum ditemukan. Tombol tersebut terlihat di gambar di atas, dan dijelaskan berikut ini:

* Tombol _Ubah_, yang umumnya akan menampilkan form isian untuk mengubah data pada baris yang bersangkutan. Penjelasan fitur umum form isian ada di [[Struktur Form Isian]]
* Tombol _Hapus_, untuk menghapus data yang bersangkutan
* Tombol _Rincian_, untuk navigasi ke halaman yang menampilkan rincian dari data yang bersangkutan. Pada contoh di gambar di atas, tombol _Rincian_ akan menampilkan Daftar Anggota Keluarga untuk baris keluarga yang diklik.

### Mengurut Kolom

Pada baris judul kolom _Tabel Data_ sering terlihat judul yang berbentuk tautan. Kolom semacam itu menunjukkan bahwa data di _Tabel Data_ dapat diurut menggunakan data kolom tersebut. Klik judul tersebut untuk mengurut data kolom tersebut dari kecil ke besar. Klik sekali lagi untuk mengurut data kolom itu dari besar ke kecil.

Pada contoh _Tabel Data_ di atas, terlihat bahwa _Tabel Data_ Keluarga dapat diurut berdasarkan kolom 'Nomor KK' dan nama 'Kepala Keluarga'.

### Tautan Data

Di _Tabel Data_ juga sering ditemukan adanya data yang tampil sebagai tautan. Apabila diklik, akan menyebabkan navigasi ke halaman terkait data tersebut.

Pada contoh _Tabel Data_ di atas, tautan data di kolom 'Nomor KK' akan menampilkan Contoh Kartu Keluarga, sedangkan tautan data di kolom 'Jumlah Anggota' akan menampilkan Daftar Anggota Keluarga.

## Panel Paginasi

Pada modul yang memiliki banyak data, umumnya tidak semua data ditampilkan sekaligus. Pembagian data ke dalam kelompok tampilan disebut _Paginasi_. _Panel Paginasi_ berisi fitur untuk manipulasi pembagian data tersebut. Lihat contoh _Panel Paginasi_ di bawah.

![panel-paginasi](https://user-images.githubusercontent.com/249563/45463985-86243d00-b762-11e8-80ec-04797c535a82.jpg)

Pada contoh di atas, terlihat satu halaman maksimum menampilkan 50 baris data. Jumlah ini bisa diubah dengan memilih jumlah _baris-per-halaman_ lain yang tersedia. Pada contoh di atas, pilihan lain yang tersedia adalah 100 atau 200 _baris-per-halaman_.

Kalau jumlah data melebihi jumlah baris-per-halaman, navigasi ke halaman data tertentu dapat dilakukan menggunakan tombol _navigasi halaman paginasi_. Klik tombol _Awal_, _Akhir_ atau nomor halaman untuk menampilkan data untuk _halaman paginasi_ tersebut.

Pada contoh di atas, terlihat jumlah data (97) melebihi baris-per-halaman (50). Karena itu, di _navigasi halaman paginasi_ terlihat ada tombol navigasi ke halaman 1 dan halaman 2.

Daftar setiap menu dan modul yang tersedia diberikan di [[Daftar Modul Komponen Administrasi]]. Halaman wiki tersebut juga berisi tautan ke petunjuk penggunaan masing-masing modul.
