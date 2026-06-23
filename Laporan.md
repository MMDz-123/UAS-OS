# Laporan UAS Sistem Operasi

Nama: Ahmad Adrian Ramadhan
NIM: 254107020118

## Remastering Ubuntu
### Pendahuluan
Remastering adalah proses membuat ISO kustom dengan menambahkan aplikasi, tema, dan wallpaper sendiri sehingga tidak perlu kustomisasi setelah menginstall. Pada remastering Ubuntu, tools yang digunakan adalah Cubic (Custom Ubuntu ISO Creator).

### Hal-hal yang perlu disiapkan
Hal-hal berikut perlu disiapkan untuk melakukan remastering
* Komputer dengan spesifikasi minimal sebagai berikut:
    * CPU 2 Core
    * RAM 4GB (Direkomendasikan 6GB)
    * Virtual Disk 30GB (Lebih baik jika dilebihkan)
* Ubuntu desktop sebagai host, baik secara langsung maupun Virtual Machine
* ISO Ubuntu LTS versi terbaru
* Akses admin

## Langkah-langkah 
1.	Menyiapkan tools dan ISO untuk di-remaster
    1.	Unduh ISO Ubuntu dari situs resmi https://ubuntu.com/download/desktop. Jika menggunakan Virtual Machine, file ISO dari komputer host dapat disalin ke dalam VM untuk memangkas waktu
    2.	Install paket pengelola repository dengan menggunakan perintah berikut pada terminal:
        sudo apt update
        sudo apt install software - properties - common -y
    3.	Tambahkan PPA Cubic dengan perintah:
        sudo add - apt - repository ppa : cubic - wizard / release
    4.	Install cubic dengan perintah
        sudo apt update
        sudo apt install cubic -y
    Proses instalasi dapat bervariasi, tergantung kecepatan internet
    5.	Setelah proses instalasi, jalankan Cubic. Maka tampilan akan menjadi seperti berikut
    
    ![Tampilan Cubic](<Screenshot 2026-06-16 211053.png>)

2. Memulai proses remastering
    1. Pilih atau buat folder proyek, lalu klik next
    2. Pada kolom *Filename*, pilih file ISO yang sudah diinstall atau disalin
    3. Buat nama unik output ISO untuk menghindari kekeliruan dengan file ISO asli, klik next
    4. Tunggu Cubic mengekstrak isi ISO

Setelah Cubic mengekstrak ISO, sebuah terminal akan tampil. Pada terminal inilah proses remastering dilakukan, mulai dari mengubah tampilan, menambahkan aplikasi hingga membuat aplikasi *bash* sederhana.

3. Menambahkan aplikasi. Aplikasi yang akan ditambahkan yakni **VLC Media Player** untuk pemutar multimedia, **GIMP** untuk mengedit gambar, **Visual Studio Code** sebagai editor teks, **Apache2 + php** untuk web server lokal
    1. Update repository dengan perintah `apt update`
    2. Untuk menginstall VLC Media Player dan GIMP, perintah yang dijalankan adalah sebagai berikut
        apt install vlc gimp -y
    3. Untuk Apache2, PHP, dan beberapa ekstensi yang umum digunakan, perintah yang dijalankan adalah sebagai berikut: 
        apt install apache2 php libapache2-mod-php php-mysql php-gd php-curl php-json php-mbstring php-xml php-zip -y

        > Beberapa aplikasi tidak menyediakan repository APT yang selalu update. Jika aplikasi yang ingin ditambahkan etidak menyediakan APT, penambahan dapat dilakukan dengan mengunduh file `.deb` dari browser

    4. Agar ukuran hasil ISO tidak membengkak, hapus *cache* hasil instalasi
        apt clean
        apt autoremove -y

