## 👥 FASE 0.5: Pembuatan User Spesifik & Konfigurasi RDP
*(Selesaikan tahap ini jika soal LKS secara spesifik meminta pembuatan user tertentu dan mengaktifkan akses Remote Desktop sebelum dilakukan Hardening).*

### 🛠️ 1. Pembuatan User Baru (Active Directory)
Di lingkungan Domain, pembuatan *user* tidak lagi melalui *Computer Management*, melainkan lewat *Active Directory*.
1. Buka **Active Directory Users and Computers** (`dsa.msc`).
2. Rentangkan nama domain kamu (misal: `lks.local`), lalu klik kanan pada folder **Users**.
3. Pilih **New** > **User**.
4. Isi kolom *First name* dan *User logon name* sesuai permintaan soal (Misalnya: `PesertaLKS`). Klik **Next**.
5. Masukkan kata sandi (Pastikan memenuhi syarat kompleksitas: huruf besar, kecil, angka, dan simbol).
6. Hilangkan centang pada *User must change password at next logon*, lalu centang **Password never expires** (agar tidak repot saat lomba). Klik **Next** lalu **Finish**.

### 🛠️ 2. Mengaktifkan Layanan RDP (Remote Desktop)
Secara *default*, Windows Server memblokir akses RDP dari luar.
1. Buka kotak *Run* (Win + R), ketik `sysdm.cpl` lalu tekan Enter (Ini akan membuka *System Properties*).
2. Pergi ke tab **Remote** di sebelah paling kanan.
3. Pada bagian *Remote Desktop*, pilih **Allow remote connections to this computer**.
4. Biarkan centang pada *Allow connections only from computers running Remote Desktop with NLA* (Network Level Authentication) demi keamanan.
5. Jika ada peringatan *Firewall Exception*, klik **OK**.

### 🛠️ 3. Memberikan Izin Akses RDP ke User Spesifik
Jika juri meminta *user* biasa (bukan Admin) untuk bisa melakukan RDP, kamu harus memasukkannya ke grup khusus.
1. Masih di tab **Remote** (jendela `sysdm.cpl`), klik tombol **Select Users...**
2. Klik **Add...**
3. Ketikkan nama *user* yang baru saja kamu buat (misal: `PesertaLKS`), lalu klik **Check Names** (nama akan tergaris bawah jika benar). Klik **OK** dan **OK** lagi untuk menyimpan.
4. *(Catatan Hardening)*: Jika soal mewajibkan user ini untuk RDP, maka saat kamu melakukan FASE 3 (GPO User Rights Assignment), pada bagian `Allow log on through Remote Desktop Services`, kamu harus memastikan grup **Remote Desktop Users** juga ikut dimasukkan selain grup `Administrators`.

### 🧪 Langkah Uji Coba (Verifikasi RDP):
* Nyalakan *Virtual Machine* Windows 10 (Client).
* Buka aplikasi **Remote Desktop Connection** (`mstsc.exe`).
* Masukkan IP Address Windows Server.
* Saat ditanya kredensial, *login* menggunakan akun yang baru dibuat dengan format domain: `lks.local\PesertaLKS`.
* Jika berhasil masuk dan melihat layar *desktop* server, konfigurasi RDP sukses!

# ⚙️ FASE 0: Persiapan Sistem & Promosi Domain Controller (Prasyarat Wajib)

Sebelum melakukan *hardening* tingkat lanjut, Windows Server 2022 harus dinaikkan pangkatnya (*Promote*) dari *Stand-alone Server* menjadi **Domain Controller (DC)**. 

*(Catatan: Jika server belum di-promote, manajemen *user* dilakukan melalui `compmgmt.msc` dan pengaturan kebijakan melalui `secpol.msc` di tingkat lokal).*

---

## Tahap A: Persiapan Konfigurasi Jaringan (Wajib)
Server DC wajib memiliki IP Address statis sebelum instalasi *Active Directory* dimulai.

1. Buka jendela *Run* (Win + R) lalu ketikkan `ncpa.cpl` untuk membuka pengaturan jaringan.
2. Klik kanan pada *adapter* jaringan yang aktif > **Properties** > **IPv4** > **Properties**.
3. Atur **IP Address** secara manual (misalnya: `192.168.10.1`).
4. Pada bagian **DNS Server**, isi dengan IP server itu sendiri (misalnya: `192.168.10.1` atau `127.0.0.1`).
5. Klik **OK** dan simpan pengaturan.

