SID menyediakan berbagai fitur yang memakai fasilitas peta dari Google Maps. Untuk mempergunakan fasilitas Google tersebut, Google mengharuskan pemakai memiliki Google API Key.

Sebagai contoh, widget Lokasi Kantor Desa di sidebar modul web tidak akan menampilkan peta apabila Google API Key belum terpasang.

## Mendapatkan Google API Key

Untuk mendapatkan Google API Key, pergilah ke laman https://developers.google.com/maps/web/?hl=id. Di laman itu, klik tombol _Dapatkan Kunci_ (lihat gambar di bawah) dan ikuti panduan dari Google.

<img src="https://cloud.githubusercontent.com/assets/249563/17460963/11b41cbc-5cae-11e6-8b52-c57c64a7e7f5.jpg" width="80%">

## Memasang Google API Key

Setelah memperoleh Google API Key, key tersebut perlu dipasang di OpenSID supaya peta dapat ditampilkan.

Pemasangan Google API Key dilakukan dengan mengisi setting aplikasi <em>google_key</em> di halaman _Setting Aplikasi_. Petunjuk lebih lanjut ada di [[Panduan-Konfigurasi-Aplikasi]].
