## Artikel
Untuk masuk ke menu artikel, Klik menu _Admin Web_ > _Artikel_. 

![](https://user-images.githubusercontent.com/33612251/58371484-fd41e000-7f43-11e9-96fb-df51980d702f.png)

Berikut ini tampilan menu artikel:

![](https://user-images.githubusercontent.com/33612251/58371518-6b86a280-7f44-11e9-86f3-2682b1e8a648.png)

Secara garis besar, artikel dapat dibagi dua yaitu, 
1. Artikel Statis
2. Artikel Dinamis

1. Artikel Statis adalah artikel yang jarang berganti. Artikel ini biasanya berisi informasi desa yang tetap, seperti Sejarah Desa, Batas Desa, atau, bisa juga berisi informasi tentang desa yang sifatnya jarang diganti, seperti, visi misi desa, struktur organisasi desa, data BPD, LPM, Karang taruna, Pkk, dll.

2. Artikel dinamis adalah artikel yang sering berganti dan sifatnya mengandung informasi yang terus diperbaharui.

Baik artikel statis maupun artikel dinamis, cara penulisannya sama.

### Cara Membuat Artikel Baru
Untuk membuat artikel baru, caranya dengan memilih kategori artikel, kemudian klik tombol Tambah Berita Desa Baru (Nama tombol sesuai dengan kategori artikel terpilih), lengkapnya seperti pada gambar dibawah ini:

![](https://user-images.githubusercontent.com/33612251/58371683-fae08580-7f45-11e9-9a3a-fd8aee4ac3c2.png)

Maka form artikel baru akan terbuka:

![image](https://user-images.githubusercontent.com/33612251/58375560-5af81b80-7f88-11e9-9f6a-c33bb5dd2906.png)

1. Judul Artikel : tempat memasukkan judul artikel
2. Toolbar Artikel  : Untuk melakukan modifikasi isi artikel, seperti menambahkan tabel, menambahkan gambar secara langsung di dalam artikel, dll.
3. Isi Artikel : tempat memasukkan isi artikel.
4. Unggah Gambar : Unggah gambar artikel. Ada 1 gambar utama dan 3 gambar tambahan. Gambar utama biasanya akan tampil sebagai thumbnail artikel dan atau sebagai slider, jika, slider diambil dari artikel.
5. Pengaturan lainnya.
Dokumen lampiran, tempat memasukkan dokumen yang bisa diuunduh di artikel.
Nama dokumen, Nama Dokumen yang akan ditampilkan di dokumen lampiran.
6. Tanggal Posting: tanggal posting artikel, kosongkan jika ingin artikel langsung ditampilkan, atau atur sesuai dengan keiinginan.
7. Tombol Simpan : Untuk menyimpan artikel.

### Cara Menyisipkan Gambar Langsung di dalam artikel.
Untuk menyisipkan gambar langsung kedalam artikel, bisa dengan cara berikut.
- ![](https://user-images.githubusercontent.com/33612251/58376114-2e96cc00-7f95-11e9-9449-437e53181520.png)

Di form yang mucul, isi seperti gambar dibawah ini:
- ![](https://user-images.githubusercontent.com/33612251/58376129-86353780-7f95-11e9-9f81-9ed4ff26c6d7.png).

Saat memilih memasukkan gambar, maka akan muncul seperti gambar dibawah ini:
- ![](https://user-images.githubusercontent.com/33612251/58376152-f9d74480-7f95-11e9-8fed-7bc3720515df.png)

- ![](https://user-images.githubusercontent.com/33612251/58376174-db257d80-7f96-11e9-9ea3-d7ca38ed210b.png)

- ![](https://user-images.githubusercontent.com/33612251/58376181-0e680c80-7f97-11e9-91e0-11fcdb87510d.png)

- ![](https://user-images.githubusercontent.com/33612251/58376186-335c7f80-7f97-11e9-98b2-b83d0e8430aa.png)

- ![](https://user-images.githubusercontent.com/33612251/58376193-60109700-7f97-11e9-91cc-559a62fb5e78.png)

- ![](https://user-images.githubusercontent.com/33612251/58376197-820a1980-7f97-11e9-8672-920583b1b215.png)

### Cara Menyisipkan Video dalam artikel.
Video yang akan disisipkan kali ini berasal dari youtube. Oleh karena itu, kita buka dulu video youtube yang akan kita masukkan kedalam artikel. Berikut ini tampilan halamam youtube yang akan kita masukkan nanti kedalam artikel.

![](https://user-images.githubusercontent.com/33612251/58376228-7703b900-7f98-11e9-8454-20862d4d2a99.png)

Kemudian klik kanan didalam video itu dan pilih "copy video artikel", seperti pada gambar dibawah ini:
- ![](https://user-images.githubusercontent.com/33612251/58376240-b3cfb000-7f98-11e9-96b3-e36824d4cb24.png)

Setelah itu kembali ke form tambah artikel dan pilih menu "insert/edit media" seperti gambar dibawah ini:

- ![](https://user-images.githubusercontent.com/33612251/58376274-45d7b880-7f99-11e9-902f-f81ae27d9854.png)

Pada form yang muncul, di tab general, isi dengan detail seperti ini:

- ![](https://user-images.githubusercontent.com/33612251/58376292-2725f180-7f9a-11e9-9cb6-c7aacb32f805.png)

Video sudah berhasil dimasukkan:
- ![](https://user-images.githubusercontent.com/33612251/58376299-54729f80-7f9a-11e9-9b0d-fa4e07b9ecf6.png)

### Cara Menyisipkan Media dalam artikel.
Biasanya pemasangan video atau media lain seperti Peta dari Google Map, dokumen PDF dari Google Drive menggunakan script seperti berikut ini, memakai tag HTML seperti <iframe>.

`<iframe width="420" height="315"`
`src="https://www.youtube.com/embed/tgbNymZ7vqY">`
`</iframe>`

Penggunaan tag seperti itu secara default dinon-aktifkan di penampilan Web, karena alasan keamanan. Tag seperti <iframe> hanya bisa aktif untuk artikel yang dibuat oleh pengguna terpecaya. Pengguna yang dipercaya dalam hal ini ditentukan melalui setting di berkas desa/config/config.php. Lihat gambar berikut berisi contoh setting user_admin untuk membuat pengguna dengan id 1 (biasanya admin) menjadi pengguna terpecaya yang dapat membuat artikel yang menampilkan video atau fitur lainnya yang mempunyai resiko keamanan.

Setting ini sengaja harus dilakukan melalui berkas (yaitu hanya dapat dilakukan oleh petugas yang mempunyai akses pada cPanel atau sistem operasi), untuk mengurangi resiko dimanipulasi oleh penyerang web.

![](https://user-images.githubusercontent.com/249563/42673578-78f299d0-86af-11e8-9c65-e2a8e297bf0a.png)

### Mengubah Artikel
Untuk mengubah artikel, klik tombol seperti dibawah ini:

![](https://user-images.githubusercontent.com/33612251/58380005-e3ed7200-7fdd-11e9-9ff3-17fe42dd0bbc.png)

Setelah form ubah artikel muncul, isikan perubahan dan klik pada tombol simpan untuk menyimpan perubahan yang anda lakukan.

### Menghapus Artikel
Untuk menghapus artikel, klik tombol seperti dibawah ini:

![](https://user-images.githubusercontent.com/33612251/58380032-6fff9980-7fde-11e9-8111-39d791a3c71d.png)

Pada form konfirmasi yang muncul, klik tombol hapus:

![](https://user-images.githubusercontent.com/33612251/58380051-a6d5af80-7fde-11e9-9e0b-cfcf04ac8a6f.png)

### Mengubah Kategori Artikel
Ada kalanya kita ingin mengubah kategori dari sebuah artikel. Untuk melakukannya, tinggal klik pada tombol seperti pada gambar dibawah ini:

![](https://user-images.githubusercontent.com/33612251/58380074-eef4d200-7fde-11e9-91fa-ae285b759e78.png)

Setelah itu lakukan perubahan seperti digambar di bawah ini:

![](https://user-images.githubusercontent.com/33612251/58380118-c91bfd00-7fdf-11e9-8557-73ed0189628d.png)

### Mengaktifkan/Menonaktifkan Kolom Komentar Pada Artikel
Kolom komentar pada artikel bisa diaktifkan atau dinonaktifkan. Untuk mensetting hal ini, klik tombol seperti dibawah ini:

![](https://user-images.githubusercontent.com/33612251/58380151-48113580-7fe0-11e9-9575-6f40a69d011e.png)

Artikel dengan Kolom Komentar Aktif

![](https://user-images.githubusercontent.com/33612251/58380184-bd7d0600-7fe0-11e9-9a0a-4717bf838e2d.png)

Artikel dengan kolom Komentar Non aktif

![](https://user-images.githubusercontent.com/33612251/58380199-f4ebb280-7fe0-11e9-81e9-3e3c0d5f7777.png)

### Mengaktif atau Menonaktifkan Artikel
Kita bisa membuat artikel, namun tidak menampilkannya dahulu di halaman depan dari website. Misalnya untuk artikel yang masih perlu tahap editing lebih lanjut, atau artikel yang belum lengkap foto dan atau dokumennya. Untuk melakukan hal ini, kita bisa menonaktifkan artikel yang kita buat dengan mengklik tombol seperti gambar dibawah ini:

![](https://user-images.githubusercontent.com/33612251/58380213-249aba80-7fe1-11e9-80ee-4a17a7c8e9e5.png)

Berikut ini tampilan ketika artikel masih dalam keadaan aktif. Artikel muncul dihalaman depan website.

![](https://user-images.githubusercontent.com/33612251/58380315-36c92880-7fe2-11e9-88de-07f33e330303.png)

Berikut ini tampilan ketika artikel dalam keadaan non aktif. Artikel tidak muncul dihalaman depan website.

![](https://user-images.githubusercontent.com/33612251/58380359-b0f9ad00-7fe2-11e9-9bb0-2e541dac8523.png)

### Menjadikan Artikel sebagai headline.

Klik seperti pada gambar untuk menjadikan artikel sebagai headline atau sebaliknya. Artikel yang menjadi headline akan selalu muncul dibagian atas daripada artikel-artikel yang lainnya. Jadikan artikel yang penting sebagai headline atau artikel yang sifatnya  diketahui oleh umum. Bisa juga artikel yang berisi pengumuman kepada masyarakat desa.

![](https://user-images.githubusercontent.com/33612251/58380376-f8803900-7fe2-11e9-8aee-07bb1abbca90.png)

Contoh artikel yang menjadi headline:

![](https://user-images.githubusercontent.com/33612251/58380443-ae4b8780-7fe3-11e9-9a76-3e315b51886e.png)

### Masukkan atau keluarkan gambar artikel dari slider
Untuk memasukkan atau mengeluarkan gambar artikel dari slider, klik pada tombol seperti dibawah ini:

![](https://user-images.githubusercontent.com/33612251/58380463-ebb01500-7fe3-11e9-8ba5-7d25bfe51b20.png)