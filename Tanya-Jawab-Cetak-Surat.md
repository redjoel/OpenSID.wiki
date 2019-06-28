## T: Setelah update ke v18.09, ada tampilan form surat terlihat tidak rapi, tidak seperti tampilan form surat lain

**J:** Error ini disebabkan di folder _desa/surat_ ada subfolder untuk surat bermasalah tersebut yang masih menggunakan format form lama (sebelum v18.09), seperti terlihat di gambar berikut. Untuk mengatasi masalah ini, perbaiki form surat di folder _desa/surat_ tersebut supaya mengikuti format yang digunakan di v18.09. Ikuti contoh form surat bawaan sistem di folder _surat_.

![surat-salah](https://user-images.githubusercontent.com/249563/46863878-58670c80-ce64-11e8-82dd-d6c0992efce0.jpg)


## T: Lampiran surat (F-1.01 atau lainnya) kosong

<img src="https://cloud.githubusercontent.com/assets/249563/25061510/7893d43c-21fb-11e7-8b14-3e6c26ce50de.jpg" title="lampiran-kosong" width="80%">


**J:** File lampiran (misalnya _f-1.01.php_) perlu tersimpan di folder yang sama dengan template _.rtf_ untuk surat yang bersangkutan. Jika template _.rtf_-nya telah diubah sesuai kebutuhan desa, maka template tersebut akan tersimpan di folder _desa/surat/export_. Dalam hal ini file lampirannya perlu ada di folder itu juga. 

Apabila file lampiran (misalnya _f-1.01.php_) untuk suatu surat dirilis sesudah suratnya diubah, maka file lampiran tersebut belum tersalin ke folder _desa/surat/export_.

Untuk memindahkan file lampiran suatu surat ke folder _desa/surat/export_, lakukan:

1. Di laman _Master Surat_, lakukan _Download_ untuk surat yang bersangkutan
1. Kemudian langsung _Upload_ file template yang telah di-download tersebut (tanpa diubah). Sistem akan menyalin file lampiran yang diperlukan secara otomatis.
 
## T: Data ayah/ibu/suami/istri salah pada surat

**J:** Periksa pengisian Nomor Induk Kependudukan (NIK) untuk penduduk yang bersangkutan. SID membolehkan pengisian NIK dengan angka 0 (nol) apabila NIK seseorang tidak diketahui. Namun perlu diperhatikan, NIK 0 (yang jelas tidak unik) bisa menghasilkan data yang salah pada surat yang menampilkan data ayah/ibu/suami/istri. Untuk mencegah masalah ini, bisa menggunakan NIK-sementara berisi 16 angka (harus unik).

## T: Pada waktu mencetak surat, ukuran kertas defaultnya A4. Bagaimana mengubahnya?

**J:** Surat yang dihasilkan oleh fitur Cetak Surat adalah HTML yang tidak mempunyai setting ukuran kertasnya. Yang memberi default A4 itu adalah fitur print pada sistem operasi (Windows, Linux, dsbnya) dan ukuran kertas yang tersedia pada printer anda. Untuk mengubahnya, ganti page size pada waktu print. 

Misalnya, ukuran kertas surat keterangan desa umumnya F4 (216mm x 330mm). Di Windows, ukuran kertas ini biasanya dikenal sebagai _Folio_. Pada _print dialog_, pilih Folio sebelum mencetak surat.

Untuk membuat ukuran Folio itu sebagai default, pada Windows 10 lakukan di Control Panel. Pilih _Devices and Printers_ dan klik printer yang akan dipakai. Pada klik-kanan, pilih _Printing preferences_ dan klik tombol _Advanced_. Di isian _Paper size_ ganti pilihan menjadi Folio dan klik OK. Sesudah itu, ukuran kertas default untuk printer itu akan tampil sebagai Folio.

[screen shot Windows 10 advanced printer settings]

## T: Pada waktu mencetak surat, bagaimana menghilangkan tulisan nama file di footer dan header?

**J:** Ini terjadi saat mencetak memakai fitur Cetak Surat. Tulisan di footer dan header itu adalah setting default pada print dialog untuk sistem operasi (Windows, Linux, dsbnya) dan printer yang anda pakai untuk mencetak halaman web. Untuk menghilangkan tulisan di footer dan header itu, di print dialog di bagian _Options_, pilihan _Headers and footers_ jangan dicentang. 

[screen shot Windows 10 print dialog]

## T: Di [[Master Surat]], ada surat yang tidak menampilkan tombol _Unduh_ 

**J:** Pada daftar surat di laman _Master Surat_, surat yang tidak menampilkan tombol _Unduh_ menandakan bahwa surat tersebut belum ada template untuk _Export Doc_. Template Export Doc untuk surat tersebut dapat dibuat dengan mengikuti langkah-langkah berikut:

1. Unduh contoh template _Export Doc_ (mana saja), mengikuti langkah yang dijelaskan di [[Master Surat]].
1. Ubah template yang sudah diunduh itu sesuai dengan kebutuhan surat baru yang belum memiliki template itu. Panduan menyunting template surat export bisa dilihat di atas.
1. Unggah template baru itu dengan menekan tombol _Unggah_ pada surat yang belum memiliki template itu. Setelah diunggah, pencetakan selanjutnya untuk surat itu akan mempergunakan template baru itu. Tombol _Unduh_ akan tampil sekarang untuk surat itu, dan dapat dipakai untuk mengunduh template itu lagi, apabila diperlukan.