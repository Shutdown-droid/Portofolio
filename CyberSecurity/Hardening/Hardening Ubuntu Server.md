Markdown
# 🛡️ Master Document: Ubuntu Server 24.04 LTS Hardening
**Standar:** CIS Ubuntu 24.04 LTS Benchmark v1.0 & NIST SP 800-53
**Kesesuaian Silabus LKS 2026:** PAM | Dangerous Services | Misconfigurations | Network Security | Logging

Dokumen ini adalah Prosedur Operasional Standar (SOP) modern khusus untuk **Ubuntu Server 24.04 LTS**. Konfigurasi dirancang menggunakan pendekatan direktori *drop-in* (`.d`) agar aturan tidak tertimpa saat sistem melakukan pembaruan.

---

## FASE 1: Privileged Access Management (PAM) & SSH Security
*Ubuntu 24.04 membaca konfigurasi SSH dari `/etc/ssh/sshd_config.d/`. Kita akan membuat file konfigurasi kustom agar menjadi prioritas tertinggi.*

### 🛠️ Langkah Konfigurasi:
**A. Pengerasan SSH:**
1. Buat file konfigurasi khusus keamanan: 
   ```bash
   sudo nano /etc/ssh/sshd_config.d/99-lks-hardening.conf
Masukkan parameter berikut:

Bash
Port 2222
PermitRootLogin no
PasswordAuthentication no
PermitEmptyPasswords no
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 0
X11Forwarding no
AllowTcpForwarding no
Terapkan konfigurasi: sudo systemctl restart ssh

B. Penguncian Akun (PAM Faillock):

Instal modul PAM modern: sudo apt install libpam-faillock

Aktifkan modul secara resmi di Ubuntu:

Bash
sudo pam-auth-update --enable faillock
Edit parameter spesifiknya di sudo nano /etc/security/faillock.conf:

Bash
deny = 3
unlock_time = 1800
even_deny_root
🧪 Langkah Uji Coba (Verifikasi):
SSH: Jalankan ssh root@localhost -p 2222. Akses wajib langsung terputus dengan Permission denied (publickey).

Faillock: Gunakan faillock --user [nama_user] untuk melihat status penguncian setelah melakukan 4 kali percobaan login gagal.

FASE 2: Common Misconfigurations (Sistem File & Hak Akses)
Di Ubuntu 24.04, pengamanan folder /tmp dan manajemen hak istimewa SUID adalah langkah krusial untuk mencegah Privilege Escalation.

🛠️ Langkah Konfigurasi:
A. Pengamanan Direktori /tmp (Mencegah Eksekusi Malware):

Ubuntu modern terkadang menggunakan systemd mount. Kita pastikan keamanannya via fstab:

Bash
sudo nano /etc/fstab
Tambahkan baris berikut di bagian paling bawah:

Plaintext
tmpfs /tmp tmpfs defaults,rw,nosuid,nodev,noexec,relatime 0 0
tmpfs /var/tmp tmpfs defaults,rw,nosuid,nodev,noexec,relatime 0 0
Terapkan tanpa reboot: sudo mount -a (atau sudo systemctl daemon-reload && sudo mount -o remount /tmp).

B. Razia Hak Akses SUID & Akun Root Siluman:

Temukan binary yang berpotensi menjadi celah (SUID):

Bash
sudo find / -perm -4000 -type f 2>/dev/null
Cabut hak SUID pada tools yang tidak seharusnya dimiliki user biasa (contoh: kompilator atau editor teks):

Bash
sudo chmod -s /usr/bin/pkexec   # (Contoh jika tidak dipakai)
sudo chmod -s /usr/bin/vim
Pastikan HANYA root yang memiliki UID 0:

Bash
awk -F: '($3 == "0") {print}' /etc/passwd
🧪 Langkah Uji Coba (Verifikasi):
Buat file eksekusi di /tmp: echo 'echo "Test"' > /tmp/test.sh && chmod +x /tmp/test.sh.

Eksekusi file tersebut: /tmp/test.sh. Sistem Ubuntu 24.04 harus menolak eksekusi dengan pesan Permission denied.

FASE 3: Dangerous / Exposed Services
Menutup pintu belakang dan memusnahkan layanan bawaan yang sudah tidak memenuhi standar kriptografi modern.

🛠️ Langkah Konfigurasi:
Hapus paket tidak aman secara permanen (purge):

Bash
sudo apt-get purge telnetd ftp rsh-server rsh-client nis rpcbind
sudo apt-get autoremove --purge
Periksa layanan yang bersembunyi (Listening Ports):

Bash
sudo ss -tulpn
Jika ada layanan tidak penting (misalnya cups atau avahi-daemon pada server), matikan secara permanen:

Bash
sudo systemctl disable --now cups avahi-daemon
🧪 Langkah Uji Coba (Verifikasi):
Eksekusi sudo ss -tulpn lagi. Daftar port harus benar-benar bersih dan hanya menampilkan layanan krusial (seperti port 2222 untuk SSH dan port layanan yang memang sedang dilombakan).

FASE 4: Network Service Security (UFW & Sysctl.d)
Praktik terbaik di Ubuntu 24.04 adalah meletakkan parameter kernel di /etc/sysctl.d/ alih-alih mengedit /etc/sysctl.conf secara langsung.

🛠️ Langkah Konfigurasi:
A. Konfigurasi Firewall (UFW):

Atur kebijakan Strict:

Bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp
sudo ufw enable
B. Pengerasan Kernel Network (Anti-DoS & Spoofing):

Buat file konfigurasi kernel khusus:

Bash
sudo nano /etc/sysctl.d/99-network-security.conf
Tempelkan parameter standar CIS:

Ini, TOML
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
Terapkan konfigurasi: sudo sysctl --system

🧪 Langkah Uji Coba (Verifikasi):
Periksa status mitigasi IP Spoofing dengan menjalankan cat /proc/sys/net/ipv4/conf/all/rp_filter. Hasilnya harus mengembalikan angka 1.

Cek status UFW dengan sudo ufw status verbose.

FASE 5: Logging & Auditing (AppArmor & Auditd)
Ubuntu 24.04 memiliki integrasi ketat dengan AppArmor. Pastikan fitur ini aktif bersamaan dengan Auditd.

🛠️ Langkah Konfigurasi:
Pastikan AppArmor Aktif (Bawaan Ubuntu):

Bash
sudo apt install apparmor-utils
sudo aa-status
(Pastikan output menunjukkan status "enabled").

Instalasi Auditd:

Bash
sudo apt install auditd audispd-plugins
sudo systemctl enable --now auditd
Aturan Forensik Kustom:
Buka sudo nano /etc/audit/rules.d/99-lks.rules dan tambahkan:

Bash
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k priv_escalation
-a always,exit -F arch=b64 -S execve -C uid!=euid -F euid=0 -k elevated_commands
Muat ulang aturan: sudo augenrules --load

🧪 Langkah Uji Coba (Verifikasi):
Eksekusi sudo tail -n 20 /var/log/audit/audit.log. Kamu harus melihat log yang mencatat aktivitas daemon secara langsung.

Lakukan perubahan kecil pada /etc/passwd (misal menambah spasi di akhir lalu save), kemudian jalankan sudo aureport -k. Tindakanmu akan terekam dengan kunci identity.


Dengan menggunakan format *drop-in directory* (`.d`), *script* ini jauh lebih elegan dan tahan peluru terhadap pembaruan sistem yang mungkin dijalankan oleh juri secara diam-diam. Siap di-*commit* untuk menjadi senjata andalan di LKS! Ada bagian konfigurasi spesifik Ubuntu ini yang ingin kita diskusikan lebih dalam?