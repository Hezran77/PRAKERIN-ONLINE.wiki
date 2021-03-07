# Hak Akses & Kepemilikan

CHMOD adalah kependekan dari CHange MODe, atau terjemahan bebasnya adalah merubah mode. Mode disini adalah mode akses dari suatu file / direktori di sistem operasi Linux. Chmod berfungsi untuk mengatur hak akses atau permission terhadap suatu file/direktori kepada user, group dan other. Ada tiga jenis hak akses yang biasanya dipakai chmod beserta simbolnya, yaitu:
* r = read
* w = write
* x = execute

Setiap file dan folder mempunyai kepemilikan yaitu owner dan group. Sedangkan others digunakan untuk user yang tidak menjadi pemilik serta tidak di dalam group yang sama. Semua file yang ada di dalam Linux mempunyai tiga tipe user :

1. user = Semua user yang membuat dan memiliki file/direktori.
2. group = Semua user merupakan anggota dari group yang sama. 
3. others = Semua user lain di dalam sistem yang bukan owner atau member dari sebuah group.

Maka kepemilikan Linux menjadi  : 
**Ugo**

* u = user  
* g = group  
* o = other

Permission File Linux Seperti ini : 
**d rwx rwx rwx**

* d           = Direktori
* rwx pertama = Permission User
* rwx kedua   = Permission Group
* rwx ketiga  = Permission Other

Perintah chmod juga dapat menggunakan angka/numerik untuk mendeklarasikan tipe hak akses yang diinginkan :

* 0 = --  = No Permission
* 1 = -x  = Execute
* 2 = -w  = Write
* 3 = -wx = Write and Execute
* 4 = r-  = Read
* 5 = r-x = Read and Execute
* 6 = rw  = Read and Write
* 7 = rwx = Read, Write, and Execute

Angka 7 berasal dari hasil 1 + 2 + 4 = 1(Execute), 2(Write), 4(Read). Jadi 7 menjadi (execute, write and read).

# Tugas
1. Login sebagai super user / root

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/masuk%20ke%20super%20user%20dulu.png)

2. Buat User baru dengan perintah **useradd [namauser]**. Sebagai contoh, Saya memakai nama teman - teman Sekolah Saya.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/buat%20user%20add.png)

3. Selanjutnya buat grup dengan perintah **groupadd [namagrup]** sekaligus buat folder di dalamnya dengan perintah **mkdir -p [namafolder]**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/mkdir%20prakerin%20dan%20groupadd%20.png)

4. Atur pembagian user ke dalam grup yang berbeda - beda. Ketik perintah **usermod -a [namauser] -d [nama grup] -G [namagrup]**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/useermod%20-a%20.png)

5. Lakukan pengecekan apabila user sudah masuk kedalam grup-nya. Cek menggunakan perintah **cat /etc/group**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/masuk%20ke%20direktori%20cat%20etc%20group.png)

User sudah masuk ke dalam grup semua 

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/user%20sudah%20masuk%20dalam%20group.png)

6. Masuk ke grup yang dibuat tadi, lalu buatlah file teks dengan perintah **touch [namafile].txt**. Lakukan pada setiap grup.

**PRAKERIN_1**

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G%2BW)%20PRAKERIN_1/PRAKERIN_1.png)

**PRAKERIN_2**

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G-WX)%20PRAKERIN_2/PRAKERIN_2.png)

**PRAKERIN_3**

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(O%20%2B%20W)%20PRAKERIN_3/PRAKERIN_3.png)

**PRAKERIN_4**

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/PRAKERIN_4/PRAKERIN_4.png)

## g+w filename
1. Masuk ke grup / direktori PRAKERIN dengan perintah **cd PRAKERIN_1** lalu ketik **ls -lah** untuk menampilkan permission dan kepemilikan file nya.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G%2BW)%20PRAKERIN_1/MENAMPILKAN%20PERMISSON%20PADA%20KEPEMILIKAN%20USER.png)

2. Ubah permission file teks nya dengan perintah **chmod -R [namafile]**. Lalu cek lagi dengan **ls -lah**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G%2BW)%20PRAKERIN_1/UBAH%20PERMISSION%20FILE%20CHMOD%20G%2BW.png) 

3. Setelah itu ubah kepemilikan file dengan perintah **chown -R [namauser]:[namagrup] [namafile]**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G%2BW)%20PRAKERIN_1/UBAH%20KEPEMILIKAN%20FILE%20CHOWN%20-R.png)

4. Karena tadi Saya coba menggunakan nama anggifha, masuk sebagai user anggifha untuk mengetes permission dan kepemilikan. Dengan perintah **su anggifha** lalu **nano anggifha.txt**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G%2BW)%20PRAKERIN_1/MASUK%20SEBAGAI%20USER%20ANGGIFHA.png)

5. Ketik sesuatu dalam file nya, kemudian save **[CTRL + X]**. File dapat di save karena dapat hak akses dan di edit oleh pemiilik folder.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G%2BW)%20PRAKERIN_1/TES%20ANGGIFHA.png)

