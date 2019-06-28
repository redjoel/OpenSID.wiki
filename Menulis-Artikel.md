## Membuka form 

Ikuti petunjuk di [Menu Dinamis](Menu-Dinamis) atau [Menu Statis](Menu-Statis) untuk membuat atau mengubah artikel.

## Mengisi artikel

Setelah form artikel terbuka, isi judul artikel, isi artikel dan klik Simpan. Tampak seperti gambar berikut.

![contoh artikel](https://cloud.githubusercontent.com/assets/20592788/17304279/748f4358-5857-11e6-8349-63fb8452faff.png)

## Memasukkan gambar ke artikel

    Apakah anda dapat melengkapi panduan ini?

## Memasukkan video ke artikel

Ikuti petunjuk berikut untuk memasukkan media video ke dalam artikel: [Cara-Membuat-Artikel-Berita-Disertai-Video-pada-Opensid.pdf](https://github.com/eddieridwan/OpenSID/files/1065096/Cara-Membuat-Artikel-Berita-Disertai-Video-pada-Opensid.pdf).

Biasanya pemasangan video menggunakan script seperti berikut ini, memakai tag HTML seperti `<iframe>`. 

```
<iframe width="420" height="315"
src="https://www.youtube.com/embed/tgbNymZ7vqY">
</iframe>
```
Penggunaan tag seperti itu secara default dinon-aktifkan di penampilan Web, karena alasan keamanan. Tag seperti `<iframe>` hanya bisa aktif untuk artikel yang dibuat oleh _pengguna terpecaya_. Pengguna yang dipercaya dalam hal ini ditentukan melalui setting di berkas `desa/config/config.php`. Lihat gambar berikut berisi contoh setting _user_admin_ untuk membuat pengguna dengan _id_ 1 (biasanya _admin_) menjadi _pengguna terpecaya_ yang dapat membuat artikel yang menampilkan video atau fitur lainnya yang mempunyai resiko keamanan.

Setting ini sengaja harus dilakukan melalui berkas (yaitu hanya dapat dilakukan oleh petugas yang mempunyai akses pada cPanel atau sistem operasi), untuk mengurangi resiko dimanipulasi oleh penyerang web.

<img width="1298" alt="setting-user-admin" src="https://user-images.githubusercontent.com/249563/42673578-78f299d0-86af-11e8-9c65-e2a8e297bf0a.png">





