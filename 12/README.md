<h1 align="center">Modul 12: Teknologi P2P (Peer-to-Peer)</h1>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white">
  <img alt="Protocol" src="https://img.shields.io/badge/Protocol-TCP%20Socket-0A7EA4">
  <img alt="Hash" src="https://img.shields.io/badge/Hash-SHA--1-4C9A2A">
  <img alt="DHT" src="https://img.shields.io/badge/P2P-DHT-8E44AD">
  <img alt="BitTorrent" src="https://img.shields.io/badge/BitTorrent-Metadata-D35400">
  <img alt="Library" src="https://img.shields.io/badge/bcoding-1.5-B8860B">
  <img alt="OS" src="https://img.shields.io/badge/OS-Kali%20Linux-557C94?logo=kalilinux&logoColor=white">
</p>

<p align="center"><b>Chat Socket</b> · <b>Distributed Hash Table</b> · <b>BitTorrent</b></p>

<p align="center">
  <b>Praktikum Sistem Terdistribusi dan Terdesentralisasi</b><br>
  Program Studi Informatika – Universitas Teknologi Digital Indonesia
</p>


| | |
|---|---|
| **Nama** | Usat Jalung |
| **NIM** | 255410017 |
| **Kelas** | IF-1 |
| **Lingkungan** | Kali Linux, Python 3 |

---


## Daftar Isi

