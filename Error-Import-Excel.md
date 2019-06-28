Berikut ini dijelaskan error yang sering ditemukan pada waktu _Import Data Kependudukan_ dan penanganannya.

## Berkas impor tidak bisa dibaca

**Error yang dialami**: Pada waktu impor, ditemukan error seperti di gambar berikut.

<img width="80%" alt="impor-not-readable" src="https://user-images.githubusercontent.com/249563/44266006-443fce00-a26c-11e8-90b3-d26dbbe6d32c.png">

Masalah ini terjadi saat mengimpor berkas yg dihasilkan oleh _Pengaturan > Database > Ekspor Database_, karena formatnya tidak persis seperti berkas Excel. 

Untuk mengatasinya, buka berkas yg bermasalah menggunakan Microsoft Excel dan _Save As..._ dalam format Excel 2003 (.xls). 

## Jumlah data yang diimpor tidak sesuai dengan jumlah penduduk di halaman Penduduk

**Error yang dialami**: Pada waktu impor, jumlah data yang dilaporkan lebih dari jumlah data yang tampil di halaman Penduduk.

Hal ini bisa terjadi apabila ada data dengan NIK yang sama. Baris-baris itu akan menghasilkan satu penduduk untuk NIK itu, dengan data yang diisi dari baris terakhir yang mempunyai NIK tersebut. Yaitu, impor penduduk akan menimpa data penduduk dengan NIK yang sama, kalau ada.

> Perhatian. Untuk mengimpor penduduk yang belum memiliki NIK, isi dengan NIK bernilai 0 (nol). NIK nol menunjukkan penduduk tersebut belum memiliki NIK resmi.

## Dusun, RW, RT tidak tampil

**Error yang dialami**: Setelah data penduduk diimpor (Impor Excel), ada data penduduk yang tidak menampilkan Dusun, RW dan RT; padahal di file Excel kolom Dusun, RW dan RT telah terisi dengan benar.

<img src="https://image.prntscr.com/image/CpG7BoXiTB6YpnrfysPgMQ.jpg" width="80%">

Kemungkinan besar error ini terjadi karena pada kumpulan baris dengan No. KK sama (yaitu anggota keluarga yang sama), tidak ada anggota keluarga yang tertulis sebagai kepala keluarga. Yaitu tidak ada anggota keluarga yang mempunyai nilai '1' di kolom _Status Hubungan Dalam Keluarga_.

<img src="https://image.prntscr.com/image/le67DIxzTqukQFJ86wIgxA.jpg" width="80%">

**Solusinya**: pastikan untuk setiap keluarga (yaitu baris penduduk dengan nomor Kartu Keluarga yang sama), ada satu yang mempunyai nilai '1' di kolom _Status Hubungan Dalam Keluarga_.

<img src="https://image.prntscr.com/image/4FhUFxvZQXeOF6sT4vSlqA.jpg" width="80%">

simpan dan coba lakukan impor data ulang.

<img src="https://image.prntscr.com/image/VAO6yQzxQyeMZsV6hMRZ5g.jpg" width="80%">

## Tanggal lahir terimpor salah

Beberapa pengguna melaporkan masalah di mana kolom _tanggal lahir_ terimpor salah, di mana banyak tanggal lahir menjadi _1 Januari 1970_ padahal yang ada di file Excel bukan itu.

Error ini bisa terjadi jika format tanggal di file Excel bukan _yyyy-mm-dd_ (seperti 1978-03-28). Misalnya, jika tanggal lahir di file Excel mempunyai format _dd/mm/yy_ (seperti 28/03/78), akan terimpor salah, menjadi 1 Januari 1970. Dalam hal ini, ubah format semua tanggal lahir menjadi _yyyy-mm-dd_. 

OpenSID juga dapat mengimpor tanggal lahir yang menggunakan format _dd/mm/yyyy_ atau _dd-mm-yyyy_. Tetapi ada kalanya versi perangkat lunak Office yang digunakan menghasilkan format tanggal yang tidak kompatibel dengan plug-in Excel (versi Excel 2003) yang digunakan di OpenSID. Jika terjadi kesalahan tanggal lahir sewaktu menggunakan salah satu format ini, ubah format semua tanggal lahir menjadi _yyyy-mm-dd_.

Untuk mengubah tanggal lahir ke format _yyyy-mm-dd_, di Excel pilih format _Custom_ dan isi _Type_ dengan pola _yyyy-mm-dd_. Atau anda bisa juga melakukan copy/paste format cell dari contoh kolom tanggal lahir yang disediakan di berkas _assets/import/FormatImportExcel.xls_.

![format tanggal lahir](https://user-images.githubusercontent.com/35319600/47168507-4802d600-d32b-11e8-99cc-725a0fb6611d.png)

<strong>PERHATIAN. Kalau impor tanggal lahir masih salah, periksa versi PHP yang digunakan. Error ini bisa terjadi pada PHP v7. Dalam hal ini, ganti ke PHP versi v5.3 ke atas ([[Panduan-Install-OpenSID]]).
</strong>



## File terlalu besar

Apabila file yang dimpor terlalu besar, pengguna akan mendapat error seperti berikut:

> **_Data Gagal Disimpan -> Ukuran file melebihi batas 2 MB_**

Batasan ukuran file yang bisa diupload dan batas waktu melakukan upload ditentukan oleh setting di file _php.ini_. Lokasi file ini bisa dilihat di control panel XAMPP (misalnya lihat https://mahabib.wordpress.com/2014/12/08/mengenal-dan-merubah-konfigurasi-php-ini/).

Bisa juga dilihat di menu _Pengaturan > Info Sistem_.

Batas ukuran file default biasanya 2M.

Pada komputer lokal setting in bisa diubah. Setting yang perlu disesuaikan adalah:

* post_max_size
* upload_max_filesize
* max_input_time
* max_execution_time

Setelah setting di atas diubah, Apache perlu direstart pada control panel XAMPP.

Tetapi di server hosting, perubahan setting ini memerlukan bantuan admin, dan belum tentu disetujui, karena akan mempengaruhi pemakai lain. Dalam hal ini, ukuran file yang diupload perlu dikurangi sesuai dengan batas yang diperbolehkan.

Atau anda juga bisa membagi file penduduk tersebut menjadi dua / tiga / berapapun bagian, asal tidak melebihi batas ukuran 2 M. Setelah file penduduk tersebut anda pecah menjadi beberapa bagian, ketika mengimpor data penduduk untuk yang kedua / ketiga dst, pastikan untuk tidak mencentang "hapus data penduduk sebelum impor" dengan begitu data penduduk anda akan menjadi satu dalam database aplikasi openSID

<img src="https://image.prntscr.com/image/tAHSYotRTeCCALURX-2M4g.jpg" width="80%">