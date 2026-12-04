# 📖 Dokumentasi Praktikum Mandiri: Infrastruktur Web & Proxmox VE

**Materi:** Instalasi Proxmox, VM, LAMP Stack, WordPress, Live Migration, dan Nginx Reverse Proxy.

---

## 🌐 1. Parameter Jaringan (Contoh PVE Node 3)
* **Hostname:** `pve-node3.sija.lan`
* **IP Address:** `10.10.10.3`
* **Subnet Mask:** `255.255.255.0 (/24)`
* **Gateway (GW):** `10.10.10.254`
* **DNS:** `10.10.10.254`

---

## ⚙️ 2. TAHAP 1: Instalasi Baremetal Proxmox VE 9
*(Referensi: Lihat Gambar 1-6)*

1. Tancapkan Flashdisk Bootable Proxmox VE 9 pada masing-masing Server Dell R750.
2. Masuk ke **Boot Menu** (Tekan `F11` saat *booting*) dan pilih Flashdisk Bootable.
3. Jalankan *wizard* Install Proxmox VE (Graphical).
4. Atur Target Harddisk (Pilih sistem *storage local RAID* yang tersedia).
5. Konfigurasikan Timezone (**Asia/Jakarta**) dan Password Root Server.
6. Masukkan parameter *Management Network* sesuai alokasi masing-masing node:
   * **Node 1:** Hostname `pve-node1.sija.lan`, IP `10.10.10.1/24`, GW `10.10.10.254`, DNS `10.10.10.254`
   * **Node 2:** Hostname `pve-node2.sija.lan`, IP `10.10.10.2/24`, GW `10.10.10.254`, DNS `10.10.10.254`
   * **Node 3:** Hostname `pve-node3.sija.lan`, IP `10.10.10.3/24`, GW `10.10.10.254`, DNS `10.10.10.254`
7. Lakukan proses instalasi hingga selesai, lalu **Reboot** server.

---

## 💻 3. TAHAP 2: Membuat Virtual Machine (VM)
Masuk ke Web GUI Proxmox, klik kanan pada Node lalu pilih **Create VM**.

* **TAB General** ➔ Node: *(menyesuaikan)* | VM ID: *(menyesuaikan)* | Name: *(menyesuaikan)*
* **TAB OS** ➔ Storage: `local` | ISO image: `ubuntu-22.04`
* **TAB System** ➔ Standard / *(Lihat Gambar 9)*
* **TAB Disk** ➔ Standard / *(Lihat Gambar 10)*
* **TAB CPU** ➔ Sockets: `1` | Cores: `3`
* **TAB Memory** ➔ Memory: `4096 MB`
* **TAB Network** ➔ Standard / *(Lihat Gambar 13)*

Klik **Confirm**, lalu **OK**. Jalankan VM dan selesaikan instalasi OS Ubuntu Server.

### Konfigurasi Awal VM (Cek Internet & Pasang SSH)
Setelah Ubuntu terinstal, login ke console VM dan jalankan perintah berikut:

```bash
# Cek Koneksi Internet
ping google.com
ping 8.8.8.8

# Instalasi SSH Server
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
```

> 💡 **Penting:** Buka CMD di laptop *client*, lalu *remote* VM menggunakan `ssh k31@10.10.10.31` (Jangan menggunakan `root@`).

---

## 🛠️ 4. TAHAP 3: Instalasi LAMP Stack & WordPress

### A. Instalasi Apache, MySQL, dan PHP
```bash
# 1. Update Repository & Instalasi Apache
sudo apt update
sudo apt install apache2 -y
sudo systemctl status apache2

# 2. Instalasi MySQL Server
sudo apt install mysql-server -y
sudo systemctl status mysql
sudo mysql_secure_installation

# 3. Instalasi PHP & Modul pendukung
sudo apt install php libapache2-mod-php php-mysql -y
php -v
```

### B. Konfigurasi Database WordPress
Masuk ke MySQL dengan perintah:
```bash
sudo mysql
```
Jalankan perintah SQL ini di dalam MySQL:
```sql
CREATE DATABASE wordpress_db;
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'rahasia123';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wp_user'@'localhost';
FLUSH PRIVILEGES;
exit;
```

### C. Mengunduh & Menyiapkan WordPress
```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzvf latest.tar.gz
sudo mv wordpress /var/www/html/

# Mengatur Hak Akses (Permissions)
sudo chown -R www-data:www-data /var/www/html/wordpress
sudo chmod -R 755 /var/www/html/wordpress
```

### D. Konfigurasi Apache untuk WordPress
**1. Mengarahkan tampilan utama web ke WordPress**
```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```
*Ubah DocumentRoot menjadi:* `DocumentRoot /var/www/html/wordpress`