1. [Pengantar](#0-pengantar)
2. [Tautan Repositori](#tautan-repositori)
3. [Struktur Folder](#struktur-folder)
4. [Persiapan Lingkungan](#persiapan-lingkungan)
5. [Bagian 1 – Koneksi Antar Node (Chat P2P)](#1-koneksi-antar-node-chat-p2p)
6. [Bagian 2 – DHT (Distributed Hash Table)](#2-dht-distributed-hash-table)
7. [Bagian 3 – Torrent](#3-torrent)
8. [Ringkasan: Apa yang Diubah](#ringkasan-apa-yang-diubah-dari-kode-modul)
9. [Kesimpulan](#kesimpulan)

---

## 0. Pengantar

Teknologi **P2P** terdiri atas sekumpulan *node* yang terhubung langsung tanpa server perantara. Setiap node berfungsi sebagai **client sekaligus server**. Penggunaannya antara lain berbagi file, aplikasi chat, dan game.

| No | Topik | Source code | Bukti terminal |
|----|-------|-------------|----------------|
| 1 | Koneksi antar node (chat socket) | [`src/01/simple_chat.py`](src/01/simple_chat.py) | [`node1`](01_Koneksi_Antar_Nodes_Chat_P2P/01_simple_chat_terminal_node1.txt), [`node2`](01_Koneksi_Antar_Nodes_Chat_P2P/01_simple_chat_terminal_node2.txt) |
| 2 | Simulasi Distributed Hash Table | [`src/02/dht.py`](src/02/dht.py) | [`02_dht_terminal.txt`](02_DHT_Distributed_Hash_Table/02_dht_terminal.txt) |
| 3 | Membaca metadata file `.torrent` | [`src/03/read_torrent.py`](src/03/read_torrent.py) | [`install & run`](03_Torrent_Metadata/03_torrent_terminal_install_dan_run.txt), [`sesudah diubah`](03_Torrent_Metadata/03_torrent_terminal_sesudah_diubah.txt) |

---

## Tautan Repositori

Seluruh hasil praktikum Modul 12 tersimpan di repositori [`prak-dis-dec`](https://github.com/usatjalung25-stack/prak-dis-dec) (commit `4cbdea1`, folder `12`).

| Isi | Tautan |
|-----|--------|
| Hasil Tugas 1 – Koneksi Antar Nodes (Chat P2P) | [`01_Koneksi_Antar_Nodes_Chat_P2P`](https://github.com/usatjalung25-stack/prak-dis-dec/tree/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/01_Koneksi_Antar_Nodes_Chat_P2P) |
| Hasil Tugas 2 – DHT (Distributed Hash Table) | [`02_DHT_Distributed_Hash_Table`](https://github.com/usatjalung25-stack/prak-dis-dec/tree/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/02_DHT_Distributed_Hash_Table) |
| Hasil Tugas 3 – Torrent Metadata | [`03_Torrent_Metadata`](https://github.com/usatjalung25-stack/prak-dis-dec/tree/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/03_Torrent_Metadata) |
| Gambar / screenshot | [`image`](https://github.com/usatjalung25-stack/prak-dis-dec/tree/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/image) |
| Pembuatan kode (log setup source) | [`00_setup_source_modul12.txt`](https://github.com/usatjalung25-stack/prak-dis-dec/blob/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/00_setup_source_modul12.txt) |
| File kode 1, 2, dan 3 | [`src`](https://github.com/usatjalung25-stack/prak-dis-dec/tree/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/src) |

---

## Struktur Folder

```text
12/
├── README.md
├── 00_setup_source_modul12.txt            # log pembuatan folder & file source
├── 01_Koneksi_Antar_Nodes_Chat_P2P/
│   ├── 01_simple_chat_terminal_node1.txt
│   └── 01_simple_chat_terminal_node2.txt
├── 02_DHT_Distributed_Hash_Table/
│   └── 02_dht_terminal.txt
├── 03_Torrent_Metadata/
│   ├── 03_read_torrent_sebelum_diubah.py
│   ├── 03_read_torrent_sesudah_diubah.py
│   ├── 03_torrent_terminal_install_dan_run.txt
│   └── 03_torrent_terminal_sesudah_diubah.txt
├── image/
│   └── 03_torrent_screenshot_fosstorrents.png
└── src/
    ├── 01/simple_chat.py
    ├── 02/dht.py
    └── 03/
        ├── read_torrent.py
        ├── requirements.txt
        └── FreeBSD-15.0-RELEASE-amd64-bootonly.iso.torrent
```

## Persiapan Lingkungan

Semua source dibuat di `~/Documents/src/` (lihat [`00_setup_source_modul12.txt`](00_setup_source_modul12.txt)):

```bash
BASE=~/Documents/src
mkdir -p $BASE/01 $BASE/02 $BASE/03
```

Bagian 1 dan 2 hanya memakai library bawaan Python. Bagian 3 memerlukan `bcoding`, dipasang di *virtual environment*:

```bash
cd ~/Documents/src/03
python3 -m venv venv
source venv/bin/activate
pip install bcoding
```

Output instalasi:

```text
Collecting bcoding
  Using cached bcoding-1.5-py2.py3-none-any.whl.metadata (741 bytes)
Using cached bcoding-1.5-py2.py3-none-any.whl (4.4 kB)
Installing collected packages: bcoding
Successfully installed bcoding-1.5
```

---

## 1. Koneksi Antar Node (Chat P2P)

🔗 Hasil tugas: [`01_Koneksi_Antar_Nodes_Chat_P2P`](https://github.com/usatjalung25-stack/prak-dis-dec/tree/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/01_Koneksi_Antar_Nodes_Chat_P2P) · Kode: [`src`](https://github.com/usatjalung25-stack/prak-dis-dec/tree/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/src) · Pembuatan kode: [`00_setup_source_modul12.txt`](https://github.com/usatjalung25-stack/prak-dis-dec/blob/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/00_setup_source_modul12.txt)

Program: [`src/01/simple_chat.py`](src/01/simple_chat.py)

### Kode

```python
import socket
import threading
import sys

def terima_pesan(port_saya):
    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

    try:
        # a. Membuka port yang menerima pesan
        server_socket.bind(('0.0.0.0', port_saya))
        server_socket.listen(1)
        print(f"\n[SERVER] Mendengarkan di port {port_saya}...", file=sys.stderr)

        koneksi, alamat_peer = server_socket.accept()
        print(f"\n[SERVER] Terhubung dengan peer: {alamat_peer}", file=sys.stderr)

        # b. Menerima pesan
        while True:
            data = koneksi.recv(1024)
            if not data:
                print("\n[SERVER] Peer memutuskan koneksi.", file=sys.stderr)
                break
            print(f"\n[Peer]: {data.decode('utf-8')}")

    except Exception as e:
        print(f"[SERVER] Error: {e}", file=sys.stderr)
    finally:
        server_socket.close()


def kirim_pesan(ip_tujuan, port_tujuan):
    # a. Membuka koneksi keluar ke peer
    client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

    print(f"[CLIENT] Mencoba terhubung ke {ip_tujuan}:{port_tujuan}...", file=sys.stderr)
    try:
        client_socket.connect((ip_tujuan, port_tujuan))
        print("[CLIENT] Sukses terhubung!", file=sys.stderr)

        print("Silakan ketik pesan dan tekan Enter (Ketik 'keluar' untuk berhenti):")
        # c. Mengirim pesan
        while True:
            pesan = input()
            if pesan.lower() == 'keluar':
                break
            client_socket.sendall(pesan.encode('utf-8'))

    except Exception as e:
        print(f"[CLIENT] Gagal terhubung atau mengirim pesan: {e}", file=sys.stderr)
    finally:
        client_socket.close()


if __name__ == "__main__":
    print("=== Praktikum Modul 12 - Sub 01 ===")

    port_lokal = int(input("Masukkan PORT LOKAL untuk server Anda (contoh: 5001): "))

    thread_server = threading.Thread(target=terima_pesan, args=(port_lokal,))
    thread_server.daemon = True
    thread_server.start()

    import time
    time.sleep(1)

    print("\n--- Konfigurasi Hubungan ke Peer Lain ---")
    ip_target = input("Masukkan IP TARGET (Peer tujuan, contoh: 192.168.1.10 atau localhost): ")
    port_target = int(input("Masukkan PORT TARGET (Port server peer tujuan): "))

    kirim_pesan(ip_target, port_target)

    print("\nProgram Selesai.")
```

### Tugas 1 – Cara menjalankan

Buka **dua terminal** (dua node) di komputer yang sama, lalu jalankan program di keduanya. Port lokal masing-masing node harus berbeda, dan port target diisi dengan port lokal lawan.

| | Node 1 | Node 2 |
|---|---|---|
| Perintah | `python3 simple_chat.py` | `python3 simple_chat.py` |
| PORT LOKAL | `5001` | `5002` |
| IP TARGET | `localhost` | `localhost` |
| PORT TARGET | `5002` | `5001` |

```bash
cd ~/Documents/src/01
python3 simple_chat.py
```

Jika dijalankan di dua komputer berbeda dalam satu jaringan, ganti `localhost` dengan alamat IP komputer lawan (cek dengan `ip a`). Setelah muncul `[CLIENT] Sukses terhubung!`, ketik pesan lalu tekan **Enter**. Ketik `keluar` untuk berhenti.

### Output

**Node 1 (port 5001)**

```text
┌──(usat㉿kali)-[~/Documents/src/01]
└─$ python3 simple_chat.py
=== Praktikum Modul 12 - Sub 01 ===
Masukkan PORT LOKAL untuk server Anda (contoh: 5001): 5001

[SERVER] Mendengarkan di port 5001...

--- Konfigurasi Hubungan ke Peer Lain ---
Masukkan IP TARGET (Peer tujuan, contoh: 192.168.1.10 atau localhost): localhost
Masukkan PORT TARGET (Port server peer tujuan): 5002
[CLIENT] Mencoba terhubung ke localhost:5002...
[CLIENT] Sukses terhubung!
Silakan ketik pesan dan tekan Enter (Ketik 'keluar' untuk berhenti):

[SERVER] Terhubung dengan peer: ('127.0.0.1', 35288)
HAI AKU USAT

[Peer]: AKU CELSI
SALAM KENAL CELSI

[Peer]: SALAM KENAL JUGA USAT
KALAU BOLEH TAU KAMU YAH YANG JATUH DI PARIT TADI

[Peer]: OLAHHH YAH ITU SAYA MALU BANGET LAGI, MALU DITAMBAH RASA SAKIT AHHAHHH
KO KAMU BISA JATUH KAMU NGA LIAT ITU PARIT

[Peer]: TERLALU FOKUS  KE HP 
WOLAHHH

[Peer]: TERIMA KASIH YAH UDAH NOLONGIN AKU TADI
EHEHH YAH SAMA-SAMA LAIN KALI HATI-HATI YAH

[Peer]: OKEE USAT
```

**Node 2 (port 5002)**

```text
┌──(usat㉿kali)-[~/Documents/src/01]
└─$ python3 simple_chat.py
=== Praktikum Modul 12 - Sub 01 ===
Masukkan PORT LOKAL untuk server Anda (contoh: 5001): 5002

[SERVER] Mendengarkan di port 5002...

--- Konfigurasi Hubungan ke Peer Lain ---
Masukkan IP TARGET (Peer tujuan, contoh: 192.168.1.10 atau localhost): localhost
Masukkan PORT TARGET (Port server peer tujuan): 5001
[SERVER] Terhubung dengan peer: ('127.0.0.1', 37336)

[CLIENT] Mencoba terhubung ke localhost:5001...
[CLIENT] Sukses terhubung!
Silakan ketik pesan dan tekan Enter (Ketik 'keluar' untuk berhenti):

[Peer]: HAI AKU USAT
AKU CELSI

[Peer]: SALAM KENAL CELSI
SALAM KENAL JUGA USAT

[Peer]: KALAU BOLEH TAU KAMU YAH YANG JATUH DI PARIT TADI
OLAHHH YAH ITU SAYA MALU BANGET LAGI, MALU DITAMBAH RASA SAKIT AHHAHHH

[Peer]: KO KAMU BISA JATUH KAMU NGA LIAT ITU PARIT
TERLALU FOKUS  KE HP 

[Peer]: WOLAHHH
TERIMA KASIH YAH UDAH NOLONGIN AKU TADI

[Peer]: EHEHH YAH SAMA-SAMA LAIN KALI HATI-HATI YAH
OKEE USAT
```

**Cara membaca output:**

| Output | Arti |
|--------|------|
| `[SERVER] Mendengarkan di port ...` | Thread server sudah membuka port dan menunggu peer |
| `[CLIENT] Sukses terhubung!` | Koneksi keluar ke peer lawan berhasil |
| `[SERVER] Terhubung dengan peer: ('127.0.0.1', 35288)` | Peer lawan menyambung ke server kita. Angka 35288 adalah port sementara milik sisi client lawan, dipilih otomatis oleh OS |
| `[Peer]: ...` | Pesan yang **diterima** dari lawan bicara |
| Teks tanpa awalan | Pesan yang **kita ketik** (dikirim) |

Urutan baris `[SERVER] Terhubung...` berbeda di kedua node. Di Node 1 muncul setelah `Sukses terhubung`, sedangkan di Node 2 muncul sebelum `[CLIENT] Mencoba terhubung`. Ini wajar karena server berjalan di **thread terpisah**: server Node 2 langsung menerima koneksi begitu Node 1 menyambung, bahkan saat Node 2 masih mengetik port targetnya.

### Eksperimen tambahan (sesuai perintah "silakan bereksperimen")

**Eksperimen 1 – Terhubung ke port yang tidak ada yang mendengarkan.** Node dijalankan dengan port lokal `5003`, tetapi port target diisi `5999` (tidak ada node di sana):

```text
=== Praktikum Modul 12 - Sub 01 ===
Masukkan PORT LOKAL untuk server Anda (contoh: 5001): 5003

[SERVER] Mendengarkan di port 5003...

--- Konfigurasi Hubungan ke Peer Lain ---
Masukkan IP TARGET (Peer tujuan, contoh: 192.168.1.10 atau localhost): localhost
Masukkan PORT TARGET (Port server peer tujuan): 5999
[CLIENT] Mencoba terhubung ke localhost:5999...
[CLIENT] Gagal terhubung atau mengirim pesan: [Errno 111] Connection refused

Program Selesai.
```

Artinya: koneksi **ditolak** karena tidak ada program yang `listen` di port 5999. Pesan ini berasal dari blok `except` di `kirim_pesan()`.

**Eksperimen 2 – Variasi lain yang bisa dicoba dan dicapture:**

| Eksperimen | Cara | Hasil yang diharapkan |
|------------|------|-----------------------|
| Dua laptop berbeda | Ganti `localhost` dengan IP lawan (`ip a`) | Chat tetap jalan lewat Wi-Fi/LAN |
| Salah satu keluar | Ketik `keluar` di satu node | Node lawan menampilkan `[SERVER] Peer memutuskan koneksi.` |
| Port sudah dipakai | Jalankan dua node dengan port lokal yang sama | Muncul error `Address already in use` |

### Tugas 2 – Penjelasan bagian program

**a. Membuka port yang akan menerima dan mengirim pesan**

*Port penerima (sisi server)*, di `terima_pesan()`:

```python
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_socket.bind(('0.0.0.0', port_saya))
server_socket.listen(1)
koneksi, alamat_peer = server_socket.accept()
```

| Baris | Fungsi |
|-------|--------|
| `socket.socket(AF_INET, SOCK_STREAM)` | Membuat socket IPv4 (`AF_INET`) dengan protokol TCP (`SOCK_STREAM`) |
| `bind(('0.0.0.0', port_saya))` | Mengikat socket ke port lokal di semua interface jaringan, agar peer lain bisa terhubung |
| `listen(1)` | Mulai mendengarkan koneksi masuk (antrean maksimal 1) |
| `accept()` | Menunggu sampai ada peer terhubung, lalu menghasilkan socket koneksi dan alamat peer |

*Port pengirim (sisi client)*, di `kirim_pesan()`:

```python
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client_socket.connect((ip_tujuan, port_tujuan))
```

`connect()` membuat koneksi TCP keluar ke IP dan port server milik peer lawan.

Agar satu program bisa menerima dan mengirim **bersamaan**, fungsi server dijalankan di thread terpisah. Inilah yang membuat satu node berperan sebagai client sekaligus server:

```python
thread_server = threading.Thread(target=terima_pesan, args=(port_lokal,))
thread_server.daemon = True
thread_server.start()
```

`daemon = True` membuat thread server otomatis berhenti saat program utama selesai. `time.sleep(1)` memberi waktu agar server siap sebelum client mulai menyambung.

**b. Menerima pesan** (`terima_pesan()`)

```python
while True:
    data = koneksi.recv(1024)
    if not data:
        break
    print(f"\n[Peer]: {data.decode('utf-8')}")
```

- `recv(1024)` membaca maksimal 1024 byte dari peer.
- Jika `data` kosong, peer sudah menutup koneksi, sehingga perulangan berhenti.
- `decode('utf-8')` mengubah byte menjadi teks.

**c. Mengirim pesan** (`kirim_pesan()`)

```python
while True:
    pesan = input()
    if pesan.lower() == 'keluar':
        break
    client_socket.sendall(pesan.encode('utf-8'))
```

- `input()` membaca teks yang diketik pengguna.
- Mengetik `keluar` menghentikan perulangan, lalu socket ditutup di blok `finally`.
- `encode('utf-8')` mengubah teks menjadi byte, dan `sendall()` mengirim seluruhnya ke peer.

### 💡 Contoh nyata: seperti telepon rumah

| Di dunia nyata | Di program |
|----------------|------------|
| Nomor telepon rumah | **IP address** (`localhost` / `192.168.1.10`) |
| Nomor ekstensi di rumah itu | **Port** (`5001`, `5002`) |
| Memasang telepon dan menyalakan nada dering | `bind` + `listen` (membuka port) |
| Menunggu telepon berdering lalu mengangkatnya | `accept()` |
| Mendengarkan suara lawan bicara | `recv()` (menerima pesan) |
| Berbicara ke telepon | `sendall()` (mengirim pesan) |
| Memutar nomor orang lain | `connect()` |
| Menutup telepon | `close()` / mengetik `keluar` |

Setiap node adalah **satu rumah yang punya telepon masuk dan telepon keluar sekaligus**, tanpa operator di tengah. Itulah arti P2P. Contoh pemakaian nyata: chat antar komputer di satu jaringan lab atau warnet, dan game LAN yang pemainnya langsung terhubung satu sama lain.

Contoh alur dari log kamu: Usat (node 5001) memutar nomor 5002 → server Celsi **mengangkat** (`Terhubung dengan peer`) → Usat mengetik `HAI AKU USAT` → di layar Celsi muncul `[Peer]: HAI AKU USAT`. Celsi juga memutar 5001, sehingga percakapan berjalan dua arah.

---

## 2. DHT (Distributed Hash Table)

🔗 Hasil tugas: [`02_DHT_Distributed_Hash_Table`](https://github.com/usatjalung25-stack/prak-dis-dec/tree/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/02_DHT_Distributed_Hash_Table) · Kode: [`src`](https://github.com/usatjalung25-stack/prak-dis-dec/tree/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/src) · Pembuatan kode: [`00_setup_source_modul12.txt`](https://github.com/usatjalung25-stack/prak-dis-dec/blob/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/00_setup_source_modul12.txt)

Program: [`src/02/dht.py`](src/02/dht.py)

### Kode

```python
import hashlib

def hitung_hash_8bit(teks):
    sha1 = hashlib.sha1(teks.encode('utf-8')).hexdigest()
    return int(sha1[-2:], 16)

class NodeP2P:
    def __init__(self, nama_node):
        self.nama = nama_node
        self.id = hitung_hash_8bit(nama_node)
        self.penyimpanan_lokal = {}
        print(f"Node '{self.nama}' berhasil dibuat dengan ID: {self.id}")

class LingkaranDHT:
    def __init__(self):
        self.daftar_node = []

    def tambah_node(self, node):
        self.daftar_node.append(node)
        self.daftar_node.sort(key=lambda x: x.id)

    def cari_node_terdekat(self, key_data):
        for node in self.daftar_node:
            if node.id >= key_data:
                return node
        return self.daftar_node[0]

    def simpan_data(self, nama_file, isi_konten):
        key_data = hitung_hash_8bit(nama_file)
        node_target = self.cari_node_terdekat(key_data)

        node_target.penyimpanan_lokal[key_data] = (nama_file, isi_konten)
        print(f"[SIMPAN] File '{nama_file}' (Key ID: {key_data}) disimpan di Node '{node_target.nama}' (Node ID: {node_target.id})")

    def cari_data(self, nama_file):
        key_data = hitung_hash_8bit(nama_file)
        node_target = self.cari_node_terdekat(key_data)

        print(f"\n[PENCARIAN] Mencari file '{nama_file}' dengan Key ID: {key_data}...")
        print(f"[ROUTING] Request diarahkan ke Node terdekat: '{node_target.nama}' (Node ID: {node_target.id})")

        if key_data in node_target.penyimpanan_lokal:
            nama, konten = node_target.penyimpanan_lokal[key_data]
            print(f"[SUKSES] Data ditemukan! Isi konten: '{konten}'")
        else:
            print("[GAGAL] Data tidak ditemukan di jaringan.")

if __name__ == "__main__":
    print("=== Praktikum Modul 12 - Teknologi P2P - Simulasi Distributed Hash Table (DHT) ===")

    dht = LingkaranDHT()

    node_a = NodeP2P("Node A")
    node_b = NodeP2P("Node B")
    node_c = NodeP2P("Node C")

    dht.tambah_node(node_a)
    dht.tambah_node(node_b)
    dht.tambah_node(node_c)

    print("\nUrutan Node dalam Lingkaran DHT (Ring):")
    for n in dht.daftar_node:
        print(f" -> Node ID: {n.id} ({n.nama})")

    dht.simpan_data("tugas_jaringan.pdf", "Konten: Laporan Praktikum Modul 1")
    dht.simpan_data("foto_makrab.jpg", "Konten: Data biner gambar makrab angkatan")
    dht.simpan_data("source_code.py", "Konten: print('Hello P2P')")

    dht.cari_data("tugas_jaringan.pdf")
    dht.cari_data("source_code.py")
    dht.cari_data("praktikum.py")
```

### Tugas 1 – Cara menjalankan

```bash
cd ~/Documents/src/02
python3 dht.py
```

### Output

```text
=== Praktikum Modul 12 - Teknologi P2P - Simulasi Distributed Hash Table (DHT) ===
Node 'Node A' berhasil dibuat dengan ID: 129
Node 'Node B' berhasil dibuat dengan ID: 217
Node 'Node C' berhasil dibuat dengan ID: 92

Urutan Node dalam Lingkaran DHT (Ring):
 -> Node ID: 92 (Node C)
 -> Node ID: 129 (Node A)
 -> Node ID: 217 (Node B)
[SIMPAN] File 'tugas_jaringan.pdf' (Key ID: 115) disimpan di Node 'Node A' (Node ID: 129)
[SIMPAN] File 'foto_makrab.jpg' (Key ID: 124) disimpan di Node 'Node A' (Node ID: 129)
[SIMPAN] File 'source_code.py' (Key ID: 159) disimpan di Node 'Node B' (Node ID: 217)

[PENCARIAN] Mencari file 'tugas_jaringan.pdf' dengan Key ID: 115...
[ROUTING] Request diarahkan ke Node terdekat: 'Node A' (Node ID: 129)
[SUKSES] Data ditemukan! Isi konten: 'Konten: Laporan Praktikum Modul 1'

[PENCARIAN] Mencari file 'source_code.py' dengan Key ID: 159...
[ROUTING] Request diarahkan ke Node terdekat: 'Node B' (Node ID: 217)
[SUKSES] Data ditemukan! Isi konten: 'Konten: print('Hello P2P')'

[PENCARIAN] Mencari file 'praktikum.py' dengan Key ID: 68...
[ROUTING] Request diarahkan ke Node terdekat: 'Node C' (Node ID: 92)
[GAGAL] Data tidak ditemukan di jaringan.
```

### Tugas 2 – Apa yang dilakukan program?

Program mensimulasikan **Distributed Hash Table** dengan 3 node yang disusun dalam lingkaran (*ring*) berdasarkan ID:

1. **`hitung_hash_8bit()`** menghitung SHA-1 dari sebuah teks, lalu hanya mengambil 2 digit heksadesimal terakhir (8 bit), sehingga hasilnya angka **0–255**. Fungsi ini dipakai untuk membuat **ID node** (dari nama node) dan **Key ID data** (dari nama file).
2. **`NodeP2P`** mewakili satu peer: punya nama, ID, dan penyimpanan lokal berupa dictionary.
3. **`LingkaranDHT`** menyimpan daftar node yang selalu diurutkan berdasarkan ID (membentuk ring).
4. **`simpan_data()`** menghitung Key ID file, mencari node tujuan, lalu menyimpan file di node tersebut.
5. **`cari_data()`** menghitung Key ID file, mengarahkan permintaan ke node yang bertanggung jawab (*routing*), lalu memeriksa apakah data ada di sana.

**Aturan penentuan node:** data disimpan di node pertama yang ID-nya **lebih besar atau sama dengan** Key ID data. Jika tidak ada (key lebih besar dari semua ID node), data kembali ke node pertama di ring (*wrap-around*).

**Penjelasan hasil output:**

| File | Key ID | Node tujuan | Alasan |
|------|--------|-------------|--------|
| `tugas_jaringan.pdf` | 115 | Node A (129) | Node pertama dengan ID ≥ 115 |
| `foto_makrab.jpg` | 124 | Node A (129) | Node pertama dengan ID ≥ 124 |
| `source_code.py` | 159 | Node B (217) | Node C (92) dan A (129) lebih kecil dari 159, jadi B (217) |
| `praktikum.py` | 68 | Node C (92) | Request diarahkan ke C, tetapi file ini **tidak pernah disimpan**, jadi hasilnya `[GAGAL]` |

Hash SHA-1 bersifat deterministik, sehingga nama yang sama selalu menghasilkan ID yang sama di komputer mana pun.

### 💡 Contoh nyata: seperti kos-kosan dengan nomor kamar

Bayangkan 3 kamar kos bernomor **92, 129, 217** (itu Node C, A, B). Aturannya: *barang disimpan di kamar pertama yang nomornya sama atau lebih besar dari nomor barang*.

| Barang (file) | Nomor barang (Key ID) | Disimpan di kamar | Alasan |
|---------------|-----------------------|-------------------|--------|
| `tugas_jaringan.pdf` | 115 | 129 (Node A) | 92 terlalu kecil, 129 ≥ 115 |
| `foto_makrab.jpg` | 124 | 129 (Node A) | 129 ≥ 124 |
| `source_code.py` | 159 | 217 (Node B) | 92 dan 129 terlalu kecil, 217 ≥ 159 |
| `praktikum.py` | 68 | 92 (Node C) | 92 ≥ 68 (tetapi tidak pernah dititipkan) |

Saat kamu ingin mengambil `source_code.py`, kamu **tidak perlu mengetuk semua kamar**. Cukup hitung nomornya (159), maka langsung tahu harus ke kamar 217. Sedangkan mencari `praktikum.py` (nomor 68) membawa kita ke kamar 92, tetapi di sana kosong, sehingga hasilnya `[GAGAL]`.

Contoh nyata di dunia teknologi: **BitTorrent** memakai DHT untuk mencari peer yang punya file tanpa tracker, dan **IPFS** memakai DHT untuk mencari lokasi data. Sistem seperti itu bisa memiliki jutaan node tanpa satu server pusat.

### Tugas 3 – Bagaimana DHT dipakai mencari data di node lain? (Algoritma)

Kunci idenya: **tidak ada node yang perlu menyimpan atau mengetahui semua data**. Cukup dengan menghitung hash dari nama file, kita langsung tahu node mana yang bertanggung jawab, lalu permintaan hanya diarahkan ke node itu.

```text
ALGORITMA CariData(nama_file)
  Input  : nama_file
  Output : isi data atau pesan gagal

  1. key  ← HASH_8BIT(nama_file)          // 8 bit terakhir dari SHA-1
  2. Urutkan semua node berdasarkan ID    // membentuk ring
  3. node_target ← NULL
  4. UNTUK setiap node pada ring (urut dari ID terkecil):
        JIKA node.id ≥ key MAKA
            node_target ← node
            KELUAR dari perulangan
  5. JIKA node_target = NULL MAKA          // key lebih besar dari semua ID node
        node_target ← node pertama pada ring   // wrap-around
  6. Kirim permintaan pencarian ke node_target   // routing
  7. JIKA key ada di penyimpanan_lokal node_target MAKA
        KEMBALIKAN isi data                // data ditemukan
     SELAIN ITU
        KEMBALIKAN "Data tidak ditemukan"
```

**Flowchart singkat:**

```text
 nama_file ──► HASH_8BIT ──► key
                              │
                              ▼
               cari node pertama dengan ID ≥ key
                              │
                 ┌────────────┴────────────┐
              ada│                         │tidak ada
                 ▼                         ▼
            node_target             node_target = node pertama (wrap)
                 └────────────┬────────────┘
                              ▼
                  kirim request ke node_target
                              │
                  ┌───────────┴───────────┐
          key ada │                       │ key tidak ada
                  ▼                       ▼
            data ditemukan            data tidak ditemukan
```

**Contoh dari output:** mencari `source_code.py` → key = 159 → node dengan ID ≥ 159 adalah Node B (217) → request ke Node B → data ada → ditemukan. Pencarian bisa dimulai dari node mana pun dan hasilnya sama, karena semua node memakai aturan hash yang sama. Pada DHT sungguhan (Chord atau Kademlia), routing dilakukan bertahap lewat beberapa node dengan *routing table*, sehingga tetap efisien (kira-kira O(log N)) walau jumlah node sangat banyak.

### Contoh nyata menjalankan algoritma (langkah demi langkah)

**Kasus:** Node mana pun ingin mengambil `tugas_jaringan.pdf`.

| Langkah | Proses | Hasil |
|---------|--------|-------|
| 1 | Hitung `HASH_8BIT("tugas_jaringan.pdf")` | key = **115** |
| 2 | Ring terurut: C(92), A(129), B(217). Periksa C: 92 ≥ 115? | Tidak |
| 3 | Periksa A: 129 ≥ 115? | **Ya**, node_target = Node A |
| 4 | Kirim request ke Node A | `[ROUTING] ... 'Node A' (Node ID: 129)` |
| 5 | Apakah key 115 ada di penyimpanan Node A? | Ada |
| 6 | Kembalikan isi data | `[SUKSES] ... 'Konten: Laporan Praktikum Modul 1'` |

**Kasus wrap-around:** misalkan ada file dengan key **230**. Node C (92), A (129), dan B (217) semuanya lebih kecil dari 230, sehingga tidak ada node yang cocok. Aturan *wrap-around* mengembalikan data ke node pertama di ring, yaitu **Node C (92)**. Ini seperti jam dinding: setelah angka terbesar, kembali lagi ke angka terkecil.

---

## 3. Torrent

🔗 Hasil tugas: [`03_Torrent_Metadata`](https://github.com/usatjalung25-stack/prak-dis-dec/tree/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/03_Torrent_Metadata) · Gambar: [`image`](https://github.com/usatjalung25-stack/prak-dis-dec/tree/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/image) · Kode: [`src`](https://github.com/usatjalung25-stack/prak-dis-dec/tree/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/src) · Pembuatan kode: [`00_setup_source_modul12.txt`](https://github.com/usatjalung25-stack/prak-dis-dec/blob/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/00_setup_source_modul12.txt)

Torrent adalah teknologi berbagi file P2P. File `.torrent` tidak berisi file aslinya, melainkan **metadata**: alamat tracker, nama file, ukuran, ukuran potongan (*piece*), dan hash tiap piece. Alur umumnya: klien membuka file `.torrent` → menghubungi *tracker* → tracker memberi daftar peer (*seed* dan *leech*) → klien bertukar potongan data dalam sebuah *swarm*.

File torrent diunduh dari <https://fosstorrents.com/> (pencarian `freebsd`):

![FOSS Torrents](https://github.com/usatjalung25-stack/prak-dis-dec/blob/4cbdea14fe71047cf28cc11a8f3efd13bcad7511/12/image/03_torrent_screenshot_fosstorrents.png?raw=true)

### Tugas 1 – Menjalankan program (versi awal)

Program awal: [`03_read_torrent_sebelum_diubah.py`](03_Torrent_Metadata/03_read_torrent_sebelum_diubah.py). Nama file torrent ditulis permanen di dalam kode.

```python
import bcoding
import hashlib

def baca_metadata_torrent(path_file_torrent):
    print(f"=== ANALISIS METADATA TORRENT: {path_file_torrent} ===")

    try:
        with open(path_file_torrent, 'rb') as f:
            data_torrent = bcoding.bdecode(f)

        print(f"[TRACKER URL] : {data_torrent.get('announce')}")

        info = data_torrent.get('info')
        if info:
            print(f"[NAMA FILE]   : {info.get('name')}")
            print(f"[UKURAN FILE] : {info.get('length')} bytes")
            print(f"[UKURAN PIECE]: {info.get('piece length')} bytes")

            info_bencoded = bcoding.bencode(info)
            info_hash = hashlib.sha1(info_bencoded).hexdigest()
            print(f"[INFO HASH]   : {info_hash}")

            jumlah_pieces = len(info.get('pieces')) // 20
            print(f"[TOTAL PIECES]: {jumlah_pieces} potongan")

    except FileNotFoundError:
        print("Gagal: File .torrent tidak ditemukan. Pastikan path benar.")
    except Exception as e:
        print(f"Error saat membaca torrent: {e}")

if __name__ == "__main__":
    baca_metadata_torrent("FreeBSD-15.0-RELEASE-amd64-bootonly.iso.torrent")
```

Cara menjalankan (file `.torrent` harus satu folder dengan script):

```bash
cd ~/Documents/src/03
python3 -m venv venv
source venv/bin/activate
pip install bcoding
python3 read_torrent.py
```

### Output

```text
┌──(venv)─(usat㉿kali)-[~/Documents/src/03]
└─$ python3 read_torrent.py
=== ANALISIS METADATA TORRENT: FreeBSD-15.0-RELEASE-amd64-bootonly.iso.torrent ===
[TRACKER URL] : udp://fosstorrents.com:6969/announce
[NAMA FILE]   : FreeBSD-15.0-RELEASE-amd64-bootonly.iso
[UKURAN FILE] : 556255232 bytes
[UKURAN PIECE]: 262144 bytes
[INFO HASH]   : f9abad3a1b4956e7545d27e010af8faa416d0ae5
[TOTAL PIECES]: 2122 potongan
```

Program awal mengabaikan argumen. Saat dijalankan dengan `python read_torrent.py salah.torrent`, hasilnya tetap sama seperti di atas (judul tetap menampilkan `FreeBSD-15.0-RELEASE-amd64-bootonly.iso.torrent`). Ini menunjukkan kenapa program perlu diubah pada Tugas 3.

### Tugas 2 – Mengapa output seperti itu?

| Output | Asal | Penjelasan |
|--------|------|------------|
| `=== ANALISIS METADATA ... ===` | `print(f"=== ... {path_file_torrent} ===")` | Judul, menampilkan nama file torrent yang dibaca |
| `[TRACKER URL] : udp://fosstorrents.com:6969/announce` | `data_torrent.get('announce')` | Kunci `announce` berisi alamat tracker yang dihubungi klien untuk mendapat daftar peer. Protokolnya `udp` di port 6969 (port umum tracker) |
| `[NAMA FILE]` | `info.get('name')` | Nama file ISO yang akan diunduh |
| `[UKURAN FILE] : 556255232 bytes` | `info.get('length')` | Total ukuran file, sekitar 530 MiB (556255232 ÷ 1024² ≈ 530,5) |
| `[UKURAN PIECE] : 262144 bytes` | `info.get('piece length')` | Ukuran satu potongan = 256 KiB (2¹⁸ byte). File dipecah menjadi potongan sama besar agar bisa diunduh paralel dari banyak peer |
| `[INFO HASH]` | SHA-1 dari `bencode(info)` | Pengenal unik torrent (40 digit heksadesimal). Dipakai klien, tracker, dan DHT untuk mengenali torrent dan mencari peer |
| `[TOTAL PIECES] : 2122` | `len(info['pieces']) // 20` | Kunci `pieces` berisi hash SHA-1 tiap piece, masing-masing 20 byte. Jumlahnya cocok dengan 556255232 ÷ 262144 ≈ 2121,9, dibulatkan ke atas menjadi 2122 (piece terakhir lebih kecil) |

Alur kerjanya:

1. File dibuka dalam mode biner (`'rb'`) karena format `.torrent` adalah **bencode**, bukan teks biasa.
2. `bcoding.bdecode()` mengubahnya menjadi dictionary Python.
3. Nilai diambil dengan `.get()` lalu dicetak.
4. Info hash dihitung dengan meng-encode ulang bagian `info`, lalu mengambil SHA-1-nya.
5. Jika file tidak ada, `FileNotFoundError` ditangkap sehingga yang muncul pesan gagal, bukan error panjang.

### 💡 Contoh nyata: seperti mengirim buku tebal ke banyak teman

File ISO FreeBSD berukuran **±530 MiB**. Bayangkan itu sebuah buku dengan **2122 halaman**, dan tiap halaman punya "cap sidik jari" (hash SHA-1) agar keasliannya bisa dicek.

| Di dunia nyata | Di file `.torrent` |
|----------------|--------------------|
| Daftar isi dan keterangan buku (bukan isi bukunya) | File `.torrent` itu sendiri (hanya metadata) |
| Nama dan ukuran buku | `name`, `length` |
| Satu halaman | Satu **piece** (256 KiB), total 2122 |
| Cap sidik jari tiap halaman | Hash SHA-1 tiap piece (20 byte), disimpan di `pieces` |
| Nomor ISBN buku (unik) | **Info hash** `f9abad3a…` |
| Resepsionis yang tahu siapa saja yang punya halaman | **Tracker** `udp://fosstorrents.com:6969/announce` |
| Teman yang sudah punya buku lengkap / yang masih menyalin | **Seed** / **leech** |

Jadi, kalau kamu mengunduh ISO ini lewat torrent, kamu tidak mengambil seluruh buku dari satu orang. Kamu meminta halaman 1 dari teman A, halaman 2 dari teman B, dan seterusnya **secara bersamaan**. Setiap halaman yang datang dicocokkan dengan cap sidik jarinya; jika tidak cocok (rusak), halaman itu diunduh ulang. Karena itu torrent cepat dan tidak bergantung pada satu server.

### Tugas 3 – Nama file torrent sebagai argumen

Program setelah diubah: [`03_read_torrent_sesudah_diubah.py`](03_Torrent_Metadata/03_read_torrent_sesudah_diubah.py)

Perubahan hanya pada import dan bagian `__main__`:

```python
import sys          # <-- baru: untuk membaca argumen
import bcoding
import hashlib

# ... fungsi baca_metadata_torrent() tidak berubah ...

if __name__ == "__main__":
    if len(sys.argv) < 2:                                   # <-- baru
        print("Penggunaan: python read_torrent.py namafile.torrent")
        sys.exit(1)
    baca_metadata_torrent(sys.argv[1])                      # <-- ganti nama file permanen
```

| Perubahan | Fungsi |
|-----------|--------|
| `import sys` | Mengakses argumen baris perintah |
| `sys.argv` | List argumen: `sys.argv[0]` = nama script, `sys.argv[1]` = nama file torrent |
| `len(sys.argv) < 2` | Validasi: jika tidak ada argumen, tampilkan petunjuk penggunaan |
| `sys.exit(1)` | Keluar dengan kode status 1 (penggunaan salah) |
| `baca_metadata_torrent(sys.argv[1])` | Memakai nama file dari argumen, bukan teks yang ditulis permanen |

Cara menjalankan:

```bash
python read_torrent.py namafile.torrent
```

**Apa saja yang diubah?** Perbandingan `03_read_torrent_sebelum_diubah.py` dengan `03_read_torrent_sesudah_diubah.py` (baris `-` dihapus, baris `+` ditambah):

```diff
-import bcoding 
+import sys
+import bcoding
 import hashlib
 ...
 if __name__ == "__main__":
-    baca_metadata_torrent("FreeBSD-15.0-RELEASE-amd64-bootonly.iso.torrent")
+    if len(sys.argv) < 2:
+        print("Penggunaan: python read_torrent.py namafile.torrent")
+        sys.exit(1)
+    baca_metadata_torrent(sys.argv[1])
```

Intinya hanya **3 perubahan**; fungsi `baca_metadata_torrent()` tidak diubah (selain merapikan spasi kosong):

| No | Sebelum | Sesudah | Manfaat |
|----|---------|---------|---------|
| 1 | Tidak ada `import sys` | `import sys` | Agar program bisa membaca argumen dari terminal |
| 2 | Nama file ditulis permanen di kode | `sys.argv[1]` | Nama file ditentukan saat program dijalankan |
| 3 | Tidak ada pengecekan argumen | `if len(sys.argv) < 2` + pesan petunjuk | Pengguna yang lupa mengisi file diberi arahan, bukan hasil yang membingungkan |

**Kode lengkap setelah diubah** (`03_read_torrent_sesudah_diubah.py`):

```python
import sys
import bcoding
import hashlib

def baca_metadata_torrent(path_file_torrent):
    print(f"=== ANALISIS METADATA TORRENT: {path_file_torrent} ===")

    try:
        with open(path_file_torrent, 'rb') as f:
            data_torrent = bcoding.bdecode(f)

        print(f"[TRACKER URL] : {data_torrent.get('announce')}")

        info = data_torrent.get('info')
        if info:
            print(f"[NAMA FILE]   : {info.get('name')}")
            print(f"[UKURAN FILE] : {info.get('length')} bytes")
            print(f"[UKURAN PIECE]: {info.get('piece length')} bytes")

            info_bencoded = bcoding.bencode(info)
            info_hash = hashlib.sha1(info_bencoded).hexdigest()
            print(f"[INFO HASH]   : {info_hash}")

            jumlah_pieces = len(info.get('pieces')) // 20
            print(f"[TOTAL PIECES]: {jumlah_pieces} potongan")

    except FileNotFoundError:
        print("Gagal: File .torrent tidak ditemukan. Pastikan path benar.")
    except Exception as e:
        print(f"Error saat membaca torrent: {e}")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Penggunaan: python read_torrent.py namafile.torrent")
        sys.exit(1)
    baca_metadata_torrent(sys.argv[1])
```

**💡 Contoh nyata: kenapa lebih fleksibel?** Versi lama seperti **mesin fotokopi yang hanya bisa menyalin satu dokumen yang sudah dipasang permanen**. Untuk dokumen lain, kamu harus membongkar mesinnya (mengedit kode). Versi baru seperti mesin fotokopi biasa: kamu tinggal **meletakkan dokumen apa saja** (memberi nama file sebagai argumen).

Contoh pemakaian dengan file torrent yang berbeda-beda (contoh perintah, nama file hanya ilustrasi):

```bash
python read_torrent.py FreeBSD-15.0-RELEASE-amd64-bootonly.iso.torrent
python read_torrent.py kali-linux.iso.torrent
python read_torrent.py ubuntu-desktop.iso.torrent

# memeriksa semua file .torrent di folder sekaligus
for f in *.torrent; do python read_torrent.py "$f"; done
```

Pada versi lama, ketiga perintah pertama selalu menghasilkan data FreeBSD yang sama, karena argumennya diabaikan. Di log kamu terbukti: `python read_torrent.py salah.torrent` pada versi lama tetap menampilkan data FreeBSD, sedangkan pada versi baru muncul pesan `Gagal: File .torrent tidak ditemukan`.

**Output pengujian** ([`03_torrent_terminal_sesudah_diubah.txt`](03_Torrent_Metadata/03_torrent_terminal_sesudah_diubah.txt)):

1. Dengan argumen benar:

   ```text
   └─$ python read_torrent.py FreeBSD-15.0-RELEASE-amd64-bootonly.iso.torrent
   === ANALISIS METADATA TORRENT: FreeBSD-15.0-RELEASE-amd64-bootonly.iso.torrent ===
   [TRACKER URL] : udp://fosstorrents.com:6969/announce
   [NAMA FILE]   : FreeBSD-15.0-RELEASE-amd64-bootonly.iso
   [UKURAN FILE] : 556255232 bytes
   [UKURAN PIECE]: 262144 bytes
   [INFO HASH]   : f9abad3a1b4956e7545d27e010af8faa416d0ae5
   [TOTAL PIECES]: 2122 potongan
   ```

2. Tanpa argumen:

   ```text
   └─$ python read_torrent.py
   Penggunaan: python read_torrent.py namafile.torrent
   ```

3. File tidak ditemukan:

   ```text
   └─$ python read_torrent.py salah.torrent
   === ANALISIS METADATA TORRENT: salah.torrent ===
   Gagal: File .torrent tidak ditemukan. Pastikan path benar.
   ```

Sekarang `salah.torrent` benar-benar dibaca, sehingga pesan gagal muncul sebagaimana mestinya.

---

## Ringkasan: Apa yang Diubah dari Kode Modul?

| Bagian | Kode asli modul | Kode hasil kerja | Alasan |
|--------|-----------------|------------------|--------|
| 1. Chat | `print(sys.stderr, "...")` | `print("...", file=sys.stderr)` | Kode asli ikut mencetak objek `sys.stderr` (teks `<_io.TextIOWrapper ...>`). Bentuk yang benar mengirim pesan ke jalur *stderr* tanpa teks aneh |
| 2. DHT | Tidak diubah | Tidak diubah | Dijalankan apa adanya sesuai perintah |
| 3. Torrent | Nama file permanen di kode | Nama file dari `sys.argv[1]` + petunjuk penggunaan | Perintah Tugas 3: program menjadi fleksibel |

---

## Kesimpulan

1. **Chat socket:** dalam P2P, satu program bisa menjadi server (`bind`, `listen`, `accept`, `recv`) dan client (`connect`, `sendall`) sekaligus, dengan bantuan *thread* agar keduanya berjalan bersamaan.
2. **DHT:** pencarian data tanpa server pusat dimungkinkan dengan memetakan ID node dan Key data ke ruang hash yang sama. Node penanggung jawab ditentukan aturan sederhana (node pertama dengan ID ≥ key), sehingga data bisa ditemukan dari node mana pun.
3. **Torrent:** file `.torrent` hanya berisi metadata (tracker, ukuran, piece, hash). Metadata ini cukup bagi klien untuk menemukan peer, mengunduh file secara paralel, dan memverifikasi integritas tiap piece. Dengan `sys.argv`, program pembaca metadata menjadi fleksibel untuk file torrent apa pun.
