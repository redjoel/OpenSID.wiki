Pengelolaan data Profil Desa dan Keluarga (Prodeskel) telah mulai diintegrasikan ke dalam OpenSID, sebagai analisis bawaan sistem. Klik menu _Analisis_ untuk menampilkan _Daftar Analisis_ yang ada. Seperti terlihat di gambar di bawah, _Daftar Analisis_ berisi analisis Prodeskel sebagai berikut:

1. Data Anggota Keluarga (Prodeskel), untuk mengelola data anggota keluarga. Daftar pertanyaan dan pilihan jawabannya sudah disesuaikan dengan form isian Data Anggota Keluarga di Prodeskel online.
2. Data Dasar Keluarga (Prodeskel), untuk mengelola data dasar keluarga (DDK). Daftar pertanyaan dan pilihan jawabannya sudah disesuaikan dengan kuesioner DDK di Prodeskel online.

![analisis-prodeskel](https://user-images.githubusercontent.com/249563/37704373-bf04acb8-2d4c-11e8-8946-c7f0e09834ed.png)

Jadi, untuk data profil desa anggota keluarga dan DDK, desa tidak perlu lagi menggunakan aplikasi terpisah atau Excel untuk mengelola data ini secara offline. Bonusnya, desa dapat juga menggunakan fitur menu Analisis lainnya, seperti membuat laporan statistik dsbnya.

## Mengisi dan mengubah data Prodeskel

Sebagai contoh, berikut ini dijelaskan pengisian dan perubahan data anggota keluarga. Pengisian dan perubahan data dasar keluarga mengikuti cara yang serupa.

Di _Daftar Analisis_, klik tombol _Rincian_ di analisis _Data Anggota Keluarga (Prodeskel)_, seperti terlihat di gambar berikut.

![tombol-rincian-dak](https://user-images.githubusercontent.com/249563/37704379-c0361766-2d4c-11e8-8e15-0e4b8531461b.png)

Di halaman rincian _Data Anggota Keluarga (Prodeskel)_ klik menu _INPUT DATA SENSUS/SURVEI_, seperti terlihat di gambar berikut.

![menu-input-data-analisis](https://user-images.githubusercontent.com/249563/37704376-bfc17258-2d4c-11e8-8990-9fac01823b00.png)

Akan ditampilkan daftar semua subjek untuk analisis ini. Karena subjek _Data Anggota Keluarga (Prodeskel)_ adalah Penduduk, halaman ini menampilkan semua penduduk, seperti terlihat di gambar berikut.

![daftar-subjek-analisis](https://user-images.githubusercontent.com/249563/37704374-bf3be8cc-2d4c-11e8-9282-6d6a66643d43.png)

Status pengisian data respon setiap subjek ditampilkan di kolom _Status_. Seperti terlihat di gambar di atas, aikon <img src="https://user-images.githubusercontent.com/249563/37705473-3ff92026-2d50-11e8-9cdb-394c05d54e7e.png" width="17px">
 menunjukkan belum ada data yang diisi untuk subjek bersangkutan. Aikon <img src="https://user-images.githubusercontent.com/249563/37705472-3fc46c1e-2d50-11e8-9868-f5b767bf3553.png" width="17px"> menunjukkan sudah ada data yang diisi untuk subjek tersebut, tetapi tidak menjamin SEMUA data telah diisi.

Untuk mengisi dan mengubah data respon suatu subjek, klik tombol _Input Data_ untuk subjek tersebut, seperti terlihat di gambar berikut.

![tombol-input-data-respon](https://user-images.githubusercontent.com/249563/37704377-bffcd8fc-2d4c-11e8-8658-be2cceeedc94.png)

Di form isian yang ditampilkan, isi setiap kolom sesuai dengan data subjek. Isi sesuai dengan jenis pertanyaan, seperti terlihat di gambar berikut:

* Di pertanyaan dengan isian kotak, isi teks bebas
* Di pertanyaan dengan pilihan _drop-down_, pilih satu opsi
* Di pertanyaan dengan pilihan _check-box_, pilih satu atau lebih opsi

![form-isian-data-respon](https://user-images.githubusercontent.com/249563/37704375-bf895bfc-2d4c-11e8-960a-235874ffa9d5.png)

Setelah data selesai diisi, klik tombol _Simpan_ untuk menyimpan data yang telah diisi.

## Mengunduh data Prodeskel

Unduh data respon untuk analisis yang bersangkutan (DAK atau DDK) menggunakan tombol _Unduh_ seperti terlihat di gambar berikut. Di form yang ditampilkan, pilih apakah akan mengunduh format Excel yang berisi data yang sudah terisi sebelumnya (tombol _Form Excel + Isi Data_) atau format Excel yang hanya berisi kolom isian kosong untuk semua subjek analisis -- penduduk/keluarga (tombol _Form Excel + Kode Data_).

<img width="1301" alt="unduh-data-analisis" src="https://user-images.githubusercontent.com/249563/38119518-074b63f0-340e-11e8-84ed-de121871ba83.png">

Data dalam format Excel yang diunduh ini dapat dilengkapi dan diimpor kembali untuk menggantikan data respon yang ada di analisis yang bersangkutan.

## Mengimpor data Prodeskel

Data isian Prodeskel (DAK atau DDK) dapat diimpor menggunakan tombol _Impor_ seperti terlihat di gambar berikut. Impor ini menggunakan format Excel yang diunduh mempergunakan fitur _Unduh_ seperti dijelaskan di bagian _Mengunduh data Prodeskel_ di atas.

<img width="1301" alt="impor-data-analisis" src="https://user-images.githubusercontent.com/249563/38119517-0710bf3e-340e-11e8-931f-a0c45c4e85ba.png">

Sekiranya desa sudah memiliki data Prodeskel, misalnya hasil unduhan dari Prodeskel online, data tersebut perlu disalin dulu ke dalam format Excel hasil _Mengunduh data Prodeskel_ di atas. 

Berikut ini contoh berkas data Prodeskel hasil unduh dan untuk digunakan mengimpor data Prodeskel: <br>
[format-unduh-impor-prodeskel.zip](https://github.com/OpenSID/OpenSID/files/1862306/format-unduh-impor-prodeskel.zip)

## Mengunggah data ke Prodeskel Online

Untuk mengunggah data analisis DAK ke Prodeskel Online menggunakan _AP-Prodeskel_, ikuti langkah berikut:

1. Unduh data Analisis DAK Profil Desa mengikuti petunjuk _Mengunduh data Prodeskel_.
2. Ubah data hasil _Unduh_ ke format Excel yang digunakan aplikasi _AP-Prodeskel_.
3. Unggah data tersebut ke Prodeskel Online mengikuti panduan https://github.com/OpenSID/prodeskel/wiki.

<img width="1116" alt="ap-prodeskel" src="https://user-images.githubusercontent.com/249563/38119701-6abcd22e-340f-11e8-8f0e-aae8fc0acf5c.png">

## File ".tmp is not readable"
![tmp_not_readable](https://github.com/rhezaaw/siput/blob/master/5.jpg?raw=true)

Ketika meng-import data analisis dan terjadi error "the file name ..tmp is not readable" maka file hasil unduhan DDK perlu dibuka menggunakan Excel dan kemudian di-'save as' dalam format .xls format 2003. File dengan format Excel 2003 tersebut yg diimport.

## Melakukan analisis atas data Prodeskel

    Siapa yang bisa melengkapi ini?
