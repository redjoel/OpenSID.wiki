Instalasi OpenSID dapat dipindahkan dari satu hosting ke hosting yang lain, tanpa kehilangan data, dengan mengikuti langkah2 berikut:

1. Backup database di hosting lama
2. Backup folder _desa_ di hosting lama dalam format .zip. Folder ini berisi semua file ubahan desa, termasuk semua gambar dan dokumen yang telah diunggah
3. Install OpenSID versi terkini di hosting baru
4. Unggah folder _desa_ yang telah dibackup dalam format .zip ke hosting baru, dan ekstrak 
5. Restore database yang telah dibackup ke hosting baru
6. Jalankan Database > Migrasi DB

