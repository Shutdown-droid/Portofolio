# 🚀 DOKUMENTASI SUPER ULTIMATE: INFRASTRUKTUR WEB, PROXMOX & OTOMASI

**Tim Eksekutor:** AXIOM Team (Kelompok 6) & SMKN 2 Yogyakarta  
**Materi:** Instalasi Baremetal Proxmox, Live Migration, Provisioning VM & LXC, LAMP Stack, WordPress, Konfigurasi DNS/Domain, Nginx Reverse Proxy, & SSL/HTTPS.  
**Keterangan:** Dokumen ini adalah versi **paling lengkap dan final** yang menggabungkan standar automasi praktikum mandiri, instruksi resmi Guru, panduan kolaboratif teman sejawat, dan seluruh memori *Troubleshooting* yang pernah terjadi [cite: 9, 10].

---

## 📌 1. Parameter Infrastruktur & Jaringan
* **Hostname Node Proxmox:** `pve-node1.sija.lan`, `pve-node2.sija.lan`, `pve-node3.sija.lan` [cite: 9]
* **IP Address Proxmox:** `10.10.10.1`, `10.10.10.2`, `10.10.10.3` [cite: 9]
* **Format Hostname CT/VM:** `wp-nama-absen`
* **Target IP Domain (Proxy Public):** `103.210.35.186`
* **IP Reverse Proxy Nginx (Lokal):** `10.10.10.6` [cite: 9]
* **Gateway (GW) & DNS:** `10.10.10.254` [cite: 9]
* **Format Domain Resmi Sekolah:** `namasiswa-absen.smk2-yk.sch.id`
* **Format Domain Lokal (Testing):** `4rsadject.my.id` [cite: 10]

---

## ⚙️ TAHAP 1: Instalasi Baremetal Proxmox VE 9 (Proses Paling Awal)
*(Referensi: Server Dell PowerEdge R750)*

1. Tancapkan Flashdisk Bootable Proxmox VE 9 pada masing-masing Server Dell R750 [cite: 9].
2. Masuk ke **Boot Menu** (Tekan `F11` saat *booting*) dan pilih Flashdisk Bootable [cite: 9].
3. Jalankan *wizard* Install Proxmox VE (Graphical) [cite: 9].
4. Atur Target Harddisk (Pilih sistem *storage local RAID* yang tersedia) [cite: 9].
5. Konfigurasikan Timezone (**Asia/Jakarta**) dan Password Root Server [cite: 9].
6. Masukkan parameter *Management Network* sesuai alokasi masing-masing node (IP `10.10.10.1/24` s/d `10.10.10.3/24`) [cite: 9].
7. Lakukan proses instalasi hingga selesai, lalu cabut flashdisk dan **Reboot** server [cite: 9].

---

## 🔄 TAHAP 2: Uji Coba Live Migration (Clustering)
*Memastikan fitur High Availability antar Node berjalan baik sebelum mendeploy server asli.*

1. Ping Test dari CMD Client: `ping 10.10.10.31 -t` [cite: 9].
2. Di Web GUI Proxmox, masuk ke menu **Hardware** VM Anda [cite: 9].
3. Klik ganda CD/DVD Drive ➔ **Edit** ➔ ubah menjadi **Do not use any media** ➔ OK [cite: 9].
4. Klik Hard disk (Scsi0) ➔ **Disk Action** ➔ **Move Storage** [cite: 9].
5. Pilih Target Storage `NAS-SHARED-STORAGE`, centang **Delete source disk** ➔ **Move Disk** [cite: 9].
6. Klik kanan pada VM ➔ **Migrate** ➔ Pilih Target Node [cite: 9].
7. Pastikan opsi **Online** dicentang [cite: 9]. Klik Migrate dan tunggu tulisan `TASK OK` [cite: 9].

---

## 🏗️ TAHAP 3: Provisioning Environment Web Server
*Terdapat dua opsi *environment* yang bisa digunakan. Rekomendasi utama menggunakan LXC sesuai standar instruksi.*

