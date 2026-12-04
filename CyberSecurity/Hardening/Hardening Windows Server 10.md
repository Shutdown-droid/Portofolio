Markdown
# 🛡️ Master Document: Windows Server & Active Directory Hardening
**Standar:** CIS Windows Server Benchmarks & Microsoft Tiered Administration
**Kesesuaian Silabus LKS 2026:** PAM | Basic Security Configurations on Active Directory | GPO AD Policy | Network Service | AV | Logging

Dokumen ini adalah Prosedur Operasional Standar (SOP) untuk mengamankan Windows Server yang bertindak sebagai **Domain Controller (DC)**. Konfigurasi dilakukan secara terpusat untuk melindungi jantung infrastruktur jaringan.

---

## FASE 1: Privileged Access Management (PAM) di Active Directory
*Tujuan: Mengamankan akun tertinggi di jaringan (Domain Admin) dan mencegah eksploitasi bawaan.*

### 🛠️ Langkah Konfigurasi:
1. **Amankan Akun Administrator Domain (`dsa.msc`):**
   * Buka **Active Directory Users and Computers** (`dsa.msc`).
   * Masuk ke folder **Users**. Cari akun bawaan `Administrator`.
   * Klik kanan > **Rename** menjadi nama yang tidak mencurigakan (Misal: `SVC_RootAdmin`).
   * Buat akun *Domain Admin* baru dengan nama yang unik dan gunakan sandi yang sangat panjang (Passphrase).
   * Nonaktifkan akun `Guest` di level Domain.
2. **Pisahkan Grup Admin (Tiering):**
   * Jangan masukkan akun operasional harian ke dalam grup `Domain Admins`, `Enterprise Admins`, atau `Schema Admins`. Gunakan grup tersebut HANYA saat melakukan perubahan server inti.

### 🧪 Langkah Uji Coba (Verifikasi):
* Di komputer *client* (Windows 10) yang sudah bergabung ke domain, buka terminal dan ketik `net user Administrator /domain`. Pastikan nama akun tersebut sudah tidak ditemukan atau statusnya *Account active: No*.

---

## FASE 2: GPO AD Policy (Password & Lockout)
*Tujuan: Memaksakan aturan kata sandi yang ketat ke seluruh komputer dan server di dalam jaringan.*

### 🛠️ Langkah Konfigurasi:
Buka **Group Policy Management** (`gpmc.msc`), rentangkan nama domain kamu, klik kanan pada **Default Domain Policy**, lalu pilih **Edit**.
1. **Domain Password Policy:**
   * Navigasi ke: **Computer Configuration** > **Policies** > **Windows Settings** > **Security Settings** > **Account Policies** > **Password Policy**.
   * `Enforce password history`: **24 passwords remembered**
   * `Minimum password length`: **14 characters**
   * `Password must meet complexity requirements`: **Enabled**
2. **Domain Lockout Policy:**
   * Navigasi ke **Account Lockout Policy** di bawah folder yang sama.
   * `Account lockout threshold`: **3 invalid logon attempts**
   * `Account lockout duration`: **30 minutes**

### 🧪 Langkah Uji Coba (Verifikasi):
* Buka terminal (CMD) di server sebagai administrator, lalu ketik `gpupdate /force` untuk menerapkan kebijakan. 
* Ketik `net accounts`. Pastikan *Lockout threshold*, *Minimum password length*, dan *Password history* sudah berubah sesuai angka yang disetel di GPO.

---

## FASE 3: Basic Security Configurations on AD (Hak Eksekusi Server)
*Tujuan: Memastikan pengguna biasa (*Standard User*) tidak bisa mengakses, me-remote, atau mematikan Domain Controller.*

### 🛠️ Langkah Konfigurasi:
Di `gpmc.msc`, rentangkan folder **Domain Controllers**, klik kanan pada **Default Domain Controllers Policy**, lalu pilih **Edit**.
1. **User Rights Assignment:**
   * Navigasi ke: **Computer Configuration** > **Policies** > **Windows Settings** > **Security Settings** > **Local Policies** > **User Rights Assignment**.
   * `Allow log on locally`: Hapus grup `Print Operators`, `Server Operators`, dan `Account Operators`. Sisakan hanya `Administrators`.
   * `Allow log on through Remote Desktop Services`: Pastikan hanya grup `Administrators` yang ada di sini.
   * `Shut down the system`: Pastikan HANYA `Administrators` yang bisa mematikan server.

### 🧪 Langkah Uji Coba (Verifikasi):
* Coba lakukan koneksi *Remote Desktop* (RDP) ke IP Windows Server menggunakan akun domain biasa (bukan admin). Akses wajib ditolak dengan pesan bahwa pengguna tidak memiliki hak untuk masuk melalui *Remote Desktop Services*.

---

## FASE 4: Network Service Security & Kriptografi
*Tujuan: Menutup kerentanan protokol warisan dan mewajibkan enkripsi pada lalu lintas Active Directory.*

### 🛠️ Langkah Konfigurasi:
Kembali ke pengaturan **Default Domain Controllers Policy** (`gpmc.msc`).
1. **Wajibkan Enkripsi LDAP (LDAP Signing):**
   * Navigasi: **Security Settings** > **Local Policies** > **Security Options**.
   * Cari `Domain controller: LDAP server signing requirements`, ubah menjadi **Require signing**.
   * Cari `Network security: LDAP client signing requirements`, ubah menjadi **Require signing**.
2. **Wajibkan Enkripsi SMB:**
   * Cari `Microsoft network server: Digitally sign communications (always)`, ubah menjadi **Enabled**.
3. **Matikan Print Spooler di Server Utama:**
   * Sangat krusial! Peretas menggunakan *PrintNightmare* untuk mengambil alih server AD. Jika server ini BUKAN server printer, matikan layanannya.
   * Buka `services.msc` di server > cari `Print Spooler` > Stop & set *Startup type* ke **Disabled**.

### 🧪 Langkah Uji Coba (Verifikasi):
* Lakukan penangkapan paket (*sniffing*) menggunakan Wireshark dari komputer *client* saat proses *login*. Lalu lintas protokol LDAP tidak boleh terbaca dalam bentuk *plaintext* (teks biasa), melainkan sudah terenkripsi (*LDAPS / Signed*).

---

## FASE 5: Logging (Advanced Audit Policy) via GPO
*Tujuan: Memerintahkan seluruh komputer di jaringan untuk mencatat secara detail setiap aktivitas mencurigakan.*

### 🛠️ Langkah Konfigurasi:
Kembali edit **Default Domain Policy** di `gpmc.msc`.
1. **Aktifkan Audit Detail Terpusat:**
   * Navigasi: **Computer Configuration** > **Policies** > **Windows Settings** > **Security Settings** > **Advanced Audit Policy Configuration** > **Audit Policies**.
   * Buka **Logon/Logoff** > klik `Audit Logon` & `Audit Special Logon` (Centang **Success** & **Failure**).
   * Buka **Account Management** > klik `Audit User Account Management` (Centang **Success** & **Failure**). Ini sangat penting untuk tahu jika peretas diam-diam membuat akun admin baru di jaringan!
   * Buka **Detailed Tracking** > klik `Audit Process Creation` (Centang **Success**).

### 🧪 Langkah Uji Coba (Verifikasi):
* Buat *user* baru di *Active Directory Users and Computers*.
* Buka **Event Viewer** (`eventvwr.msc`) di server > **Windows Logs** > **Security**.
* Cari Event ID **4720** (A user account was created). Catatan ini akan menjadi barang bukti forensik digital utama saat laporan akhir LKS.