---

## Tahap B: Instalasi Role AD DS (Active Directory Domain Services)

1. Buka **Server Manager** (melalui menu Start).
2. Di dasbor utama, klik **Add roles and features**.
3. Klik **Next** sampai di bagian *Installation Type*, pastikan memilih **Role-based or feature-based installation**, lalu klik **Next**.
4. Di bagian *Server Selection*, biarkan pilihan *default* (server kamu terpilih), klik **Next**.
5. Di bagian *Server Roles*, centang kotak **Active Directory Domain Services**.
6. Akan muncul *pop-up* konfirmasi, klik tombol **Add Features**, lalu klik **Next**.
7. Terus klik **Next** sampai muncul tombol **Install**. Klik **Install** dan tunggu hingga *bar* proses instalasi selesai.

---

## Tahap C: Proses Promote (Menaikkan Pangkat Server)

1. Setelah instalasi selesai, perhatikan ikon **Bendera Kuning** (Peringatan) di pojok kanan atas Server Manager. Klik ikon bendera tersebut.
2. Klik tautan teks berwarna biru: **"Promote this server to a domain controller"**.
3. Pada jendela *Deployment Operation*, pilih **Add a new forest** (karena ini adalah server pertama di jaringan LKS).
4. **Root domain name:** Masukkan nama domain kompetisi (Misalnya: `lks.local` atau `axiom.net`). Klik **Next**.
5. **Domain Controller Options:** 
   * Biarkan centang **DNS** dan **GC** (*Global Catalog*) menyala.
   * Masukkan **DSRM Password** (Gunakan sandi kompleks, misal: `P@ssw0rdLKS2026!`). Klik **Next**.
6. **DNS Options:** Abaikan pesan peringatan yang muncul, klik **Next**.
7. **Additional Options:** Nama *NetBIOS* akan terisi otomatis (misal: `LKS`). Biarkan saja, klik **Next**.
8. **Paths:** Biarkan direktori *default* (Folder NTDS dan SYSVOL). Klik **Next**.
9. **Prerequisites Check:** Sistem akan mengecek kesiapan server. Jika muncul centang hijau bertuliskan *"All prerequisite checks passed successfully"*, klik **Install**.

*(Catatan: Server akan otomatis melakukan **Restart** setelah instalasi selesai).*

---

## Tahap D: Verifikasi Pasca-Restart

1. Saat server menyala kembali, perhatikan tampilan *login* yang berubah. Kamu tidak lagi masuk sebagai admin lokal.
2. Format *login* akan berubah menjadi mode domain: `NAMADOMAIN\Administrator` (Contoh: `LKS\Administrator`).
3. **Status:** Server kini resmi menjadi **Domain Controller**. 
4. Aplikasi manajemen tingkat lanjut seperti **Active Directory Users and Computers** (`dsa.msc`) dan **Group Policy Management** (`gpmc.msc`) kini sudah terinstal dan siap digunakan untuk FASE 1.

# 🛡️ Master Document: Windows Server 2022 Hardening (Active Directory)
**Standar:** CIS Windows Server 2022 Benchmark v3.0 & NIST SP 800-53
**Kesesuaian Silabus LKS 2026:** PAM | Basic AD Configurations | GPO AD Policy | Network Service | AV | Logging

Dokumen ini adalah Prosedur Operasional Standar (SOP) untuk mengamankan **Windows Server 2022** yang bertindak sebagai *Domain Controller* (DC). Konfigurasi ini menutup celah pergerakan lateral, eksploitasi layanan bawaan, dan mengamankan jantung infrastruktur Active Directory.

---

## FASE 1: Privileged Access Management (PAM) di AD
*Tujuan: Melindungi akun "Dewa" (Domain Admin) dari serangan Brute-Force dan Pass-the-Hash.*

