# 📄 LEMBAR KERJA PESERTA DIDIK (LKPD)
**Mata Pelajaran:** Platform as a Service (Komputasi Awam)  
**Topik:** Deployment WordPress di Proxmox LXC dengan Reverse Proxy & Domain  
**Alokasi Waktu:** 4 JP (10 x 45 Menit)  

---

## 👤 IDENTITAS SISWA
* **Nama Siswa:** Arsad Azami Nursamal
* **Kelas / No. Absen:** XII SIJA 2 / 05
* **IP Container (LXC):** `10.10.10.205`

---

## 🎯 A. TUJUAN PEMBELAJARAN
1. Siswa mampu membuat LXC Container Ubuntu 24.04 pada cluster Proxmox VE.
2. Siswa mampu mengonfigurasi Web Server LAMP (Linux, Apache, MySQL/MariaDB, PHP) pada Ubuntu 24.04.
3. Siswa mampu melakukan instalasi dan konfigurasi CMS WordPress hingga siap diakses.
4. Siswa mampu mendaftarkan domain gratis pada portal sekolah dan mengarahkan DNS record ke Reverse Proxy `103.210.35.186`.

---

## 🧰 B. ALAT DAN BAHAN
* PC / Laptop Klien terkoneksi Jaringan Lab
* Browser (Chrome / Firefox)
* Web Portal Proxmox VE Cluster (`https://10.10.10.1:8006`)
* Portal Domain Sekolah (`https://domain.smk2-yk.sch.id/`)

---

## 🛠️ C. LANGKAH KERJA

### 1. Pembuatan LXC Container di Proxmox VE
*Wajib menggunakan ID CT sesuai Nomor Absen (Contoh: Absen 05 → ID: 205).*
1. Akses Proxmox VE di browser melalui IP cluster `https://10.10.10.1:8006`.
2. Klik tombol **Create CT** pada pojok kanan atas.
3. Masukkan **CT ID**: `205` dan **Hostname**: `wp-arsad-05`. Set *Password* root.
4. Pada tab **Template**, pilih `ubuntu-24.04-standard`.
5. Pada tab **Disks**, alokasikan Disk minimum `20 GB` (Storage: `local-lvm`).
6. Pada tab **CPU & Memory**, alokasikan `4` Core CPU dan Memory `4096 MB` (serta Swap `4096 MB`).
7. Pada tab **Network**, isi IP Static: `10.10.10.205/24` dan Gateway: `10.10.10.254`.
8. Selesaikan *wizard*, lalu **Start** CT tersebut dan buka menu **Console**.

### 2. Instalasi Stack LAMP pada Ubuntu 24.04
*Jalankan perintah di dalam terminal console LXC.*

**Update repository dan paket sistem:**
```bash
apt update && apt upgrade -y
```

**Install Apache, MariaDB, PHP, dan modul pendukung WordPress:**
```bash
apt install apache2 mariadb-server php php-mysql libapache2-mod-php php-cli php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip -y
```

**Aktifkan modul Apache rewrite dan restart service:**
```bash
a2enmod rewrite
systemctl restart apache2
```

### 3. Konfigurasi Database MySQL/MariaDB
*Membuat database dan user khusus WordPress.*

**Masuk ke prompt MariaDB:**
```bash
mysql -u root -p
```

**Jalankan perintah SQL berikut secara berurutan:**
```sql
CREATE DATABASE db_wordpress;
CREATE USER 'user_wp'@'localhost' IDENTIFIED BY 'PasswordSiswa123!';
GRANT ALL PRIVILEGES ON db_wordpress.* TO 'user_wp'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 4. Instalasi & Konfigurasi WordPress
*Download source code resmi dan set permission.*

**Unduh dan ekstrak installer WordPress:**
```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzvf latest.tar.gz
cp -r wordpress/* /var/www/html/
```

**Atur hak akses direktori web:**
```bash
chown -R www-data:www-data /var/www/html/
chmod -R 755 /var/www/html/
```
*Buka browser dan akses IP LXC (`http://10.10.10.205`) untuk melengkapi instalasi GUI WordPress (Database: `db_wordpress`, User: `user_wp`, Password: `PasswordSiswa123!`).*

### 5. Registrasi Domain & Konfigurasi Reverse Proxy
*Mapping domain ke public IP Reverse Proxy.*
1. Buka browser dan akses portal: `https://domain.smk2-yk.sch.id/`.
2. Daftarkan nama domain baru sesuai format: `namasiswa-absen.smk2-yk.sch.id` (Contoh: `arsad-05.smk2-yk.sch.id`).
3. Pada pengaturan **DNS Management / Record**, isi:
   * **Type:** `A Record`
   * **Name / Host:** `@` atau `namasiswa-absen`
   * **Target / IP Address:** `103.210.35.186` (IP Reverse Proxy)
4. Simpan konfigurasi dan laporkan domain serta IP LXC lokal (`10.10.10.205`) ke Guru/Administrator untuk dipetakan (*mapping*) pada Reverse Proxy Nginx/HAProxy.

---

## 📊 D. HASIL PENGUJIAN & UJI AKSES

| No | Parameter Pengujian | URL / Detail Akses | Status (Berhasil/Gagal) | Catatan |
| :---: | :--- | :--- | :---: | :--- |
| **1** | Akses Terminal LXC Ubuntu 24.04 | IP LXC `10.10.10.205` | Berhasil | Login root via Console Proxmox |
| **2** | Tes Halaman Default Apache | `http://10.10.10.205` | Berhasil | Halaman default Apache tampil normal |
| **3** | Akses Dashboard Admin WordPress | `http://10.10.10.205/wp-admin` | Berhasil | Instalasi GUI via IP lokal sukses |
| **4** | Pendaftaran Domain Sekolah | `4rsadject.my.id` | Berhasil | Terdaftar di portal domain sekolah |
| **5** | Akses Website via Domain Publik | `https://4rsadject.my.id` | Berhasil | Diakses publik dengan SSL aktif |

---

## 📝 E. EVALUASI & ANALISIS TROUBLESHOOTING

**1. Jika website WordPress yang diakses melalui domain mengalami redirect loop atau tampilan CSS berantakan setelah ditaruh di belakang Reverse Proxy, baris konfigurasi apa yang perlu ditambahkan pada file `wp-config.php`?**

> **Jawaban Siswa:**  
> Perlu ditambahkan baris konfigurasi berikut di dalam file `wp-config.php` untuk mengatasi masalah *Mixed Content* dan *redirect loop*:  
> ```php
> $_SERVER['HTTPS'] = 'on';
> define('WP_SITEURL', 'http://' . $_SERVER['HTTP_HOST']);
> define('WP_HOME', 'http://' . $_SERVER['HTTP_HOST']);
> ```

**2. Tuliskan perintah CLI untuk melakukan pengecekan status service Apache dan MariaDB di Ubuntu 24.04!**

> **Jawaban Siswa:**  
> ```bash
> systemctl status apache2
> systemctl status mariadb
> ```