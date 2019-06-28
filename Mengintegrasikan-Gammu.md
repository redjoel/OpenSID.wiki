Petunjuk ini menjelaskan cara membuat SMS Gateway menggunakan Gammu untuk OpenSID.

## Apa itu Gammu?

Gammu adalah sebuah aplikasi yang dapat digunakan untuk mengelola berbagai fungsi pada handphone, modem dan perangkat sejenis lain nya. Fungsi-fungsi yang dapat dikelola oleh Gammu antara lain adalah fungsi nomor kontak (Phonebook) dan fungsi SMS.

Gammu merupakan salah satu pustaka atau library opensource yang dibuat sebagai gateway atau penghubung antara handphone dengan perangkat komputer. 

Pada OpenSID, Gammu digunakan sebagai SMS Gateway.

Untuk penjelasan lebih lanjut, lihat:
* https://www.istanakecilku.com/gammu-sms-gateway/
* https://wammu.eu/gammu/

## Langkah-langkah Instalasi Gammu

### Unduh Gammu

Unduh Gammu dari http://wammu.eu/gammu/. Pilih Gammu sesuai dengan operating system (O/S) yang digunakan. Karena proses instalasi berbeda untuk setiap O/S, sebagai contoh di sini dijelaskan khusus untuk Windows.

Unduh aplikasi Gammu yang berformat .zip dan ekstrak pada direktori yang diinginkan (katakan _gammu\Gammu-1.33.0-Windows_).

Masuk ke direktori C:\gammu\Gammu-1.33.0-Windows\share\doc\gammu\examples\config. 

Cari file _gammurc_ dan _smsdrc_. Copy kedua file tersebut dan masukkan ke dalam direktori C:\gammu\Gammu-1.33.0-Windows\bin.

### Setting port modem di Windows

