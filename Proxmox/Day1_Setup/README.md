# LEMBAR KERJA PESERTA DIDIK (LKPD)

**MATA PELAJARAN:** ADMINISTRASI SISTEM JARINGAN / TEKNOLOGI HYPERVISOR

**MATERI:** INSTALASI, KONFIGURASI, DAN MANAJEMEN HIGH-AVAILABILITY CLUSTER PROXMOX VE 9

**KELAS / SEMESTER:** XII SIJA / GANJIL

**SATUAN PENDIDIKAN:** SMKN 2 YOGYAKARTA

**GURU PENGAMPU:** Haryanto, S.T., M.Kom.

---

## A. IDENTITAS KELOMPOK

* **Nama Kelompok / TIM:** Kelompok 3.1
* **Tanggal Pelaksanaan:** 11 Agustus 2026

**Pembagian Peran & Anggota Tim (12 Siswa):**

1. **Tim Infrastructure & Network (2 Siswa)**
* *Tugas: Pengkabelan, konfigurasi IP Host & Gateway, verifikasi konektivitas inter-server.*
* Anggota 1 (Ketua Tim): Arsad Azami Nursamal (Absen: 05)
* Anggota 2: Azmi Adil Fathuna (Absen: 06)


2. **Tim Deployment Proxmox Node 1 (2 Siswa)**
* *Tugas: Instalasi & Konfigurasi Proxmox VE 9 pada Server Node 1 (10.10.10.1).*
* Anggota 3: ___________Delila Maharani_____________ (Absen: 07)
* Anggota 4: _________Destyn Calya Zabella___________(Absen: 08)


3. **Tim Deployment Proxmox Node 2 (2 Siswa)**
* *Tugas: Instalasi & Konfigurasi Proxmox VE 9 pada Server Node 2 (10.10.10.2).*
* Anggota 5: __________Jatayu Aji Kusuma___________(Absen: 17)
* Anggota 6: __________Juan Rasendriyakafi_________(Absen: 18)


4. **Tim Deployment Proxmox Node 3 (2 Siswa)**
* *Tugas: Instalasi & Konfigurasi Proxmox VE 9 pada Server Node 3 (10.10.10.3).*
* Anggota 7: ____LInggatama Diomindy Putranarisuka___(Absen: 20)
* Anggota 8: _____________M. Afif Madani_____________(Absen: 21)


5. **Tim Storage & Cluster Management (2 Siswa)**
* *Tugas: Pembentukan PVE Cluster (3 Node), integrasi NAS (10.10.10.100), dan konfigurasi Datastore NFS/iSCSI.*
* Anggota 9: ________Rafiudin Adzaka PUtra____________(Absen: 29)
* Anggota 10: _________Rafi Ardiansyah________________(Absen: 30)


6. **Tim Virtualization & QA (2 Siswa)**
* *Tugas: Deployment Virtual Machine (VM/CT), Live Migration, pengujian failover, dan dokumentasi.*
* Anggota 11: _________M. Hammam Firdaus______________(Absen: 24)
* Anggota 12: ______Rausyan Aufakhtar Nararya_________(Absen: 31)

---

## B. TOPOLOGI & SKEMA ALOKASI IP ADDRESS

**Tabel Parameter Jaringan & Server**

| Perangkat / Service | Hostname | IP Address | Subnet Mask | Gateway | Fungsi Utama |
| --- | --- | --- | --- | --- | --- |
| Router / Gateway | `Gateway-Lab` | `10.10.10.254/24` | `255.255.255.0` | `-` | Internet & Routing Utama |
| Storage Server | `NAS-Storage` | `10.10.10.100/24` | `255.255.255.0` | `10.10.10.254` | Central Storage (NFS/iSCSI) |
| Dell PowerEdge R750 #1 | `pve-node1` | `10.10.10.1/24` | `255.255.255.0` | `10.10.10.254` | Proxmox Node 1 (Master Cluster) |
| Dell PowerEdge R750 #2 | `pve-node2` | `10.10.10.2/24` | `255.255.255.0` | `10.10.10.254` | Proxmox Node 2 (Cluster Member) |
| Dell PowerEdge R750 #3 | `pve-node3` | `10.10.10.3/24` | `255.255.255.0` | `10.10.10.254` | Proxmox Node 3 (Cluster Member) |

---

## C. ALAT DAN BAHAN

* 3 Unit Server Dell PowerEdge R750.
* 1 Unit Server / Appliance NAS (`10.10.10.100`).
* Switch Managed Layer 2/3.
* Flashdisk Bootable Proxmox VE 9 (ISO Installer).
* Laptop / PC Client untuk manajemen Web GUI Proxmox (`[https://10.10.10.](https://10.10.10.)x:8006`).

---

## D. LANGKAH KERJA PRAKTIKUM

