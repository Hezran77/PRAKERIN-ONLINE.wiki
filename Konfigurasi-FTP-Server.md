## FTP Server
FTP (File Transfer Protocol) adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengirimkan file ke komputer (download) atau mengirimkan file ke server (upload). FTP saat ini banyak digunakan untuk melakukan pertukaran data, karena lebih mudah daripada menggunakan perangkat kabel atau fisik.

## Konfigurasi FTP Server
Sebelum memulai langkah - langkah, install terlebih dahulu WinSCP untuk melakukan pengujian konfigurasi. Download pada situs resmi nya https://winscp.net/eng/download.php

### Langkah - langkah
1. Login sebagai super user / root pada debian.
2. Update repositori, **apt-get update**
3. Install paket proFTPD dengan command, **apt-get install proftpd*** ketik y dan enter.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/apt%20install%20proftpd%2C%20pilih%20y.png)

4. Buat user baru untuk mengakses FTP dengan command, **/usr/sbin/adduser (namauser)**. Buat password, sisa nya kosongkan saja. Sesuai dengan gambar dibawah.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/adduser%20abuganjen.png)

5. Pindah ke direktori proFTPD, **cd /etc/proftpd**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/cd%20etc%20proftpd%20pindah%20direktori.png)

6. Buat direktori baru, **mkdir ftpserver(nama/bebas)**

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/abuganjen.png)

7. Ubah permission direktori yang telah dibuat menggunakan chmod, **chmod 655 ftpserver(nama)**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/chmod%20abuganjen.png)

8. Buat group dengan command, **/usr/sbin/addgroup (nama/bebas)**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/addgroup%20praktek%20abuganjen.png)

9. Lakukan restart server FTP menggunakan command, **systemctl restart profptd**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/systemctl%20restart%20proftpd.png)

10. Cek status FTP dengan command **systecmtl status proftpd**. Jika status active(running), berarti FTP sudah berjalan/aktif.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/systemctl%20status%20proftpd%20active%20bro.png)

## Pengujian
1. Lakukan pengujian dengan membuka aplikasi WinSCP. Login dengan memasukkan hostname (ip address), username, dan password yang telah dibuat.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/login%20winscp%20ganjen.png)

2. Coba transfer file apa saja dari file explorer, ke FTP server dengan cara klik pada file lalu di drag.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/pilih%20file%20lalu%20di%20drag.png)

Klik Ok.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/ok.png)

File sudah berhasil di transfer.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/anjay.png)

3. Coba cek FTP dengan mengetik **ftp://(ip address) pada kolom pencarian browser. Saya memakai Firefox. Login dengan username dan password.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/login%20di%20browser.png)

4. Tampilan menjadi seperti ini. FIle yang tadi di transfer ke WinSCP akan muncul, kita coba download. 

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/donllod.png)

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20FTP%20Server/kelar%20bosgenk.png)