### Opsi A: Menggunakan LXC Container (Standar Instruksi Guru)
*Wajib menggunakan ID CT sesuai Nomor Absen.*
1. Klik tombol **Create CT** pada pojok kanan atas Proxmox.
2. **TAB General:** CT ID: `200+No.Absen` | Hostname: `wp-nama-absen` | Password: `[PasswordSiswa]`
3. **TAB Template:** Pilih `ubuntu-24.04-standard`
4. **TAB Disks:** Alokasikan Disk minimum `10 GB`
5. **TAB CPU & Memory:** Cores: `4` | Memory: `4096 MB`
6. **TAB Network:** IPv4/CIDR: `10.10.10.2XX/24` (Ganti XX dengan absen) | Gateway: `10.10.10.254`
7. Selesaikan *wizard*, lalu **Start** CT tersebut dan buka menu Console.

### Opsi B: Menggunakan Virtual Machine / VM (Alternatif)
1. Buka Web GUI Proxmox, klik kanan Node ➔ **Create VM** [cite: 9].
2. **TAB OS:** Storage `local` | ISO: `ubuntu-22.04` [cite: 9].
3. **TAB System & Disk:** Standard `local-vm`.
4. **TAB CPU & Memory:** Sockets: `1` | Cores: `3` | RAM: `4096 MB` [cite: 9].
5. Selesaikan instalasi Ubuntu, lalu install SSH:
   ```bash
   sudo apt update
   sudo apt install openssh-server -y
   sudo systemctl enable --now ssh
   ```

---

## 🌐 TAHAP 4: Registrasi Domain & DNS Mapping

**1. Skenario Domain Resmi Sekolah (Publik)**
* Akses portal: `https://domain.smk2-yk.sch.id/`
* Daftarkan nama domain baru: `namasiswa-absen.smk2-yk.sch.id`
* Pada **DNS Management**, buat **A Record** dengan Host `@` dan Target IP `103.210.35.186` (IP Proxy Sekolah).

**2. Skenario Domain Lokal (Testing file hosts)**
* Di komputer *Client* Windows, buka Notepad as Administrator [cite: 10].
* Edit file `C:\Windows\System32\drivers\etc\hosts` [cite: 10]. Tambahkan [cite: 10]:
  ```text
  10.10.10.36    4rsadject.my.id
  10.10.10.36    www.4rsadject.my.id
  ```
* Jalankan di CMD: `ipconfig /flushdns` [cite: 10]. (Untuk Mac: `sudo dscacheutil -flushcache` [cite: 10]).

---

## ⚙️ TAHAP 5: Instalasi LAMP Stack Lengkap
*Jalankan di terminal VM / LXC Web Server Anda.*

**1. Update & Install Paket Utama:**
```bash
sudo apt update && sudo apt upgrade -y
# Gabungan paket komprehensif 
sudo apt install apache2 mariadb-server php libapache2-mod-php php-mysql php-cli php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip -y
```

**2. Manajemen Modul & Firewall:**
```bash
sudo a2enmod rewrite
sudo systemctl enable apache2
sudo systemctl start apache2
sudo ufw allow 'Apache Full'
sudo systemctl restart apache2
```
*(Cek status dengan `sudo systemctl status apache2` [cite: 10]).*

---

## 🗄️ TAHAP 6: Setup Database MariaDB / MySQL
*Membuat database dan kredensial akses untuk WordPress.*

```bash
sudo mysql_secure_installation
sudo mysql -u root -p
```
*Eksekusi Query SQL berikut:*
```sql
CREATE DATABASE wordpress_db;
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'Kelompok36!';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wp_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
*(Catatan: Keluar dari MySQL menggunakan `EXIT;` sebelum menjalankan perintah Bash lainnya [cite: 10]).*

---

## 📦 TAHAP 7: Unduh & Setup Direktori WordPress

```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzvf latest.tar.gz

