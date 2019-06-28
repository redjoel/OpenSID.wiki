## Modul Cetak Surat

Untuk mencetak surat, pergi ke halaman _Cetak Surat_. Di modul Administrasi, klik _Layanan Surat > Cetak Surat_. Akan tampak halaman seperti gambar berikut. Halaman ini menunjukkan semua jenis surat yang disediakan oleh OpenSID. Surat yang ditandai sebagai favorit di [[Pengaturan Surat]] tampil di bagian atas, supaya lebih mudah ditemukan. 

<img width="80%" alt="halaman-cetak-surat" src="https://user-images.githubusercontent.com/33612251/58370109-3de62d00-7f35-11e9-8ebe-fa4ee840340e.png">

## Pencarian Surat

Untuk mencari surat, ketikkan judul surat di kotak pencarian seperti terlihat di gambar berikut. Dari daftar surat yang ditampilkan, klik surat yang diinginkan.

<img width="80%" alt="cari-surat" src="https://user-images.githubusercontent.com/33612251/58370129-8aca0380-7f35-11e9-9727-fc537958dd20.png">

## Mencetak Surat

Klik surat yang akan dicetak, misalnya _Surat Keterangan Pengantar_. Setelah diklik, akan ditampilkan form isian untuk _Surat Keterangan Pengantar_, seperti gambar berikut.

<img src="https://user-images.githubusercontent.com/33612251/58370195-36735380-7f36-11e9-842e-262562f0676b.png" width="80%">

Isi semua kotak isian di form isian itu. Setelah selesai diisi, suratnya dapat dicetak.

Seperti terlihat di gambar di atas, ada dua cara mencetak surat:

* melalui tombol _Cetak_
* melalui tombol _Ekspor Dok_

Karena isi dan penampilan surat mungkin berbeda antara yang dihasilkan tombol _Cetak_ dengan yang dihasilkan _Ekspor Dok_, desa perlu menentukan versi mana yang akan dipakai oleh desa secara konsisten.

OpenSID menganjurkan desa untuk menggunakan surat _Ekspor Dok_, karena formatnya lebih mudah disesuaikan oleh pengguna . Bagi surat _Ekspor Doc_ yang memiliki lampiran (seperti _F-2.01_), lampiran yang dihasilkan dapat diunduh dari [[Arsip Layanan]].

### Manajemen Dokumen Kelengkapan Penduduk

Setelah penduduk pemohon surat telah dipilih di form surat, keterangan singkat penduduk tersebut ditampilkan, seperti terlihat di gambar di bawah. Di tampilan itu terlihat ada tombol untuk:

* _Daftar Dokumen_, untuk menampilkan daftar dokumen kependudukan (seperti hasil scan Kartu Keluarga, Akta Kelahiran, dsbnya) untuk warga yang bersangkutan
* _Manajemen Dokumen_, untuk navigasi ke halaman pengelolaan dokumen kependudukan untuk warga yang bersangkutan ([[Pengelolaan-Dokumen]])

Gunakan fitur ini kalau ada informasi kependudukan warga yang perlu diperiksa dulu sebelum membuat surat yang dimohon.

<img width="80%" alt="surat-dokumen-kependudukan" src="https://user-images.githubusercontent.com/33612251/58370245-dd57ef80-7f36-11e9-9927-1da17ac09087.png">

### Tombol: Cetak

Tombol _Cetak_ akan menampilkan surat mempergunakan template PHP yang disediakan oleh OpenSID di folder _donjo-app/views/surat/print_. Misalnya, _Surat Keterangan Pengantar_ akan ditampilkan mempergunakan template <em>donjo-app/views/surat/print_surat_ket_pengantar.php</em>.

> **Perhatian**: Surat yang dihasilkan oleh _Cetak_ hanya akan direkam di [[Arsip Layanan]] namun tidak bisa untuk dicetak ulang.

> **Perhatian**: Rilis resmi OpenSID tidak akan memperbaiki atau membuat template baru untuk surat _Cetak_. OpenSID akan fokus pada surat _Ekspor Dok_. Ini untuk menghindari ada dua versi surat yang mungkin berbeda, dan juga karena surat _Cetak_ lebih sulit disesuaikan oleh pengguna, dan surat _Cetak_ tidak disimpan di Arsip Layanan sehingga tidak bisa di cetak ulang. Fitur _Cetak_ langsung akan dihapus dari rilis resmi mulai versi v20.01, yaitu pada rilis tgl 1 Januari 2020. Dengan demikian, apabila anda masih menggunakan fitur _Cetak_ langsung, anda perlu segera memindahkan surat anda ke _Ekspor Dok_.

