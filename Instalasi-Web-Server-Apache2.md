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