4. Aplikasi Custom. Salah satu hal yang dapat dilakukan saat remastering adalah membuat aplikasi sendiri dengan basis *bash*. Disini aplikasi yang dibuat digunakan untuk me-monitoring CPU, Penggunaan RAM, dan ruang penyimpanan dan diberi nama `sysinfo`
    1. Gunakan teks editor nano dan buat file baru dengan nama `sysinfo` dengan perintah: `nano usr/local/bin/sysinfo`
    2. Kode untuk aplikasi *bash* adalah sebagai berikut:

    ```bash
    #!/bin/bash

    clear

    echo "========================================"
    echo "          Informasi Sistem              "
    echo "========================================"
    echo ""

    #CPU
    CPU_MODEL=$(grep -m 1 'model name' /proc/cpuinfo | awk -F: '{print $2}' | sed 's/^ //')
    CPU_CORES=$(nproc)
    echo "  CPU"
    echo "  Model     : $CPU_MODEL"
    echo "  Inti Core : $CPU_CORES Cores"
    echo "----------------------------------------"

    # RAM
    RAM_TOTAL=$(free -h | awk '/^Mem:/ {print $2}')
    RAM_USED=$(free -h | awk '/^Mem:/ {print $3}')
    RAM_FREE=$(free -h | awk '/^Mem:/ {print $4}')
    echo "  RAM"
    echo "  Total RAM : $RAM_TOTAL"
    echo "  Terpakai  : $RAM_USED"
    echo "  Tersedia  : $RAM_FREE"
    echo "----------------------------------------"

    # Internal
    DISK_TOTAL=$(df -h / | awk 'NR==2 {print $2}')
    DISK_USED=$(df -h / | awk 'NR==2 {print $3}')
    DISK_FREE=$(df -h / | awk 'NR==2 {print $4}')
    DISK_PERC=$(df -h / | awk 'NR==2 {print $5}')
    echo "  RUANG INTERNAL (Root /)"
    echo "  Total Size : $DISK_TOTAL"
    echo "  Terpakai   : $DISK_USED ($DISK_PERC)"
    echo "  Tersedia   : $DISK_FREE"
    echo "========================================"
    echo ""

    read -p "Tekan [Enter] untuk keluar..."
    ```

    > Untuk memberi estetika, dapat ditambahkan ASCII art yang bisa didapatkan dari ASCII art generator

    3. Simpan dengan `Ctrl + O` lalu keluar dari nano dengan `ctrl + x` dan beri izin eksekusi dengan `chmod +x /usr/local/bin/sysinfo`
    4. Buat file untuk konfigurasi aplikasi dengan `nano /usr/share/applications/sysinfo.desktop`
    4. Edit konfigurasi aplikasi dengan perintah:

    ```
    [Desktop Entry]
    Version=1.0
    Type=Application
    Name=Informasi Sistem
    Comment=Menampilkan informasi CPU, RAM, dan Penyimpanan
    Exec=gnome-terminal -- sysinfo
    Icon=utilities-system-monitor
    Terminal=false
    Categories=System;Utility;
    ```

5. Tampilan seperti *wallpaper*, tema, dan *icon pack*
    1. Menyiapkan file, dapat langsung dari terminal Cubic dengan `wget`. Namun cara yang paling aman adalah dengan cara *download* dari browser. Dengan demikian, *wallpaper*, tema dan *icon pack* dapat dilihat terlebih dahulu agar dapat dicocokkan dengan selera pengguna.
    2. Jika file diunduh dari browser, hasil *download* dapat langsung di-*drag and drop* langsung ke jendela terminal Cubic. Sebelum *drag and drop*, ganti directory tujuan berdasarkan file masing-masing dengan perintah `cd /usr/share/(backgrounds/themes/icons)/` dengan `backgrounds` untuk *wallpaper*, `themes` untuk tema dan `icons` untuk *icon pack*
    3. File-file tersebut harus meng-*override* pengaturan tampilan default agar dapat tampil langsung saat file ISO digunakan. Agar dapat meng-*override*, buat file *override* melalui *nano* dengan perintah `nano /usr/share/glib-2.0/schemas/99_custom_style.gschema.override`
    4. Edit konfigurasi file *override* dengan peerintah

    ```bash
    [org.gnome.desktop.interface]
    gtk-theme='Sweet-Dark-v10'
    icon-theme='Nama-Ikon-Anda'
    cursor-theme='Yaru'

    [org.gnome.desktop.background]
    picture-uri='file:///usr/share/backgrounds/nama-file-wallpaper.jpg'
    picture-uri-dark='file:///usr/share/backgrounds/nama-file-wallpaper.jpg'
    picture-options='zoom'

    [org.gnome.desktop.screensaver]
    picture-uri='file:///usr/share/backgrounds/nama-file-wallpaper.jpg'
    ```

    dengan tema yang diunduh berjudul `Sweet-Dark-v10` dan icon pack berjudul `Sweet-Rainbow` dan *wallpaper* berjudul `background`

    ![Lokasi tema dan icon pack](Scrennshot.jpg)

    5. Recompile skema Glib dengan perintah `glib-compile-schemas /usr/share/glib-2.0/schemas/`

    > Untuk mengubah Ubuntu Dock (Taskbar di windows), dapat menambahkan perintah berikut pada file *override*
    >```bash
    >[org.gnome.shell.extensions.dash-to-dock]
    >dock-position='BOTTOM'
    >dash-max-icon-size=32
    >extend-height=false
    >```

5. Generate. Setelah proses kustomisasi selesai, proses selanjutnya adalah generate file ISO baru. Proses ini dapat memakan waktu yang cukup lama tergantung jumlah RAM dan kecepatan disk

6. Uji coba
> **Gunakan Virtual Machine sebelum menginstall ISO hasil remaster ke komputer asli**

Maka tampilan hasil kustomisasi Ubuntu adalah sebagai berikut: 

![Tampilan beranda](<Screenshot 2026-06-23 222141.png>)

![Tampilan Menu](<Screenshot 2026-06-23 222156.png>)

![Aplikasi kustom](<Screenshot 2026-06-23 222816.png>)