### Bagaimana Cara Kerja DNS?<br><br>

Sebelum mengetahui cara kerja DNS, perlu diketahui bahwa pengelola DNS terdiri dari 3 komponen, yaitu :

1. DNS resolver : adalah klien yang merupakan komputer pengguna, pihak yang membuat permintaan DNS dari suatu program aplikasi
2. Recursive DNS server : adalah pihak yang melakukan pencarian melalui DNS berdasarkan permintaan resolver, kemudian memberikan jawaban pada resolver tersebut.
3. Authoritative DNS server : pihak yang memberikan respon setelah recursive melakukan pencarian. Respon dapat berupa sebuah jawaban maupun delegasi ke DNS server lainnya.
<br>
Jadi prinsip Kerja DNS Adalah sebagai berikut
<br><br>
1. DNS resolver melakukan pencarian alamat host pada file HOSTS. Jika alamat host yang dicari sudah ditemukan dan diberikan, maka proses selesai.<br><br>
2. DNS resolver melakukan pencarian pada data cache yang sudah dibuat oleh resolver untuk menyimpan hasil permintaan sebelumnya. Bila ada, kemudian disimpan dalam data cache lalu hasilnya diberikan dan selesai.<br><br>
3. DNS resolver melakukan pencarian pada alamat server DNS pertama yang telah ditentukan oleh pengguna.
4. Server DNS ditugaskan untuk mencari nama domain pada cache-nya.<br><br>
5. Apabila nama domain yang dicari oleh server DNS tidak ditemukan, maka pencarian dilakukan dengan melihat file database (zones) yang dimiliki oleh server.<br><br>
1. Apabila masih tidak ditemukan, pencarian dilakukan dengan menghubungi server DNS lain yang masih terkait dengan server yang dimaksud. Jika sudah ditemukan kemudian disimpan dalam cache lalu hasilnya diberikan ke client (melalui web browser).<br><br>
Jadi, jika apa yang dicari di server DNS pertama tidak ditemukan. Pencarian dilanjutkan pada server DNS kedua dan seterusnya dengan 6 proses yang sama seperti di atas. Perlu dicatat, pencarian dari client ke sejumlah server DNS dikenal dengan istilah proses pencarian iteratif sedangkan proses pencarian domain antar server DNS dikenal dengan istilah pencarian rekursif.<br><br>

# 1. Intallasi DNS Server
## Intall Aplikasi Bind9
### Sintak nya apt-get install bind9
kemudian tunggu sampai proses selesai

## Mengubah alamat IP<br><br>
Ketikkan Command berikut pada terminal : nano /etc/network/interfaces

## Edit alamat IP server DNS<br><br>
Lalu, Masukkan alamat ip yang ingin anda gunakan sebagai alamat ip DNS server.
Edit isi file sesuai dengan gambar di atas. Untuk alamat IP dan netmask kalian menggunakan IP dan netmask kalian sendiri. Di sini saya menggunakan IP 192.168.100.1 dan netmask 255.255.255.0 

## Restart network<br><br>
Langkah berikutnya adalah merestart jaringan agar IP pada ubuntu berubah.

Command : /etc/init./d/networking restart


## Konfigurasi default-zones
Lalu kita konfigurasi forward dan reverse default-zones nya

Dengan command : nano /etc/bind/named.conf.default-zones

Disini kalian menggunakan domain sendiri untuk konfigurasi DNS server (db.namadomain). Disini saya menggunakan domain db.vgax sebagai contoh. Dan db.192 agar sama dengan IP. Dan dari konfigurasi di atas db.vgax adalah file forward dan db.192 adalah file reversenya.

## Copy file forward db.local
Salin file dari db.local ke db.namadomain

contoh command : cp db.local db.vgax

Jika kalian masih belum berada pada directory bind, maka masukkan command : cp /etc/bind/db.local /etc/bind/db.vgax

Sesuaikan file db. sesuai nama domain kalian

Salin file ini bertujuan agar file asli tidak rusak ketika kita melakukan edit pada file tersebut. Jadi ketika kita lupa kita tidak akan kehilangan file tersebut.

## Copy file reverse db.127
Salin file dari db.127 ke db.192

