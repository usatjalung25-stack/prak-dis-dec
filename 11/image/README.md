# Folder `image/`: Screenshot Modul 11

Folder ini berisi **22 screenshot** pengerjaan Bab 2 Modul 11 (*Pengenalan Blockchain dan Ethereum*): memasang MetaMask di Firefox, membuat wallet, mengaktifkan jaringan uji Sepolia, dan meminta token lewat Chainlink Faucet. Penjelasan langkahnya ada di [`../README.md`](../README.md), bagian 7.

> Screenshot **tidak** memuat *Secret Recovery Phrase*. Jangan pernah menambahkan gambar frasa itu ke repositori.

## Daftar Gambar

### A. Memasang MetaMask di Firefox

| Gambar | Berkas | Keterangan |
|---|---|---|
| ![1](1.png) | `1.png` | Halaman *MetaMask – Crypto Wallet* di Firefox Add-ons, klik **Add to Firefox** |
| ![2](2.png) | `2.png` | Dialog izin *Add MetaMask*, klik **Add** |
| ![3](3.png) | `3.png` | Pemberitahuan *MetaMask was added*, centang **Pin extension to toolbar** lalu **OK** |
| ![4](4.png) | `4.png` | Ikon MetaMask muncul di toolbar browser |

### B. Membuat wallet

| Gambar | Berkas | Keterangan |
|---|---|---|
| ![5](5.png) | `5.png` | Layar *Help improve MetaMask*, klik **Continue** |
| ![6](6.png) | `6.png` | Pilihan **Create a new wallet** atau *I have an existing wallet* |
| ![7](7.png) | `7.png` | Pilihan metode pembuatan, dipakai **Use Secret Recovery Phrase** |
| ![8](8.png) | `8.png` | Membuat dan mengonfirmasi **password** MetaMask |
| ![9](9.png) | `9.png` | *Your wallet is ready!*, klik **Done** |
| ![10](10.png) | `10.png` | Dashboard wallet (*Account 1*, *Fund your wallet*) |

### C. Mengaktifkan jaringan uji Sepolia

| Gambar | Berkas | Keterangan |
|---|---|---|
| ![11](11.png) | `11.png` | Opsi **Show test networks** masih mati |
| ![12](12.png) | `12.png` | **Show test networks** aktif, daftar testnet (Sepolia, Linea Sepolia, dan lain-lain) tampil |
| ![13](13.png) | `13.png` | Pemilih jaringan *All default networks* |
| ![14](14.png) | `14.png` | Daftar *Select network*, pilih **Sepolia** pada bagian *Testnets* |
| ![15](15.png) | `15.png` | Hasil: saldo **0 SepoliaETH** dan label *Network: Sepolia* |

### D. Meminta token testnet (Chainlink Faucet)

Urutan di bawah mengikuti alur modul: pilih faucet, masukkan alamat, hubungkan MetaMask, tanda tangani permintaan, lalu selesai.

| Urutan | Gambar | Isi |
|---|---|---|
| 1 | ![16](16.png) `16.png` | *Choose Faucets*, pilih **Ethereum Sepolia** |
| 2 | ![17](17.png) `17.png` | Bilah *1 Faucet selected*, klik **Continue** |
| 3 | ![18](18.png) `18.png` | Memasukkan alamat Ethereum wallet, klik **Connect** |
| 4 | ![19](19.png) `19.png` | *Connect your wallet*, setujui *Terms of Service* dan pilih **MetaMask** |
| 5 | ![21](21.png) `21.png` | MetaMask meminta izin menghubungkan `faucets.chain.link`, klik **Connect** |
| 6 | ![20](20.png) `20.png` | *Signature request* dari `faucets.chain.link`, klik **Confirm** |
| 7 | ![22](22.png) `22.png` | *Finished*, status **Success** beserta *Transaction Hash* |

> **Perhatian pada urutan nomor file.** Secara alur, `21.png` (Connect) tampil **sebelum** `20.png` (Signature request). Nomor file tidak sama dengan urutan langkah, jadi ikuti tabel di atas.

## Ringkasan

| Kelompok | Gambar | Jumlah |
|---|---|---|
| Memasang MetaMask | 1-4 | 4 |
| Membuat wallet | 5-10 | 6 |
| Mengaktifkan Sepolia | 11-15 | 5 |
| Meminta token faucet | 16-22 | 7 |
| **Total** | | **22** |
