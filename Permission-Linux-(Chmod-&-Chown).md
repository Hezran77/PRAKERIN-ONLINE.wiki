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


