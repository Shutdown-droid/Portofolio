Langkah 1: Konfigurasi Jaringan & Keamanan (AWS VPC & Security Group)
1. Login ke AWS Management Console melalui portal AWS Academy Learner Lab.
2. Buka layanan VPC -> Klik Create VPC -> Pilih VPC and more.
   - Name tag auto-generate: VPC-SMKN2-[NamaSiswa]
   - IPv4 CIDR block: 10.0.0.0/16
   - Number of Availability Zones (AZs): 1
   - Number of Public subnets: 1 (10.0.1.0/24)
   - Number of Private subnets: 0 | NAT Gateways: None
   - Klik Create VPC.

3. Buka menu Security Groups -> Klik Create Security Group.
   - Security Group Name: SG-WordPress-[NamaSiswa]
   - VPC: Pilih VPC-SMKN2-[NamaSiswa]
   - Inbound Rules: Add Rule HTTP (Port 80, Source: 0.0.0.0/0) & SSH (Port 22, Source: 0.0.0.0/0).
   - Klik Create security group.

Langkah 2: Provisioning Virtual Server Amazon EC2
1. Buka EC2 Dashboard -> Klik Launch Instance.
2. Isikan parameter konfigurasi berikut:
   - Name: WordPress-Server-[NamaSiswa]
   - AMI: Amazon Linux 2023 AMI
   - Instance Type: t2.micro / t3.micro
   - Key Pair: Buat Key Pair baru KeyPair-SMKN2-[NamaSiswa] (Unduh & simpan file .pem).
   - Network Settings: Edit -> Pilih VPC-SMKN2, Subnet Public-1, Auto-assign Public IP: Enable, dan Security Group SG-WordPress.
3. Klik Launch Instance dan tunggu hingga status instance 'Running'.

Langkah 3: Instalasi Web Stack LAMP (Linux, Apache, MariaDB, PHP)
1. Hubungkan PC lokal ke instance server via SSH Client:
   ssh -i "KeyPair-SMKN2-[NamaSiswa].pem" ec2-user@<PUBLIC_IP_EC2>
2. Jalankan pembaruan sistem dan install stack LAMP:
   sudo dnf update -y
   sudo dnf install -y httpd mariadb105-server php php-mysqlnd php-gd php-xml php-mbstring
3. Aktifkan dan jalankan service Apache & MariaDB:
   sudo systemctl start httpd && sudo systemctl enable httpd
   sudo systemctl start mariadb && sudo systemctl enable mariadb

Langkah 4: Konfigurasi Database MariaDB/MySQL untuk WordPress
1. Masuk ke console database MariaDB sebagai root:
   sudo mysql -u root
2. Eksekusi perintah SQL berikut untuk membuat database dan pengguna khusus:
   CREATE DATABASE db_wordpress;
   CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'PasswordSMKN2#2026';
   GRANT ALL PRIVILEGES ON db_wordpress.* TO 'wp_user'@'localhost';
   FLUSH PRIVILEGES;
   EXIT;

Langkah 5: Unduh dan Deployment CMS WordPress
1. Unduh source code WordPress versi terbaru dan ekstrak paket:
   cd /tmp && wget https://wordpress.org/latest.tar.gz && tar -xzf latest.tar.gz
2. Salin seluruh file WordPress ke root direktori web server:
   sudo cp -r wordpress/* /var/www/html/
3. Atur hak akses (permission) dan kepemilikan direktori web:
   sudo chown -R apache:apache /var/www/html/
   sudo chmod -R 755 /var/www/html/

Langkah 6: Finalisasi Instalasi WordPress via Web Browser
1. Buka web browser di client, ketikkan alamat Public IP EC2: http://<PUBLIC_IP_EC2>
2. Pilih Bahasa (Bahasa Indonesia / English) -> Klik Lanjutkan.
3. Masukkan rincian koneksi database:
   - Nama Database: db_wordpress | Nama Pengguna: wp_user
   - Sandi: PasswordSMKN2#2026 | Host Database: localhost | Prefiks Tabel: wp_
4. Klik Kirim / Submit -> Klik Jalankan Pemasangan / Run the installation.
5. Lengkapi data situs: Judul Situs, Username Admin, Password, dan Email Siswa -> Klik Install WordPress.

Masukkan Domain di Managament Domain
