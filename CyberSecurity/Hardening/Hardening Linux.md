Markdown
# 🛡️ Master Document: Windows 10 Hardening 
**Standar:** CIS Benchmarks & NIST SP 800-53
**Kesesuaian Silabus LKS 2026:** PAM | Basic AD & GPO | Network Service | AV | Logging

Dokumen ini adalah Prosedur Operasional Standar (SOP) tingkat internasional untuk mengamankan OS Windows 10. Konfigurasi dirancang menutup celah eksploitasi, pergerakan lateral, dan memastikan kesiapan forensik digital.

---

## FASE 1: Privileged Access Management (PAM)
**Penjelasan Standar (CIS 4.3):** Akun administrator bawaan (*Built-in Administrator*) adalah target utama *Brute-Force*. Standar global mewajibkan penggantian nama akun bawaan dan penonaktifannya, serta penerapan *Principle of Least Privilege* (PoLP).

### 🛠️ Langkah Konfigurasi:
1. Buka `compmgmt.msc` (Computer Management) > **Local Users and Groups** > **Users**.
2. Klik kanan pada akun `Administrator` > **Rename**. Ubah menjadi nama kamuflase (Misal: `SysAdmin_Local`).
3. Klik kanan akun yang sudah diubah namanya > **Properties** > Centang **Account is disabled**.
4. Lakukan hal yang sama pada akun `Guest` (Pastikan berstatus *disabled*).
5. Buat satu akun baru berstatus **Standard User** untuk operasional (jangan jadikan akun operasional sebagai Administrator).

### 🧪 Langkah Uji Coba (Verifikasi):
* **Uji Akses Ditolak:** Di layar *Login* atau menggunakan terminal (`runas /user:Administrator cmd`), cobalah masuk. Sistem wajib menolak dengan pesan *"Your account has been disabled. Please see your system administrator."*

---

## FASE 2: GPO Local & Basic AD Policy Simulation
**Penjelasan Standar (CIS 1.1 - 1.2):** Dalam lingkungan *Active Directory* (AD) maupun lokal, *Group Policy Object* (GPO) digunakan untuk memaksakan aturan sandi dan hak pengguna (User Rights). Ini mencegah serangan kamus (*Dictionary Attack*) dan eskalasi hak istimewa.

### 🛠️ Langkah Konfigurasi:
**A. Kebijakan Sandi & Lockout (Buka `secpol.msc`):**
1. Masuk ke **Account Policies** > **Password Policy**:
   * `Enforce password history`: **24 passwords remembered**
   * `Minimum password length`: **14 characters** (Standar minimal NIST saat ini).
   * `Password must meet complexity requirements`: **Enabled**
2. Masuk ke **Account Policies** > **Account Lockout Policy**:
   * `Account lockout threshold`: **3 invalid logon attempts**
   * `Account lockout duration`: **30 minutes**
   * `Reset account lockout counter after`: **30 minutes**

**B. Pembatasan Hak Pengguna (User Rights Assignment):**
1. Masuk ke **Local Policies** > **User Rights Assignment**:
   * Cari `Deny access to this computer from the network`: Tambahkan `Guest`, `Local account`, dan akun Administrator bawaan.
   * Cari `Deny log on through Remote Desktop Services`: Tambahkan `Guest` dan `Local account`.

### 🧪 Langkah Uji Coba (Verifikasi):
* **Uji Kompleksitas Sandi:** Masuk ke *Control Panel* atau tekan `Ctrl+Alt+Del` > *Change a password*. Coba ubah sandi menjadi `123456`. Sistem wajib menolak perubahan karena tidak memenuhi syarat panjang dan kompleksitas.
* **Uji Lockout:** *Lock* PC kamu (`Win + L`). Sengaja masukkan sandi yang salah sebanyak 4 kali berturut-turut. Pada percobaan keempat, sistem harus memunculkan peringatan *"The referenced account is currently locked out..."*.

---

## FASE 3: Network Service Security
**Penjelasan Standar (CIS 9.1 & 18.9):** Layanan jaringan yang usang adalah pintu masuk utama *malware* (seperti Ransomware WannaCry via SMBv1). *Firewall* juga harus diset ke mode *Strict* (blokir semua masuk, izinkan semua keluar).

### 🛠️ Langkah Konfigurasi:
1. **Musnahkan SMBv1 (Protokol Usang):**
   * Buka PowerShell (Run as Administrator) dan eksekusi:
     ```powershell
     Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol
     ```
