<div align="center">

# Modul 10: Data Terdistribusi (YugabyteDB)

![YugabyteDB](https://img.shields.io/badge/YugabyteDB-2025.2.3.0_(LTS)-FF5A1F)
![YSQL](https://img.shields.io/badge/API-YSQL_(PostgreSQL_15)-336791?logo=postgresql&logoColor=white)
![Cluster](https://img.shields.io/badge/Cluster-3_Node_(RF_3)-4C9A16)
![Platform](https://img.shields.io/badge/Platform-macOS_(Apple_Silicon)-999999?logo=apple&logoColor=white)

</div>

| | |
|---|---|
| **Nama** | Usat Jalung |
| **NIM** | 255410017 |
| **Kelas** | IF-1 |
| **Mata kuliah** | Praktikum Sistem Terdistribusi dan Terdesentralisasi |
| **Penulis modul** | Dr. Bambang Purnomosidi D. P. |
| **Institusi** | Program Studi Informatika, Universitas Teknologi Digital Indonesia |

Dokumen ini menjelaskan pengerjaan **Tugas no. 1 Modul 10**: mengerjakan langkah 0 sampai 4 pada modul, lengkap dengan penjelasan kode dan pembahasan output. Seluruh output berasal dari log terminal `terminal.yugabytedb.txt` dan dua gambar di folder `image/`.

> **Catatan platform.** Modul ditulis untuk Linux (WSL). Pengerjaan ini dilakukan di **macOS (MacBook Pro, Apple Silicon)**, sehingga ada beberapa penyesuaian. Semuanya dijelaskan di [bagian 8](#8-perbedaan-dengan-modul-linux-vs-macos).

---

## Daftar Isi

1. [Isi Folder](#1-isi-folder)
2. [Konsep Dasar](#2-konsep-dasar)
3. [Langkah 0: Pengantar dan Unduh](#3-langkah-0-pengantar-dan-unduh)
4. [Langkah 1: Instalasi](#4-langkah-1-instalasi)
5. [Langkah 2: Membuat Klaster 3 Node](#5-langkah-2-membuat-klaster-3-node)
6. [Langkah 3: Sharding](#6-langkah-3-sharding)
7. [Langkah 4: Shutdown](#7-langkah-4-shutdown)
8. [Perbedaan dengan Modul (Linux vs macOS)](#8-perbedaan-dengan-modul-linux-vs-macos)
9. [Catatan dan Temuan](#9-catatan-dan-temuan)
10. [Kesimpulan](#10-kesimpulan)

---

## 1. Isi Folder

```text
10/
├── README.md                          # dokumen ini
├── terminal.yugabytedb.txt            # log terminal lengkap (langkah 1-4)
└── image/
    ├── yugabytedb-get-started.png     # halaman unduh YugabyteDB (macOS)
    └── localhost-15433.png.png        # UI YugabyteDB (Universe overview)
```

---

## 2. Konsep Dasar

| Istilah | Arti |
|---|---|
| **Data terdistribusi** | Data disimpan dan diproses di banyak node, bukan satu server. Tujuannya skalabilitas dan *high availability*. |
| **YugabyteDB** | Database SQL terdistribusi (open source, Apache 2.0) yang kompatibel dengan PostgreSQL (YSQL) dan Cassandra (YCQL). |
| **yb-master** | Proses yang menyimpan metadata klaster (tabel, lokasi tablet). |
| **yb-tserver** | Proses yang menyimpan dan melayani data (tablet). |
| **yugabyted** | CLI untuk membuat dan mengelola klaster. Ia menjalankan yb-master, yb-tserver, dan UI sekaligus. |
| **Tablet** | Potongan tabel. Satu tabel bisa terdiri atas banyak tablet yang tersebar di node. |
| **Sharding** | Proses membagi baris tabel ke tablet berdasarkan primary key. Pemetaannya deterministik sehingga baris dapat ditemukan cepat. |
| **Replication Factor (RF)** | Jumlah salinan tiap tablet. RF 3 berarti 3 replika, tersebar di 3 node. |
| **Fault tolerance (zone)** | Klaster tetap hidup walau satu *availability zone* mati. |

Arsitektur klaster yang dibuat:

```mermaid
flowchart TB
    subgraph Universe["Universe 684959e2-8ed8-4f8c-bb5e-d9ffb0f7b1cc (RF 3)"]
        N1["Node 1<br/>127.0.0.1<br/>zona us-east-2a<br/>~/var/node1"]
        N2["Node 2<br/>127.0.0.2<br/>zona us-east-2b<br/>~/var/node2"]
        N3["Node 3<br/>127.0.0.3<br/>zona us-east-2c<br/>~/var/node3"]
    end
    N2 -- "--join 127.0.0.1" --> N1
    N3 -- "--join 127.0.0.1" --> N1
    C["ysqlsh (client)"] -- "port 5433" --> N1
    UI["Browser UI :15433"] --> N1
```

Ketiga node berjalan di satu laptop, dibedakan oleh alamat IP loopback (127.0.0.1, .2, .3) dan direktori data. Zona AWS di sini hanya **label logis** untuk simulasi, bukan lokasi fisik.

---

## 3. Langkah 0: Pengantar dan Unduh

Modul meminta kita membuka https://download.yugabyte.com, memilih sistem operasi, dan memakai versi **LTS** (Long-Term Support: stabil, aman, didukung lama). Versi STS lebih cepat mendapat fitur baru tetapi kurang cocok untuk dasar pembelajaran.

![Halaman unduh YugabyteDB dengan macOS terpilih](image/yugabytedb-get-started.png)

**Pembahasan gambar.** Halaman *Get started* memiliki empat tab: **Download** (instalasi lokal), **Deploy** (klaster multi-node), **Aeon** (layanan cloud terkelola), dan **Voyager** (alat migrasi). Tab yang dipakai adalah *Local Install > Download*. Empat pilihan platform tersedia: macOS, Linux, Kubernetes, Docker. Di gambar, **macOS** terpilih (garis oranye), sesuai perangkat yang dipakai. Tulisan di halaman juga menegaskan server dan SQL shell dirilis dengan lisensi Apache 2.0.

---

## 4. Langkah 1: Instalasi

Instalasi terdiri dari: unduh, ekstrak, pindahkan, buat symlink, jalankan `post_install.sh`, ubah ulimit, buat file *env variables*, dan `source`.

### 4.1 Unduh dan ekstrak

```bash
mkdir -p ~/master/dbms/yugabytedb && cd ~/master/dbms/yugabytedb
ARCH=$(uname -m); [ "$ARCH" = "arm64" ] && P=darwin-arm64 || P=darwin-x86_64
[ -f yugabyte-2025.2.3.0-b149-$P.tar.gz ] || curl -LO "https://software.yugabyte.com/releases/2025.2.3.0/yugabyte-2025.2.3.0-b149-$P.tar.gz"
tar -xf yugabyte-2025.2.3.0-b149-$P.tar.gz
```

| Perintah | Penjelasan |
|---|---|
| `mkdir -p ~/master/dbms/yugabytedb && cd ...` | Membuat folder kerja untuk file unduhan (`-p` membuat folder induk bila belum ada) lalu masuk ke dalamnya. |
| `ARCH=$(uname -m)` | Menyimpan arsitektur CPU ke variabel. Apple Silicon menghasilkan `arm64`. |
| `[ "$ARCH" = "arm64" ] && P=darwin-arm64 \|\| P=darwin-x86_64` | Memilih akhiran nama file: `darwin-arm64` untuk Apple Silicon, `darwin-x86_64` untuk Mac Intel. Skrip ini membuat perintah yang sama bisa dipakai di kedua jenis Mac. |
| `[ -f file ] \|\| curl -LO URL` | Jika file belum ada (`-f` menguji keberadaan file), unduh. `-L` mengikuti redirect, `-O` menyimpan dengan nama aslinya. Ini mencegah unduh ulang file ±457 MB. |
| `tar -xf file` | Mengekstrak arsip (`-x` extract, `-f` nama file). Hasilnya folder `yugabyte-2025.2.3.0/`. Tanpa `-v`, tidak ada daftar file yang ditampilkan. |

### 4.2 Memindahkan ke subdirektori dan membuat symlink

```bash
mkdir -p ~/software/dbms
mv yugabyte-2025.2.3.0 ~/software/dbms/
cd ~/software/dbms && ln -s yugabyte-2025.2.3.0 yugabytedb
xattr -r -d com.apple.quarantine ~/software/dbms/yugabyte-2025.2.3.0
```

| Perintah | Penjelasan |
|---|---|
| `mv ... ~/software/dbms/` | Memindahkan hasil ekstrak ke lokasi instalasi tetap, terpisah dari folder unduhan. |
| `ln -s yugabyte-2025.2.3.0 yugabytedb` | Membuat **symbolic link** `yugabytedb` yang menunjuk ke folder berversi. Saat upgrade versi, cukup mengganti tujuan symlink; PATH dan konfigurasi lain tidak perlu diubah. |
| `xattr -r -d com.apple.quarantine ...` | **Khusus macOS.** File hasil unduhan diberi atribut karantina oleh Gatekeeper sehingga biner yang tidak ditandatangani bisa diblokir. Perintah ini menghapus atribut tersebut secara rekursif (`-r`) di seluruh isi folder. |

### 4.3 Menjalankan `post_install.sh`

```bash
cd ~/software/dbms/yugabytedb/bin && ./post_install.sh | tail -1
```

**Output (ringkas):**

```text
HMAC : (Module_Integrity) : Pass
SHA1 : (KAT_Digest) : Pass
...
RSA_Decrypt : (KAT_AsymmetricCipher) : Pass
INSTALL PASSED
FIPS module: ./../bin/../lib/ossl-modules/fips.dylib
```

**Pembahasan.** Skrip ini menyiapkan dan memvalidasi **modul FIPS OpenSSL** bawaan YugabyteDB. Setiap baris adalah *self-test*:

- `KAT` (Known Answer Test): algoritma diberi masukan tetap dan hasilnya dibandingkan dengan jawaban yang sudah diketahui. Mencakup digest (SHA1/2/3), cipher (TDES, AES_GCM, AES_ECB), signature (RSA), KDF (PBKDF2, HKDF, dll.), dan key agreement (DH, ECDH).
- `PCT` (Pairwise Consistency Test): menguji pasangan kunci pada ECDSA dan DSA.
- `DRBG` dan `Continuous_RNG_Test`: menguji generator bilangan acak.
- `Module_Integrity` (HMAC): memastikan berkas modul tidak berubah atau rusak.

Semua berstatus **Pass** dan diakhiri `INSTALL PASSED`, artinya komponen kriptografi siap dipakai (mis. untuk mode aman/TLS di kemudian hari). Path modul di macOS adalah `fips.dylib`, sedangkan di Linux pada modul `fips.so` (lihat [bagian 8](#8-perbedaan-dengan-modul-linux-vs-macos)). Walau perintah memakai `| tail -1`, keluaran tetap tampil penuh; kemungkinan karena sebagian keluaran skrip ditulis ke stderr yang tidak melewati pipe.

### 4.4 Mengubah ulimit

Pada Linux modul meminta mengedit `/etc/security/limits.conf` (mis. `nofile 1048576`, `nproc 12000`) lalu restart. macOS tidak memakai berkas itu, sehingga digunakan:

```bash
sudo launchctl limit maxfiles 1048576 1048576
sudo launchctl limit maxproc 5000 5000
```

- `launchctl limit maxfiles soft hard`: batas jumlah *file descriptor* terbuka. YugabyteDB membuka banyak file (SSTable, WAL, koneksi), sehingga batas bawaan terlalu kecil.
- `launchctl limit maxproc soft hard`: batas jumlah proses per pengguna.
- `sudo` diperlukan karena mengubah batas level sistem (itu sebabnya muncul prompt `Password:`).

### 4.5 File *env variables*

```bash
mkdir -p ~/env/zsh/dbms
cat > ~/env/zsh/dbms/yugabytedb <<'EOF'
export PATH="$HOME/software/dbms/yugabytedb/bin:$HOME/software/dbms/yugabytedb/postgres/bin:$HOME/software/dbms/yugabytedb/tools:$PATH"
ulimit -n 1048576 2>/dev/null || ulimit -n 65536
ulimit -u 2500 2>/dev/null
EOF
source ~/env/zsh/dbms/yugabytedb
```

| Bagian | Penjelasan |
|---|---|
| `cat > file <<'EOF' ... EOF` | *Here-document*: menulis beberapa baris ke file. Tanda kutip pada `'EOF'` mencegah `$HOME` dan `$PATH` diperluas saat file dibuat; keduanya baru dihitung ketika file di-`source`. |
| `export PATH=...` | Menambahkan `bin` (yugabyted, ysqlsh, ycqlsh), `postgres/bin`, dan `tools` di depan PATH. Karena lewat symlink `yugabytedb`, PATH tetap valid setelah ganti versi. |
| `ulimit -n 1048576 2>/dev/null \|\| ulimit -n 65536` | Menaikkan batas file terbuka untuk shell ini; jika ditolak, turun ke 65536. `2>/dev/null` menyembunyikan pesan error. |
| `ulimit -u 2500 2>/dev/null` | Mencoba menaikkan batas proses ke 2500 (nilai yang disarankan yugabyted). |
| `source file` | Menjalankan isi file di shell saat ini, sehingga PATH dan ulimit berlaku. Harus diulang di setiap shell baru. |

### 4.6 Verifikasi

```bash
yugabyted --help | head -5
ulimit -n; ulimit -u
lsof -nP -iTCP -sTCP:LISTEN | grep -E ":(5433|7000|7100|9000|9042|15433|12000|13000)"
```

**Output:**

```text
+------------------------------------------------------+
|     Yugabyted CLI: YugabyteDB command line           |
+------------------------------------------------------+
YugabyteDB command-line interface for creating and configuring YugabyteDB cluster.

1048576
1392
```

**Pembahasan.**

- `yugabyted --help` tampil, membuktikan PATH sudah benar.
- `ulimit -n` = **1048576**: batas file terbuka berhasil dinaikkan.
- `ulimit -u` = **1392**: batas proses **tidak berhasil** menjadi 2500. Ini penyebab peringatan `max user processes ulimits value set low` pada semua node di langkah 2 (lihat [bagian 9](#9-catatan-dan-temuan)).
- `lsof ... | grep` **tidak mengeluarkan apa pun**, artinya tidak ada proses yang mendengarkan di port milik YugabyteDB. Berikut arti port-portnya:

| Port | Fungsi |
|---|---|
| 5433 | YSQL (PostgreSQL-compatible) |
| 9042 | YCQL (Cassandra-compatible) |
| 7000 / 7100 | yb-master (web UI / RPC) |
| 9000 / 9100 | yb-tserver (web UI / RPC) |
| 12000 / 13000 | Web server YSQL / YCQL |
| 15433 | UI yugabyted |

Pengecekan ini penting agar tidak ada bentrok port sebelum klaster dijalankan.

---

## 5. Langkah 2: Membuat Klaster 3 Node

### 5.0 Menyiapkan alamat loopback tambahan (khusus macOS)

```bash
sudo ifconfig lo0 alias 127.0.0.2 up
sudo ifconfig lo0 alias 127.0.0.3 up
```

Di Linux seluruh blok `127.0.0.0/8` otomatis aktif di loopback. Di macOS hanya `127.0.0.1`, sehingga `127.0.0.2` dan `127.0.0.3` harus ditambahkan sebagai alias pada antarmuka `lo0`. Tanpa ini, node 2 dan 3 tidak bisa mengikat (*bind*) alamatnya.

### 5.1 Node 1

```bash
yugabyted start --advertise_address=127.0.0.1 --base_dir=${HOME}/var/node1 --cloud_location=aws.us-east-2.us-east-2a
```

| Opsi | Penjelasan |
|---|---|
| `--advertise_address` | Alamat yang dipakai node untuk berkomunikasi dengan node lain. |
| `--base_dir` | Folder data, log, dan konfigurasi node (di sini `~/var/node1`). Setiap node wajib memakai folder berbeda. |
| `--cloud_location=cloud.region.zone` | Label lokasi `aws.us-east-2.us-east-2a`: cloud=aws, region=us-east-2, zone=us-east-2a. Dipakai untuk penempatan replika lintas zona. |

**Output (inti):**

```text
Starting yugabyted...
✅ YugabyteDB Started
✅ UI ready
✅ Data placement constraint successfully verified
⚠ WARNINGS:
- max user processes ulimits value set low. Please set soft and hard limits to 2500.
- Cluster started in an insecure mode without authentication and encryption enabled...
| Status       : Running.
| YSQL Status  : Not Ready
| YugabyteDB UI: http://127.0.0.1:15433
| JDBC         : jdbc:postgresql://127.0.0.1:5433/yugabyte?user=yugabyte&password=yugabyte
| Data Dir     : /Users/usatjalung/var/node1/data
| Universe UUID: 684959e2-8ed8-4f8c-bb5e-d9ffb0f7b1cc
```

**Pembahasan.**

- Empat centang hijau berarti proses utama sudah hidup. Pada node pertama, yugabyted **membentuk universe baru** dan memberinya UUID `684959e2-...`.
- `YSQL Status: Not Ready` di akhir proses start itu normal: layanan YSQL masih inisialisasi. Pada `yugabyted status` di akhir langkah 2 statusnya sudah `Ready`.
- Tidak ada baris *Replication Factor* karena baru ada satu node.
- Dua peringatan: (1) batas proses rendah (akibat `ulimit -u` 1392), dan (2) klaster **insecure**: tanpa autentikasi dan enkripsi. Ini wajar untuk latihan lokal, tetapi **tidak boleh** dipakai di produksi. Itulah sebabnya JDBC memakai user/password bawaan `yugabyte`/`yugabyte`.

### 5.2 Node 2

```bash
yugabyted start --advertise_address=127.0.0.2 --base_dir=${HOME}/var/node2 --cloud_location=aws.us-east-2.us-east-2b --join 127.0.0.1
```

Perbedaannya: alamat 127.0.0.2, folder `node2`, zona `us-east-2b`, dan `--join 127.0.0.1` yang menyuruh node ini **bergabung ke klaster yang sudah ada** lewat node 1.

**Output (inti):**

```text
Fetching configs from join IP...
✅ Node joined a running cluster with UUID 684959e2-8ed8-4f8c-bb5e-d9ffb0f7b1cc
| Status             : Running.
| Replication Factor : 1
| YugabyteDB UI      : http://127.0.0.2:15433
| Universe UUID      : 684959e2-8ed8-4f8c-bb5e-d9ffb0f7b1cc
```

**Pembahasan.** UUID universe **sama** dengan node 1, bukti node 2 benar-benar bergabung ke klaster yang sama, bukan klaster baru. Replication Factor masih **1** karena yugabyted baru menaikkan RF ke 3 setelah ada **3 node**. Dengan 2 node, klaster belum punya toleransi kegagalan.

### 5.3 Node 3

```bash
yugabyted start --advertise_address=127.0.0.3 --base_dir=${HOME}/var/node3 --cloud_location=aws.us-east-2.us-east-2c --join 127.0.0.1
```

**Output (inti):**

```text
✅ Node joined a running cluster with UUID 684959e2-8ed8-4f8c-bb5e-d9ffb0f7b1cc
| Status             : Running.
| Replication Factor : 3
| YugabyteDB UI      : http://127.0.0.3:15433
```

**Pembahasan.** Setelah node ketiga bergabung, Replication Factor menjadi **3**: setiap tablet kini memiliki tiga replika, masing-masing di zona berbeda (2a, 2b, 2c).

### 5.4 Mengatur data placement (toleransi kegagalan)

```bash
yugabyted configure data_placement --base_dir=${HOME}/var/node1 --fault_tolerance=zone
```

**Output:**

```text
| Status          : Configuration successful.
| Fault Tolerance : Primary Cluster can survive at most any 1 availability zone failure
```

**Pembahasan.** Opsi `--fault_tolerance=zone` menyebar replika lintas zona. Dengan RF 3 dan 3 zona, tiap zona menyimpan satu replika tiap tablet. Bila satu zona mati, dua replika tersisa masih membentuk **mayoritas (quorum 2 dari 3)** pada protokol konsensus Raft, sehingga klaster tetap dapat membaca dan menulis. Hasilnya: *"can survive at most any 1 availability zone failure"*.

### 5.5 Memeriksa status

```bash
yugabyted status --base_dir=${HOME}/var/node1
yugabyted status --base_dir=${HOME}/var/node2
```

**Output (node 1 dan node 2 sama pola):**

```text
| Status             : Running.
| YSQL Status        : Ready
| Replication Factor : 3
| Universe UUID      : 684959e2-8ed8-4f8c-bb5e-d9ffb0f7b1cc
```

**Pembahasan.** Kedua node `Running`, YSQL sudah `Ready` (berbeda dari saat start yang masih `Not Ready`), RF = 3, dan UUID universe sama. Pada log, perintah status node 2 dijalankan dua kali dan status node 3 tidak dijalankan secara terpisah. Kesehatan node 3 sudah terlihat dari output `start`-nya (Running, RF 3) dan dari UI (lihat bawah).

### 5.6 UI YugabyteDB di `localhost:15433`

![UI YugabyteDB Universe overview](image/localhost-15433.png.png)

**Pembahasan gambar.** Ini tampilan tab **Overview** halaman *Universe*:

| Panel | Nilai pada gambar | Arti |
|---|---|---|
| Fault Tolerance | None | Data placement belum dikonfigurasi saat gambar diambil. |
| Replication Factor | 1 | Klaster belum 3 node. |
| Database Version | v2025.2.3.0 | Sesuai versi yang diunduh. |
| Total vCPU / Memory / Disk | 4 / 5.04 GB / 112.71 GB | Sumber daya gabungan node yang berjalan. |
| Encryption / Authentication | None (ikon peringatan) | Sesuai peringatan *insecure mode*. |
| Nodes | 2 total, 2 running, 0 down, 0 bootstrapping | Hanya dua node aktif. |
| Tablets | 13 total, 0 under-replicated, 0 unavailable | Semua tablet sehat dan lengkap replikanya. |
| vCPU | 127.0.0.1 (us-east-2a) 18.89%, 127.0.0.2 (us-east-2b) 15.93% | Beban CPU hanya di dua node. |
| Alerts | `max_user_processes`: *Low max user processes ulimit* (Warning) | Cocok dengan temuan `ulimit -u` = 1392. |

**Penting:** gambar ini diambil **ketika klaster baru berisi 2 node** (setelah node 2 bergabung, sebelum node 3 dan sebelum `configure data_placement`). Karena itu angkanya berbeda dari contoh pada modul (3 node, RF 3, Fault Tolerance *Availability Zone Level*, 19 tablet). Selisih jumlah tablet (13 pada gambar, 19 pada modul) kemungkinan berkaitan dengan jumlah node dan tablet sistem yang ikut dihitung; log tidak merinci penyebab pastinya. Pada klaster 3 node yang sudah dikonfigurasi, UI akan menampilkan RF 3, fault tolerance tingkat zona, dan 3 node `running`, konsisten dengan output terminal di 5.3 sampai 5.5. Grafik *Operations/Sec* dan *Average Latency* di bagian bawah menunjukkan aktivitas sangat rendah dengan sedikit lonjakan saat node baru start (sumbu waktu sekitar 11.57 sampai 12.03).

---

## 6. Langkah 3: Sharding

YugabyteDB membagi tabel menjadi **tablet**. Pemetaan baris ke tablet bergantung pada primary key. Ada dua mekanisme: **range sharding** dan **hash sharding**. Percobaan dilakukan lewat `ysqlsh`:

```bash
ysqlsh -h 127.0.0.1 -U yugabyte -d yugabyte
```

`-h` host, `-U` user, `-d` database. Di dalamnya, `\timing on` menampilkan waktu tiap perintah.

### 6.1 Range sharding

```sql
CREATE TABLE user_range (id INT, name VARCHAR(50), PRIMARY KEY (id ASC));
INSERT INTO user_range VALUES (1,'user range 1'),(2,'user range 2'),(3,'user range 3'),
                              (4,'user range 4'),(5,'user range 5'),(6,'user range 6');

CREATE TABLE users (user_id INT, username VARCHAR, PRIMARY KEY (user_id ASC))
  SPLIT AT VALUES ((3),(6),(9));
INSERT INTO users VALUES (1,'user 1'),(2,'user 2'),(3,'user 3'),(4,'user 4'),(5,'user 5'),(6,'user 6');
```

| Kode | Penjelasan |
|---|---|
| `PRIMARY KEY (id ASC)` | Primary key berurutan naik. Ini yang membuat tabel memakai **range sharding**: baris disimpan terurut berdasarkan `id`. |
| `VALUES (...),(...)` | Memasukkan 6 baris dalam satu perintah. |
| `SPLIT AT VALUES ((3),(6),(9))` | Membagi tabel sejak awal pada titik 3, 6, dan 9. Tiga titik potong menghasilkan **4 tablet**. Tanpa `SPLIT`, range sharding hanya membuat 1 tablet. |

Menurut modul, pembagiannya: tablet 1 untuk id 1 sampai 3, tablet 2 untuk 4 sampai 6, tablet 3 untuk 7 sampai 9, dan tablet 4 untuk id 10 ke atas. Ketepatan batas (apakah nilai 3 jatuh ke tablet pertama atau kedua) tidak terlihat dari output praktik ini; yang terverifikasi adalah **jumlah tablet = 4**.

**Memeriksa jumlah tablet**

```sql
SELECT * FROM yb_table_properties('user_range'::regclass);
SELECT * FROM yb_table_properties('users'::regclass);
```

```text
 num_tablets | num_hash_key_columns | is_colocated | tablegroup_oid | colocation_id
-------------+----------------------+--------------+----------------+---------------
           1 |                    0 | f            |                |            -- user_range

           4 |                    0 | f            |                |            -- users
```

**Pembahasan.** `yb_table_properties` adalah fungsi YugabyteDB untuk melihat properti fisik tabel, dan `::regclass` mengubah nama tabel menjadi OID.

- `user_range` memiliki **1 tablet** (perilaku bawaan range sharding).
- `users` memiliki **4 tablet**, sesuai `SPLIT AT VALUES` dengan tiga titik potong.
- `num_hash_key_columns = 0` pada keduanya: tidak ada kolom hash, membuktikan keduanya memakai range sharding.
- `is_colocated = f`: tabel punya tablet sendiri, tidak berbagi tablet dengan tabel lain.

**Membandingkan query dengan `EXPLAIN (ANALYZE, DIST, COSTS OFF)`**

`ANALYZE` benar-benar menjalankan query dan mencatat waktu aktual, `DIST` menambahkan statistik terdistribusi (permintaan ke storage), `COSTS OFF` menyembunyikan estimasi biaya agar output ringkas. Kolom yang diamati: `Storage Table Read Requests`, `Storage Table Read Execution Time`, `Storage Table Rows Scanned`.

| Query pada `user_range` | Jenis scan | Read Requests | Rows Scanned | Rows Returned | Execution Time |
|---|---|---|---|---|---|
| `SELECT *` | Seq Scan | 1 | 6 | 6 | 1.059 ms |
| `WHERE id=1` | Index Scan (`user_range_pkey`) | 1 | **1** | 1 | 0.933 ms |
| `WHERE id > 2 AND id < 6` | Index Scan (`user_range_pkey`) | 1 | **3** | 3 | 0.747 ms |

**Pembahasan.**

1. `SELECT *`: tidak ada filter, jadi **semua baris dibaca** (6 dari 6) dengan *Seq Scan*.
2. `WHERE id=1`: memakai *Index Scan* pada primary key (`Index Cond: (id = 1)`). Hanya **1 baris** dibaca.
3. `WHERE id > 2 AND id < 6`: *Index Scan* dengan `Index Cond: ((id > 2) AND (id < 6))`. Baris yang dibaca **persis sama dengan baris yang cocok (3)**, tidak membaca seluruh tabel. Ini keunggulan range sharding: data terurut sehingga rentang cukup dibaca secara berurutan.

Catatan membaca angka waktu: query `user_range` pertama menunjukkan `Catalog Read Requests` 9, 4, dan 7 (pembacaan katalog/metadata yang pertama kali, sehingga *Planning Time* lebih besar, 4.809 ms pada query pertama). Pada query berikutnya ke tabel lain, nilai ini 0 karena metadata sudah ada di cache. Karena tabelnya hanya 6 baris dan tiap query dijalankan sekali, **selisih milidetik tidak boleh dianggap bukti performa**; yang dapat dipercaya adalah perbedaan `Rows Scanned`.

Modul juga menyebut bahwa untuk tabel yang di-*split* ke beberapa tablet, query berdasarkan kolom kunci akan cepat. Hal ini terlihat pada `users` (4 tablet) pada modul: `WHERE user_id=1` hanya membaca 1 baris. Pada log praktik ini, query `EXPLAIN` terhadap `users` tidak dijalankan; yang dijalankan adalah `yb_table_properties('users')` yang membuktikan pembagian 4 tablet.

### 6.2 Hash sharding

```sql
CREATE TABLE user_hash (id INT, name VARCHAR, PRIMARY KEY (id HASH));
INSERT INTO user_hash VALUES (1,'user hash 1'),(2,'user hash 2'),(3,'user hash 3'),
                             (4,'user hash 4'),(5,'user hash 5'),(6,'user hash 6');
SELECT * FROM user_hash;
```

`PRIMARY KEY (id HASH)` membuat YugabyteDB menghitung **fungsi hash** dari `id`, dan hasil hash itulah yang menentukan tablet. Baris dengan id berdekatan tersebar acak ke tablet berbeda, sehingga beban merata.

**Output `SELECT *`:**

```text
 id |    name
----+-------------
  5 | user hash 5
  1 | user hash 1
  6 | user hash 6
  4 | user hash 4
  2 | user hash 2
  3 | user hash 3
```

**Pembahasan.** Urutan hasil **acak (5, 1, 6, 4, 2, 3)**, sedangkan `user_range` terurut 1 sampai 6. Ini bukti langsung bahwa pada hash sharding baris disimpan menurut nilai hash, bukan menurut nilai id.

| Query pada `user_hash` | Jenis scan | Read Requests | Rows Scanned | Rows Returned | Execution Time |
|---|---|---|---|---|---|
| `SELECT *` | Seq Scan | 1 | 6 | 6 | 0.961 ms |
| `WHERE id=1` | Index Scan (`user_hash_pkey`) | 1 | **1** | 1 | 0.848 ms |
| `WHERE id>2 AND id<6` | **Seq Scan** + `Storage Filter` | 1 | **6** | 3 | 10.305 ms |

**Pembahasan.**

1. `SELECT *`: semua baris dibaca. Pada modul, jumlah permintaan baca setara jumlah tablet; di sini terlihat 1 permintaan.
2. `WHERE id=1`: pencarian **titik** tetap efisien. Nilai hash `id=1` langsung menunjuk tablet dan baris yang tepat, hanya 1 baris dibaca.
3. `WHERE id>2 AND id<6`: **tidak efisien**. Rencana berubah menjadi *Seq Scan* dengan `Storage Filter: ((id > 2) AND (id < 6))`: **seluruh 6 baris dibaca** lalu disaring menjadi 3. Alasannya, nilai hash menghilangkan urutan id, sehingga id 3, 4, 5 tidak berdekatan secara fisik dan tidak bisa dibaca sebagai rentang. Pada data besar, ini berarti memindai seluruh tabel di seluruh tablet.

### 6.3 Perbandingan range vs hash

| Aspek | Range sharding (`ASC`) | Hash sharding (`HASH`) |
|---|---|---|
| Urutan data | Terurut menurut key | Acak menurut hash |
| Tablet bawaan | 1 (bisa diatur `SPLIT AT`) | Dibagi otomatis oleh sistem |
| Query satu baris | Cepat (1 baris dibaca) | Cepat (1 baris dibaca) |
| Query rentang | Cepat: baris dibaca = baris cocok (3 dari 3) | Lambat: seluruh baris dibaca (6 untuk 3 hasil) |
| Distribusi beban | Bisa timpang (*hotspot*) jika key naik terus | Merata antar tablet |
| Cocok untuk | Rentang, urutan, tanggal, `ORDER BY` | Pencarian per key, beban tulis tinggi |

Singkatnya: pilih **range** bila sering melakukan query rentang; pilih **hash** bila akses dominan per key dan ingin beban menyebar merata.

---

## 7. Langkah 4: Shutdown

```bash
for n in 3 2 1; do yugabyted stop --base_dir=${HOME}/var/node$n; done
```

**Output:**

```text
Stopped yugabyted using config /Users/usatjalung/var/node3/conf/yugabyted.conf.
Stopped yugabyted using config /Users/usatjalung/var/node2/conf/yugabyted.conf.
Stopped yugabyted using config /Users/usatjalung/var/node1/conf/yugabyted.conf.
```

**Penjelasan kode.** `for n in 3 2 1; do ...; done` mengulang perintah stop untuk node 3, 2, lalu 1, dengan `$n` mengisi nama folder. `--base_dir` menentukan node mana yang dihentikan; yugabyted membaca konfigurasi dari `conf/yugabyted.conf` di folder itu (tampil pada pesan hasil).

**Pembahasan.** Urutan dibalik (3, 2, 1) agar node 1, yaitu node tempat node lain bergabung (`--join`) dan tempat `configure data_placement` dijalankan, dihentikan **paling akhir**. Ketiga node berhenti dengan bersih, dan data tetap tersimpan di `~/var/node1..3/data`, sehingga bisa dijalankan lagi tanpa kehilangan tabel. Data baru hilang hanya jika memakai `yugabyted destroy`.

Setelah shutdown, log mencatat tiga perintah persiapan agar klaster dapat dijalankan lagi:

```bash
source ~/env/zsh/dbms/yugabytedb
sudo ifconfig lo0 alias 127.0.0.2 up
sudo ifconfig lo0 alias 127.0.0.3 up
```

Ini perlu karena `source` hanya berlaku per shell, dan alias IP loopback hilang setelah komputer restart.

---

## 8. Perbedaan dengan Modul (Linux vs macOS)

| Hal | Modul (Linux/WSL) | Pengerjaan ini (macOS) |
|---|---|---|
| Berkas unduhan | `yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz` | `...-darwin-arm64.tar.gz` (otomatis pilih arm64/x86_64) |
| Ekstrak | `tar -xvf` (menampilkan daftar file) | `tar -xf` (senyap) |
| Karantina file | Tidak ada | `xattr -r -d com.apple.quarantine` |
| Modul FIPS | `fips.so` | `fips.dylib` |
| Batas sistem | Edit `/etc/security/limits.conf` lalu restart | `launchctl limit maxfiles/maxproc` + `ulimit` di file env |
| File env | `~/env/bash/dbms/yugabytedb` (bash) | `~/env/zsh/dbms/yugabytedb` (zsh) + baris `ulimit` |
| IP node 2 dan 3 | Otomatis tersedia | Harus `ifconfig lo0 alias 127.0.0.2/3` |
| Direktori home | `/home/bpdp/...` | `/Users/usatjalung/...` |
| UUID universe | `da33ffb4-...` | `684959e2-8ed8-4f8c-bb5e-d9ffb0f7b1cc` |
| Nilai waktu `EXPLAIN` | contoh modul | berbeda (mesin berbeda), tetapi pola `Rows Scanned` sama |

---

## 9. Catatan dan Temuan

1. **Batas proses tidak berhasil naik.** `ulimit -u` tetap 1392, sehingga peringatan *max user processes* muncul pada ketiga node dan sebagai *alert* di UI. Peringatan ini tidak menghentikan klaster. Untuk membersihkannya di macOS, batas proses harus dinaikkan pada level sistem (batas bawaan macOS membatasi proses per pengguna), atau peringatan dapat diabaikan untuk latihan lokal.
2. **Klaster insecure.** Tidak ada autentikasi dan enkripsi; hanya untuk belajar di laptop.
3. **Screenshot UI diambil pada kondisi 2 node** (RF 1, fault tolerance None, 13 tablet), bukan kondisi akhir 3 node. Kondisi akhir dibuktikan oleh output terminal (RF 3, fault tolerance zona).
4. **Input *paste* tampak kacau di log.** Satu blok SQL panjang ditempel sekaligus, sehingga teks terlihat tercampur (mis. `EXCREATE TABLE`) dan perintah terakhir berakhir dengan `\q`. Semua statement tetap dieksekusi berurutan dan hasilnya benar; ysqlsh keluar karena `\q`.
5. **Tabel `users` tidak di-`EXPLAIN`.** Hanya dibuktikan memiliki 4 tablet. Tablet tabel `user_hash` juga tidak diperiksa dengan `yb_table_properties`; bila ingin melengkapi, jalankan `SELECT * FROM yb_table_properties('user_hash'::regclass);`.
6. **Waktu eksekusi tidak dibandingkan secara ketat.** Data hanya 6 baris dan tiap query dijalankan sekali, jadi dasar kesimpulan adalah `Rows Scanned` dan jenis scan, bukan milidetik.

---

## 10. Kesimpulan

- YugabyteDB 2025.2.3.0 (LTS) berhasil dipasang di macOS dan lolos uji `post_install.sh` (`INSTALL PASSED`).
- Klaster **3 node** (127.0.0.1, .2, .3) di tiga zona berhasil dibuat dengan **Replication Factor 3**, dan fault tolerance tingkat zona diaktifkan: klaster dapat bertahan dari kegagalan 1 zona.
- **Range sharding** cocok untuk query rentang (3 baris cocok = 3 baris dibaca) dan dapat dipecah manual dengan `SPLIT AT VALUES` (4 tablet pada tabel `users`).
- **Hash sharding** efisien untuk pencarian satu key (1 baris dibaca) tetapi tidak untuk rentang (6 baris dibaca untuk 3 hasil, dengan `Storage Filter`).
- Seluruh node dimatikan dengan `yugabyted stop` per `base_dir`, dengan data tetap utuh.
