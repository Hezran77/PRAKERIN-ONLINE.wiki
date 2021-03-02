#  Web Server Apache2
Terdapat beberapa bahan yang diperlukan untuk memulai Instalai Web Server Apache2 ini, yaitu :
1. Aplikasi VM Virtual Box
2. File ISO Debian 9.5 
3. Sistem Operasi Linux yang sudah ter-Install. Saya memakai versi 9.5
4. Aplikasi Browser (Chrome / Firefox) 

## Proses Penginstalan
1. Jalankan Sistem Operasi Debian 9.5 yang sudah terinstall di Virtual Box. Kemudian kita Login dengan Username dan Password kalian, lalu masuk ke root dengan perintah _**su**_ dan masukkan Password kalian lagi

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/su.png)

2. Selanjutnya, ketik perintah **_apt-get install apache2_** untuk memulai instalasi apache nya lalu kita konfirmasi dengan memilih y.
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/get%20install.png)

3. Muncul perintah untuk memasukkan ISO Debian binary-1.
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/perintah%20masukkan%20iso%20debian.png)

4. Klik menu **Devices** pada bagian atas, kemudian pilih **Optical Drives** pilih **DVD-1.iso**. Setelah itu tekan **_Enter_** untuk melanjutkan proses instalasi dan tunggu hingga selesai.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/masukkin%20iso%20debian%209.5.png)

5. Setelah selesai, masukkan perintah **_apt-get install net-tools_**.
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/install%20net-tools.png)

6. Ketik perintah **_Ifconfig_** untuk melihat **Ip Address pada Debian kita**.
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/melihat%20ip%20address.png)

7. Masukkan perintah **_cd /var/www/_** untuk masuk ke direktori tersebut, kemudian ketik **_ls -lah_** untuk menampilkan isi direktori-nya.
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/perinah%20cd%20var%20ww%20dan%20ls%20lah.png)

8. Kita buat Direktori baru, saya akan membuatnya dengan nama **PRAKERIN**. Masukkan perintah **_mkdir -p PRAKERIN_** untuk membuat direktori PRAKERIN.
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/buat%20folder%20dengan%20mkdir.png)

9. Masukkan perintah _chmod -R 755(namafile)_, karena nama Direktori saya PRAKERIN, maka perintah-nya **_chmod -R 755 PRAKERIN_**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/chmod%20-755.png)

10. Pindah ke Direktori yang kita buat tadi dengan perintah **_cd PRAKERIN__** dan buatlah file teks baru. Saya akan membuat fie teks-nya dengan nama 
LAMPIRAN dengan perintah **_LAMPIRAN.txt_**. 

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/cd%20PRAKERIN.png)

11. Selanjutnya masuk ke file yang telah dibuat tadi dengan perintah **_nano LAMPIRAN.txt_**.
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/masuk%20ke%20folder%20teks%20nya%2C%20nano%20lampiran.png)

12. Kemudian tulislah suatu kalimat dalam file tersebut, contoh disini saya mengetik **"SELAMAT DATANG !"**. Setelah itu kita save.
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/isi%20teks%20dalam%20LAMPIRAN.txt.png)

13. Selanjutnya pindah direktori dengan perintah cd /etc/apache2, kemudian cd sites-available. Jika sudah ketik perintah ls -lah untuk menampilkan file yang terdapat di direktori tersebut.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/masuk%20ke%20ditektori%20apache%202%2C%20kkkk.png)

14. Kemudian copy file _**000-default.conf**_ dengan nama yang berbeda, disini saya akan meng-copy nya dengan nama **PRAKERIN.conf**. Ketikkan perintah _**cp 000-default.conf**_ _**PRAKERIN.conf**_ untuk meng-copy nya. Jika sudah buka file yang telah dicopy dengan perintah _**nano PRAKERIN.conf.**_
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/copy%20000%20default.png)

15. Pada bagian document root tambahkan nama direktori yang telah dibuat tadi. Karena tadi saya membuat dengan nama PRAKERIN, jadi tambahkan saja **/PRAKERIN** setelah **/html** contohnya seperti gambar. Jika sudah silahkan di save.
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/tambahkan%20prakerin%20setelah%20html.png)

16. Selanjutnya masukkan perintah _**a2ensite prakerin.conf**_ untuk mengaktifkan vhost yang telah dibuat pada apache.
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/a2ensite%20PRAKERIN.conf.png)

17. Kemudian masukkan perintah _**cd /var/www**_ untuk berpindah kedirektori _**/var/www.**_ Selanjutnya pindahkan direktori prakerin ke dalam folder html dengan perintah_** mv PRAKERIN -t html**_ dan ketikkan _**ls -lah**_ untuk melihat isi direktori _**/var/www.**_
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/mv%20PRAKERIN.png)

18. Selanjutnya masuk ke direktori html dengan perintah _**cd html**_ dan ketikkan perintah _**ls -lah**_ untuk melihat direktori prakerin yang telah dipindahkan tadi telah ada atau tidak.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/nge%20cek%20di%20direktori%20html.png)

19. Kemudian masukkan perintah _**systemctl restart apache2**_ untuk merestart apache nya.
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/systemctl%20reload.png)

20. Salanjutnya akses webserver apache pada browser (Saya menggunakan Chrome) dengan menuliskan **ip address/namafolder**, jadi nya seperti ini **192.168.43.43/PRAKERIN** pada kolom pencarian Browser. Lalu klik file LAMPIRAN.txt untuk melihat-nya.
![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/buka%20di%20browser.png)

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/kelar%20anjeng.png)


