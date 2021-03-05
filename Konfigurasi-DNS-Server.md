# DNS SERVER
Domain Name Server atau DNS adalah sebuah sistem yang menghubungkan Uniform Resource Locator (URL) dengan Internet Protocol Address (IP Address).

DNS adalah sistem yang meringkas pekerjaan ini untuk Anda. Kini, Anda tinggal mengingat nama domain dan memasukkannya dalam address bar. DNS kemudian akan menerjemahkan domain tersebut ke dalam IP Address yang komputer pahami.

## Langkah - langkah konfigurasi

1. Login sebagai super user / root. Siapkan repositori serta di update **apt-get update**.

2. Install paket bind9, **apt-get install bind9**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/install%20bind9.png)

3. Tambahkan IP untuk adapter internal network (enp0s8) dengan command **ifconfig enp0s8 IP address/24**. Cek menggunakan command **ifconfig -a**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/DNS%20BARU/IFCONFIG%20ENP0S8.png)

4. Buat domain name yang digunakan di file hostname dengan command **nano /etc/hostname**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/DNS%20BARU/GANTI%20HOSTNAME%20KE%20hezran.com.png)

5. Ketik perintah **nano /etc/hostname**. Masukkan IP dan domain name.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/DNS%20BARU/ETC%20HOSTNAME.png)

6. Ketik perintah **nano /etc/network/interfaces** untuk menambahakn IP enp0s8.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/DNS%20BARU/NETWORK%20INTERFACES.png)

7. Masuk ke direktori bind, **cd /etc/bind**. Cek isi direktori dengan comman **ls**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/DNS%20BARU/LS.png)

8. Ketik perintah **cp db.127 db.192 dan cp db.local db.domainname** untuk mengcopy file.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/DNS%20BARU/CP%20DB.127%20DAN%20CP%20DB.192.png)

9. Ketik perintah **nano named.conf.default-zones**. Edit IP dan Domain name seperti gambar dibawah.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/DNS%20BARU/NAMED.png)

10. Masuk ke file db.192, menggunakan perintah **nano db.192 / db.domainname**. Edit seperti gambar dibawah.

**db.192**

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/DNS%20BARU/DB.192.png)

**db.hezran.com**

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/DNS%20BARU/DB.HEZRAN.COM.png)

11. Ketik perintah **nano /etc/resolv.conf**. Tambahkan IP dan search domain name.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/DNS%20BARU/RESOLV.CONF.png)

12. Lakukan restart network menggunakan perintah **/etc/init.d/networking restart**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/DNS%20BARU/NETWORKING%20RESTARRT.png)

13. Lakukan pengecekan status, lihat apakah status "LISTEN"" dengan perintah **netstat -tulpen**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/DNS%20BARU/UDAH%20LISTEN%20NIH.png)

## Pengujian

14. Lakukan pengujian menggunakan perintah **nslookup domainname / IP address**

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/DNS%20BARU/udah%20kelar%20wkwk.png)

Jika hasil sudah sesuai dengan gambar diatas, maka konfigurasi telah berhasil.