2. **Matikan Layanan Berbahaya (Buka `services.msc`):**
   * Cari layanan berikut, klik kanan > **Properties** > ubah *Startup type* menjadi **Disabled** dan klik **Stop**:
     * `Print Spooler` (Celah eksploitasi PrintNightmare - Wajib mati jika PC bukan *server printer*).
     * `Remote Registry` (Mencegah peretas mengedit *registry* dari jarak jauh).
     * `Routing and Remote Access`
3. **Konfigurasi Strict Firewall (Buka `wf.msc`):**
   * Pada **Windows Defender Firewall Properties** (Klik kanan node teratas):
   * Untuk tab **Domain Profile**, **Private Profile**, dan **Public Profile**, atur:
     * `Inbound connections`: **Block (default)**
     * `Outbound connections`: **Allow (default)**

### 🧪 Langkah Uji Coba (Verifikasi):
* **Uji Layanan:** Buka terminal, ketik `sc query Spooler`. Status (STATE) wajib menunjukkan `STOPPED`.
* **Uji Port:** Dari mesin Linux/Kali atau PowerShell, lakukan *scanning* lokal: `Test-NetConnection -ComputerName localhost -Port 445`. Pastikan SMBv1 tidak merespons, hanya SMBv2/v3 yang aman jika layanan *sharing* memang dibutuhkan.

---

## FASE 4: Antivirus (AV) Hardening
**Penjelasan Standar (CIS 18.8):** Peretas (dan *malware*) tingkat lanjut selalu diprogram untuk mematikan *Antivirus* terlebih dahulu sebelum mengeksekusi *payload* utama. *Tamper Protection* mencegah hal ini terjadi, bahkan jika peretas memiliki akses Administrator.

### 🛠️ Langkah Konfigurasi:
1. Buka **Windows Security** (ikon perisai di *taskbar*) > **Virus & threat protection**.
2. Di bawah *Virus & threat protection settings*, klik **Manage settings**.
3. Pastikan tuas **Real-time protection** menyala (On).
4. Gulir ke bawah, pastikan tuas **Tamper Protection** menyala (On).

### 🧪 Langkah Uji Coba (Verifikasi):
* **Uji Ketahanan (Tamper Test):** Buka PowerShell sebagai Administrator. Cobalah mematikan AV secara paksa menggunakan perintah ini:
  ```powershell
  Set-MpPreference -DisableRealtimeMonitoring $true
Jika Tamper Protection aktif dan bekerja sesuai standar, perintah ini akan ditolak (Access Denied atau diabaikan oleh sistem) dan perlindungan waktu nyata akan tetap berjalan.

FASE 5: Logging (Advanced Audit Policy)
Penjelasan Standar (CIS 17.1): Tanpa logging, tim Forensik Digital (Blue Team) buta. Standar internasional mewajibkan pencatatan setiap proses yang dieksekusi dan setiap upaya masuk (logon) jaringan maupun lokal.

🛠️ Langkah Konfigurasi:
Buka secpol.msc > Advanced Audit Policy Configuration > System Audit Policies.

Audit Kredensial: Buka Logon/Logoff:

Klik ganda Audit Logon > Centang Success dan Failure.

Klik ganda Audit Special Logon > Centang Success dan Failure.

Audit Eksekusi Malware/Tools: Buka Detailed Tracking:

Klik ganda Audit Process Creation > Centang Success.

(Opsional namun krusial) Buka gpedit.msc > Computer Configuration > Administrative Templates > System > Audit Process Creation. Aktifkan Include command line in process creation events (Ini akan mencatat perintah spesifik yang diketik peretas di terminal).

🧪 Langkah Uji Coba (Verifikasi):
Uji Rekam Logon: Lakukan logout dan masukkan kata sandi yang salah secara sengaja.

Uji Rekam Proses: Buka aplikasi CMD, ketik ping 127.0.0.1 dan tekan Enter.

Cek Barang Bukti: Buka eventvwr.msc (Event Viewer) > Windows Logs > Security.

Cari Event ID 4625 (Logon Failure). Laporan harus ada.

Cari Event ID 4688 (A new process has been created). Laporan harus mencatat bahwa ping.exe baru saja dieksekusi, lengkap dengan jam dan detiknya.


Silakan ditinjau, Kapten. Struktur ini sudah dibuat sedetail dan semilitan mungkin untuk menghadapi serangan siber profesional di lingkungan kompetisi!