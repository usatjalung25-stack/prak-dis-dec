
<div align="center">

# Modul 11: Sistem Terdesentralisasi, Blockchain dan Web 3.0

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![SHA-256](https://img.shields.io/badge/Hash-SHA--256-4C9A16)
![Ethereum](https://img.shields.io/badge/Ethereum-Sepolia_Testnet-627EEA?logo=ethereum&logoColor=white)
![Wallet](https://img.shields.io/badge/Wallet-MetaMask-F6851B?logo=metamask&logoColor=white)

</div>

| | |
|---|---|
| **Nama** | Usat Jalung |
| **NIM** | 255410017 |
| **Kelas** | IF-1 |
| **Mata kuliah** | Praktikum Sistem Terdistribusi dan Terdesentralisasi |
| **Penulis modul** | Dr. Bambang Purnomosidi D. P. |
| **Institusi** | Program Studi Informatika, Fakultas Teknologi Informasi, Universitas Teknologi Digital Indonesia |

Dokumen ini berisi pengerjaan **seluruh isi Modul 11** beserta **Tugas 1, Tugas 2, dan Tugas 3**: kode yang dijalankan, cara menjalankannya, pembahasan hasilnya, dan langkah pembuatan wallet MetaMask sampai mendapatkan token di jaringan uji Sepolia.

> **Catatan keamanan.** *Secret Recovery Phrase* MetaMask tidak boleh difoto, ditulis di README, atau di-commit ke GitHub. Siapa pun yang memegang frasa itu menguasai seluruh isi wallet. Untuk praktikum ini sebaiknya pakai wallet khusus belajar yang tidak berisi aset nyata.

---

## Daftar Isi

1. [Isi Folder](#1-isi-folder)
2. [Konsep Dasar](#2-konsep-dasar)
3. [Persiapan dan Cara Menjalankan](#3-persiapan-dan-cara-menjalankan)
4. [Tugas 1: Hash dan Simpulannya](#4-tugas-1-hash-dan-simpulannya)
5. [Tugas 2: Penjelasan Source Code UtdiBlockchain](#5-tugas-2-penjelasan-source-code-utdiblockchain)
6. [Percobaan Tambahan: Membuktikan Blockchain Anti-Ubah](#6-percobaan-tambahan-membuktikan-blockchain-anti-ubah)
7. [Pengenalan Ethereum, MetaMask, dan Sepolia (Langkah demi Langkah)](#7-pengenalan-ethereum-metamask-dan-sepolia-langkah-demi-langkah)
8. [Tugas 3: Istilah Web 3.0 dan Peranti Pengembangan DApps](#8-tugas-3-istilah-web-30-dan-peranti-pengembangan-dapps)
9. [Catatan dan Temuan](#9-catatan-dan-temuan)
10. [Kesimpulan](#10-kesimpulan)

---

## 1. Isi Folder

```text
11/
├── README.md                          # dokumen ini (pembahasan Modul 11 + Tugas 1-3)
├── modul11.zip                        # arsip kode: hash_demo.py, CoreBlockchain.py,
│                                      #   UtdiBlockchain.py, blockchain_demo_01.py
├── python-simple-blockchain-utdi      # catatan struktur proyek + log terminal pengerjaan
└── image/
    ├── README.md                      # daftar dan keterangan 22 screenshot
    └── 1.png ... 22.png               # screenshot MetaMask, Sepolia, dan faucet
```

Isi `modul11.zip` setelah diekstrak:

```text
modul11/
├── hash_demo.py            # Tugas 1: hash SHA-256 dua teks
├── CoreBlockchain.py       # kelas satu blok
├── UtdiBlockchain.py       # kelas rantai blok (chain)
└── blockchain_demo_01.py   # Tugas 2: demo membuat blockchain berisi 3 blok
```

> Folder `__pycache__/` yang ikut terarsip di dalam zip hanya cache Python. Folder itu tidak perlu di-commit, cukup dimasukkan ke `.gitignore`.

---

## 2. Konsep Dasar

Modul ini membedakan tiga hal yang sering dianggap sama:

| Istilah | Arti | Posisi |
|---|---|---|
| **Sistem terdesentralisasi** | Arsitektur yang mendelegasikan kontrol dan pengambilan keputusan ke sekumpulan node yang saling terhubung, bukan ke satu otoritas pusat. | Konsep abstrak |
| **Blockchain** | Salah satu teknologi untuk merealisasikan sistem terdesentralisasi. Bukan satu-satunya: ada juga jaringan P2P, Holochain, dan lain-lain. | Teknologi/implementasi |
| **Web 3.0** | Visi generasi ketiga internet yang berfokus pada desentralisasi, transparansi, dan kontrol penuh pengguna atas data pribadi. Berbeda dari Web 2.0 yang dikuasai perusahaan teknologi besar. | Visi/tujuan |

Hubungannya: **Web 3.0** adalah visinya, **sistem terdesentralisasi** adalah arsitektur untuk mencapainya, dan **blockchain** adalah salah satu teknologi untuk mewujudkan arsitektur itu.

### Tipe blockchain

| Tipe | Siapa yang boleh jadi node | Contoh penggunaan |
|---|---|---|
| **Public** | Siapa saja, di seluruh dunia, tanpa batasan | Ethereum (dipakai di praktikum ini), Bitcoin |
| **Private** | Hanya node di lingkungan lokal/organisasi tertentu | Pencatatan internal satu perusahaan |
| **Consortium** | Anggota beberapa organisasi yang diizinkan | Jaringan antarbank atau antarinstansi |

Ethereum juga punya implementasi tingkat private, misalnya **Hyperledger Besu**, tetapi praktikum ini memakai Ethereum sebagai public blockchain.

### Istilah penting

| Istilah | Penjelasan singkat |
|---|---|
| **Hash** | String angka dan huruf (heksadesimal) hasil perhitungan algoritma terhadap suatu data. Dipakai sebagai "sidik jari" data. |
| **SHA-256** | Algoritma hash yang selalu menghasilkan 256 bit (64 karakter heksadesimal). |
| **Blok** | Satu paket data: indeks, waktu, isi data, hash blok sebelumnya, nonce, dan hash blok itu sendiri. |
| **Genesis block** | Blok pertama dalam rantai. Tidak punya blok sebelumnya. |
| **Nonce** | *Number used only once*, angka yang dipakai sekali. Pada blockchain nyata, nonce diubah-ubah dalam proses penambangan (*mining*) sampai hash memenuhi syarat tertentu. |
| **Wallet** | Aplikasi pengelola akun dan kunci. Contoh: MetaMask. |
| **Testnet** | Jaringan uji dengan koin tanpa nilai, untuk belajar tanpa risiko kehilangan uang. |

---

## 3. Persiapan dan Cara Menjalankan

**Kebutuhan:** Python 3 (di log pengerjaan memakai Python 3.14) dan terminal. Library yang dipakai (`hashlib`, `time`) sudah bawaan Python, jadi tidak perlu `pip install`.

```bash
# 1. buat folder kerja
mkdir -p ~/modul11 && cd ~/modul11

# 2. (opsi A) ekstrak dari repositori
unzip /path/ke/modul11.zip && cd modul11

# 2. (opsi B) atau buat file satu per satu (isinya ada di bagian 4 dan 5)

# 3. jalankan Tugas 1
python3 hash_demo.py

# 4. jalankan Tugas 2
python3 blockchain_demo_01.py
```

Empat file harus berada **dalam satu folder** karena `UtdiBlockchain.py` memakai `import CoreBlockchain` dan `blockchain_demo_01.py` memakai `import UtdiBlockchain`.

---

## 4. Tugas 1: Hash dan Simpulannya

> **Soal:** Kerjakan potongan script (hash) dan buatlah simpulan terkait hasil proses hash.

### 4.1 Kode: `hash_demo.py`

```python
import hashlib

text = "UTDI"
hash_object = hashlib.sha256(text.encode('utf-8'))
hex_dig = hash_object.hexdigest()
print(f"SHA-256 Hash: {hex_dig}")

text = "Fakultas Teknologi Informasi"
hash_object = hashlib.sha256(text.encode('utf-8'))
hex_dig = hash_object.hexdigest()
print(f"SHA-256 Hash: {hex_dig}")
```

### 4.2 Penjelasan baris per baris

| Baris | Fungsi |
|---|---|
| `import hashlib` | Memuat modul bawaan Python untuk algoritma hash (SHA-256, MD5, dan lain-lain). |
| `text = "UTDI"` | Teks yang akan di-hash. |
| `text.encode('utf-8')` | Mengubah string menjadi **bytes**. `hashlib` hanya menerima bytes, bukan string biasa. |
| `hashlib.sha256(...)` | Membuat objek hash SHA-256 dan langsung memasukkan data ke dalamnya. |
| `hash_object.hexdigest()` | Mengambil hasil hash dalam bentuk string heksadesimal (64 karakter). |
| `print(f"SHA-256 Hash: ...")` | Menampilkan hasil. |
| Blok kedua | Pola yang sama, hanya teksnya diganti menjadi `"Fakultas Teknologi Informasi"`. |

### 4.3 Hasil eksekusi

```text
$ python3 hash_demo.py
SHA-256 Hash: e26d7d497c24e33ca2027102df133770c250847dd64280218fb7cb38a5127e64
SHA-256 Hash: 55763386b23c14645c89874760dd19a42023e7b67b080e4d0d142ac82ef608fa
```

Hasil ini **identik** dengan yang ada pada screenshot modul (hash `UTDI` berawalan `e26d7d49...` dan hash `Fakultas Teknologi Informasi` berawalan `55763386...`). Itu bukti bahwa SHA-256 bersifat deterministik.

### 4.4 Simpulan Tugas 1

1. **Deterministik.** Input yang sama selalu menghasilkan hash yang sama. Teks `"UTDI"` dijalankan berkali-kali, di komputer mana pun, tetap menghasilkan `e26d7d49...`. Karena itu hash bisa dipakai untuk memverifikasi bahwa data tidak berubah.
2. **Panjang tetap.** Teks pendek (`UTDI`, 4 karakter) dan teks lebih panjang (`Fakultas Teknologi Informasi`, 28 karakter) sama-sama menghasilkan **64 karakter heksadesimal = 256 bit**. Panjang input tidak memengaruhi panjang output.
3. **Input berbeda, output sangat berbeda.** Kedua hash di atas tidak memiliki kemiripan sama sekali. Ini disebut **avalanche effect**: perubahan sekecil apa pun pada input mengubah hash secara drastis. Sebagai pembuktian, saya menghitung hash `"UTDI"` dan `"UTDi"` (hanya huruf terakhir yang diubah dari besar ke kecil):

   ```text
   UTDI  -> e26d7d497c24e33ca2027102df133770c250847dd64280218fb7cb38a5127e64
   UTDi  -> 3a91780d0f395f6e0c359178a4b88ba64e0547552ff85d1fdc19fc0919c90da5
   ```

   Dari 256 bit, sebanyak **141 bit berbeda** (sekitar 55%, mendekati 50% yang ideal). Satu huruf berubah, hash berubah total.
4. **Satu arah (*one-way*).** Dari hash tidak bisa dihitung balik menjadi teks asli. Yang bisa dilakukan hanya mencoba menebak input lalu membandingkan hash-nya.
5. **Relevansi untuk blockchain.** Sifat-sifat inilah yang membuat blockchain bisa "mengunci" blok: hash blok sebelumnya disimpan di blok berikutnya, sehingga mengubah satu blok lama akan merusak seluruh rantai setelahnya (dibuktikan di [bagian 6](#6-percobaan-tambahan-membuktikan-blockchain-anti-ubah)).

---

## 5. Tugas 2: Penjelasan Source Code UtdiBlockchain

> **Soal:** Jelaskan berbagai source code di atas (`CoreBlockchain.py`, `UtdiBlockchain.py`, `blockchain_demo_01.py`).

### 5.1 Gambaran arsitektur

```mermaid
flowchart LR
    D["blockchain_demo_01.py<br/>(program utama)"] -->|membuat & memakai| U["UtdiBlockchain.py<br/>(kelas rantai)"]
    U -->|membuat banyak objek| C["CoreBlockchain.py<br/>(kelas satu blok)"]
    C -->|menghitung| H["hashlib.sha256"]
```

| File | Peran |
|---|---|
| `CoreBlockchain.py` | Mendefinisikan **satu blok**: data apa yang ada di dalamnya dan bagaimana hash-nya dihitung. |
| `UtdiBlockchain.py` | Mendefinisikan **rantai blok**: membuat blok genesis dan menambah blok baru yang terkait ke blok sebelumnya. |
| `blockchain_demo_01.py` | **Program demo**: membuat blockchain, menambah dua transaksi, lalu mencetak seluruh isi rantai. |

### 5.2 `CoreBlockchain.py` (satu blok)

```python
import hashlib
import time

class CoreBlockchain:
    def __init__(self, idx, data, previous_hash):
        self.idx = idx
        self.timestamp = time.time()
        self.data = data
        self.previous_hash = previous_hash
        self.nonce = 0  # number used only once
        self.hash = self.count_hash()

    def count_hash(self):
        # gabungkan semua isi blok lalu di-hash
        block_contents = (
            str(self.idx) +
            str(self.timestamp) +
            str(self.data) +
            str(self.previous_hash) +
            str(self.nonce)
        )
        return hashlib.sha256(block_contents.encode()).hexdigest()
```

**Atribut sebuah blok**

| Atribut | Isi | Keterangan |
|---|---|---|
| `idx` | Nomor urut blok | 0 untuk genesis, lalu 1, 2, dan seterusnya |
| `timestamp` | `time.time()` | Waktu blok dibuat (detik sejak 1 Januari 1970, bertipe float) |
| `data` | Isi blok | Pada demo berupa teks transaksi |
| `previous_hash` | Hash blok sebelumnya | **Inilah "rantai"-nya**: pengait ke blok sebelumnya |
| `nonce` | Angka, awalnya 0 | Pada versi ini tidak diubah (belum ada *mining*) |
| `hash` | Hash blok ini | Dihitung otomatis lewat `count_hash()` saat blok dibuat |

**Method `count_hash()`**: menggabungkan kelima atribut (`idx`, `timestamp`, `data`, `previous_hash`, `nonce`) menjadi satu string, mengubahnya ke bytes dengan `.encode()`, lalu menghitung SHA-256. Karena `previous_hash` ikut dihitung, hash sebuah blok **bergantung pada blok sebelumnya**.

### 5.3 `UtdiBlockchain.py` (rantai blok)

```python
import CoreBlockchain

class UtdiBlockchain:
    def __init__(self):
        self.chain = []
        self.init_genesis_block()  # Genesis = blok pertama

    def init_genesis_block(self):
        first_block = CoreBlockchain.CoreBlockchain(0, "Blok Genesis / Awal", "0")
        self.chain.append(first_block)

    def add_block(self, new_data):
        last_block = self.chain[-1]
        new_block = CoreBlockchain.CoreBlockchain(
            idx=len(self.chain),
            data=new_data,
            previous_hash=last_block.hash  # kunci dengan hash blok sebelumnya
        )
        self.chain.append(new_block)
```

| Bagian | Penjelasan |
|---|---|
| `import CoreBlockchain` | Memakai file `CoreBlockchain.py` sebagai modul. Karena itu pemanggilannya `CoreBlockchain.CoreBlockchain(...)` (modul.kelas). |
| `self.chain = []` | Daftar (list) yang menampung seluruh blok secara berurutan. |
| `init_genesis_block()` | Dipanggil otomatis di konstruktor. Membuat blok pertama: indeks `0`, data `"Blok Genesis / Awal"`, dan `previous_hash = "0"` karena memang tidak ada blok sebelumnya. |
| `add_block(new_data)` | Menambah blok baru di ujung rantai. |
| `last_block = self.chain[-1]` | Mengambil blok terakhir (indeks `-1` pada list Python = elemen paling akhir). |
| `idx=len(self.chain)` | Indeks blok baru = jumlah blok saat ini. Ada 1 blok (genesis) maka blok baru berindeks 1. |
| `previous_hash=last_block.hash` | **Mengunci** blok baru dengan hash blok terakhir. Ini inti mekanisme blockchain. |
| `self.chain.append(new_block)` | Memasukkan blok baru ke rantai. |

> Pada komentar modul tertulis "*Genesis always has 9 for previous block*", padahal kodenya memakai `"0"`. Yang berlaku adalah kode: `previous_hash` blok genesis bernilai `"0"`.

### 5.4 `blockchain_demo_01.py` (program utama)

```python
import UtdiBlockchain

informatika_blockchain = UtdiBlockchain.UtdiBlockchain()

# Membuat 2 data:
informatika_blockchain.add_block("Bambang transfer ke Zaky sebesar 5 koin")
informatika_blockchain.add_block("Zaky transfer ke Didik sebesar 10 koin")

# Cetak isi Blockchain
for block in informatika_blockchain.chain:
    print(f"Blok #{block.idx}")
    print(f"Data: {block.data}")
    print(f"Hash Sebelumnya: {block.previous_hash}")
    print(f"Hash Sekarang  : {block.hash}\n" + "-"*40)
```

| Bagian | Penjelasan |
|---|---|
| `UtdiBlockchain.UtdiBlockchain()` | Membuat objek blockchain. Otomatis langsung berisi blok genesis. |
| `add_block(...)` dua kali | Menambah dua transaksi: Bambang ke Zaky 5 koin, lalu Zaky ke Didik 10 koin. |
| `for block in ...chain` | Mengulang seluruh blok dari yang pertama sampai terakhir. |
| `print(...)` | Mencetak indeks, data, hash sebelumnya, dan hash sekarang. `"-"*40` mencetak garis pemisah. |

### 5.5 Hasil eksekusi

Output dari log terminal pengerjaan:

```text
$ python3 blockchain_demo_01.py
Blok #0
Data: Blok Genesis / Awal
Hash Sebelumnya: 0
Hash Sekarang  : 29e17092482cdcb4a186e442ceb6b58bf11a90fb2d26f5197b8aa9cd11233336
----------------------------------------
Blok #1
Data: Bambang transfer ke Zaky sebesar 5 koin
Hash Sebelumnya: 29e17092482cdcb4a186e442ceb6b58bf11a90fb2d26f5197b8aa9cd11233336
Hash Sekarang  : 36c4de0b0f224bb6ba6ca14f9d5f8404aacef851e5cfc7bf2c5afb74aee3ce21
----------------------------------------
Blok #2
Data: Zaky transfer ke Didik sebesar 10 koin
Hash Sebelumnya: 36c4de0b0f224bb6ba6ca14f9d5f8404aacef851e5cfc7bf2c5afb74aee3ce21
Hash Sekarang  : 818fd2f02f13d60d1acd25c04fa1db835471b225c775a31e5ef16f92c4c9a722
----------------------------------------
```

### 5.6 Pembahasan hasil

```mermaid
flowchart LR
    B0["Blok #0 (Genesis)<br/>prev: 0<br/>hash: 29e17092..."] --> B1["Blok #1<br/>prev: 29e17092...<br/>hash: 36c4de0b..."]
    B1 --> B2["Blok #2<br/>prev: 36c4de0b...<br/>hash: 818fd2f0..."]
```

1. **Rantai terbukti terhubung.** `Hash Sebelumnya` blok #1 (`29e17092...`) sama persis dengan `Hash Sekarang` blok #0. Begitu juga blok #2 terhadap blok #1 (`36c4de0b...`).
2. **Blok genesis** memakai `Hash Sebelumnya: 0` karena tidak ada blok sebelumnya.
3. **Hash berbeda dari screenshot modul, dan itu normal.** Hash dihitung dari gabungan `idx + timestamp + data + previous_hash + nonce`. Karena `timestamp` memakai waktu saat program dijalankan, setiap eksekusi menghasilkan hash berbeda, bahkan untuk data yang sama. Itu sebabnya hash pada log ini tidak sama dengan hash pada modul. Berbeda dengan Tugas 1, yang inputnya tetap sehingga hasilnya selalu sama.
4. **Keterbatasan versi sederhana ini.** (a) `nonce` selalu 0, jadi tidak ada proses *mining* atau *proof of work*. (b) Tidak ada fungsi validasi rantai. (c) Hanya berjalan di satu komputer, tanpa jaringan antar-node dan tanpa mekanisme konsensus, sehingga belum "terdesentralisasi", hanya **model struktur data** blockchain. Blockchain sungguhan seperti Ethereum menambahkan jaringan node, konsensus, dan tanda tangan digital.

---

## 6. Percobaan Tambahan: Membuktikan Blockchain Anti-Ubah

Percobaan ini tidak diminta modul, tetapi membuktikan mengapa hash menjadikan blockchain sulit dipalsukan. Tambahkan fungsi validasi lalu coba ubah data blok #1.

```python
import UtdiBlockchain

def validasi(chain):
    for i, b in enumerate(chain):
        if b.hash != b.count_hash():
            return False, i, "hash blok tidak cocok dengan isinya"
        if i > 0 and b.previous_hash != chain[i - 1].hash:
            return False, i, "previous_hash tidak cocok dengan hash blok sebelumnya"
    return True, None, "rantai valid"

bc = UtdiBlockchain.UtdiBlockchain()
bc.add_block("Bambang transfer ke Zaky sebesar 5 koin")
bc.add_block("Zaky transfer ke Didik sebesar 10 koin")

print("1. Kondisi awal   :", validasi(bc.chain))

# Penyerang mengubah jumlah transfer di blok #1
bc.chain[1].data = "Bambang transfer ke Zaky sebesar 500 koin"
print("2. Data diubah    :", validasi(bc.chain))

# Penyerang menghitung ulang hash blok #1 supaya terlihat sah
bc.chain[1].hash = bc.chain[1].count_hash()
print("3. Hash dihitung ulang:", validasi(bc.chain))
```

Hasil yang saya dapatkan:

```text
1. Kondisi awal   : (True, None, 'rantai valid')
2. Data diubah    : (False, 1, 'hash blok tidak cocok dengan isinya')
3. Hash dihitung ulang: (False, 2, 'previous_hash tidak cocok dengan hash blok sebelumnya')
```

| Tahap | Yang terjadi | Hasil |
|---|---|---|
| 1 | Tidak ada perubahan | Rantai valid |
| 2 | Data blok #1 diubah dari 5 menjadi 500 koin | Terdeteksi di blok #1: isi blok tidak lagi cocok dengan hash-nya |
| 3 | Penyerang menghitung ulang hash blok #1 | Blok #1 lolos, tetapi **blok #2 gagal**: `previous_hash`-nya masih menunjuk hash lama blok #1 |

**Artinya:** untuk memalsukan satu blok, penyerang harus menghitung ulang hash blok itu **dan semua blok sesudahnya**. Pada blockchain sungguhan, ia juga harus mengalahkan mayoritas node dan biaya komputasi *mining*. Itulah dasar sifat **immutable** (tidak bisa diubah) pada blockchain.

---

## 7. Pengenalan Ethereum, MetaMask, dan Sepolia (Langkah demi Langkah)

Bagian ini mengikuti Bab 2 modul. Screenshot ada di folder [`image/`](image/) (keterangan lengkap di [`image/README.md`](image/README.md)).

**Alur besarnya:**

```mermaid
flowchart LR
    A["Pasang MetaMask<br/>di browser"] --> B["Buat wallet baru<br/>+ Recovery Phrase"]
    B --> C["Aktifkan jaringan<br/>uji Sepolia"]
    C --> D["Minta token testnet<br/>lewat faucet"]
    D --> E["Wallet siap dipakai<br/>untuk Smart Contract"]
```

### 7.1 Memasang MetaMask

MetaMask adalah wallet Ethereum yang banyak dipakai, tersedia sebagai ekstensi browser (Chrome, Firefox, Brave, Opera, Edge) di <https://metamask.io>. Pada praktikum ini dipakai **Firefox**.

1. Buka halaman ekstensi MetaMask untuk Firefox (<https://addons.mozilla.org/en-US/firefox/addon/ether-metamask/>), klik **Add to Firefox**.

   ![Halaman MetaMask di Firefox Add-ons](image/1.png)

2. Muncul dialog izin. Klik **Add**.

   ![Dialog izin Add MetaMask](image/2.png)

3. Muncul pemberitahuan **MetaMask was added**. Centang **Pin extension to toolbar** supaya ikonnya selalu terlihat, lalu klik **OK**.

   ![MetaMask was added](image/3.png)

4. Ikon rubah MetaMask muncul di toolbar browser. Klik ikon itu untuk membuka MetaMask. (Jika tidak di-pin, buka lewat menu **Extensions**.)

   ![Ikon MetaMask di toolbar](image/4.png)

### 7.2 Membuat wallet baru

5. Pada layar *Help improve MetaMask*, pilih sesuai keinginan (data penggunaan dasar bersifat opsional), lalu klik **Continue**.

   ![Help improve MetaMask](image/5.png)

6. Pilih **Create a new wallet**.

   ![Create a new wallet](image/6.png)

7. Pilih metode pembuatan. Modul memakai **Use Secret Recovery Phrase**.

   ![Pilihan metode pembuatan wallet](image/7.png)

8. Buat **password** (minimal 8 karakter) dan konfirmasi, centang pernyataan bahwa password yang hilang tidak dapat direset MetaMask, lalu klik **Create password**. Password ini hanya membuka MetaMask di perangkat itu.

   ![Membuat password MetaMask](image/8.png)

9. MetaMask membuat **Secret Recovery Phrase**. Simpan di tempat aman dan rahasia, lalu jawab validasi yang diminta. Setelah selesai tampil **Your wallet is ready!**. Klik **Done**.

   ![Your wallet is ready](image/9.png)

10. Wallet sudah bisa dipakai untuk mengirim dan menerima *cryptocurrency*, tidak hanya ETH. **Akun** (nama akun dan alamat `0x...`) terlihat di kiri atas. Nama akun bisa diganti lewat menu akun lalu **Rename**.

    ![Dashboard wallet](image/10.png)

### 7.3 Mengaktifkan jaringan uji Sepolia

Untuk memakai public blockchain Ethereum sungguhan, ETH harus dibeli. Untuk belajar, gunakan **testnet** yang koinnya tidak bernilai. Testnet Ethereum yang dipakai modul adalah **Sepolia**.

11. Buka menu MetaMask, pilih **Networks**, lalu aktifkan **Show test networks** (awalnya mati).

    ![Show test networks mati](image/11.png)

12. Setelah diaktifkan, daftar testnet muncul. Pilih **Sepolia**.

    ![Show test networks aktif, Sepolia terlihat](image/12.png)

13. Pada pemilih jaringan, awalnya tertulis *All default networks*.

    ![All default networks](image/13.png)

14. Buka daftar *Select network*, lalu pilih **Sepolia** pada bagian *Testnets*.

    ![Memilih Sepolia](image/14.png)

15. Tampilan setelah memilih Sepolia: saldo **0 SepoliaETH** dan label *Network: Sepolia*. Wallet masih kosong.

    ![Saldo 0 SepoliaETH](image/15.png)

### 7.4 Meminta token testnet lewat faucet

*Faucet* adalah layanan pembagi koin testnet gratis. Modul memakai Chainlink Faucet di <https://faucets.chain.link/>.

16. Buka <https://faucets.chain.link/> dan pilih **Ethereum Sepolia** pada daftar *Choose Faucets*.

    ![Choose Faucets](image/16.png)

17. Setelah satu faucet terpilih, muncul bilah *1 Faucet selected*. Klik **Continue**.

    ![1 Faucet selected](image/17.png)

18. Masukkan **alamat Ethereum** wallet (salin dari MetaMask, berawalan `0x`), lalu klik **Connect**.

    ![Memasukkan alamat wallet](image/18.png)

19. Pada *Connect your wallet*, centang persetujuan *Terms of Service* Chainlink Foundation dan pilih **MetaMask**.

    ![Connect your wallet](image/19.png)

20. MetaMask terbuka meminta izin menghubungkan situs `faucets.chain.link` dengan akun. Klik **Connect**.

    ![Menghubungkan faucet ke MetaMask](image/21.png)

21. Kembali ke jendela faucet, klik **Get tokens**. MetaMask menampilkan **Signature request** (permintaan tanda tangan untuk membuktikan Anda pemilik wallet). Baca isi pesannya, lalu klik **Confirm**. Tanda tangan ini **gratis dan tidak memindahkan dana**.

    ![Signature request](image/20.png)

22. Tunggu sampai muncul **Finished** dengan status **Success** dan *Transaction Hash*. Itu tanda token terkirim.

    ![Finished, status Success](image/22.png)

Setelah itu, **simpan wallet yang sudah terisi token** karena akan dipakai pada praktikum berikutnya tentang *Smart Contracts*.

### 7.5 Ringkasan istilah di MetaMask

| Istilah | Fungsi |
|---|---|
| **Secret Recovery Phrase** | Kunci utama pemulihan wallet. Rahasia mutlak. |
| **Password MetaMask** | Hanya membuka aplikasi di perangkat ini. Bukan pengganti recovery phrase. |
| **Account / alamat `0x...`** | Identitas publik di Ethereum, aman dibagikan untuk menerima koin. |
| **Signature request** | Bukti kepemilikan wallet tanpa mengirim dana. |
| **Transaction hash** | ID unik sebuah transaksi di blockchain, bisa dicari di block explorer. |

---

## 8. Tugas 3: Istilah Web 3.0 dan Peranti Pengembangan DApps

### 8.1 Soal 1: Penjelasan istilah

#### a. DApps (*Decentralized Applications*)

Aplikasi yang **logika backend-nya berjalan di jaringan blockchain** (lewat *smart contract*), bukan di server milik satu perusahaan. Frontend-nya (web atau mobile) tetap bisa berupa antarmuka biasa yang terhubung ke wallet seperti MetaMask.

| Aspek | Aplikasi biasa (Web 2.0) | DApp (Web 3.0) |
|---|---|---|
| Backend | Server milik satu pihak | Smart contract di blockchain |
| Kontrol | Perusahaan pemilik | Aturan kode yang terbuka, dijalankan banyak node |
| Login | Email dan password | Menghubungkan wallet |
| Data | Basis data terpusat | Tercatat di blockchain, transparan |
| Titik gagal | Satu server bisa mati | Tidak ada satu titik gagal tunggal |

Contoh: Uniswap (pertukaran token), Aave (pinjam-meminjam), dan berbagai aplikasi game atau voting berbasis blockchain.

#### b. NFT (*Non-Fungible Token*)

Token unik di blockchain yang mewakili **kepemilikan satu aset tertentu** (karya seni, musik, item game, tiket, sertifikat). *Non-fungible* artinya tidak dapat saling ditukar satu-banding-satu secara identik, karena setiap token punya identitas sendiri. Bandingkan dengan *fungible*: selembar Rp10.000 bisa ditukar dengan lembar Rp10.000 lain tanpa beda nilai.

- Standar umum di Ethereum: **ERC-721** (satu token = satu aset unik) dan **ERC-1155** (gabungan fungible dan non-fungible).
- Yang tersimpan di blockchain biasanya **bukti kepemilikan dan metadata/tautan**. File aslinya (gambar, dan sebagainya) sering disimpan di luar rantai, misalnya di IPFS.
- Contoh penggunaan: sertifikat digital (misalnya ijazah atau sertifikat pelatihan yang keasliannya bisa diverifikasi), tiket acara, aset game.

#### c. DEX (*Decentralized Exchange*)

Bursa pertukaran aset kripto yang berjalan lewat **smart contract tanpa perantara terpusat**. Pengguna menukar token langsung dari wallet masing-masing (*non-custodial*), jadi aset tidak dititipkan ke perusahaan bursa.

| Aspek | CEX (terpusat, misalnya bursa kripto biasa) | DEX |
|---|---|---|
| Penyimpanan aset | Dititipkan di bursa | Tetap di wallet pengguna |
| Pencocokan transaksi | Server bursa | Smart contract |
| Pendaftaran/KYC | Umumnya wajib | Umumnya cukup menghubungkan wallet |
| Risiko utama | Bursa diretas atau bangkrut | Bug pada smart contract, risiko kehilangan nilai di *liquidity pool* |

Banyak DEX memakai model **AMM (*Automated Market Maker*)**: harga ditentukan rumus dari rasio token dalam *liquidity pool* yang diisi pengguna, bukan buku pesanan (*order book*). Contoh: Uniswap, SushiSwap, Curve.

#### d. Tokenization

Proses **mengubah hak atas suatu aset (nyata maupun digital) menjadi token digital** di blockchain. Token itu mewakili kepemilikan atau hak tertentu dan bisa disimpan, dipindahtangankan, serta dibagi kepemilikannya (*fractional ownership*).

- Contoh aset: properti, obligasi, saham, emas, karya seni, poin loyalitas, hak royalti.
- Manfaat: kepemilikan dapat dipecah menjadi bagian kecil, transaksi lebih cepat dan transparan, bisa diperdagangkan hampir setiap saat, serta aturan (misalnya pembagian dividen) bisa diotomatisasi dengan smart contract.
- Tantangan: kepastian hukum dan regulasi, keterkaitan antara token dan aset nyata yang diwakilinya, serta keamanan smart contract.

#### e. Stablecoins

Cryptocurrency yang **dirancang menjaga nilainya stabil**, biasanya dipatok (*pegged*) ke aset acuan seperti dolar AS (1 koin ≈ 1 USD). Tujuannya mengatasi volatilitas harga kripto sehingga cocok sebagai alat pembayaran, penyimpan nilai jangka pendek, dan "mata uang" di DEX/DeFi.

| Jenis | Cara menjaga kestabilan | Contoh |
|---|---|---|
| **Fiat-collateralized** | Dijamin cadangan uang fiat atau setara kas dalam jumlah sepadan | USDT, USDC |
| **Crypto-collateralized** | Dijamin agunan kripto berlebih (*over-collateralized*) yang dikunci di smart contract | DAI |
| **Algorithmic** | Dijaga algoritma suplai dan permintaan, tanpa agunan penuh. Risikonya paling tinggi: TerraUSD runtuh pada 2022 | (contoh historis: TerraUSD/UST) |

Kestabilan stablecoin bergantung pada kepercayaan terhadap cadangan atau mekanismenya. Jadi "stabil" bukan berarti bebas risiko.

---

### 8.2 Soal 2: Peranti pengembangan DApps di Ethereum

> **Soal:** Jika Anda akan membangun DApps di Ethereum, peranti pengembangan apa yang akan Anda gunakan? Jelaskan mengapa selengkap mungkin.

**Pilihan saya: Solidity + Hardhat + OpenZeppelin + Ethers.js, diuji di jaringan Sepolia dengan MetaMask, dengan Remix IDE untuk prototipe cepat dan React untuk frontend.**

DApp terdiri dari beberapa lapisan, sehingga "peranti pengembangan" berupa satu susunan (*stack*), bukan satu alat saja.

```mermaid
flowchart TB
    FE["Frontend: React/Next.js + Ethers.js (atau viem/wagmi)"] --> W["Wallet: MetaMask"]
    W --> RPC["Node/RPC provider: Alchemy / Infura"]
    RPC --> NET["Jaringan: Sepolia (uji) → Ethereum Mainnet"]
    SC["Smart contract: Solidity + OpenZeppelin"] --> NET
    DEV["Hardhat: compile, test, deploy, jaringan lokal"] --> SC
```

#### Komponen yang dipilih dan alasannya

| Lapisan | Peranti | Mengapa dipilih |
|---|---|---|
| **Bahasa smart contract** | **Solidity** | Bahasa paling dominan untuk Ethereum dan jaringan kompatibel EVM (Polygon, Arbitrum, Base, dan lain-lain). Dokumentasi, contoh kode, dan komunitasnya paling besar. Sintaksisnya mirip JavaScript/C++ sehingga mudah dipelajari mahasiswa Informatika. |
| **Framework pengembangan** | **Hardhat** | Satu alat untuk *compile*, *test*, *deploy*, dan *debug*. Menyediakan **jaringan Ethereum lokal bawaan**, sehingga bisa mencoba kontrak tanpa gas sungguhan dan tanpa menunggu testnet. Pesan error dan *stack trace* Solidity jelas, ada `console.log` di dalam kontrak, dan ekosistem *plugin*-nya luas (verifikasi Etherscan, laporan gas, dan lain-lain). Skrip dan tes ditulis dengan JavaScript/TypeScript, bahasa yang sudah akrab bagi pengembang web. |
| **Pustaka kontrak aman** | **OpenZeppelin Contracts** | Kumpulan kontrak standar yang sudah diaudit (ERC-20, ERC-721, kontrol akses, dan lain-lain). Tidak perlu menulis ulang fungsi penting dari nol, sehingga mengurangi risiko celah keamanan. Ini krusial karena kontrak yang sudah *deploy* tidak mudah diubah dan bug dapat berarti kehilangan dana. |
| **Pustaka interaksi** | **Ethers.js** (alternatif: viem/wagmi) | Menghubungkan frontend atau skrip dengan kontrak dan wallet: membaca data, mengirim transaksi, meminta tanda tangan. API-nya ringkas dan terdokumentasi baik. |
| **Wallet** | **MetaMask** | Sudah dipasang di praktikum ini. Menjadi "pintu masuk" pengguna: menandatangani transaksi dan mengelola akun. Mendukung jaringan uji Sepolia. |
| **Jaringan uji** | **Sepolia** | Testnet Ethereum yang dipakai modul. ETH uji gratis dari faucet, perilakunya mendekati mainnet, sehingga aman untuk gagal berkali-kali. |
| **Akses ke jaringan** | **Alchemy atau Infura** (RPC provider) | Menjalankan node Ethereum sendiri berat. Provider menyediakan endpoint RPC siap pakai untuk *deploy* dan membaca data. |
| **Prototipe cepat** | **Remix IDE** | IDE berbasis browser tanpa instalasi. Cocok untuk belajar dan mencoba kontrak kecil dengan cepat, lalu proyek serius dipindah ke Hardhat. |
| **Frontend** | **React / Next.js** | Ekosistem terbesar untuk antarmuka web, dan hampir semua contoh integrasi Web3 tersedia untuk React. |
| **Verifikasi** | **Etherscan (Sepolia)** | Block explorer untuk memeriksa transaksi dan memverifikasi kode sumber kontrak agar transparan. |

#### Alur kerja yang akan saya pakai

```text
1. Prototipe ide di Remix  ──►  2. Inisialisasi proyek Hardhat (npx hardhat init)
3. Tulis kontrak Solidity (+ OpenZeppelin)  ──►  4. Tulis tes otomatis
5. Jalankan di jaringan lokal Hardhat  ──►  6. Deploy ke Sepolia (pakai SepoliaETH dari faucet)
7. Verifikasi kontrak di Etherscan  ──►  8. Bangun frontend React + Ethers.js + MetaMask
9. Setelah matang dan diaudit  ──►  10. Deploy ke mainnet
```

Contoh kontrak minimal (Solidity) untuk menyimpan sebuah angka di blockchain:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Penyimpan {
    uint256 private nilai;

    event NilaiBerubah(uint256 nilaiBaru);

    function simpan(uint256 _nilai) public {
        nilai = _nilai;
        emit NilaiBerubah(_nilai);
    }

    function baca() public view returns (uint256) {
        return nilai;
    }
}
```

`simpan` mengubah *state* di blockchain sehingga memerlukan transaksi dan **gas**. Karena itu wallet harus berisi SepoliaETH (lihat [catatan faucet](#9-catatan-dan-temuan)). `baca` hanya membaca (`view`) sehingga gratis.

#### Alasan pemilihan secara ringkas

1. **Keamanan:** kontrak sulit diubah setelah *deploy*, jadi diperlukan tes otomatis (Hardhat) dan pustaka teraudit (OpenZeppelin).
2. **Biaya belajar rendah:** Solidity dan JavaScript/TypeScript mudah dipelajari, dan Remix tidak butuh instalasi.
3. **Siklus cepat dan murah:** jaringan lokal Hardhat dan Sepolia memungkinkan percobaan tanpa biaya gas nyata.
4. **Ekosistem dan komunitas besar:** dokumentasi, tutorial, dan contoh kode melimpah, sehingga mudah mencari solusi.
5. **Sejalan dengan praktikum:** MetaMask dan Sepolia sudah disiapkan di modul ini untuk praktikum Smart Contracts berikutnya.

#### Alternatif yang dipertimbangkan

| Alternatif | Catatan |
|---|---|
| **Foundry** | Sangat cepat, tes ditulis langsung dalam Solidity. Sangat baik untuk pengembang berpengalaman. Saya memilih Hardhat karena tes dengan JavaScript lebih akrab dan mudah dipelajari. |
| **Truffle + Ganache** | Dahulu populer, tetapi pengembangannya sudah dihentikan oleh Consensys, jadi tidak dipilih untuk proyek baru. |
| **Vyper** | Bahasa kontrak berbasis Python dan lebih sederhana, tetapi ekosistemnya jauh lebih kecil daripada Solidity. |

---

## 9. Catatan dan Temuan

1. **Faucet: LINK atau ETH?** Pada screenshot ([16](image/16.png), [17](image/17.png), [22](image/22.png)), kartu yang dipilih berlabel *Ethereum Sepolia, Drips 25 LINK*, yaitu faucet yang membagikan **token LINK**. Sementara itu kartu *Ethereum Sepolia, Drips 0.5 ETH* adalah faucet yang membagikan **SepoliaETH**. Untuk membayar *gas* saat *deploy* smart contract di praktikum berikutnya dibutuhkan **SepoliaETH**. Jika saldo SepoliaETH masih 0, minta lagi lewat faucet yang membagikan ETH. Token LINK juga bisa perlu diimpor secara manual ke tampilan MetaMask (*Import tokens*) agar terlihat.
2. **Saldo yang tampil nol itu wajar** sebelum faucet berhasil. Pastikan jaringan MetaMask sedang di **Sepolia**, bukan *Ethereum Mainnet*, karena saldo dihitung per jaringan.
3. **Token testnet tidak bernilai**, jadi tidak ada kerugian jika salah transaksi. Jangan pernah mengirim aset mainnet ke alamat uji, dan sebaliknya.
4. **Tampilan MetaMask bisa berbeda** dari modul karena MetaMask sering memperbarui antarmukanya (misalnya opsi login Google/Apple/Telegram pada [gambar 7](image/7.png) dan banner promosi pada dashboard). Alur intinya tetap sama.
5. **Hash demo berbeda tiap eksekusi** (Tugas 2) karena `timestamp`, sedangkan hash Tugas 1 selalu sama karena inputnya tetap. Perbedaan ini disengaja, bukan galat.
6. **Jangan commit `__pycache__/`.** Tambahkan ke `.gitignore`:

   ```gitignore
   __pycache__/
   *.pyc
   ```

---

## 10. Kesimpulan

1. **Hash (SHA-256)** bersifat deterministik, berpanjang tetap 256 bit, sangat sensitif terhadap perubahan input (*avalanche effect*), dan satu arah. Sifat-sifat itu menjadikannya "sidik jari" data yang andal.
2. **Blockchain sederhana (`UtdiBlockchain`)** menunjukkan inti cara kerja blockchain: tiap blok menyimpan hash blok sebelumnya, sehingga membentuk rantai yang terkunci. Mengubah satu blok merusak validitas blok-blok berikutnya, terbukti pada percobaan tambahan.
3. **Versi sederhana ini belum terdesentralisasi.** Ia masih satu komputer tanpa jaringan, konsensus, dan *mining*. Blockchain sungguhan seperti Ethereum menambahkan semuanya, dan blockchain hanyalah salah satu cara merealisasikan sistem terdesentralisasi menuju visi Web 3.0.
4. **MetaMask dan Sepolia** memungkinkan belajar berinteraksi dengan Ethereum tanpa biaya nyata: membuat wallet, berpindah ke testnet, lalu mendapatkan token lewat faucet dengan alur *connect*, *signature request*, dan *transaction hash*.
5. **Tugas 3:** DApps, NFT, DEX, tokenization, dan stablecoin adalah bangunan utama ekosistem Web 3.0. Untuk membangun DApps di Ethereum, susunan **Solidity + Hardhat + OpenZeppelin + Ethers.js + MetaMask + Sepolia** dipilih karena aman, murah untuk dipelajari, cepat diuji, dan didukung ekosistem besar.
