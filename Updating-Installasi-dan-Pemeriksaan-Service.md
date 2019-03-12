# Updating Installasi dan Pemeriksaan Service

### Step 1
* Oke siahkan login masukan username dan password
### Step 2
* Oke Setelah kita berhasil menginstall Ubuntu Server 16.04 langkah selanjutnya adalah Setting Network Interface supaya Server bisa terhubung dengan Internet. ada dua cara untuk setting Interface yang pertama adalah menggunakan DHCP dan ke dua adalah Setting dengan menggunakan IP Static. yang pertama kita akan mencoba setting secara DHCP jalankan perintah berikut.

$ sudo nano /etc/network/interfaces

* tambahkan script berikut:<br><br>
auto enp0s3<br>
iface enp0s3 inet dhcp

* Simpan perubahan dengan menekan tombol pada keyboard Ctrl + X lalu pilih Y dan [ENTER]
selanjutnya aktifkan Interface enp0s3 jalankan perintah di bawah ini.<br><br>
$ sudo ifup enp0s3<br>
$ ifconfig

* Ok disini Server yang saya gunakan mendapatkan IP Address dari DHCP adalah 192.168.60.222 untuk mengetest apakah server sudah terhubung ke internet kita ping ke salah satu website disini saya mencoba untuk ping ke detik.com
* Jika kita ingin mensetting IP Address secara Static anda bisa jalankan perintah berikut.<br>
$ sudo nano /etc/network/interface<br>
auto enp0s3<br>
iface enp0s3 inet static<br>
address 192.168.60.222<br>
netmask 255.255.255.0<br>
gateway 192.168.60.1<br>
dns-search example.com<br>
dns-nameservers 192.168.60.1 8.8.8.8 8.8.4.4<br>

* Simpan perubahan dengan menekan tombol pada keyboard Ctrl + X lalu pilih Y dan [ENTER]
selanjutnya restart Interface enp0s3 jalankan perintah di bawah ini.<br>

* Masuk sebagai root<br>
$ sudo -s lalu masukan password<br>
ifdown enp0s3 && ifup enp0s3<br>
ifconfig<br>
Lalu test ping ke 8.8.8.8

### Step 3
* Selanjutnya kita akan meng update dan upgrade Ubuntu Server 16.04. jalankan perintah berikut.<br>
apt-get update<br>
* Untuk mengupgrade silahkan jalankan perintah berikut.<br>
apt-get upgrade

**Ok disini kita telah berhasil menginstall Ubuntu Server 16.04, mengkonfigurasi Network Interface dan mengupdate dan upgrade pada Ubuntu Server 16.04.**