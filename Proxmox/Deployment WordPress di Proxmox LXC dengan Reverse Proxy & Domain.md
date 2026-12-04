# 🚀 DOKUMENTASI FINAL PRAKTIKUM INFRASTRUKTUR WEB & PROXMOX

**Tim Eksekutor:** Arsad Azami Nursamal - Absen 05  
**Instansi:** SMKN 2 Yogyakarta  
**Domain Utama:** `4rsadject.my.id` [cite: 12, 13]  
**Topik:** Provisioning LXC Proxmox, LAMP Stack, WordPress, Nginx Reverse Proxy, DNS Mapping, & SSL/HTTPS [cite: 12].  
**Keterangan:** Dokumentasi ini merupakan hasil penggabungan utuh antara catatan kerja nyata praktikum (berdasarkan tangkapan layar 1 sampai 46) dan skrip automasi *Enterprise* dari awal hingga sukses diakses [cite: 12, 13].

---

## 📌 1. Parameter Infrastruktur & Jaringan
* **Node Proxmox:** `pve-node3` [cite: 12]
* **Container ID (CT ID):** `205` [cite: 12, 13]
* **Hostname LXC:** `wp-arsad-05` [cite: 12, 13]
* **IP Address LXC (Web Server):** `10.10.10.205/24` [cite: 12, 13]
* **Gateway (GW):** `10.10.10.254` [cite: 12]
* **IP Reverse Proxy Nginx (Lokal):** `10.10.10.6` [cite: 13]
* **Domain Utama:** `4rsadject.my.id` [cite: 12, 13]
* **IP Public Reverse Proxy:** `103.210.35.186` [cite: 12]

---

## 🏗️ TAHAP 1: Provisioning LXC Container di Proxmox VE
1. **Akses Proxmox VE:** Buka Web GUI Proxmox dan klik tombol **Create CT** pada pojok kanan atas (`1.png`) [cite: 12].
2. **Tab General:** Masukkan Node target (`pve-node3`), CT ID (`205`), Hostname (`wp-arsad-05`), serta set *Password* root (`2.png`) [cite: 12, 13].
3. **Tab Template:** Pilih Storage (`NAS-SHARED-STORAGE`) dan Template (`ubuntu-24.04-standard`) (`3.png`) [cite: 12, 13].
4. **Tab Disks:** Tentukan Storage (`local-lvm`) dengan ukuran Disk Size minimum `20 GB` (`4.png`) [cite: 12, 13].
5. **Tab CPU:** Atur jumlah Alokasi Core CPU (`4 Cores`) (`5.png`) [cite: 12, 13].
6. **Tab Memory:** Alokasikan Memory (`4096 MiB`) dan Swap (`4096 MiB`) (`6.png`) [cite: 12, 13].
7. **Tab Network:** Masukkan konfigurasi IP Static `10.10.10.205/24` dan Gateway `10.10.10.254` (`7.png`) [cite: 12].
8. **Tab DNS:** Biarkan menggunakan pengaturan default *host settings* (`8.png`) [cite: 12].
9. **Tab Confirm:** Periksa kembali seluruh parameter spesifikasi container yang telah diisi, lalu klik *Finish* (`9.png`) [cite: 12].
10. **Task Execution:** Tunggu hingga proses pembuatan container selesai dan memunculkan status `TASK OK` (`10.png`) [cite: 12].
11. **Start Container:** Klik tombol **Start** pada panel Proxmox untuk menyalakan LXC (`11.png`) [cite: 12].

---

## ⚙️ TAHAP 2: Konfigurasi Awal & LAMP Stack di Terminal LXC
1. **Login Console:** Buka menu Console pada LXC `wp-arsad-05`, lalu *login* menggunakan user `root` dan password yang telah dibuat (`12.png`) [cite: 12].
2. **Update Sistem:** Jalankan perintah pembaruan repositori awal (`13.png`) [cite: 12].
   ```bash
   sudo apt update
   ```
3. **Instalasi Paket Utama:** Install Apache, MySQL/MariaDB, dan PHP beserta modul pendukungnya (`14.png`) [cite: 12].
   ```bash
   sudo apt install apache2 mysql-server php libapache2-mod-php php-mysql -y
   ```
4. **Verifikasi Service Apache:** Pastikan service Apache berjalan normal tanpa kendala (`31.png`) [cite: 12].

---

## 🗄️ TAHAP 3: Pembuatan Database & Setup WordPress (Metode Automasi Cepat)
1. **Membuat Database:** Buat database `wordpress_db` melalui perintah terminal (`15.png`, `16.png`) [cite: 12].
   ```bash
   sudo mysql -e "CREATE DATABASE wordpress_db;"
   ```
2. **Membuat User Database & Privilege:** Daftarkan *user* `wp_user` dengan password khusus (`R4hs144_05`) (`17.png`, `18.png`, `19.png`) [cite: 12].
   ```bash
   sudo mysql -e "CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'R4hs144_05';"
   sudo mysql -e "GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wp_user'@'localhost';"
   sudo mysql -e "FLUSH PRIVILEGES;"
   ```
3. **Unduh & Ekstrak WordPress:** Masuk ke direktori temporer, unduh *source code* resmi WordPress, lalu ekstrak (`20.png`, `21.png`, `22.png`) [cite: 12].
   ```bash
   cd /tmp
   wget https://wordpress.org/latest.tar.gz
   tar -xzvf latest.tar.gz
   ```
4. **Pindah Direktori & Atur Hak Akses:** Pindahkan file hasil ekstrak ke direktori web utama dan atur kepemilikan foldernya (`23.png`) [cite: 12].
   ```bash
   sudo mv wordpress /var/www/html/
   sudo chown -R www-data:www-data /var/www/html/wordpress
   sudo chmod -R 755 /var/www/html/wordpress
   sudo cp /var/www/html/wordpress/wp-config-sample.php /var/www/html/wordpress/wp-config.php
   ```
