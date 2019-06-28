Berikut ini terdaftar semua kode isian yang dapat dipergunakan di template surat _Export Doc_. Pada waktu mencetak surat, kode isian yang ada di template akan digantikan dengan data sesuai dengan kodenya. Misalnya '_[nomor_surat]_' akan diganti dengan nomor surat yang diisi pada form input surat.

### Data Surat

| Kode isian | Keterangan |
|------------|------------|
| [bulan_romawi] | Bulan dalam angka Romawi |
| [judul_surat] | Judul surat seperti tertulis di tabel _Master Surat_ |
| [kode_surat] | Kode surat seperti tertulis di tabel _Master Surat_ |
| [tahun] | Tahun surat di-download |
| [tgl_surat] | Tanggal surat, yaitu tanggal surat di-download |
| [tgl_surat_hijri] | Tanggal surat dalam penanggalan Hijri |

### Data Konfigurasi Aplikasi

Data untuk kode isian berikut diambil dari konfigurasi aplikasi di berkas _desa/config/config.php_ (lihat [Panduan Konfigurasi Aplikasi](Panduan-Konfigurasi-Aplikasi)). Penulisan huruf besar/kecil di kode_isian akan menentukan penulisan huruf besar/kecil penggantian sebutan desa: 

1. Kedua huruf pertama besar, yaitu [SEbutan_desa] akan diganti dengan sebutan desa huruf besar semua, misalnya _KAMPUNG_ 
2. Huruf pertama saja yang besar, yaitu [Sebutan_desa] akan diganti dengan sebutan desa yang hanya huruf pertama besar, misalnya _Kampung_ 
3. Huruf pertama kecil, yaitu [sebutan_desa] akan diganti dengan sebutan desa yang huruf kecil semua, misalnya _kampung_ 

| Kode isian | Keterangan |
|------------|------------|
| [sebutan_dusun] |Kode isian ini akan diganti dengan sebutan dusun yang dimasukkan di berkas _desa/config/config.php_.|
| [sebutan_desa] |Kode isian ini akan diganti dengan sebutan desa yang dimasukkan di berkas _desa/config/config.php_.|
| [sebutan_kecamatan] |Kode isian ini akan diganti dengan sebutan kecamatan yang dimasukkan di berkas _desa/config/config.php_.|
| [sebutan_camat] |Kode isian ini akan diganti dengan sebutan camat yang dimasukkan di berkas _desa/config/config.php_.|
| [sebutan_kabupaten] |Kode isian ini akan diganti dengan sebutan kabupaten yang dimasukkan di berkas _desa/config/config.php_.|

### Data Identitas Desa

Data untuk kode isian berikut diambil dari halaman _Identitas Desa_.

| Kode isian | Keterangan |
|------------|------------|
| [alamat_desa] | Alamat kantor desa beserta alamat email dan kode pos |
| [email_desa] | Alamat email desa |
| [kode_desa] | Kode desa |
| [kode_pos] | Kode pos desa |
| [nama_desa] | Nama desa |
| [nama_kabupaten] | Nama kabupaten |
| [nama_kecamatan] | Nama kecamatan |
| [nama_kepala_camat] | Nama Kepala Kecamatan |
| [nama_kepala_desa] | Nama Kepala Desa |
| [nama_provinsi] | Nama provinsi |
| [nip_kepala_camat] | NIP Kepala Kecamatan |
| [nip_kepala_desa] | NIP Kepala Desa |
| [telepon_desa] | Nomor telepon resmi kantor desa |
| [website_desa] | URL website resmi desa |

### Data Penduduk

Data untuk kode isian berikut diambil dari data penduduk yang meminta surat.

| Kode isian | Keterangan |
|------------|------------|
| [agama] | Agama penduduk |
| [akta lahir] | Nomor Akta Kelahiran penduduk |
| [akta_perceraian] | Nomor Akta Perceraian penduduk |
| [akta_perkawinan] | Nomor Akta Perkawinan/Buku Nikah penduduk |
| [alamat] | Alamat-wilayah penduduk termasuk jalan/perumahan, RW, RT dan dusunnya |
| [alamat_jalan] | Alamat jalan/perumahan penduduk |
| [alamat_sebelumnya] | Alamat penduduk sebelumnya |
| [ayah_nik] | NIK ayah penduduk |
| [cacat] | Kelainan fisik/mental penduduk |
| [dokumen_pasport] | Nomor Paspor penduduk |
| [dusun] | Nama dusun tempat tinggal penduduk |
| [gol_darah] | Golongan darah penduduk |
| [hubungan] | Status hubungan penduduk dalam keluarga |
| [ibu_nik] | NIK ibu penduduk |
| [kepala_kk] | Nama kepala keluarga penduduk |
| [nama] | Nama penduduk |
| [nama_ayah] | Nama ayah penduduk |
| [nama_ibu] | Nama ibu penduduk |
| [no_kk] | Nomor Kartu Keluarga penduduk |
| [no_ktp] | Nomor KTP penduduk |
| [pendidikan] | Pendidikan penduduk dalam KK |
| [pekerjaan] | Pekerjaan penduduk |
| [rt] | Nomor RT tempat tinggal penduduk |
| [rw] | Nomor RW tempat tinggal penduduk |
| [sex] | Jenis kelamin penduduk |
| [status] | Status kawin penduduk |
| [tanggallahir] | Tanggal lahir penduduk |
| [tanggalperceraian] | Tanggal pelaksanaan perceraian penduduk |
| [tanggalperkawinan] | Tanggal pelaksanaan perkawinan penduduk |
| [tanggal_akhir_paspor] | Tanggal berakhir paspor penduduk |
| [tempatlahir] | Tempat lahir penduduk |
| [tempat_tgl_lahir] | Tempat dan tanggal lahir penduduk |
| [usia] | Usia penduduk sekarang |
| [warga_negara] | Kewarganegaraan penduduk |

### Data Input Surat

Data untuk kode isian berikut diambil dari data yang diisi di form input surat. Kode isian ini berlaku untuk semua jenis surat.

| Kode isian | Keterangan |
|------------|------------|
| [jabatan] | Jabatan staf desa yang menandatangani surat |
| [keperluan] | Data isian Keperluan |
| [keterangan] | Data isian Keterangan |
| [mulai_berlaku] | Tanggal surat mulai berlaku |
| [nama_pamong] | Nama staf desa yang menandatangani surat |
| [nomor_surat] | Nomor Surat |
| [nomor_surat, 99] | Nomor Surat, dimana 99 merupakan angka (1-99) sebagai penentu jumlah digit nomor surat dimaksud |
|                   | Contoh : [nomor_surat, 3], maka akan tampil 009 (jika nomor suratnya 9)
| [pamong_nip] | NIP staf desa yang menandatangani surat |
| [penandatangan] | Blok penandatangan surat, termasuk a.n, u.b. dan pamong yang menandatangani surat. Untuk keterangan lebih lanjut, lihat [[Blok Penandatangan Surat]] |
| [tgl_akhir] | Tanggal keberlakuan surat berakhir |

Selain kode isian umum di atas, juga disediakan kode isian khusus untuk setiap jenis surat. Kode isian ini dijelaskan di [[Kode-Isian-Form-Surat]].

