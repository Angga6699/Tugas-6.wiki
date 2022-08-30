## UFW (Uncomplicated Firewall) adalah salah satu fitur frontend iptables pada linux untuk mengkonfigurasi sistem firewall.

# Apa Itu Firewall???

### Firewall merupakan garis pertahanan pertama dalam menjaga keamanan jaringan komputer. Firewall menjadi bagian penting dari teknologi sistem keamanan. Selain itu, berbagai jenis firewall bekerja sama untuk menyediakan suatu payung sistem perlindungan lengkap.

# Risiko utama komputer atau jaringan yang tidak dilindungi oleh firewall adalah sebagai berikut:

### Tanpa firewall, komputer akan menerima setiap koneksi ke jaringan dari siapapun. Sehingga rentan terhadap kejahatan cyber.

### Tanpa firewall dapat membuat perangkat komputer memiliki akses terbuka, yang memungkinkan siapa saja dapat memegang kendali atas komputer dan jaringan pribadi. Peretas dapat melakukan pencurian data pribadi atau menghapus data tersebut.

## 1.Ufw Installation

### Untuk melakukan Instalasi kalian bisa menggunakan perintah dibawah ini.

### apt install ufw

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_49_57.png)

### 2.ufw deny incoming

### ufw default deny incoming

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_50_51.png)

### memblokir semua akses yang masuk

### 3.ufw allow outgoing

### ufw default allow outgoing

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_51_24.png)

### membuka semua akses yang keluar

### 4.ufw app list

### ufw app list

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_51_43.png)

### untuk menampilkan aplikasi yang didukung oleh ufw pada server

### 5.ufw allow nginx

### ufw allow "Nginx Full"

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_52_21.png)

### untuk mengizinkan akses dari luar ke dalam untuk aplikasi nginx

### 6.ufw allow

### ufw allow 22

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_52_37.png)

### untuk membuka akses port 22

### 7.ufw allow/tcp

### TCP/IP adalah standar komunikasi data yang digunakan oleh komunitas internet dalam proses tukar-menukar data dari satu komputer ke komputer lain di ### dalam jaringan Internet.

### Contoh :

### Koneksi yang masih menggunakan http://

### ufw allow 22/tcp

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_52_58.png)

### membuka akses untuk port 22 dengan koneksi tcp

### 8.ufw allow/udp

### UDP adalah kepanjangan dari User Datagram Protocol. Salah satu protocol yang menjadi lapisan transport TCP/IP sehingga mendukung atau memungkinkan ### terjadinya komunikasi yang tidak andal (unreliable), tanpa adanya koneksi antar host jaringan yang menggunakan TCP/IP.

### Contoh :

### Koneksi yang masih menggunakan https://

### ufw allow 22/udp

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_53_19.png)

### membuka akses untuk port 22 dengan koneksi udp

### 9.ufw deny

### ufw deny 80

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_53_39.png)

### memblokir semua akses ke port 80

### 10.ufw delete deny

### ufw delete deny 80

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_54_06.png)

### menghapus konfigurasi, harus sama dengan perintah yang ingin di hapus.

### 12.ufw active dan verbose

### ufw enable

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_54_28.png)

### untuk menghidupkan firewall

### ufw verbose

![](https://github.com/Angga6699/Tugas-6/blob/main/VirtualBox_Klon%20Angga_30_08_2022_12_54_42.png)

### untuk melihat koneksi apa saja yang ada