Karena saya memakai 192 maka commandnya : cp db.127 db.192

Jika kalian masih belum berada pada directory bind, maka masukkan command : cp /etc/bind/db.127 /etc/bind/db.192

## Edit file forward dan reverse
Setelah itu edit file db.vgax dan db.192

Pengecekkan dan load serial file
Setelah itu kita cek apakah ada salah pengetikkan pada script

Dengan command : named-checkconf

Lalu load file forward dan reversenya

Command : named-checkzone db.vgax db.192

Setelah OK itu artinya file berhasil di load

## Ganti nameserver
Setelah selesai saatnya kita mengganti nameserver sesuai dengan IP yang kita setting tadi

buka file resolv.conf dengan mengetikkan command : nano /etc/resolv.conf

lalu isikan nameserver nya

Start bind9
Terakhir kita Start service aplikasi bind9

Command : etc/init.d/bind9 start

Jika ada tanda OK itu artinya bind9 berhasil dijalankan

## Mengecek DNS
Kita tinggal mengecek apakah DNS berhasil disetting menggunakan nslookup

Jika terjadi error itu artinya konfigurasi ada yang salah.

**Intall dan konfigurasi Proxy**

**Install aplikasi Squid3**

Masuklah sebagai root dengan perintah sudo su, lalu install aplikasi Squid3 dengan perintah “apt-get install squid3”

**Mengubah alamat IP**

Ketikkan perintah berikut di terminal: “nano /etc/network/interfaces”

Lalu masukkan alamat IP yang akan digunakan untuk proxy server

**Restart network**

Langkah selanjutnya merestart jaringan agar IP pada Ubuntu berubah, ketikan perintah “/etc/init.d/networking restart” pada terminal untuk merestart jaringan.

**Mengkonfigurasi file squid**

Masuklah pada direktori squid lalu buka file konfigurasi squid dengan mengetikan perintah “nano squid.conf”.

Lalu cari baris “And finally deny all other access to this proxy” dengan kombinasi tombol Ctrl+W, edit dan tambah file konfigurasi squid sesuai gambar berikut.<br>
![image](https://user-images.githubusercontent.com/47946423/54182235-7d26e500-44d3-11e9-8b24-ce3c3194a51f.png)<br>
Membuat file “urlblok.txt” pada direktori squid

Langkah selanjutnya membuat file urlblok.txt pada direktori squid untuk memblok situs-situs yang kita inginkan.

**Mengkonfigurasi jaringan browser**

Bukalah browser anda, Open menu-Preferences-Advanced-Network-Setting dan lakukan konfigurasi sesuai gambar berikut.<br>
![image](https://user-images.githubusercontent.com/47946423/54182291-afd0dd80-44d3-11e9-9216-4c2e9cf944ba.png)
<br>
Masukkan IP sesuai IP yang telah kita setting tadi.

Bukalah situs yang kita blokir dan tampilan situs yang kita buka akan seperti gambar berikut.

Tampilan situs akan error dan tidak bisa di buka.

**Menambahkan Authentication**

kita bisa menambahkan authentication atau hak akses berupa Username dan Password dengan menginstall “Apache2-utils” dengan mengetikkan perintah “apt-get install apache2-utils” pada terminal.

**Mengubah isi konfigurasi squid**

Buka kembali kofigurasi squid dan edit isi file squid.conf sesuai gambar berikut.

![image](https://user-images.githubusercontent.com/47946423/54182693-ce83a400-44d4-11e9-888b-c8780fff5637.png)

**Membuat hak akses**

Ketikkan perintah “htpasswd –c /etc/squid.users [nama user]” pada terminal untuk membuat hak akses.

Lalu berikan password sesuai yang kita inginkan dan lakukan konfirmasi terhadap konfigurasi untuk hak akses dengan mengetikkan perintah “chmod o+r /etc/squid/users” pada terminal.

**Buka situs yang kita blokir**

Buka kembali situs yang telah kita blokir dan proxy akan meminta hak akses untuk membuka situs.

![image](https://user-images.githubusercontent.com/47946423/54182752-efe49000-44d4-11e9-8186-b8215d550ec2.png)