6. Coba untuk mengedit file nya dengan user lain yang berbeda grup.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G%2BW)%20PRAKERIN_1/COBA%20EDIT%20FILE%20DGN%20USER%20BEDA%20GROUP.png)

7. Ketika di save, akses ditolak karena berbeda user dan grup.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G%2BW)%20PRAKERIN_1/KETIKA%20DI%20SAVE%20PERMIISSION%20ERROR%20DENIED.png)

## g-wx filename
1. Masuk ke grup / direktori PRAKERIN_2 **cd PRAKERIN_2** lalu **ls -lah** untuk melihat hak akses serta kepemilikan file.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G-WX)%20PRAKERIN_2/MASUK%20KE%20GRUP%20PRAKERIN_2%20LALU%20LS%20-LAH%20TUK%20LIHAT%20HAK%20AKSES.png)

2. Ubah hak akses dengan perintah **chmod g+wx [namafile]**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G-WX)%20PRAKERIN_2/UBAH%20HAK%20AKSES%20CHMOD%20G%2BWX.png)

3. Setelah itu ubah kepemilikan dengan perintah **chown**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G-WX)%20PRAKERIN_2/UBAH%20KEPEMILIKAN%20DGN%20CHOWN.png)

4. Coba edit file menggunakan user yang memegang kepemilikan file.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G-WX)%20PRAKERIN_2/TES%20EDIT%20FILE%20DGN%20MASUK%20SEBAGAI%20USER%20DAFFA.png)

5. Muncul tulisan File is not __unwritable__ yang berarti file tersebut dapat di edit.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G-WX)%20PRAKERIN_2/TERDAPAT%20TULISAN%20NOT%20WRITABLE.png)

6. Coba edit menggunakan user yang beda grup.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G-WX)%20PRAKERIN_2/CLBA%20USER%20YANG%20BEDA.png)

7. Maka tertulis File is __unwritable__ yang berarti file tidak dapat di edit karena tidak mendapatkan hak akses.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(G-WX)%20PRAKERIN_2/UNWRITABLE.png)

## o+w 
1. Masuk ke grup PRAKERIN_3, **cd PRAKERIN_3** dan **ls -lah**

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(O%20%2B%20W)%20PRAKERIN_3/MASUK%20KE%20GRUP%2C%20LALU%20LS%20-LAH.png)

2. Ubah hak kepemilikan dengan perintah **chown**.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(O%20%2B%20W)%20PRAKERIN_3/UBAH%20KEPEMILIKAN%20FILE%20CHOWN.png)

3. Ubah hak akses file dengan perintah **chmod**

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(O%20%2B%20W)%20PRAKERIN_3/UBAH%20FILE%20PERMISSION%20CHMOD.png)

4. Masuk menggunakan user yang berbeda grup atau sebagai __other__

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(O%20%2B%20W)%20PRAKERIN_3/MASUK%20PAKE%20USER%20BEDA%20GROUP.png)

5. File tersebut dapat di edit dikarenakan ada akses permission untuk other atau user yang berbeda grup.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(O%20%2B%20W)%20PRAKERIN_3/IS%20NOT%20WRITABLE%20(DAPAT%20DIEDIT)%20OLEH%20USER%20GROUP%20LAIN.png)

6. Coba masuk menggunakan user lain namun satu grup

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(O%20%2B%20W)%20PRAKERIN_3/MASUK%20PAKE%20USER%20SATU%20GRUP.png)

7. File tidak dapat di edit, karena user satu grup tidak mendapatkan hak akses file atau permission file.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/(O%20%2B%20W)%20PRAKERIN_3/MAKA%20FILE%20TIDAK%20BISA%20DI%20EDIT%20KARNA%20TDK%20ADA%20AKSES.png)

## o-rwx
1. Kembali ke direktori utama dengan perintah **cd ..** lalu **ls -lah**

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/LS%20-LAH%20DI%20DIREKTORI%20UTAMA.png)

2. Ubah hak akses folder nya dengan perintah **chmod o-rwx PRAKERIN_1** lalu **ls -lah** lagi.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/UBAH%20PERMISSON%20CHMOD.png)

3. Masuk ke folder yang telah diubah permission nya (PRAKERIN_1). Kemudian masuk dengan salah satu user dari grup PRAKERIN_1, namun buka file dari grup lain.

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/MASUK%20KE%20GRUOP%201%20LALU%20MASUK%20SEBAGAI%20USER%20DISITU%2C%20BUKA%20FOLDER%20LAIN.png)

4. Maka tertulis __Permission denied__ sebab uses diluar grup tidak mendapat akses read, write dan execute (rwx).

![](https://github.com/Hezran77/PRAKERIN-ONLINE/blob/main/Tugas%20chmod%20user/GROUP/ERROR%20PERMISSION%20DENIED.png)




