Colokkan HP yang akan digunakan sebagai modem ke komputer. Gunakan HP yang kompatibel dengan Gammu (http://wammu.eu/phones/).

Lakukan instalasi modem/HP yang digunakan mengikuti langkah-langkah berikut ini. 

Langkah pertama adalah mencari port untuk modem. Lihat pada _Device Manager_ dengan cara berikut: 
* klik kanan pada _Computer_ atau mycomputer yang ada pada menu _Start_, 
* lalu pilih _Manage_, selanjutnya pilih _Device Manager_, 
* sesudah itu pilih node _Modems_, 
* di sana pilih modem yang digunakan.
 
![windows-modem-setting](https://user-images.githubusercontent.com/249563/37241937-410dbb5a-24b5-11e8-9c98-54ed90ad0d82.png)

Klik 2x pada modem yang digunakan. Misalnya, di gambar di atas pilih Nokia 2700 Classic sebagai media mengiriman SMS. Selanjutnya pilih tab Modem dan di situ temukan port yang akan dipergunakan.
 
![windows-port-setting](https://user-images.githubusercontent.com/249563/37241938-4144a516-24b5-11e8-8765-6b7351a70a92.png)

### Edit file _gammurc_

Edit file _gammurc_ bagian _device_ dan sesuaikan dengan port yang ditemukan sebelumnya untuk modem. Dalam contoh berikut port yang digunakan adalah port com11. Untuk setting _connection_, sesuaikan dengan modem/hp yang digunakan. Daftar tipe _connection_ dapat dilihat pada tautan http://wammu.eu/phones/. Misalnya pada contoh berikut modem yang dipergunakan memiliki tipe koneksi _at_. Contoh pengisian file _gammurc_ dapat dilihat berikut ini.

```
[gammu]
device = com11:
connection = at
```
### Cek modem sesuai setting

Selanjutnya masuk ke dalam _command prompt_. Masukkan _command_ berikut (sesuaikan dengan folder yang digunakan):
```
cd C:\gammu\Gammu-1.33.0-Windows\bin
gammu --identify
``` 
![gammu-identify](https://user-images.githubusercontent.com/249563/37241930-4025bda0-24b5-11e8-8105-f29a0a9b6697.png)

![gammu-identify-hasil](https://user-images.githubusercontent.com/249563/37242000-1a184398-24b6-11e8-94b4-233d6300c584.png)

_Command_ di atas akan memberitahukan jika settingan modem telah benar.
 
### Edit file _smsdrc_

Selanjutnya edit file _smsdrc_ pada bagian _device_ dan _port_. Sesuaikan dengan setingan pada file _gammurc_. Begitu juga pada bagian _connection_, sesuaikan dengan setingan yang terdapat pada _gammurc_. Contoh isi file _smsdrc_ dapat dilihat di bawah:

```
[gammu]
device = com11:
connection = at
[smsd]
port = com11:
connection = at
PIN = 1234
debuglevel = 0
commtimeout = 30
sendtimeout = 30
service = mysql
checksecurity = 0
user = root
password =
pc = localhost
database = sms
driver = native_mysql
```

### Buat database untuk Gammu

Siapkan database untuk Gammu dengan melakukan:
* Buat database dengan menggunakan nama "sms" pada Mysql,
* Import file `C:\gammu\Gammu-1.32.0-Windows\share\doc\gammu\examples\sql\mysql.sql`.
* Pastikan telah menjalankan service Mysql dengan mencentang pada bagian modul svc yang terdapat pada Control Panel XAMPP.

![service-mysql](https://user-images.githubusercontent.com/249563/37241935-40d59dba-24b5-11e8-9bb2-301a2be0bc9a.png)

### Buat service Gammu

Tahap selanjutnya masuk ke _command prompt_ sebagai administrator, dan masukkan perintah berikut.
```
cd C:\gammu\Gammu-1.33.0-Windows\bin
gammu-smsd -c smsdrc -i
```
Perintah di atas bertujuan untuk membuat service Gammu pada komputer yang kita pergunakan.
 
![service-gammu](https://user-images.githubusercontent.com/249563/37241932-409dd6f0-24b5-11e8-9221-0b7fff1b6250.png)
 
Untuk melihat service Gammu tersebut terlah terinstall dengan baik, kita dapat melakukan pengecekan pada "Control Panel > Administrative Tools > service" atau dengan mengetikkan "services" pada form yang ada pada _Start_ jika menggunakan Windows 7.

![cek-service-gammu](https://user-images.githubusercontent.com/249563/37241999-19de3338-24b6-11e8-8bac-fa2dd62f6e04.png)
 
### Tes pengiriman SMS

Coba mengirimkan SMS dengan mengikuti langkah-langkah berikut. 

* Masuk ke _command prompt_ dan jalankan _command_ berikut.
```
cd C:\gammu\Gammu-1.33.0-Windows\bin
gammu --sendsms text 089732xxxxxxxx
```
* Kemudian masukkan pesan. 
* Setelah pesan dimasukkan, tekan "enter". 
* Kemudian tekan "Ctrl+z" dan ketikkan simbol titik dua ":"  dan tekan "enter". 

Contoh pengiriman dapat dilihat berikut ini.

![kirim-sms](https://user-images.githubusercontent.com/249563/37241931-40647acc-24b5-11e8-89a5-268923244075.png)
 
### Integrasi dengan OpenSID

Database yang digunakan Gammu (database _sms_) perlu diintegrasikan dengan database OpenSID.

    Siapa yang dapat menjelaskan cara integrasi ini?

Setelah diintegrasikan, pengiriman dan penerimaan SMS dapat dilakukan menggunakan menu SMS di OpenSID.

Untuk mengirim SMS, aplikasi OpenSID akan memasukkan data ke tabel _outbox_. Misalnya, melalui command Mysql:
 
`insert into outbox (DestinationNumber, TextDecoded, CreatorID) values ‘0857696xxxxx’,’Coba sms pake Database’,’Gammu’);`

Dengan memasukkan data ke tabel tersebut, SMS akan otomatis terkirim ke nomor tujuan. Hasil pengiriman dapat dicek pada tabel _senditems_. 

## Cara Integrasi Gammu pada OpenSID

Unduh Gammu Versi 1.28.90 https://s.id/gammu (struktur database yang sudah di _customize_), kemudian ekstrak pada direktori desa yang ada di OpenSID.

![](https://user-images.githubusercontent.com/46939846/52827706-90bf7580-30f8-11e9-953d-60ea6b000950.png)

_Import_ database `mysql.sql` yang tersedia di _folder_ "gammu" kemudian timpa ke database OpenSID yang sudah dimiliki sebelumnya.

![](https://user-images.githubusercontent.com/46939846/52827710-91f0a280-30f8-11e9-8837-77592ff96c52.png)

Edit file `gammurc` dan file `smsdrc` yang ada di folder gammu, sesuaikan dengan _Port Modem_ yang telah terpasang. Tidak lupa sesuaikan juga koneksi database pada baris bagian bawah.

![](https://user-images.githubusercontent.com/46939846/52827709-91580c00-30f8-11e9-8136-8c19a6ee2fb0.png)

Setelah proses di atas dilakukan dengan benar, buka `Command Prompt` bisa dengan cara ketik "cmd" melalui _start menu_.

![](https://user-images.githubusercontent.com/46939846/52827711-91f0a280-30f8-11e9-8780-ca644f10292e.png)

Ketikkan perintah di bawah ini pada htdocs\opensid\desa\gammu>

* // untuk cek koneksi dengan modem/HP apakah bekerja dengan baik
`gammu –identify`
* // untuk install service gammu
`gammu-smsd -c smsdrc -i`
* // untuk menjalankan service gammu
`gammu-smsd -c smsdrc -s`
* // untuk stop service gammu
`gammu-smsd -c smsdrc -k`
* // untuk uninstall service gammu
`gammu-smsd -c smsdrc -u`

Pilih perintah di atas sesuai dengan kebutuhan, misal hanya cek koneksi, _install service_, dan menjalankan _service_.

![](https://user-images.githubusercontent.com/46939846/52827712-91f0a280-30f8-11e9-952a-2bdace09b8c9.png)

![](https://user-images.githubusercontent.com/46939846/52827715-92893900-30f8-11e9-93b0-0a1ff641271a.png)

Pastikan _service gammu_ sudah berjalan, bisa cek di `task manager`

![](https://user-images.githubusercontent.com/46939846/52827718-92893900-30f8-11e9-974d-68b2926b765f.png)

Selesai, SMS sudah bisa digunakan untuk kirim dan terima pesan melalui halaman Admin OpenSID.

### 1. Tulis Pesan Baru

![](https://user-images.githubusercontent.com/46939846/52827721-93ba6600-30f8-11e9-9551-d13ab2005bae.png)

### 2. Proses kirim pesan ke Menu `Pesan Tertunda` dan jika sukses akan pindah ke menu `Pesan Terkirim`

![](https://user-images.githubusercontent.com/46939846/52827723-9452fc80-30f8-11e9-8328-5198c95b5c68.png)

### 3. Pesan Masuk

![](https://user-images.githubusercontent.com/46939846/52827724-94eb9300-30f8-11e9-8abd-e1b0609bd19b.png)

### 4. Contoh Tampilan SMS diterima dan dikirim yang ada di Handphone.

![](https://user-images.githubusercontent.com/46939846/52827726-94eb9300-30f8-11e9-8214-4cf33fbe969e.png)


### Catatan:
Apabila gagal dalam menjalankan _service_ gammu, biasanya terjadi pada windows 10. Salah satu caranya adalah klik kanan program `gammu-smsd` yang ada di folder gammu pilih `properties`.

Cara tersebut dilakukan supaya _service_ gammu berjalan sebagai Administrator.

![](https://user-images.githubusercontent.com/46939846/52827719-9321cf80-30f8-11e9-8b5d-f5d7eb347c8d.png)