sudo mkdir -p /var/www/html/wordpress
sudo cp -r wordpress/* /var/www/html/wordpress/
sudo chown -R www-data:www-data /var/www/html/wordpress
sudo chmod -R 755 /var/www/html/wordpress
```

---

## ⚙️ TAHAP 8: Konfigurasi `wp-config.php` (Automasi + Keamanan)
*Menggabungkan metode injeksi `sed` dengan perlindungan API Salt WordPress.*

**1. Copy file konfigurasi bawaan:**
```bash
sudo cp /var/www/html/wordpress/wp-config-sample.php /var/www/html/wordpress/wp-config.php
```

**2. Injeksi Kredensial Database via `sed` (Mencegah Typo):**
```bash
sudo sed -i 's/database_name_here/wordpress_db/g' /var/www/html/wordpress/wp-config.php
sudo sed -i 's/username_here/wp_user/g' /var/www/html/wordpress/wp-config.php
sudo sed -i 's/password_here/Kelompok36!/g' /var/www/html/wordpress/wp-config.php
sudo sed -i '2i define("WP_SITEURL", "http://" . $_SERVER["HTTP_HOST"]);' /var/www/html/wordpress/wp-config.php
sudo sed -i '3i define("WP_HOME", "http://" . $_SERVER["HTTP_HOST"]);' /var/www/html/wordpress/wp-config.php
```

**3. Generate & Terapkan Authentication Keys (Keamanan Tambahan):**
```bash
curl -s https://api.wordpress.org/secret-key/1.1/salt/
```
* Buka file `wp-config.php` dengan `nano` [cite: 10].
* *Copy* hasil *curl* tersebut, dan tempel menggantikan 8 baris `AUTH_KEY`, `SECURE_AUTH_KEY`, dst di dalam file [cite: 10].

---

## 🚦 TAHAP 9: Virtual Host Apache & .htaccess
**1. Membuat Blok Virtual Host:**
```bash
sudo nano /etc/apache2/sites-available/wordpress.conf
```
*Isi konfigurasinya:*
```apache
<VirtualHost *:80>
    ServerAdmin admin@hamf.my.id
    DocumentRoot /var/www/html/wordpress
    ServerName hamf.my.id
    ServerAlias www.hamf.my.id

    <Directory /var/www/html/wordpress/>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/wordpress_error.log
    CustomLog ${APACHE_LOG_DIR}/wordpress_access.log combined
</VirtualHost>
```

**2. Setup .htaccess untuk Permalink:**
```bash
sudo nano /var/www/html/wordpress/.htaccess
```
*Masukkan:*
```apache
# BEGIN WordPress
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
</IfModule>
# END WordPress
```

**3. Aktifkan & Restart:**
```bash
sudo chown www-data:www-data /var/www/html/wordpress/.htaccess
sudo a2ensite wordpress.conf
sudo a2dissite 000-default.conf
sudo apache2ctl configtest
sudo systemctl restart apache2
```

---

## 🔀 TAHAP 10: Nginx Reverse Proxy & SSL (2 Skenario)

### Skenario A: Nginx dan Apache di Server Berbeda (Rekomendasi Enterprise)
*Dieksekusi di LXC Gateway terpisah (Contoh IP: `10.10.10.6`).*
```bash
sudo apt update && sudo apt install nginx -y
sudo nano /etc/nginx/sites-available/namasiswa.conf
```
*Isi konfigurasi:*
```nginx
server {
    listen 80;
    server_name namasiswa-absen.smk2-yk.sch.id;

    location / {
        proxy_pass http://10.10.10.2XX; # IP LXC/VM Web Server
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### Skenario B: Nginx dan Apache di Server yang Sama
*Apache digeser ke port `8080`, Nginx bertugas di port `80`.*
```bash
sudo nano /etc/apache2/ports.conf # Ubah Listen 80 ke Listen 8080
sudo nano /etc/apache2/sites-available/wordpress.conf # Ubah <VirtualHost *:80> ke <VirtualHost *:8080>
sudo systemctl restart apache2
```
*Konfigurasi Nginx:*
```nginx
server {
    listen 80;
    server_name 4rsadject.my.id www.4rsadject.my.id;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Aktivasi Proxy & Pemasangan SSL Certbot:**
```bash
sudo ln -s /etc/nginx/sites-available/namasiswa.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Pemasangan SSL HTTPS
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d namasiswa-absen.smk2-yk.sch.id
```

---

## 🖥️ TAHAP 11: Finalisasi GUI & Fix Plugin
1. Buka browser: `http://4rsadject.my.id/` atau `https://namasiswa-absen.smk2-yk.sch.id` [cite: 10].
2. Pilih Bahasa, selesaikan instalasi (Buat User & Pass Admin WP, Simpan baik-baik!) [cite: 10].
3. Masuk ke Dashboard WordPress (`/wp-admin`) [cite: 10].
4. **Fix Error Simpan Artikel:** Masuk ke menu Plugins > **Add New Plugin**. Cari **Classic Editor**, Install lalu Activate [cite: 9].

---

## 🚨 MEGA TROUBLESHOOTING CHEAT SHEET (All-in-One)

| Gejala Error / Kasus Masalah | Penyebab Utama | Solusi & Penanganan SysAdmin |
| :--- | :--- | :--- |
| **`Error establishing database connection`** | Kredensial MySQL salah ketik atau Service mati. | Cek `systemctl status mysql` [cite: 10]. Pastikan *User*, *Password*, dan *DB Name* di `wp-config.php` 100% akurat. |
| **`password does not satisfy policy`** | Password terlalu lemah / tidak memenuhi standar [cite: 10]. | Pakai kombinasi kuat (Huruf besar+kecil+angka+simbol) [cite: 10]. Atau jalankan: `SET GLOBAL validate_password.policy = LOW;` [cite: 10]. |
| **`ERROR 1064` saat jalankan `apt install`** | Menjalankan perintah Linux di dalam prompt `mysql>` [cite: 10]. | Ketik `EXIT;` lalu `Enter` untuk keluar [cite: 10]. Baru jalankan `apt install` [cite: 10]. |
| **Sertifikat SSL Gagal: `Address Already in Use`** | Menjalankan Certbot di mesin WordPress (port 80 bentrok Apache). | `apt purge certbot nginx` di mesin WordPress. Eksekusi Certbot HANYA di **LXC Nginx Reverse Proxy**. |
| **Web Nginx "Salah Alamat" (Buka Web Teman)** | Nginx *fallback* ke konfigurasi huruf awal alfabet. | Pastikan `proxy_pass` IP benar. Buat *symlink*: `ln -s ... /sites-enabled/`. Akhiri dengan `systemctl reload nginx`. |
| **Apache Error: `404 Not Found`** | Perintah instalasi `sed` dijalankan berulang. | Kembalikan *DocumentRoot* manual ke `/var/www/html/wordpress` di `/etc/apache2/sites-available/wordpress.conf` [cite: 10]. |
| **Tampilan WordPress berantakan (Tanpa CSS)** | *Mixed Content* akibat Proxy HTTPS tapi Apache HTTP. | Buka `wp-config.php`, tambahkan `$_SERVER['HTTPS'] = 'on';`. |
| **Error `400 Bad Request` (Nginx)** | File *Cookie/Cache* browser pengunjung menumpuk. | Buka web di Mode *Incognito/Samaran* atau lakukan *Clear Cookies* di browser. |
| **Tidak bisa Edit/Simpan Artikel WP** | *Bug* Gutenberg block editor terhadang Proxy. | Install dan aktifkan Plugin **Classic Editor** [cite: 9]. |
| **Apache gagal restart** | *Syntax Error* / Typo di file konfigurasi *Virtual Host* [cite: 10]. | Jalankan `sudo apache2ctl configtest` [cite: 10] untuk cek baris error, lalu perbaiki. |
| **`ERR_CONNECTION_TIMED_OUT`** | Firewall UFW memblokir port web [cite: 10]. | `sudo ufw allow 'Apache Full'` [cite: 10] lalu cek `sudo ufw status` [cite: 9]. |
| **`DNS_PROBE_FINISHED_NXDOMAIN`** | Domain lokal belum ter- *mapping* / flush DNS gagal [cite: 10]. | Cek konfigurasi `C:\Windows\System32\drivers\etc\hosts`. Pastikan *save* sebagai "All Files", bukan `hosts.txt` [cite: 10]. |
| **Lupa Password Admin Dashboard WP** | Lupa password *login* ke `/wp-admin` [cite: 10]. | Masuk MySQL: `UPDATE wp_users SET user_pass = MD5('password_baru') WHERE user_login = 'username_kamu';` [cite: 10]. |
