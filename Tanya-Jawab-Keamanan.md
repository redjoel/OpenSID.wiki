## T: Bagaimana kalau situs kami kena hack, di mana waktu dibuka yang tampil gambar seperti berikut:
![kena-hack](https://user-images.githubusercontent.com/249563/38660854-1fe2f266-3e72-11e8-90a7-a768284a7c47.jpg)

**J:** Peretasan situs seperti ini umumnya disebabkan adanya _hacker_ (peretas) yang berhasil mengunggah script _backdoor_ ke situs anda dan kemudian menggunakan script _backdoor_ itu untuk melakukan perusakan, misalnya untuk mengubah berkas _index.php_ supaya menampilkan gambar seperti di atas.

Kalau sekadar perusakan tampilan situs seperti ini, anda beruntung, karena database tidak diserang. Dan memang, serangan seperti ini sering dimaksudkan untuk mengagetkan pemilik situs dan mengingatkan mereka situs mereka tidak aman.

Cara mengatasi perusakan seperti ini, lakukan langkah berikut di cPanel hosting:

1. Amankan folder _desa_, dengan cara _compress_ folder _desa_ (buatkan file .zip) dan unduh ke komputer lokal (offline). Folder _desa_ berisi arsip surat, dokumen dan berkas lainnya yang telah diunggah, dan semua berkas ubahan desa. Walaupun script _backdoor_ banyak ditemukan di folder _desa_, folder itu tetap perlu diamankan, karena berisi data desa. Di langkah (4) di bawah, dijelaskan bahwa folder _desa_ tersebut perlu dibersihkan. Seperti database OpenSID, folder _desa_ perlu dibackup secara rutin.
2. Hapus semua berkas di folder <em>public_html</em>. Ini dilakukan untuk menjamin script _backdoor_ yang mungkin ada telah terhapus.
3. Install ulang rilis OpenSID terkini. Selalu update ke versi terkini, yang umumnya lebih aman, karena celah keamanan yang diketahui biasanya telah ditutup.
4. Di komputer lokal, _ekstrak_ folder _desa_. Teliti setiap berkas di setiap subfolder. Periksa setiap berkas yang seharusnya tidak ada di folder yang bersangkutan, karena berkas tersebut mungkin berisi script _backdoor_. Fungsi setiap folder dijelaskan di berkas <em>baca-ini.txt</em>. Kalau ditemukan berkas yang mungkin berisi script _backdoor_:
    1. laporkan ke forum OpenSID, termasuk nama subfolder di mana ditemukan. Informasi ini digunakan untuk mencari celah yang mungkin ada, dan menentukan apa yang perlu dilakukan untuk menutup celah tersebut
    2. hapus berkas tersebut
5. Unggah folder _desa_ kembali ke folder <em>public_html</em> di cPanel.
6. Jalankan menu Database > Migrasi DB. Fungsi ini akan memeriksa setiap subfolder di folder _desa_ dan meyakinkan ada berkas _index.html_ untuk menutup pengunjung situs langsung melihat isi subfolder tersebut.
7. Ganti SEMUA password pengguna menggunakan kata sandi yang sukar ditebak. Jangan lupa melakukan ini secara rutin.
8. Pelajari lagi petunjuk2 menjaga keamanan di pedoman [[Panduan Menginstall SID di Hosting Web]].

> **Perhatian**. Kalau script _backdoor_ tidak terhapus, penyerang akan bisa menggunakan lagi untuk mengulang serangan. 

> **Perhatian**. Apabila anda merasa ragu2 atau tidak percaya diri melakukan langkah (4) di atas, anda dapat meminta bantuan pegiat OpenSID yang mengerti. Coba tanyakan di forum https://www.facebook.com/groups/OpenSID/.

> **Perhatian**. Cara di atas berasumsi aplikasi OpenSID diinstall menggunakan cPanel tersendiri (langsung di folder <em>public_html</em>. Jika aplikasi OpenSID dipasang di subfolder di dalam folder <em>public_html</em>, penanganan akan berbeda, karena celah keamanan bisa ada di aplikasi lain yang juga ada di <em>public_html</em>.

> **Perhatian**. Cara di atas tidak menggunakan _scanner backdoor_ seperti yang bisa diunduh dari http://www.nubihaxor.com/2017/11/download-shell-backdoor-scanner-terbaru.html. Alat bantu seperti itu memang bermanfaat untuk mencari script _backdoor_. Tapi untuk menggunakan alat bantu seperti ini, anda sebaiknya meminta bantuan dari pegiat yang mengerti.