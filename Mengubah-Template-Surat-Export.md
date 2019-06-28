## Surat Export

Pada laman _Cetak Surat_ (Layanan Surat > Cetak Surat), disediakan tombol untuk mengunduh suatu surat, misalnya Surat Keterangan.

<img src="https://user-images.githubusercontent.com/33612251/58301509-434e5500-7e19-11e9-81ac-cc06c96184ca.png" width="80%">

Isi dan penampilan surat itu ditentukan oleh template yang disediakan oleh OpenSID untuk surat tersebut. Semua template surat Export dikelola di laman _Pengaturan Surat_. Di laman ini, anda dapat mengunduh template suatu surat agar bisa diubah, dan dapat mengunggah suatu template untuk menggantikan template sebelumnya.

<img src="https://user-images.githubusercontent.com/33612251/58301964-44808180-7e1b-11e9-8667-583c1bc03dd0.png" width="80%">

## Mengubah template

Untuk mengubah template suatu surat, ikuti langkah-langkah berikut:

1. Di laman _Pengaturan Surat_, temukan surat yang akan diubah.
1. Unduh template surat itu dengan menekan tombol _Unudh_. Template akan diunduh dalam format .rtf.
1. Ubah template yang sudah diunduh mempergunakan editor .rtf, seperti _Microsoft Word_. Untuk petunjuk menyunting template, harap lihat di bawah.
1. Setelah diubah, unggah template tersebut melalui laman _Pengaturan Surat_ dengan menekan tombol _unggah_ untuk surat yang bersangkutan. Setelah diunggah, template baru itu akan menggantikan template sebelumnya. Pencetakan selanjutnya untuk surat itu akan mempergunakan template baru itu.

Semua file template surat export yang telah diubah disimpan di server di folder _desa/surat/export_. Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa).

## Menyunting template surat export

Di template surat, data OpenSID bisa dimasukkan melalui kode khusus, seperti '_[nomor_surat]_'. Pada waktu mencetak surat, kode isian yang ada di template akan digantikan dengan data sesuai dengan kodenya. Misalnya '_[nomor_surat]_' akan diganti dengan nomor surat yang diisi pada form input surat.

<img src="https://cloud.githubusercontent.com/assets/249563/17357500/7762f19a-598f-11e6-8193-9a44c6459f32.jpg" width="80%">

Daftar kode isian yang dapat dipergunakan di template surat manapun ada di [[Kode-Isian-Template-Surat]]. Kode isian khusus untuk suatu format surat tertentu dapat ditampilkan dengan menekan tombol seperti terlihat di gambar berikut.

<img width="80%" alt="kode-isian-surat" src="https://user-images.githubusercontent.com/33612251/58302223-9544aa00-7e1c-11e9-9368-5a3b46d8e1d5.png">

## Mengubah Logo Pada Template Surat
Di surat desa biasanya kita mencantumkan juga logo desa. Di template surat yang sudah biasanya sudah ada gambar rumah dan untuk mengganti gambar tersebut dengan logo desa masing-masing kita tinggal klik kanan di gambar > _Change Picture_ > Pilih Logo desa > _Insert_.

<img src="https://cloud.githubusercontent.com/assets/20512335/21547540/b4f141e0-ce21-11e6-8117-7eeb73f57ceb.jpg" width="80%">
Untuk Lebih jelasnya seperti di video dibawah ini:

[https://www.youtube.com/watch?v=Xy5DwlIeiLw&t=651s](https://www.youtube.com/watch?v=Xy5DwlIeiLw&t=651s)
