# Apa Itu Monitoring?

## Monitoring merupakan aktivitas untuk melihat kinerja sistem secara realtime. Berikut ini adalah beberapa perintah yang dapat kita gunakan untuk memonitoring sebuah server.

### htop
### nmon
### lsof
### ps

# Kenapa Perlu Monitoring?

### Untuk mengetahui apakah ada server down atau tidak.
### Untuk mengetahui resource dari server tersebut apakah penuh atau tidak.
### Untuk mengetahui tentang aplikasi yang berada di server kita itu jalan atau tidak, ataupun sudah up to date atau belum.

<br>
<br>
<br>

# Htop

### htop merupakan perintah untuk memonitoring sistem, kita dapat melihat penggunaan memory, cpu, swap.

<br>
<br>
<br>

## Jika pada server kalian belum terinstall, maka dapat menjalankan perintah berikut : 

### sudo apt install htop -y

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_48_41.png)

## Jalankan Htop Dengan Perintah Berikut : 

### htop

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_48_56.png)

<br>
<br>
<br>

## Keterangan :

## CPU adalah berapa jumlah core yang kita miliki.
## Mem adalah total penggunaan memory.
## Swp adalah Memory cadangan.
## Tasks adalah aplikasi yang sedang berjalan di server.
## Load average adalah rata-rata aplikasi yang berjalan.
## Uptime adalah berapa lama server kita hidup.
## PID adalah nomor proses id setiap proses yang berjalan di linux.
## VIRT adalah memory yang terpakai.
## Command adalah perintah apa yang sedang di jalankan.