### TAHAP 1: Instalasi Bare-Metal Proxmox VE 9 pada 3 Server Dell R750

1. Tancapkan Flashdisk Bootable Proxmox VE 9 pada masing-masing Server Dell R750.
2. Masuk ke *Boot Menu* (Tekan F11 saat booting) dan pilih Flashdisk Bootable.
3. Jalankan *wizard* Install Proxmox VE (Graphical).
4. Atur Target Harddisk (Pilih sistem storage local RAID yang tersedia).
5. Konfigurasikan Timezone (Asia/Jakarta) dan Password Root Server.
6. Masukkan parameter Management Network sesuai alokasi masing-masing node:
* **Node 1:** Hostname `pve-node1.sija.lan`, IP `10.10.10.1/24`, GW `10.10.10.254`, DNS `10.10.10.254`.
* **Node 2:** Hostname `pve-node2.sija.lan`, IP `10.10.10.2/24`, GW `10.10.10.254`, DNS `10.10.10.254`.
* **Node 3:** Hostname `pve-node3.sija.lan`, IP `10.10.10.3/24`, GW `10.10.10.254`, DNS `10.10.10.254`.


7. Lakukan proses instalasi hingga selesai, lalu *Reboot* server.

### TAHAP 2: Pembuatan Proxmox VE Cluster (3-Node Multi-Master)

1. Buka Web Browser Client, akses Web GUI Node 1: `[https://10.10.10.1:8006](https://10.10.10.1:8006)` (Login user: `root`).
2. Masuk ke menu **Datacenter** > **Cluster** > Klik **Create Cluster**. Beri nama cluster: `Cluster-SIJA-R750`.
3. Setelah cluster terbentuk pada Node 1, klik **Join Information** lalu klik **Copy Information** (Salin Token).
4. Akses Web GUI Node 2 (`[https://10.10.10.2:8006](https://10.10.10.2:8006)`) dan Node 3 (`[https://10.10.10.3:8006](https://10.10.10.3:8006)`).
5. Pada Node 2 & Node 3, pilih menu **Datacenter** > **Cluster** > Klik **Join Cluster**.
6. Tempelkan (*Paste*) Token yang disalin dari Node 1, masukkan kata sandi root Node 1, lalu klik **Join**.
7. Pastikan ketiga node (`pve-node1`, `pve-node2`, `pve-node3`) telah berstatus indikator hijau pada menu Datacenter.

### TAHAP 3: Integrasi External Storage (NAS Server)

1. Pada Web GUI Dashboard Cluster, navigasi ke **Datacenter** > **Storage** > Klik **Add** > Pilih **NFS** (atau iSCSI).
2. Isi formulir konfigurasi Storage terpusat:
* **ID / Storage Name:** `NAS-SHARED-STORAGE`
* **Server IP:** `10.10.10.100`
* **Export / Share Path:** `/volume1/proxmox_data` (sesuaikan path NAS)
* **Content:** Centang *VZTmpl, ISO Image, VM Image, Disk Image, Backup*.


3. Klik **Add**. Pastikan Datastore `NAS-SHARED-STORAGE` muncul dan terhubung di ketiga node Proxmox.

### TAHAP 4: Manajemen VM & Pengujian Live Migration

1. Unggah ISO OS (misal: Debian / Ubuntu) ke dalam datastore `NAS-SHARED-STORAGE`.
2. Buat sebuah Virtual Machine (VM ID: 100) di dalam `pve-node1`.
3. Pastikan virtual disk (.qcow2 / raw) disimpan di dalam datastore terpusat `NAS-SHARED-STORAGE`.
4. Jalankan (*Start*) VM tersebut.
5. Uji fitur *Live Migration*: Klik kanan pada VM 100 > Pilih **Migrate** > Pilih Target Node (`pve-node2`).
6. Amati proses perpindahan VM antar-server tanpa terputus (*zero-downtime*).

---

## E. LEMBAR PENGAMATAN & HASIL PRAKTIKUM

**1. Verifikasi Status Node & Cluster Proxmox VE 9**

| Nama Node | Target IP | Ping Status (10.10.10.254) | Status Cluster Integration | CPU & RAM Usage (GUI) |
| --- | --- | --- | --- | --- |
| **Node 1** | `10.10.10.1` | [✓] OK | [✓] Joined | CPU: Stabil |
| **Node 2** | `10.10.10.2` | [✓] OK | [✓] Joined | CPU: Stabil |
| **Node 3** | `10.10.10.3` | [✓] OK | [✓] Joined | CPU: Stabil |
| **NAS Storage** | `10.10.10.100` | [✓] OK | [✓] Mounted | *Available in all nodes* |

**2. Data Pengujian Live Migration VM**