**2. Konfigurasi URL Dinamis WordPress**
```bash
sudo nano /var/www/html/wordpress/wp-config.php
```
*Tambahkan kode ini di baris paling atas (setelah `<?php`):*
```php
define('WP_SITEURL', 'http://' . $_SERVER['HTTP_HOST']);
define('WP_HOME', 'http://' . $_SERVER['HTTP_HOST']);
```

**3. Konfigurasi File `.htaccess`**
```bash
sudo nano /var/www/html/wordpress/.htaccess
```
*Masukkan kode berikut:*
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

**4. Terapkan hak akses dan restart Apache**
```bash
sudo chown www-data:www-data /var/www/html/wordpress/.htaccess
sudo systemctl restart apache2
```

### E. Instalasi via Web Browser & Fix Error Simpan
1. Buka `http://10.10.10.31` di browser.
2. Pilih Bahasa (English / Indonesia) > **Continue** > **Let's go**.
3. Isi detail *database*:
   * **Database Name:** `wordpress_db`
   * **Username:** `wp_user` (Sesuai yang diatur di MySQL)
   * **Password:** `rahasia123`
   * **Database Host:** `localhost`
   * **Table Prefix:** `wp_`
4. Klik **Submit > Run the installation** dan buat akun Dashboard WP *(Lihat Gambar 36)*.

**Cara Memperbaiki Error Saat Menyimpan Postingan:**
1. Di menu kiri Dashboard WordPress, klik **Plugins > Add New Plugin**.
2. Cari: **Classic Editor**.
3. Klik **Install Now**, lalu **Activate**.
4. Buka Postingan > Semua Postingan > Edit artikel dan simpan. Masalah teratasi!

### F. Manajemen Firewall UFW (Opsional)
```bash
sudo ufw allow OpenSSH       # Mencegah terputus dari SSH
sudo ufw allow in "Apache"   # Membuka port 80 untuk Web
sudo ufw enable              # Mengaktifkan firewall
sudo ufw status              # Cek status
```

---

## 🔄 5. TAHAP 4: Live Migration VM

**1. Ping Test (Jalankan di CMD Client):**
```bash
ping 10.10.10.31 -t
```

**2. Eksekusi Migrasi di Web GUI Proxmox:**
1. Login Web GUI Proxmox (`https://10.10.10.1:8006`).
2. Klik VM yang akan dimigrasi pada panel kiri.
3. Masuk ke menu **Hardware**.
4. Klik ganda CD/DVD Drive > klik **Edit** > ubah menjadi **Do not use any media** > **OK**.
5. Masih di Hardware, klik Hard disk (Scsi0).
6. Di bagian atas, klik dropdown **Disk Action > Move Storage**.
7. Pilih Target Storage ke direktori NAS (misal: `NAS-SHARED-STORAGE`).
8. Centang kotak **Delete source disk** > klik **Move Disk**.
9. Pada panel kiri, klik kanan pada VM Anda > pilih **Migrate**.
10. Pilih Target Node (misal: `pve-node2`).
11. Pastikan kotak opsi **Online** dicentang (agar VM tidak mati/terkunci).
12. Klik **Migrate** dan tunggu sampai muncul tulisan `TASK OK`.

---

## 🔀 6. TAHAP 5: Konfigurasi Nginx Reverse Proxy (LXC)

### A. Siapkan Template & Buat Container
1. Buka Proxmox > Pilih storage local > CT Templates > Templates.
2. Cari dan unduh `ubuntu-22.04-standard`. Tunggu hingga `TASK OK`.
3. Klik tombol **Create CT**:
   * **TAB General:** Hostname: `Reverse-Proxy` | Password: *(bebas)*
   * **TAB Template:** Storage: `local` | Template: *(Pilih Ubuntu 22.04 yang baru diunduh)*
   * **TAB Disk:** Storage: `NAS-SHARED-STORAGE` | Disk: `8 GB`
   * **TAB CPU & Memory:** Cores: `1-2` | Memory: `512-1024 MB`
   * **TAB Network:** IPv4/CIDR: `10.10.10.6/24` | Gateway: `10.10.10.254`
   * **TAB DNS:** Kosongkan
4. Klik **Next > Confirm >** Centang **Start after created > Finish**.

### B. Instalasi & Konfigurasi Nginx
Buka menu Console pada Container tersebut, login dengan user `root` dan password yang baru dibuat.
```bash
apt update
apt install nginx -y

# Buka file konfigurasi default Nginx
nano /etc/nginx/sites-available/default
```

*(Hapus semua isi bawaannya menggunakan `Ctrl+K`, lalu masukkan baris kode di bawah ini):*
```nginx
server {
    listen 80;
    server_name 4rsadject.my.id;

    location / {
        proxy_pass http://10.10.10.31;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Simpan file (`Ctrl+O`, `Enter`, `Ctrl+X`), lalu uji dan restart Nginx:
```bash
nginx -t
systemctl restart nginx
```
**Pengujian Akhir:** Buka browser dan akses `http://10.10.10.6`.