Setiap desa bisa saja membuat surat sendiri atau menyesuaikan surat bawaan sistem. Surat tambahan atau ubahan tersebut bisa dibagi dengan mudah untuk dimanfaatkan oleh desa lain. 

## Unsur Surat

Setiap jenis surat memiliki berbagai berkas yang semuanya tersimpan di satu subfolder yang namanya sama dengan _URL_ surat tersebut seperti terlihat di [[Pengaturan Surat]].

Sebagai contoh, semua unsur Surat Keterangan Pengantar ada di subfolder <em>surat/surat_ket_pengantar</em>. Jika surat tersebut sudah disesuaikan untuk kebutuhan desa, semua unsur surat tersebut ada di subfolder <em>desa/surat/surat_ket_pengantar</em>. Semua unsur surat yang dibuat desa atau diubah desa akan tersimpan di folder _desa/surat_.

Sebagai contoh, unsur surat untuk Surat Keterangan Kelahiran terdaftar di tabel berikut.

| Berkas | Keterangan |
|---|---|
|data_form_surat_ket_kelahiran.php| Script untuk menyiapkan data yang akan ditampilkan di form surat|
|data_rtf_surat_ket_kelahiran.php| Script untuk menyiapkan data yang akan ditampilkan di template _Export Doc_ surat|
|f-2.01.php| Script untuk membuat lampiran F-2.01 untuk Surat Keterangan Kelahiran|
|get_data_lampiran.php| Script untuk menyiapkan data yang akan ditampilkan di lampiran F-2.01|
|index.html| File ini bertujuan mencegah akses ke subfolder ini oleh pengunjung web|
|print_surat_ket_kelahiran.php|Script untuk membuat surat dalam format _Cetak_ langsung|
|surat_ket_kelahiran.php| Script untuk menampilkan form isian Surat Keterangan Kelahiran|
|surat_ket_kelahiran.rtf| Template untuk surat dalam format _Export Doc_ yang dapat di-edit menggunakan MS Word|

## Berbagi Surat

Untuk berbagi suatu surat, mudah saja. Lakukan:

1. _Compress_ seluruh subfolder surat yang akan dibagi ke format _.zip_ atau lainnya. Kalau yang akan dibagi adalah ubahan Surat Keterangan Kelahiran, maka buat berkas <em>surat_ket_kelahiran.zip</em> untuk subfolder <em>desa/surat/surat_ket_kelahiran</em>.
2. Bagi berkas <em>surat_ket_kelahiran.zip</em> kepada yang membutuhkan.

## Menggabungkan Surat yang Dibagi

Untuk menggabungkan surat yang dibagi, lakukan:

1. _Extract_ berkas _.zip_, misalnya <em>surat_ket_baru.zip</em>, ke dalam subfolder di _desa/surat_.
2. Kalau surat itu menggantikan surat sama yang sudah ada, tidak perlu lakukan apa-apa lagi.
3. Kalau surat itu baru, lakukan <em>Database > Migrasi DB</em> supaya data surat baru itu dimasukkan ke database.
4. Di halaman [[Pengaturan Surat]], ubah data (misalnya Kode Surat) untuk surat baru itu sesuai kebutuhan.