| ID VM & Nama VM | Node Asal (Source) | Node Tujuan (Target) | Waktu Migrasi | Status VM Saat Migrasi (Ping Test) |
| --- | --- | --- | --- | --- |
| VM 100 - SRV-WEB | `pve-node1` | `pve-node2` | `< 10 Detik` | [✓] RTO 0 ms (Zero-Downtime) |
| VM 100 - SRV-WEB | `pve-node2` | `pve-node3` | `< 10 Detik` | [✓] RTO 0 ms (Zero-Downtime) |

---

## F. PERTANYAAN ANALISIS & EVALUASI TIM

**1. Mengapa keberadaan NAS (10.10.10.100) sangat krusial agar fitur Live Migration pada Cluster Proxmox VE 9 dapat berjalan lancar tanpa downtime?**

> **Jawab:** NAS berfungsi sebagai *Shared Storage* (Penyimpanan Terpusat). Dengan adanya NAS, file Virtual Disk (*Harddisk* VM) tidak disimpan secara lokal di satu server fisik, melainkan di storage yang bisa diakses secara bersamaan oleh semua Node Proxmox. Saat *Live Migration* dilakukan, Proxmox hanya perlu memindahkan status RAM (Memory) dari Node asal ke Node tujuan melalui jaringan. Karena disk-nya tetap berada di NAS dan tidak perlu ikut disalin (yang memakan waktu lama), proses migrasi bisa berlangsung dalam hitungan milidetik hingga detik tanpa membuat VM mengalami *downtime* atau terputus koneksinya.

**2. Pada Proxmox VE Cluster 3-Node (pve-node1, pve-node2, pve-node3), berapakah jumlah kuorum (Quorum Votes) minimum yang harus dipenuhi agar cluster tetap berfungsi normal jika salah satu server fisik mati mendadak?**

> **Jawab:** Sistem Proxmox Cluster menggunakan prinsip "Majority Rule" (Mayoritas). Rumus perhitungan *Quorum* adalah $\lfloor N/2 \rfloor + 1$. Untuk *cluster* dengan 3 Node (N=3), jumlah kuorum minimum yang harus terpenuhi adalah **2 Node**. Artinya, jika salah satu server (misalnya pve-node3) mati mendadak, *cluster* akan tetap berjalan normal karena 2 Node lainnya (mayoritas) masih hidup dan memiliki *Quorum* yang cukup untuk mengambil keputusan *High Availability* (HA).

**3. Apa keuntungan menggunakan spesifikasi Server Dell PowerEdge R750 (termasuk teknologi Virtualization Technology Intel VT-x/EPT) dalam menjalankan puluhan Virtual Machine di atas Hypervisor Proxmox VE 9?**

> **Jawab:**
> * **Ketahanan Hardware (Enterprise-Grade):** Dell R750 dirancang dengan arsitektur server tingkat tinggi yang memiliki *Redundant Power Supply* dan *ECC Memory* (RAM anti-error), sehingga sangat andal untuk menyala 24/7.
> * **Intel VT-x (Virtualization Technology):** Memungkinkan *Hypervisor* (Proxmox) memberikan akses langsung dari CPU virtual di dalam VM ke CPU fisik (*Hardware Pass-through*), sehingga VM berjalan nyaris secepat mesin fisik (*Bare-Metal*).
> * **Intel EPT (Extended Page Tables):** Mengambil alih beban manajemen memori (RAM) dari *software hypervisor* langsung ke *hardware* prosesor. Ini secara drastis mengurangi beban *overhead* server sehingga Dell R750 mampu menampung puluhan VM sekaligus dengan performa dan latensi yang sangat stabil.
> 
> 

---

## G. KESIMPULAN KELOMPOK

Dari hasil praktikum yang telah dilaksanakan, tim kami menyimpulkan bahwa implementasi **High-Availability (HA) Cluster Proxmox VE 9** dengan arsitektur 3-Node pada perangkat *Enterprise* seperti Dell PowerEdge R750 merupakan solusi infrastruktur IT yang sangat tangguh dan efisien.

Keberhasilan integrasi **NAS Storage** sebagai *Shared Storage* terbukti memegang peranan paling vital dalam menjamin kontinuitas layanan jaringan. Hal ini dibuktikan melalui pengujian **Live Migration**, di mana Virtual Machine beserta layanan (seperti *Reverse Proxy* dan *Web Server* WordPress) dapat dipindahkan antar-server secara dinamis (*On-the-fly*) tanpa mengalami *downtime* atau kehilangan paket (*Request Time Out*). Arsitektur ini memastikan bahwa jika terjadi kerusakan perangkat keras (*hardware failure*) pada salah satu Node, layanan *server* dapat terus berjalan (*Failover*), memenuhi standar ketersediaan tinggi di lingkungan industri yang sebenarnya.