### Tombol: Ekspor Dok

Tombol _Ekspor Doc_ akan mengunduh surat mempergunakan template RTF yang disediakan oleh OpenSID di folder _surat_. Misalnya, _Surat Keterangan Pengantar_ akan diunduh mempergunakan template <em>surat/surat_ket_pengantar/surat_ket_pengantar.rtf</em>.

Suratnya diunduh dalam format RTF, atau dalam format PDF apabila fitur _Cetak ke PDF_ diaktifkan sebagai dijelaskan berikut.

Surat yang dihasilkan oleh _Ekspor Dok_ akan direkam dalam arsip surat OpenSID, yang dapat dilihat di laman [[Arsip Layanan]].

## Lampiran PDF

Pada tabel [[Pengaturan Surat]], terlihat ada surat yang mempunyai lampiran. Sebagai contoh, Surat Keterangan Pindah Penduduk mempunyai lampiran formulir F-1.08 (format dari Disdukcapil). Lampiran tersebut dihasilkan dalam bentuk PDF pada saat mencetak surat menggunakan tombol _Ekspor Dok_.

<img src="https://user-images.githubusercontent.com/33612251/58370342-e5645f00-7f37-11e9-94a6-12359ab4a715.png" width="80%">

Setelah mencetak surat yang bersangkutan menggunakan _Ekspor Doc_, lampiran yang dihasilkan dapat diunduh pada tabel _Surat Keluar_ dengan menekan tombol _Lampiran_ seperti terlihat pada gambar berikut.

<img src="https://user-images.githubusercontent.com/33612251/58370308-7c7ce700-7f37-11e9-9519-2b7a24ee484c.png" width="80%">

Berikut ini adalah contoh formulir lampiran PDF yang dihasilkan.

<img src="https://user-images.githubusercontent.com/33612251/58370349-0c229580-7f38-11e9-9f2f-22f8521883a7.png" width="80%">

## Mengaktifkan Fitur Cetak ke PDF

Cetak surat memakai fitur _Ekspor Dok_ dapat menghasilkan surat dalam format PDF. Format PDF memberi kelebihan tidak bisa diubah, sehingga surat yang tersimpan di arsip surat SID bisa diyakini sama dengan surat yang diberikan kepada warga.

Sesudah fitur cetak PDF ini diaktifkan, apabila memakai browser Firefox, suratnya akan langsung tampil di browser, seperti tampak di gambar berikut. Kalau pakai Chrome, suratnya akan terunduh dan akan dibuka secara otomatis sesuai dengan setting di Chrome.

<img src="https://cloud.githubusercontent.com/assets/249563/21223265/ed617132-c2f8-11e6-99d1-1c5b8ee9f041.jpg" width="80%">

Untuk mengaktifkan fitur cetak PDF ini, ikuti langkah berikut:

### Untuk Windows

* Install Libreoffice v4.2.8.2, dengan mengunduh https://downloadarchive.documentfoundation.org/libreoffice/old/4.2.8.2/win/x86/LibreOffice_4.2.8.2_Win_x86.msi
* Setelah di-install, tambahkan baris di file desa/config/config.php yang berisi lokasi tempat program Libreoffice di-install, seperti contoh berikut:

    `$config['libreoffice_path'] = "C:/Program Files (x86)\LibreOffice 4\program";`

* Lihat contoh configurasi di _desa-contoh/config/config.php_.

### Untuk Ubuntu

* Install Libreoffice mempergunakan command terminal berikut:

    `$ sudo apt-get install libreoffice`
    `$ sudo apt-get upgrade`

* Install Microsoft true font mempergunakan command terminal berikut:

    `$ sudo apt-get install ttf-mscorefonts-installer`

* Unduh font 'bookman old style' (dipakai di template RTF) dan install mengikuti langkah berikut:
    * Unduh font bookman-old-style, misalnya dari http://ufonts.com/fonts/bookman-old-style.html
    * Copy font yang telah diunduh ke /usr/share/fonts or a subfolder
    * Di terminal jalankan
      `$ sudo fc-cache -fv`