5. **Setup File Konfigurasi (`wp-config.php`):** Lakukan injeksi kredensial *database* dan URL dinamis secara otomatis menggunakan `sed` (`24.png` - `30.png`) [cite: 12].
   ```bash
   sudo sed -i 's/database_name_here/wordpress_db/g' /var/www/html/wordpress/wp-config.php
   sudo sed -i 's/username_here/wp_user/g' /var/www/html/wordpress/wp-config.php
   sudo sed -i 's/password_here/R4hs144_05/g' /var/www/html/wordpress/wp-config.php
   sudo sed -i '2i define("WP_SITEURL", "http://" . $_SERVER["HTTP_HOST"]);' /var/www/html/wordpress/wp-config.php
   sudo sed -i '3i define("WP_HOME", "http://" . $_SERVER["HTTP_HOST"]);' /var/www/html/wordpress/wp-config.php
   sudo sed -i 's|DocumentRoot /var/www/html|DocumentRoot /var/www/html/wordpress|g' /etc/apache2/sites-available/000-default.conf
   sudo systemctl restart apache2
   ```

---

## 🌐 TAHAP 4: Domain Mapping & Nginx Reverse Proxy (Sisi Gateway)
1. **DNS Mapping (A Record):** Daftarkan domain `4rsadject.my.id` pada portal DNS sekolah agar mengarah ke IP Public Proxy (`103.210.35.186`) (`46.png`) [cite: 12].
2. **Konfigurasi Nginx Proxy:** Buka terminal LXC *Reverse Proxy* (`10.10.10.6`), buat file blok server baru (`32.png`, `33.png`) [cite: 12, 13].
   ```bash
   sudo nano /etc/nginx/sites-available/arsad.conf
   ```
   *Isi konfigurasi:*
   ```nginx
   server {
       listen 80;
       server_name 4rsadject.my.id;

       location / {
           proxy_pass http://10.10.10.205;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       }
   }
   ```
3. **Aktivasi & Uji Konfigurasi Nginx:** Buat *symlink*, uji sintaks dengan `nginx -t`, lalu *reload* service (`34.png` - `37.png`) [cite: 12].
   ```bash
   sudo ln -s /etc/nginx/sites-available/arsad.conf /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl reload nginx
   ```
4. **Pemasangan SSL/HTTPS (Certbot):** Install certbot dan pasang sertifikat SSL resmi untuk domain `4rsadject.my.id` (`38.png`, `39.png`) [cite: 12].
   ```bash
   sudo apt update
   sudo apt install certbot python3-certbot-nginx -y
   sudo certbot --nginx -d 4rsadject.my.id
   ```
   *(Saat proses instalasi berjalan, pilih opsi 2 untuk Redirect HTTP ke HTTPS) [cite: 13].*

---

## 🖥️ TAHAP 5: Instalasi Akhir via Browser & Pengujian Dashboard
1. **Pemilihan Bahasa:** Akses domain `https://4rsadject.my.id` via browser, pilih bahasa (misal: *Bahasa Indonesia*), lalu klik *Continue* (`40.png`) [cite: 12].
2. **Detail Situs & Admin:** Masukkan Judul Situs (`4rsadject`), Nama Pengguna (`Mr.X`), Sandi (`R4hs144_05`), dan Email (`4rsadject@gmail.com`), lalu klik **Instal WordPress** (`41.png`) [cite: 12].
3. **Instalasi Selesai:** Muncul pemberitahuan bahwa WordPress berhasil diinstal (`42.png`) [cite: 12].
4. **Login Dashboard:** Masuk ke halaman *login* `/wp-admin` menggunakan akun yang telah dibuat (`43.png`, `44.png`) [cite: 12].
5. **Uji Coba Postingan:** Masuk ke menu *Pos* untuk menguji pembuatan artikel pertama "Halo dunia!" (`45.png`) [cite: 12].

---

## 🚨 MEGA TROUBLESHOOTING & CATATAN LAPANGAN
* **Error 1007 / 1396 (Database Exists):** Terjadi karena *database* atau *user* MySQL sudah pernah dibuat sebelumnya [cite: 12]. Diatasi dengan menghapus data lama menggunakan perintah `DROP DATABASE` atau mengabaikannya jika hanya mengulang perintah [cite: 12].
* **Apache 404 Not Found:** Terjadi karena modifikasi *DocumentRoot* pada file konfigurasi default Apache menduplikasi direktori `/wordpress` [cite: 12]. Diatasi dengan mereset jalur *DocumentRoot* secara presisi ke `/var/www/html/wordpress` [cite: 12].
* **Mixed Content (Tampilan Berantakan):** Terjadi setelah SSL terpasang karena WordPress merender aset via HTTP [cite: 12, 13]. Diatasi dengan menambahkan konfigurasi `$_SERVER['HTTPS'] = 'on';` di dalam file `wp-config.php` [cite: 13].
* **Address Already in Use (Certbot):** Terjadi akibat salah mengeksekusi Certbot di dalam mesin LXC WordPress (bentrok port 80 dengan Apache) [cite: 12, 13]. Diatasi dengan memindahkan proses Certbot khusus ke mesin *LXC Reverse Proxy* [cite: 12, 13].
* **Error 400 Bad Request (Header/Cookie Too Large):** Penumpukan *cookie* browser akibat pengujian berulang [cite: 13]. Diatasi dengan membuka web via Mode *Incognito* atau melakukan *Clear Site Data* [cite: 13].