### 🛠️ Langkah Konfigurasi:
1. **Amankan Akun Bawaan Kritis (`dsa.msc`):**
   * Buka **Active Directory Users and Computers**.
   * Buka folder **Users**. Klik kanan akun `Administrator` bawaan > **Rename** (Ubah menjadi nama yang mengecoh, misal: `SVC_SystemRoot`).
   * Klik kanan pada akun tersebut > **Properties** > tab **Account** > Centang **Account is sensitive and cannot be delegated** (Mencegah pencurian token).
   * Pastikan akun `Guest` di level Domain berstatus *Disabled*.
2. **Implementasi Tiering Sederhana:**
   * Buat akun baru khusus untuk administrasi (misal: `Admin_Arsad`).
   * Masukkan akun tersebut ke grup `Domain Admins`.
   * **Aturan Emas:** Jangan pernah menggunakan akun *Domain Admin* ini untuk masuk (*login*) ke komputer *client* (Windows 10). Gunakan hanya di *Domain Controller*.

### 🧪 Langkah Uji Coba (Verifikasi):
* Di komputer *client* Windows 10, buka CMD dan jalankan: `net user Administrator /domain`. Sistem harus merespons bahwa nama pengguna tidak ditemukan (karena sudah diganti namanya).

---

## FASE 2: GPO AD Policy (Password & Lockout)
*Tujuan: Memaksakan aturan kata sandi anti-kamus ke seluruh komputer di bawah naungan Domain.*

### 🛠️ Langkah Konfigurasi:
Buka **Group Policy Management** (`gpmc.msc`), rentangkan nama domainmu, klik kanan pada **Default Domain Policy**, lalu pilih **Edit**.

1. **Domain Password Policy:**
   * Navigasi: **Computer Configuration** > **Policies** > **Windows Settings** > **Security Settings** > **Account Policies** > **Password Policy**.
   * `Enforce password history`: **24 passwords remembered**
   * `Maximum password age`: **60 days**
   * `Minimum password length`: **14 characters**
   * `Password must meet complexity requirements`: **Enabled**
   * `Store passwords using reversible encryption`: **Disabled** (Wajib!)
2. **Domain Lockout Policy:**
   * Navigasi ke **Account Lockout Policy** di hierarki yang sama.
   * `Account lockout threshold`: **3 invalid logon attempts**
   * `Account lockout duration`: **30 minutes**
   * `Reset account lockout counter after`: **30 minutes**

### 🧪 Langkah Uji Coba (Verifikasi):
* Di CMD Server, paksa pembaruan GPO: `gpupdate /force`.
* Ketik `net accounts`. Verifikasi bahwa parameter panjang sandi (14) dan batas *lockout* (3) sudah sesuai dengan layar *output*.

---

## FASE 3: Basic Security Configurations on AD (Hak Eksekusi)
*Tujuan: Memastikan server AD tidak bisa diakses, diremote, atau dimatikan oleh user biasa.*

### 🛠️ Langkah Konfigurasi:
Kembali ke `gpmc.msc`, rentangkan folder **Domain Controllers**, klik kanan pada **Default Domain Controllers Policy**, lalu pilih **Edit**.

1. **User Rights Assignment (Pembatasan Akses DC):**
   * Navigasi: **Computer Configuration** > **Policies** > **Windows Settings** > **Security Settings** > **Local Policies** > **User Rights Assignment**.
   * `Allow log on locally`: Hapus `Print Operators`, `Server Operators`, `Account Operators`. **Sisakan hanya `Administrators`**.
   * `Allow log on through Remote Desktop Services`: **Pastikan HANYA `Administrators`**.
   * `Shut down the system`: **Pastikan HANYA `Administrators`**.
   * `Enable computer and user accounts to be trusted for delegation`: Hapus semua, jangan biarkan ada entitas di sini jika tidak diperlukan (Celah Kerberoasting).

### 🧪 Langkah Uji Coba (Verifikasi):
* Gunakan komputer Windows 10. Buka *Remote Desktop Connection* (RDP).
* Masukkan IP Windows Server 2022 dan coba *login* menggunakan akun *Standard User* (Bukan Admin). Akses RDP ke Server akan ditolak mentah-mentah.

---

## FASE 4: Network Service Security & Kriptografi
*Tujuan: Membunuh celah PrintNightmare dan memastikan komunikasi di jaringan selalu dienkripsi.*

