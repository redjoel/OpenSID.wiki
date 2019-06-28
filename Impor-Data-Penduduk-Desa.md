## Fitur Impor Data Kependudukan

Data penduduk dapat diimpor secara masal melalui fitur _Impor Data Kependudukan_. Data penduduk yang ingin dimasukkan ke database SID dimasukkan dulu ke dalam file Excel dan kemudian diimpor. Fitur _Impor Data Kependudukan_ ini umumnya dipakai untuk memasukkan data penduduk awal, yang disiapkan sendiri oleh desa, pada saat mulai menerapkan SID di desa.

Untuk menampilkan laman _Impor Data Kependudukan_ di modul Administrasi, klik _Pengaturan > Data Base > Impor Database_

![impor database](https://user-images.githubusercontent.com/35319600/45914963-d001d700-be76-11e8-9b7f-7bffc28b735f.jpg)

Halaman tersebut menampilkan petunjuk pengisian data penduduk pada file Excel yang akan diimpor, juga memberikan tautan file Excel "Aturan dan Contoh Format" yang berisi urutan kolom pengisian data dan daftar kode yang perlu digunakan.

![contoh format](https://user-images.githubusercontent.com/35319600/45915001-6c2bde00-be77-11e8-9e75-c70e08d95db6.jpg)

File pada tautan itu dapat dipergunakan untuk mengisi data penduduk yang akan diimport. File Excel tersebut berisi fitur untuk menampilkan daftar kode pada waktu mengisi data penduduk, seperti terlihat di gambar berikut. Pastikan macro diaktifkan (_Enable Macros_) saat membuka file Excel tersebut.

<img src="https://cloud.githubusercontent.com/assets/249563/17590076/c84796de-600a-11e6-9247-18c43d7bcec8.jpg" width="80%">

## UPDATE Versi OPENSID 18.12 

Impor Data Kependudukan dapat mengimpor data berisi kode tulisan, tanpa perlu mengubah mengikuti daftar kode isian,
contoh isian data penduduk seperti 'ISTRI', 'SLTP / SEDERAJAT' , 'KAWIN' , 'KARYAWAN SWASTA' sudah tidak perlu lagi di rubah menjadi kode angka, yang perlu disesuaikan cukup format kolom tabel data penduduk excelnya saja.

![updatedatapenduduk](https://user-images.githubusercontent.com/35319600/49488846-ff6f8f80-f87a-11e8-8c96-7fef707f4993.jpg)

Setelah mengisi data pada file Excel sesuai dengan contoh format yang sudah ada, selanjutnya klik tombol "Browse" untuk memilih file Excel yang telah anda siapkan untuk diimport.

![pilih berkas](https://user-images.githubusercontent.com/35319600/45915121-caf25700-be79-11e8-8e96-0ba2017dc3d4.jpg)

Setelah memilih file Excel yang akan diimpor, maka akan muncul tampilan gambar seperti di bawah ini:

![berkas](https://user-images.githubusercontent.com/35319600/45915146-40f6be00-be7a-11e8-86f6-5c6431eebfe2.jpg)

Apabila data penduduk yang ada dalam database SID ingin dihapus dulu sebelum mengimpor yang baru, centang _checkbox_ yang ditunjukkan pada gambar di bawah. Jangan dicentang apabila data yang diimpor akan ditambahkan pada data penduduk yang sudah ada.

![centang](https://user-images.githubusercontent.com/35319600/45915174-cbd7b880-be7a-11e8-9ce5-439a3d1c8892.jpg)

Klik tombol "Impor Data Penduduk" untuk mengimpor file pilihan anda. Lamanya proses impor ini tergantung jumlah data yang diimport, kemampuan perangkat komputer serta kecepatan jaringan internet (apabila instalasi SID ada di server hosting).

Berikut tampilan gambar proses impor data setelah anda klik "Impor Data Penduduk":

![untitled12](https://user-images.githubusercontent.com/35319600/45915203-6c2ddd00-be7b-11e8-8e8c-a5e95012351e.jpg)

## Data Yang Ada Menggunakan Teks Bukan Kode

Ada desa yang melaporkan mereka memiliki data penduduk yang sudah tersedia sebelumnya di mana isian kolomnya tidak menggunakan kode, tetapi menggunakan tulisannya. Misalnya, kolom _Jenis Kelamin_ berisi tulisan 'LAKI-LAKI' atau
'PEREMPUAN' dan bukan kode '1' atau '2'. Dalam hal ini, data tersebut dapat dikonversi menggunakan berkas di tautan berikut: http://bit.ly/ImportSID.

Copas data penduduk tersebut ke dalam sheet _Data Penduduk_. Sheet _Export Data Penduduk_ akan, secara otomatis, berisi data menggunakan kode yang siap impor. Simpan sheet _Export Data Penduduk_ ke berkas baru menggunakan format Excel 2003, untuk diimpor menggunakan fitur _Impor Data Kependudukan_.

## Ketentuan Data

File Excel yang dipergunakan untuk mengimpor data penduduk perlu mengikuti ketentuan berikut:

* Boleh menggunakan tanda ' (petik satu) dalam penggunaan nama,
* Kolom Nama, Dusun, RW, RT dan NIK harus diisi. Tanda '-' bisa dipakai di mana RW atau RT tidak diketahui atau tidak ada,
* NIK dan Nomor KK harus didahului dengan tanda ' (petik satu) agar menjadi text pada cell Excel bukan bilangan (yang dibulatkan),
* NIK harus bilangan dengan 16 angka atau 0 untuk menunjukkan belum ada NIK,
* Data (Jenis Kelamin, Agama, Pendidikan, Pekerjaan, Status Perkawinan, Status Hubungan dalam Keluarga, Kewarganegaraan, Golongan darah, Jamkesmas, raskin, klasifikasi sosial ekonomi) terwakili dengan Kode Nomor. Misal : laki-laki terwakili dengan nomor 1 dan perempuan dengan nomor 2.
* Kolom Tanggal Lahir sebaiknya menggunakan format yyyy-mm-dd (misalnya 1978-03-28). Format tanggal juga boleh yyyy/mm/dd (misalnya 1978/03/28), tetapi jika hasilnya salah (misalnya ada tanggal yang menjadi 1 January 1970), sebaiknya ubah dulu formatnya menjadi yyyy-mm-dd.

Rilis OpenSID menyediakan contoh file Excel yang dapat dipergunakan untuk memasukkan data penduduk yang akan diimpor. File ini, di folder _assets/import/FormatImportExcel.xls_, menyediakan fitur yang memudahkan pemasukkan data.

## Perhatian

Bila data yang diimpor akan ditambahkan (yaitu data yang ada tidak dihapus dulu), maka ketentuan berikut berlaku:

* Apabila di database sudah ada penduduk dengan NIK sama, maka data penduduk tersebut akan di-update dengan data yang diimport
* Pada waktu mengupdate data penduduk yang sudah ada, kolom data (misalnya Nama Ayah) tidak akan diupdate apabila kolom data tersebut kosong di baris file Excel yang sedang diimpor. Yaitu, hanya kolom data yang berisi yang akan diupdate.

Apabila anda mengalami masalah pada waktu _Impor Data Kependudukan_, coba lihat lihat laman [Error Impor Data Kependudukan](Error-Impor-Data-Kependudukan). Laman itu menjelaskan error yang sering dialami dan cara menanganinya.






