## Tujuan Folder Desa

Semua file oprekan untuk keperluan desa, disimpan di folder khusus di luar file release SID inti. Folder yang dipakai, folder _desa_, tidak berisi file SID inti, dan tidak akan ditimpa sewaktu menyerap rilis baru SID. Dengan demikian, pegiat SID desa akan:

* tahu secara jelas, file apa saja yang telah diubah
* tidak mengubah file asli release SID, sehingga mengurangi kemungkinan merusak script
* mudah melakukan backup file khusus desa
* lebih mudah menyerap rilis baru SID

## Struktur Folder Desa

Struktur folder _desa_ dapat dilihat pada gambar di bawah:

|Folder|Keterangan|
|------|----------|
|_desa/arsip_ |dipakai oleh sistem untuk menyimpan, secara otomatis, semua surat yang telah diunduh mempergunakan fitur _Export Doc_ di modul Administrasi > Cetak Surat|
|_desa/config_|tempat menyimpan file _database.php_ yang berisi konfigurasi akses database yang dipergunakan SID (lihat bagian _Siapkan file konfigurasi database_ di [Panduan install OpenSID](Panduan-Install-OpenSID)). Juga berisi file _config.php_ yang berisi konfigurasi aplikasi (lihat [Panduan konfigurasi aplikasi](Panduan-Konfigurasi-Aplikasi))|
|_desa/css_|tempat menyimpan file berisi script untuk mengubah penampilan situs web desa (lihat [Mengubah penampilan web](Mengubah-Penampilan-Web))|
|_desa/logo_|dipakai oleh sistem untuk menyimpan, secara otomatis, file logo desa yang diunggah oleh pengguna mempergunakan fitur _Identitas Desa_ di modul Administrasi > SID Home|
|_desa/surat_|tempat menyimpan berkas unsur surat, baik surat baru yang dihasilkan di laman Master Surat (lihat [[Master Surat]] maupun surat yang diubah sesuai kebutuhan desa. Semua berkas untuk satu jenis surat (misalnya surat dengan _url_ <em>surat_baru</em>) disimpan di berkas dengan nama _url_, misalnya <em>desa/surat/surat_baru.</em>
|_desa/upload/artikel_|dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar artikel yang diunggah oleh pengguna|
|_desa/upload/dokumen_|dipakai oleh sistem untuk menyimpan, secara otomatis, file dokumen lampiran artikel yang diunggah oleh pengguna|
|_desa/upload/galeri_|dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar galeri yang diunggah oleh pengguna|
|_desa/upload/gis/area_|dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar area peta yang diunggah oleh pengguna|
|_desa/upload/gis/garis_|dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar obyek garis peta yang diunggah oleh pengguna|
|_desa/upload/gis/lokasi_|dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar lokasi peta yang diunggah oleh pengguna|
|_desa/upload/user_pict_|dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar pengguna yang diunggah oleh pengguna|
|_desa/upload/widget_|dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar yang diunggah untuk digunakan widget|
|_desa/widget_|tempat menyimpan file script widget yang dibuat oleh desa|

<img src="https://cloud.githubusercontent.com/assets/249563/21012983/efcc810a-bd8a-11e6-8b0e-fe7094e0a238.jpg" width="60%">

## Contoh Folder Desa

File rilis OpenSID menyediakan contoh folder desa bernama <em>desa-contoh</em>, yang dapat ditemukan di direktori root di instalasi SID anda (_htdocs_ kalau memakai XAMPP).

    Pada proses install OpenSID, buat folder desa dan copy semua isi desa-contoh ke folder itu.

Setiap folder berisi file <em>baca-ini.txt</em>, yang menjelaskan pemakaian folder tersebut.

Pada _desa-contoh_, perhatikan contoh berikut yang disediakan.

|Folder/File Contoh| Keterangan|
|-----------|-----------|
|_desa-contoh/config/database.php_|Berisi contoh setting untuk akses database|
|_desa-contoh/surat_|Berisi contoh surat yang disesuaikan untuk keperluan desa (lihat [[Master Surat]])|
|_desa-contoh/css_|Berisi contoh file CSS yang mengubah penampilan situs web desa. Contoh yang tersedia dijelaskan di [Mengubah penampilan web](Mengubah-Penampilan-Web).