### 🛠️ Langkah Konfigurasi:
Masih di **Default Domain Controllers Policy**:

1. **Wajibkan Enkripsi SMB (Mencegah SMB Relay Attack):**
   * Navigasi: **Security Settings** > **Local Policies** > **Security Options**.
   * Cari `Microsoft network server: Digitally sign communications (always)` > **Enabled**.
2. **Wajibkan Enkripsi LDAP (LDAPS):**
   * Cari `Domain controller: LDAP server signing requirements` > **Require signing**.
3. **Membunuh PrintNightmare (Sangat Krusial di Windows Server):**
   * Buka `services.msc` di Server.
   * Cari layanan `Print Spooler`.
   * Klik kanan > **Properties** > Ubah *Startup type* menjadi **Disabled** dan klik **Stop**. *(DC tidak boleh merangkap sebagai Print Server)*.
4. **Firewall Strict Mode (`wf.msc`):**
   * Buka **Windows Defender Firewall with Advanced Security**.
   * Pada level **Domain Profile**, pastikan *Inbound connections* berstatus **Block (default)** dan *Outbound connections* berstatus **Allow (default)**.

### 🧪 Langkah Uji Coba (Verifikasi):
* Jalankan perintah ini di PowerShell Server untuk memeriksa layanan Spooler:
  `Get-Service -Name Spooler`. Status wajib menunjukkan `Stopped`.

---

## FASE 5: AV (Antivirus) & Defender Hardening
*Tujuan: Memastikan Windows Defender tidak bisa dilumpuhkan oleh script atau peretas.*

### 🛠️ Langkah Konfigurasi:
1. **Aktifkan Tamper Protection:**
   * Buka **Windows Security** > **Virus & threat protection** > **Manage settings**.
   * Aktifkan tuas **Tamper Protection**.
2. **GPO Defender (Opsional tapi disarankan):**
   * Di GPO (`gpmc.msc`), navigasi ke: **Computer Configuration** > **Administrative Templates** > **Windows Components** > **Microsoft Defender Antivirus**.
   * Pastikan parameter `Turn off Microsoft Defender Antivirus` berstatus **Disabled** (Artinya: Dilarang mematikan antivirus).

### 🧪 Langkah Uji Coba (Verifikasi):
* Buka PowerShell sebagai Admin, jalankan: 
  `Set-MpPreference -DisableRealtimeMonitoring $true`
* Sistem akan memblokir eksekusi ini karena Tamper Protection menolak perubahan konfigurasi AV dari baris perintah.

---

## FASE 6: Logging & Auditing (Forensic Readiness)
*Tujuan: Mendeteksi pergerakan peretas yang mencoba membuat akun siluman atau mengeksekusi malware.*

### 🛠️ Langkah Konfigurasi:
Kembali edit **Default Domain Policy** di `gpmc.msc`:

1. **Aktifkan Advanced Audit Policy Terpusat:**
   * Navigasi: **Computer Configuration** > **Policies** > **Windows Settings** > **Security Settings** > **Advanced Audit Policy Configuration** > **Audit Policies**.
2. **Konfigurasi Target Log:**
   * **Logon/Logoff:** Buka `Audit Logon` > Centang **Success** & **Failure**.
   * **Account Management (Krusial):** Buka `Audit User Account Management` > Centang **Success** & **Failure**. (Ini akan memicu alarm jika ada yang membuat/menghapus akun AD).
   * **Detailed Tracking:** Buka `Audit Process Creation` > Centang **Success**.
3. **Rekam Jejak Teks Perintah (Command Line Logging):**
   * Navigasi ke: **Computer Configuration** > **Administrative Templates** > **System** > **Audit Process Creation**.
   * Aktifkan **Include command line in process creation events**. (Perintah PowerShell jahat akan terekam seutuhnya).

### 🧪 Langkah Uji Coba (Verifikasi):
* Buka *Active Directory Users and Computers* dan buat satu *user* baru acak (misal: `HackerTest`).
* Buka **Event Viewer** (`eventvwr.msc`) > **Windows Logs** > **Security**.
* Cari Event ID **4720**. Kamu akan menemukan log forensik lengkap yang mencatat bahwa akun `HackerTest` baru saja dibuat, siapa yang membuatnya, dan kapan.