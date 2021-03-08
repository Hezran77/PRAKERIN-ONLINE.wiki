DHCP merupakan akronim dari Dynamic Host Configuration Protocol. Fungsi DHCP server adalah perangkat yang memudahkan penyebaran IP Address ke sebuah jaringan secara merata tanpa perlu dilakukan dengan manual atau menyebar IP Address satu persatu ke perangkat.

Dynamic Host Configuration Protocol atau yang akrab disebut dengan DHCP di kalangan teknisi komputer ini sangat bermanfaat bagi otomatisasi distribusi alamat IP kepada komputer atau jaringan. Client/perangkat tidak perlu mengonfigurasi satuan alamat IP komputer dengan memakan waktu secara manual.

itulah sedikit penjelasan mengenai DHCP Server. Sekarang kita mulai langkah - langkah konfigurasi nya. Saya memakai Sistem Operasi Linux Debian 9.5 .

## Langkah - langkah
1. Kita siapkan Paket Repositori nya terlebih dahulu dengan perintah **nano /etc/apt/sources.list**. Setelah itu save **CTRL + X**. 

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/nano%20apt%20sources.list.png)

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/isi%20repo%20nya.png)

2. Update repositori nya, **apt-get update**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/apt-get%20update.png)

3. Install paket untuk DHCP server dengan perintah, **apt-get install isc-dhcp-server**

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/install.png)

4. Buka file dhcp.conf dengan perintah **nano /etc/dhcp/dhcpd.conf**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/dhcpd.conf.png)

Edit pada bagian "Slightly" hapus tanda pagar "#" dari subnet hingga tanda }. Lalu edit konfigurasi IP dan domain yang sesuai untuk dhcp server. Setelah itu silahkan di save.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/ubah%20konfig%20dhcpd.conf.png)

5. Ketik perintah nano **/etc/default/isc-dhcp-server**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/etc%20defaut%20isc%20dhcp%20server.png)

6. Tambahkan **enp0s3** pada bagian Interfaces 4.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/tambahkan%20enp0s8%20pada%20ipv4.png)

7. Ketik **nano /etc/resolv.conf** . Edit nameserver sesuai ip address dhcp dan search hostname.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/resolv.conf.png)

8. Lakukan network restart dengan perintah **/etc/init.d/networking restart** hingga berstatus ok.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/init.d%20networking%20restart.png)

9. Reboot sistem dengan perintah **systemctl reboot**

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/systemctl%20reboot.png) 

10. Lalu restart dhcp server dengan perintah **systemctl restart isc-dhcp-server**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/systtemctl%20restart%20dhcp%20server.png)

11. Cek status dhcp server, apakah sudah aktif atau belum. **systemctl status isc-dhcp-server**. 

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20DHCP/hehe.png)







 




