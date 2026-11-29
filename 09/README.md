<div align="center">

# Modul 9: Arsitektur Microservices untuk Sistem Terdistribusi (GraphQL dan gRPC)

![GraphQL](https://img.shields.io/badge/GraphQL-Strawberry-E10098?logo=graphql&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-Protocol_Buffers-244C5A?logo=grpc&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)
![uv](https://img.shields.io/badge/Package_Manager-uv-DE5FE9?logo=uv&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-macOS-999999?logo=apple&logoColor=white)
![Mode](https://img.shields.io/badge/Mode-Client--Server_(Microservices)-4C9A16)

![Nama](https://img.shields.io/badge/Nama-Usat_Jalung-0A66C2)
![NIM](https://img.shields.io/badge/NIM-255410017-6F42C1)
![Kelas](https://img.shields.io/badge/Kelas-IF--1-D9730D)

</div>

| | |
|---|---|
| **Nama** | Usat Jalung |
| **NIM** | 255410017 |
| **Kelas** | IF-1 |
| **Mata kuliah** | Praktikum Sistem Terdistribusi dan Terdesentralisasi |
| **Penulis modul** | Dr. Bambang Purnomosidi D. P. |
| **Institusi** | Program Studi Informatika, Universitas Teknologi Digital Indonesia |

Repository ini berisi dokumentasi lengkap Modul 9: penjelasan konsep, hasil **praktik** (contoh dari modul), hasil **tugas**, seluruh source code, serta bukti output berupa gambar. Modul membahas cara dua layanan (server) menyediakan data dari database SQLite yang sama dengan dua teknologi berbeda, yaitu **GraphQL** dan **gRPC**.

---

## Navigasi Cepat

Klik salah satu kartu di bawah untuk langsung membuka dokumentasinya.

| | Isi | Buka |
|---|---|---|
| **Praktik** | Mengikuti contoh modul: database `departemen-sdm.db` (tabel `sdm`), GraphQL server dan client, gRPC server dan client. Berisi 3 log terminal, 2 gambar output, penjelasan tiap kode, dan pembahasan. | **[README Praktik](terminal-peratik/README.md)** |
| **Tugas** | Mengerjakan 2 soal tugas: database `perpustakaan.db` (tabel `buku`), GraphQL endpoint dan gRPC service. Berisi 4 log terminal, 2 gambar output, penjelasan tiap kode, dan pembahasan. | **[README Tugas](terminal-tugas/README.md)** |
| **Source code** | Kode program hasil tugas (server, client, `.proto`, database). | **[Folder modul9](modul9/)** |

Pintasan ke bagian tertentu:

- Praktik: [Terminal 1](terminal-peratik/README.md#5-terminal-1--persiapan-environment--graphql-server) · [Terminal 2](terminal-peratik/README.md#6-terminal-2--graphql-client--grpc-server) · [Terminal 3](terminal-peratik/README.md#7-terminal-3--grpc-client) · [Bukti output](terminal-peratik/README.md#8-bukti-output-gambar)
- Tugas: [Tugas 1 GraphQL](terminal-tugas/README.md#tugas-1--graphql) · [Output Tugas 1](terminal-tugas/README.md#output-tugas-1) · [Pembahasan Tugas 1](terminal-tugas/README.md#pembahasan-tugas-1) · [Tugas 2 gRPC](terminal-tugas/README.md#tugas-2--grpc) · [Output Tugas 2](terminal-tugas/README.md#output-tugas-2) · [Pembahasan Tugas 2](terminal-tugas/README.md#pembahasan-tugas-2)

---

## Daftar Isi

1. [Tentang Modul](#1-tentang-modul)
2. [Isi Repository Folder 09](#2-isi-repository-folder-09)
3. [Representasi Arsitektur](#3-representasi-arsitektur)
4. [Konsep Dasar](#4-konsep-dasar)
5. [Persiapan Lingkungan](#5-persiapan-lingkungan)
6. [Praktik](#6-praktik)
7. [Tugas](#7-tugas)
8. [Perbandingan GraphQL dan gRPC](#8-perbandingan-graphql-dan-grpc)
9. [Cara Menjalankan Ulang](#9-cara-menjalankan-ulang)
10. [Catatan dan Temuan](#10-catatan-dan-temuan)
11. [Kesimpulan](#11-kesimpulan)
12. [Pembuat Modul](#12-pembuat-modul)
13. [Referensi](#13-referensi)

---

## 1. Tentang Modul

### 1.1 Gambaran umum

Microservices adalah arsitektur yang banyak dipakai pada sistem terdistribusi. Software dibagi menjadi:

- **Frontend (client):** berisi UI/UX dan menjadi titik interaksi pengguna dengan aplikasi.
- **Backend (service):** menyediakan layanan yang diminta frontend.

Service dapat dibuat dengan REST API, GraphQL, atau gRPC. Praktik pada mata kuliah ini memakai **GraphQL** dan **gRPC**.

### 1.2 Tujuan pembelajaran

Setelah mengerjakan modul ini, mahasiswa mampu:

1. Menjelaskan arsitektur microservices (client meminta layanan ke service di backend).
2. Membuat **GraphQL server** dengan Strawberry dan mengaksesnya lewat GraphQL Explorer (GraphiQL) dan GraphQL client (`gql`).
3. Membuat **gRPC server** dan **gRPC client** dengan serialisasi Protocol Buffers.
4. Mengelola Python dan virtual environment per direktori dengan **uv**.
5. Menghubungkan service dengan database SQLite melalui SQLModel.

### 1.3 Prasyarat (dari modul)

| No | Prasyarat | Keterangan |
|---|---|---|
| 1 | Database `departemen-sdm.db` | Dibuat pada pertemuan 8 (tabel `sdm` berisi `id`, `npp`, `nama`). |
| 2 | Software **uv** | Sudah terpasang dan dipahami penggunaannya. |
| 3 | Python via **uv** | Modul memakai Python 3.14.5 pada Linux. Praktik di repository ini memakai Python 3.13 pada macOS. |

### 1.4 Isi bab modul

| Bab | Judul | Inti materi |
|---|---|---|
| 0 | Pengantar | Konsep microservices, prasyarat, struktur direktori `src`, instalasi paket. |
| 1 | GraphQL | Server (Strawberry), GraphQL Explorer, client (`gql`). |
| 2 | gRPC | Protocol Buffers, kompilasi `service.proto`, server, client. |
| 3 | Tugas | Dua soal: GraphQL endpoint dan gRPC service untuk tabel SQLite. |

---

## 2. Isi Repository Folder 09

Berikut seluruh isi folder `09`.

```text
09/
├── README.md                          <- dokumen ini (README keseluruhan modul)
│
├── terminal-peratik/                  <- PRAKTIK (contoh dari modul, tabel sdm)
│   ├── README.md
│   ├── TERMINAL1.rtf
│   ├── TERMINAL2.rtf
│   ├── TERMINAL3.rtf
│   └── image/
│       ├── peratik0.1.png
│       └── peratik0.2.png
│
├── terminal-tugas/                    <- TUGAS (tabel buku, perpustakaan.db)
│   ├── README.md
│   ├── TUGAS1:TERMINAL1.rtf
│   ├── TUGAS1:TERMINAL2.rtf
│   ├── TUGAS2:TERMINAL1.rtf
│   ├── TUGAS2:TERMINAL2.rtf
│   └── image/
│       ├── tugas1.png
│       └── tugas2.png
│
└── modul9/                            <- SOURCE CODE hasil tugas
    ├── graphql/
    │   ├── server/
    │   │   ├── graphql_server.py
    │   │   ├── requirements.txt
    │   │   ├── perpustakaan.db
    │   │   └── __pycache__/graphql_server.cpython-313.pyc
    │   └── client/
    │       ├── graphql-client.py
    │       └── requirements.txt
    └── grpc/
        ├── server/
        │   ├── server.py
        │   ├── service.proto
        │   ├── service_pb2.py
        │   ├── service_pb2_grpc.py
        │   ├── requirements.txt
        │   ├── perpustakaan.db
        │   └── __pycache__/ (2 berkas .pyc)
        ├── client/
        │   ├── client.py
        │   ├── service.proto
        │   ├── service_pb2.py
        │   ├── service_pb2_grpc.py
        │   ├── requirements.txt
        │   └── __pycache__/ (2 berkas .pyc)
        └── src/graphql/server/
            ├── graphql-server.py
            └── requirements.txt
```

### 2.1 Fungsi setiap bagian

| Lokasi | Fungsi | Dibahas di |
|---|---|---|
| [`terminal-peratik/`](terminal-peratik/README.md) | Dokumentasi praktik: log terminal (`.rtf`), gambar output, dan README penjelasan. | [Bagian 6](#6-praktik) |
| [`terminal-tugas/`](terminal-tugas/README.md) | Dokumentasi tugas: log terminal (`.rtf`), gambar output, dan README penjelasan. | [Bagian 7](#7-tugas) |
| [`modul9/graphql/server/`](modul9/graphql/server/) | GraphQL server untuk tabel `buku` (Strawberry + Uvicorn). | [7.3](#73-source-code-hasil-tugas) |
| [`modul9/graphql/client/`](modul9/graphql/client/) | GraphQL client (`gql` + aiohttp). | [7.3](#73-source-code-hasil-tugas) |
| [`modul9/grpc/server/`](modul9/grpc/server/) | gRPC server, kontrak `service.proto`, dan stub hasil kompilasi. | [7.3](#73-source-code-hasil-tugas) |
| [`modul9/grpc/client/`](modul9/grpc/client/) | gRPC client dengan salinan `service.proto` dan stub yang sama dengan server. | [7.3](#73-source-code-hasil-tugas) |
| [`modul9/grpc/src/graphql/server/`](modul9/grpc/src/graphql/server/) | Salinan `graphql-server.py` versi praktik (tabel `sdm`). Posisinya tidak sesuai struktur modul, lihat [Bagian 10](#10-catatan-dan-temuan). | [6.2](#62-source-code-praktik) |

### 2.2 Daftar log terminal dan gambar

| Berkas | Isi | Kegiatan |
|---|---|---|
| [`terminal-peratik/TERMINAL1.rtf`](terminal-peratik/TERMINAL1.rtf) | Persiapan environment, instalasi paket, pembuatan database, GraphQL server | Praktik |
| [`terminal-peratik/TERMINAL2.rtf`](terminal-peratik/TERMINAL2.rtf) | GraphQL client, `service.proto`, kompilasi, gRPC server | Praktik |
| [`terminal-peratik/TERMINAL3.rtf`](terminal-peratik/TERMINAL3.rtf) | gRPC client | Praktik |
| [`terminal-peratik/image/peratik0.1.png`](terminal-peratik/image/peratik0.1.png) | Hasil query di GraphiQL | Praktik |
| [`terminal-peratik/image/peratik0.2.png`](terminal-peratik/image/peratik0.2.png) | Hasil `python client.py` (gRPC) | Praktik |
| [`terminal-tugas/TUGAS1:TERMINAL1.rtf`](terminal-tugas/TUGAS1%3ATERMINAL1.rtf) | Persiapan, database, instalasi, GraphQL server | Tugas 1 |
| [`terminal-tugas/TUGAS1:TERMINAL2.rtf`](terminal-tugas/TUGAS1%3ATERMINAL2.rtf) | GraphQL client | Tugas 1 |
| [`terminal-tugas/TUGAS2:TERMINAL1.rtf`](terminal-tugas/TUGAS2%3ATERMINAL1.rtf) | Persiapan, database, `service.proto`, kompilasi, gRPC server | Tugas 2 |
| [`terminal-tugas/TUGAS2:TERMINAL2.rtf`](terminal-tugas/TUGAS2%3ATERMINAL2.rtf) | gRPC client | Tugas 2 |
| [`terminal-tugas/image/tugas1.png`](terminal-tugas/image/tugas1.png) | Hasil query di GraphiQL | Tugas 1 |
| [`terminal-tugas/image/tugas2.png`](terminal-tugas/image/tugas2.png) | Hasil `python client.py` (gRPC) | Tugas 2 |

---

## 3. Representasi Arsitektur

### 3.1 Konsep microservices

```mermaid
flowchart LR
    U["Pengguna"] --> F["Frontend / Client<br/>UI dan UX"]
    F -- "meminta layanan" --> B1["Service 1<br/>GraphQL"]
    F -- "meminta layanan" --> B2["Service 2<br/>gRPC"]
    B1 --> D[("SQLite")]
    B2 --> D
```

### 3.2 Alur besar kedua layanan

```mermaid
flowchart LR
    subgraph DB["Database SQLite"]
        T1[("departemen-sdm.db<br/>tabel sdm - praktik")]
        T2[("perpustakaan.db<br/>tabel buku - tugas")]
    end

    subgraph GQL["GraphQL, port 8000"]
        GS["Server<br/>Strawberry + SQLModel"]
        GC["Client<br/>gql + aiohttp"]
    end

    subgraph GRPC["gRPC, port 50051"]
        RS["Server<br/>grpcio + SQLModel"]
        RC["Client<br/>stub gRPC"]
        PR[["service.proto<br/>service_pb2*.py"]]
    end

    GC -- "HTTP POST, query" --> GS
    GS -- "SELECT" --> DB
    RC -- "GetSdm / GetBuku<br/>Protocol Buffers" --> RS
    RS -- "SELECT ... WHERE id" --> DB
    PR -. "dipakai bersama" .-> RS
    PR -. "dipakai bersama" .-> RC
```

### 3.3 Urutan pemanggilan GraphQL

```mermaid
sequenceDiagram
    participant C as GraphQL client
    participant S as GraphQL server (8000)
    participant D as SQLite
    C->>S: query: minta field id, npp, nama dari sdms
    S->>D: select semua baris
    D-->>S: baris data
    S-->>C: JSON dengan kunci data
```

### 3.4 Urutan pemanggilan gRPC

```mermaid
sequenceDiagram
    participant C as gRPC client
    participant S as gRPC server (50051)
    participant D as SQLite
    C->>S: GetSdm dengan id 1
    S->>D: select where id = 1
    D-->>S: satu baris
    S-->>C: SdmResponse
    C->>S: GetSdm dengan id 10000
    S->>D: select where id = 10000
    D-->>S: kosong
    S-->>C: status NOT_FOUND
```

### 3.5 Alur kerja gRPC dari file proto

```mermaid
flowchart TD
    P["service.proto<br/>kontrak layanan"] --> K["Kompilasi<br/>python -m grpc_tools.protoc"]
    K --> A["service_pb2.py<br/>kelas pesan"]
    K --> B["service_pb2_grpc.py<br/>Servicer dan Stub"]
    A --> S["server.py"]
    B --> S
    A --> C["client.py"]
    B --> C
```

### 3.6 Tahapan pengerjaan modul

```mermaid
flowchart TD
    A["Persiapan: uv, Python, venv per direktori"] --> B["Database SQLite"]
    B --> C["GraphQL server"]
    C --> D["GraphQL client"]
    D --> E["service.proto lalu kompilasi"]
    E --> F["gRPC server"]
    F --> G["gRPC client"]
    G --> H["Tugas: ulangi dengan tabel buku"]
```

---

## 4. Konsep Dasar

### 4.1 GraphQL

GraphQL adalah spesifikasi *query language* untuk API di sisi server. Cara kerjanya mirip REST API, tetapi berbeda pada cara melakukan query: client mengirim query yang menyebut data apa saja yang diinginkan, dan server hanya mengembalikan data tersebut.

- **Schema:** daftar tipe dan field yang boleh di-query.
- **Query:** permintaan dari client, ditulis dengan sintaks GraphQL.
- **Resolver:** fungsi di server yang mengambil data untuk sebuah field.
- **Satu endpoint:** semua query dikirim ke satu alamat (`/graphql`).

Contoh query dari praktik:

```graphql
{
  sdms {
    id
    npp
    nama
  }
}
```

Pustaka yang dipakai: **Strawberry** (server) dan **gql** (client).

### 4.2 gRPC

gRPC (*gRPC Remote Procedure Calls*) adalah mekanisme dan spesifikasi untuk komunikasi antara dua node atau komputer, dengan **Protocol Buffers** sebagai format serialisasi data. Client memanggil fungsi di server seolah-olah fungsi lokal.

- **File `.proto`:** kontrak yang berisi `message` (bentuk data) dan `service` (daftar fungsi yang bisa dipanggil).
- **Kompilasi:** `.proto` dikompilasi menjadi kode Python (*stub*).
- **Stub:** perantara di sisi client untuk memanggil fungsi server.
- **Servicer:** kelas di sisi server yang mengisi logika fungsi.

Aturan penting dari modul: **file proto dan hasil kompilasinya harus sama untuk server dan client.** File `service_pb2.py` dan `service_pb2_grpc.py` tidak diedit langsung. Jika ingin mengubah, edit `service.proto` lalu kompilasi ulang.

Jika response harus berisi banyak data, modul menyarankan kata kunci `repeated`:

```protobuf
message SdmMessage {
  int32 id = 1;
  string npp = 2;
  string nama = 3;
}

message SdmResponse {
  repeated SdmMessage records = 1;
}
```

### 4.3 Ringkasan perbedaan konsep

| Aspek | GraphQL | gRPC |
|---|---|---|
| Kontrak | Skema (di Strawberry: kelas Python) | File `.proto` |
| Format data | JSON | Protocol Buffers (biner) |
| Siapa menentukan bentuk data | Client memilih field | Server menentukan lewat `message` |
| Langkah tambahan | Tidak ada | Kompilasi `.proto` |

Perbandingan lengkap dengan data dari praktik ada di [Bagian 8](#8-perbandingan-graphql-dan-grpc).

---

## 5. Persiapan Lingkungan

### 5.1 Python dengan uv

Modul mengunci versi Python per direktori memakai `uv`:

```bash
uv python pin cpython-3.14.5-linux-x86_64-gnu --managed-python
uv python list
cat .python-version
```

Pada praktik dan tugas di repository ini dipakai Python **3.13** pada macOS (`uv python pin 3.13 --managed-python` untuk praktik dan `uv venv --python 3.13` untuk tugas). Perbedaan versi tidak memengaruhi hasil.

### 5.2 Struktur direktori `src`

Modul meminta dua direktori (`graphql` dan `grpc`) yang masing-masing berisi `server` dan `client`:

```text
src/
├── graphql/
│   ├── client/
│   │   ├── graphql-client.py
│   │   ├── .python-version
│   │   └── requirements.txt
│   └── server/
│       ├── departemen-sdm.db
│       ├── graphql-server.py
│       ├── .python-version
│       └── requirements.txt
└── grpc/
    ├── client/
    │   ├── client.py
    │   ├── .python-version
    │   ├── requirements.txt
    │   ├── service_pb2_grpc.py
    │   ├── service_pb2.py
    │   └── service.proto
    └── server/
        ├── departemen-sdm.db
        ├── .python-version
        ├── requirements.txt
        ├── server.py
        ├── service_pb2_grpc.py
        ├── service_pb2.py
        └── service.proto
```

- Direktori **server** berisi source code dan resource untuk membuat server.
- Direktori **client** berisi contoh program untuk memanggil server tersebut.

### 5.3 Virtual environment dan paket

Pada keempat direktori dibuat venv (`uv venv`), lalu paket dipasang sesuai `requirements.txt`. Venv yang aktif harus dinonaktifkan (`deactivate`) sebelum mengaktifkan venv di direktori lain.

```bash
cd <direktori>
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
deactivate
```

| Direktori | Isi `requirements.txt` (praktik) | Fungsi |
|---|---|---|
| `graphql/server` | `strawberry-graphql`, `uvicorn`, `sqlmodel` | Server GraphQL, server ASGI, akses SQLite |
| `graphql/client` | `gql[aiohttp]` | Client GraphQL dengan transport HTTP async |
| `grpc/server` | `grpcio`, `grpcio-tools`, `sqlmodel` | Runtime gRPC, kompilator proto, akses SQLite |
| `grpc/client` | `grpcio`, `grpcio-tools` | Runtime gRPC dan kompilator proto |

---

## 6. Praktik

> **Dokumentasi lengkap:** [terminal-peratik/README.md](terminal-peratik/README.md)

Praktik mengikuti contoh pada modul memakai database `departemen-sdm.db`.

### 6.1 Data praktik

Tabel `sdm` dibuat ulang dengan Python (database dari pertemuan 8 tidak tersedia di komputer praktik) dan berisi tiga baris:

| id (PK) | npp | nama |
|---|---|---|
| 1 | 112233 | Karyawan 1 |
| 2 | 223344 | Karyawan 2 |
| 3 | 334455 | Karyawan 3 |

### 6.2 Source code praktik

<details>
<summary><b>GraphQL server: <code>graphql-server.py</code></b></summary>

```python
import typing
import strawberry
from sqlmodel import Field, Session, SQLModel, create_engine, select


@strawberry.type
class Sdm(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    npp: str
    nama: str


engine = create_engine("sqlite:///departemen-sdm.db")

def get_sdms():
    # SQLModel select statement
    with Session(engine) as session:
        statement = select(Sdm)
        results = session.exec(statement).all()
    return results


@strawberry.type
class Query:
    sdms: typing.List[Sdm] = strawberry.field(resolver=get_sdms)


schema = strawberry.Schema(query=Query)
```

Dijalankan dengan `strawberry dev graphql-server` dan melayani `http://0.0.0.0:8000/graphql`. Kode ini sesuai log terminal praktik; salinannya di [`modul9/grpc/src/graphql/server/`](modul9/grpc/src/graphql/server/graphql-server.py) hanya berbeda pada satu baris komentar dan satu baris kosong.

</details>

<details>
<summary><b>GraphQL client: <code>graphql-client.py</code></b></summary>

```python
import asyncio

from gql import Client, gql
from gql.transport.aiohttp import AIOHTTPTransport


async def main():
    # Pilih transport dengan URL endpoint yang ditentukan
    transport = AIOHTTPTransport(url="http://localhost:8000/graphql")

    # Buat GraphQL client memakai transport tersebut
    client = Client(transport=transport)

    # Tulis query GraphQL
    query = gql(
        """
        query getSdms {
          sdms {
            id
            npp
            nama
          }
        }
        """
    )

    # async with membuka koneksi dan menyediakan variabel session
    async with client as session:
        result = await session.execute(query)
        print(result)


asyncio.run(main())
```

</details>

<details>
<summary><b>gRPC: <code>service.proto</code></b></summary>

```protobuf
syntax = "proto3";

package mydb;

message SdmRequest {
  int32 id = 1;
}

message SdmResponse {
  int32 id = 1;
  string npp = 2;
  string nama = 3;
}

service SdmService {
  rpc GetSdm (SdmRequest) returns (SdmResponse);
}
```

Dikompilasi dengan `python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. service.proto`.

</details>

<details>
<summary><b>gRPC server: <code>server.py</code></b></summary>

```python
import grpc
from concurrent import futures
from sqlmodel import Field, Session, SQLModel, create_engine, select

# Stub hasil kompilasi
import service_pb2
import service_pb2_grpc


class Sdm(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    npp: str
    nama: str


engine = create_engine("sqlite:///departemen-sdm.db")


class SdmServiceServicer(service_pb2_grpc.SdmServiceServicer):
    def GetSdm(self, request, context):
        with Session(engine) as session:
            statement = select(Sdm).where(Sdm.id == request.id)
            results = session.exec(statement)
            sdm_result = results.first()
            if sdm_result is None:
                context.set_code(grpc.StatusCode.NOT_FOUND)
                context.set_details("User not found")
                return service_pb2.SdmResponse()

            return service_pb2.SdmResponse(
                id = sdm_result.id,
                npp = sdm_result.npp,
                nama = sdm_result.nama,
            )


def serve():
    # Inisialisasi server
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
    service_pb2_grpc.add_SdmServiceServicer_to_server(SdmServiceServicer(), server)

    # Dengarkan di port 50051
    server.add_insecure_port('[::]:50051')
    print("Server started. Listening on port 50051...")

    server.start()
    server.wait_for_termination()


if __name__ == '__main__':
    serve()
```

</details>

<details>
<summary><b>gRPC client: <code>client.py</code></b></summary>

```python
import grpc
import service_pb2
import service_pb2_grpc


def run_client():
    # Buat koneksi (channel) ke server
    with grpc.insecure_channel('localhost:50051') as channel:
        # Buat stub (client)
        stub = service_pb2_grpc.SdmServiceStub(channel)

        # Request dengan id yang ada
        request = service_pb2.SdmRequest(id=1)

        try:
            response = stub.GetSdm(request)
            print(f"Sdm Name: {response.nama}")
        except grpc.RpcError as e:
            print(f"Error: {e.code()} - {e.details()}")

        # Request dengan id yang tidak ada
        request_not_found = service_pb2.SdmRequest(id=10000)

        try:
            response = stub.GetSdm(request_not_found)
            print(f"Sdm Name: {response.nama}")
        except grpc.RpcError as e:
            print(f"Error: {e.code()} - {e.details()}")


if __name__ == '__main__':
    run_client()
```

</details>

Penjelasan baris demi baris untuk setiap kode di atas ada di [README Praktik](terminal-peratik/README.md).

### 6.3 Hasil praktik

**GraphQL: query `sdms` di GraphiQL (`http://localhost:8000/graphql`)**

![Praktik: hasil query GraphQL di GraphiQL](terminal-peratik/image/peratik0.1.png)

**gRPC: hasil `python client.py`**

![Praktik: hasil gRPC client](terminal-peratik/image/peratik0.2.png)

Teks hasil dari terminal:

```text
# graphql-client.py
{'sdms': [{'id': 1, 'npp': '112233', 'nama': 'Karyawan 1'},
          {'id': 2, 'npp': '223344', 'nama': 'Karyawan 2'},
          {'id': 3, 'npp': '334455', 'nama': 'Karyawan 3'}]}

# client.py (gRPC)
Sdm Name: Karyawan 1
Error: StatusCode.NOT_FOUND - User not found
```

### 6.4 Pembahasan praktik

1. **GraphQL mengembalikan seluruh data.** Query `sdms` menampilkan ketiga karyawan, sama persis dengan isi tabel. Client memilih sendiri field `id`, `npp`, dan `nama`.
2. **gRPC mengambil satu data per `id`.** Permintaan `id=1` dijawab `Karyawan 1`.
3. **`NOT_FOUND` memang disengaja.** Permintaan `id=10000` sengaja dikirim untuk menguji server. Baris `Error: StatusCode.NOT_FOUND - User not found` membuktikan penanganan error berjalan, bukan bug.
4. **Hasil sama dengan contoh modul.** Output GraphiQL dan output gRPC client sesuai dengan tangkapan layar pada modul.
5. **Server harus berjalan lebih dulu.** Karena itu praktik memakai tiga terminal terpisah: satu untuk server dan lainnya untuk client.

---

## 7. Tugas

> **Dokumentasi lengkap:** [terminal-tugas/README.md](terminal-tugas/README.md)

### 7.1 Soal tugas (ringkasan modul)

| No | Soal |
|---|---|
| 1 | Dengan file SQLite dari tugas sebelumnya (tabel dengan 1 primary key dan minimal tipe data `INT`, `CHAR`, `VARCHAR`, `BOOLEAN`, `FLOAT`), buat **GraphQL endpoint** untuk tabel tersebut dan berikan contoh akses client untuk **mengambil semua data**. |
| 2 | Dengan file SQLite yang sama, buat `service.proto` untuk data tersebut, kompilasi, buat **gRPC server**, lalu berikan contoh **gRPC client untuk mengambil salah satu data**. |

### 7.2 Jawaban: tabel `buku` pada `perpustakaan.db`

Tabel dirancang agar memenuhi seluruh syarat tipe data pada soal:

| Kolom | Tipe | Aturan | Memenuhi syarat |
|---|---|---|---|
| `id` | `INTEGER` | `PRIMARY KEY` | 1 primary key |
| `kode` | `CHAR(6)` | `NOT NULL UNIQUE` | `CHAR` |
| `judul` | `VARCHAR(100)` | `NOT NULL` | `VARCHAR` |
| `tahun_terbit` | `INT` | `NOT NULL` | `INT` |
| `harga_sewa` | `FLOAT` | `NOT NULL` | `FLOAT` |
| `tersedia` | `BOOLEAN` | `NOT NULL DEFAULT 1` | `BOOLEAN` |

Isi tabel (5 baris, sudah diperiksa pada file `perpustakaan.db` di repository):

| id | kode | judul | tahun_terbit | harga_sewa | tersedia |
|---|---|---|---|---|---|
| 1 | BK0001 | Pemrograman Python Dasar | 2021 | 5000.0 | 1 |
| 2 | BK0002 | Sistem Terdistribusi | 2019 | 7500.5 | 1 |
| 3 | BK0003 | Basis Data Lanjut | 2020 | 6000.0 | 0 |
| 4 | BK0004 | Jaringan Komputer | 2018 | 5500.75 | 1 |
| 5 | BK0005 | Kecerdasan Buatan | 2023 | 8000.25 | 0 |

Pembuatan tabel dan data:

```sql
CREATE TABLE buku (
    id            INTEGER       PRIMARY KEY,
    kode          CHAR(6)       NOT NULL UNIQUE,
    judul         VARCHAR(100)  NOT NULL,
    tahun_terbit  INT           NOT NULL,
    harga_sewa    FLOAT         NOT NULL,
    tersedia      BOOLEAN       NOT NULL DEFAULT 1
);
INSERT INTO buku (kode, judul, tahun_terbit, harga_sewa, tersedia) VALUES
    ('BK0001', 'Pemrograman Python Dasar', 2021, 5000.00, 1),
    ('BK0002', 'Sistem Terdistribusi',     2019, 7500.50, 1),
    ('BK0003', 'Basis Data Lanjut',        2020, 6000.00, 0),
    ('BK0004', 'Jaringan Komputer',        2018, 5500.75, 1),
    ('BK0005', 'Kecerdasan Buatan',        2023, 8000.25, 0);
```

### 7.3 Source code hasil tugas

Semua berkas berikut ada di folder [`modul9/`](modul9/).

<details>
<summary><b>Tugas 1, GraphQL server: <code>modul9/graphql/server/graphql_server.py</code></b></summary>

```python
import typing

import strawberry
from sqlmodel import Field, Session, SQLModel, create_engine, select
from strawberry.asgi import GraphQL


class Buku(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    kode: str
    judul: str
    tahun_terbit: int
    harga_sewa: float
    tersedia: bool


engine = create_engine("sqlite:///perpustakaan.db")


@strawberry.type
class BukuType:
    id: int
    kode: str
    judul: str
    tahun_terbit: int
    harga_sewa: float
    tersedia: bool


def get_buku() -> typing.List[BukuType]:
    with Session(engine) as session:
        rows = session.exec(select(Buku)).all()
        return [
            BukuType(
                id=r.id,
                kode=r.kode,
                judul=r.judul,
                tahun_terbit=r.tahun_terbit,
                harga_sewa=r.harga_sewa,
                tersedia=r.tersedia,
            )
            for r in rows
        ]


@strawberry.type
class Query:
    buku: typing.List[BukuType] = strawberry.field(resolver=get_buku)


schema = strawberry.Schema(query=Query)
app = GraphQL(schema)
```

`requirements.txt`: `strawberry-graphql`, `starlette`, `uvicorn`, `sqlmodel`. Dijalankan dengan `uvicorn graphql_server:app --port 8000`.

</details>

<details>
<summary><b>Tugas 1, GraphQL client: <code>modul9/graphql/client/graphql-client.py</code></b></summary>

```python
import asyncio

from gql import Client, gql
from gql.transport.aiohttp import AIOHTTPTransport


async def main():
    transport = AIOHTTPTransport(url="http://localhost:8000/graphql")
    client = Client(transport=transport)

    query = gql(
        """
        query getBuku {
          buku {
            id
            kode
            judul
            tahunTerbit
            hargaSewa
            tersedia
          }
        }
        """
    )

    async with client as session:
        result = await session.execute(query)
        for row in result["buku"]:
            print(row)


asyncio.run(main())
```

`requirements.txt`: `gql[aiohttp]`.

</details>

<details>
<summary><b>Tugas 2, kontrak: <code>modul9/grpc/server/service.proto</code></b></summary>

```protobuf
syntax = "proto3";

package perpustakaan;

message BukuRequest {
  int32 id = 1;
}

message BukuResponse {
  int32 id = 1;
  string kode = 2;
  string judul = 3;
  int32 tahun_terbit = 4;
  double harga_sewa = 5;
  bool tersedia = 6;
}

service BukuService {
  rpc GetBuku (BukuRequest) returns (BukuResponse);
}
```

Dikompilasi menjadi `service_pb2.py` dan `service_pb2_grpc.py`. Isi `service.proto`, `service_pb2.py`, dan `service_pb2_grpc.py` di folder `server` dan `client` identik (sudah dibandingkan).

</details>

<details>
<summary><b>Tugas 2, gRPC server: <code>modul9/grpc/server/server.py</code></b></summary>

```python
import grpc
from concurrent import futures
from sqlmodel import Field, Session, SQLModel, create_engine, select

import service_pb2
import service_pb2_grpc


class Buku(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    kode: str
    judul: str
    tahun_terbit: int
    harga_sewa: float
    tersedia: bool


engine = create_engine("sqlite:///perpustakaan.db")


class BukuServiceServicer(service_pb2_grpc.BukuServiceServicer):
    def GetBuku(self, request, context):
        with Session(engine) as session:
            statement = select(Buku).where(Buku.id == request.id)
            results = session.exec(statement)
            buku = results.first()
            if buku is None:
                context.set_code(grpc.StatusCode.NOT_FOUND)
                context.set_details("Buku not found")
                return service_pb2.BukuResponse()

            return service_pb2.BukuResponse(
                id=buku.id,
                kode=buku.kode,
                judul=buku.judul,
                tahun_terbit=buku.tahun_terbit,
                harga_sewa=buku.harga_sewa,
                tersedia=buku.tersedia,
            )


def serve():
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
    service_pb2_grpc.add_BukuServiceServicer_to_server(BukuServiceServicer(), server)
    server.add_insecure_port('[::]:50051')
    print("Server started. Listening on port 50051...")
    server.start()
    server.wait_for_termination()


if __name__ == '__main__':
    serve()
```

`requirements.txt`: `grpcio`, `grpcio-tools`, `sqlmodel`.

</details>

<details>
<summary><b>Tugas 2, gRPC client: <code>modul9/grpc/client/client.py</code></b></summary>

```python
import grpc
import service_pb2
import service_pb2_grpc


def run_client():
    with grpc.insecure_channel('localhost:50051') as channel:
        stub = service_pb2_grpc.BukuServiceStub(channel)

        request = service_pb2.BukuRequest(id=1)
        try:
            r = stub.GetBuku(request)
            print(f"id={r.id} kode={r.kode} judul={r.judul} "
                  f"tahun_terbit={r.tahun_terbit} harga_sewa={r.harga_sewa} "
                  f"tersedia={r.tersedia}")
        except grpc.RpcError as e:
            print(f"Error: {e.code()} - {e.details()}")

        request_not_found = service_pb2.BukuRequest(id=10000)
        try:
            r = stub.GetBuku(request_not_found)
            print(f"Judul: {r.judul}")
        except grpc.RpcError as e:
            print(f"Error: {e.code()} - {e.details()}")


if __name__ == '__main__':
    run_client()
```

`requirements.txt`: `grpcio`, `grpcio-tools`.

</details>

Penjelasan baris demi baris setiap kode ada di [README Tugas](terminal-tugas/README.md).

### 7.4 Hasil tugas

**Tugas 1: query `buku` di GraphiQL**

![Tugas 1: hasil query GraphQL di GraphiQL](terminal-tugas/image/tugas1.png)

**Tugas 2: hasil `python client.py` (gRPC)**

![Tugas 2: hasil gRPC client](terminal-tugas/image/tugas2.png)

Teks hasil dari terminal gRPC client:

```text
id=1 kode=BK0001 judul=Pemrograman Python Dasar tahun_terbit=2021 harga_sewa=5000.0 tersedia=True
Error: StatusCode.NOT_FOUND - Buku not found
```

### 7.5 Pembahasan tugas

1. **Tugas 1 memenuhi soal.** Endpoint GraphQL melayani query `buku` yang mengembalikan seluruh data (5 buku). Pada GraphiQL, kolom `tersedia` yang di SQLite bernilai `1`/`0` tampil sebagai `true`/`false`.
2. **Nama field berubah menjadi camelCase.** Kolom `tahun_terbit` dan `harga_sewa` dipanggil sebagai `tahunTerbit` dan `hargaSewa` di GraphQL. Konversi dilakukan otomatis oleh Strawberry.
3. **Tugas 2 memenuhi soal.** `service.proto` menjelaskan `BukuRequest` dan `BukuResponse` dengan 6 field, dikompilasi, dan dilayani oleh gRPC server. Client mengambil satu buku (`id=1`).
4. **Tipe data proto mengikuti tipe kolom.** `INT` menjadi `int32`, `FLOAT` menjadi `double`, `BOOLEAN` menjadi `bool`, dan `CHAR`/`VARCHAR` menjadi `string`.
5. **Uji kasus gagal.** Permintaan `id=10000` menghasilkan `NOT_FOUND - Buku not found`, sesuai rancangan.
6. **Client GraphQL belum punya output terekam.** Pada log, client dijalankan dengan nama file yang salah ketik (`graphql-client.pyv`), sehingga hasil query GraphQL pada tugas didokumentasikan lewat GraphiQL. Rinciannya ada di [Bagian 10](#10-catatan-dan-temuan).

### 7.6 Perbedaan praktik dan tugas

| Aspek | Praktik | Tugas |
|---|---|---|
| Database | `departemen-sdm.db` | `perpustakaan.db` |
| Tabel | `sdm` (3 kolom, 3 baris) | `buku` (6 kolom, 5 baris) |
| Tipe data | `INT`, `VARCHAR` | `INT`, `CHAR`, `VARCHAR`, `FLOAT`, `BOOLEAN` |
| GraphQL query | `sdms { id npp nama }` | `buku { id kode judul tahunTerbit hargaSewa tersedia }` |
| Cara menjalankan GraphQL | `strawberry dev graphql-server` | `uvicorn graphql_server:app --port 8000` |
| gRPC service | `SdmService.GetSdm` | `BukuService.GetBuku` |
| Pesan error `NOT_FOUND` | `User not found` | `Buku not found` |
| Output client gRPC | Mencetak `nama` saja | Mencetak seluruh field buku |

---

## 8. Perbandingan GraphQL dan gRPC

| Aspek | GraphQL | gRPC |
|---|---|---|
| Library server | Strawberry | grpcio |
| Library client | gql | grpcio (stub) |
| Port pada praktikum | 8000 | 50051 |
| Protokol | HTTP, endpoint `/graphql` | HTTP/2 |
| Format data | JSON (teks) | Protocol Buffers (biner) |
| Kontrak | Skema dari kelas Python | `service.proto` |
| Kompilasi | Tidak ada | Wajib (`grpc_tools.protoc`) |
| Cara meminta data | Client memilih field sendiri | Memanggil fungsi yang sudah didefinisikan |
| Data yang diambil di modul | Semua baris | Satu baris berdasarkan `id` |
| Data tidak ditemukan | Pada query seluruh data, hasilnya list kosong | Status `NOT_FOUND` |
| Pengujian tanpa kode | GraphiQL di browser | Harus lewat client |
| Cocok untuk | Client yang butuh fleksibilitas memilih data | Komunikasi antar-layanan yang cepat dan terdefinisi ketat |

---

## 9. Cara Menjalankan Ulang

Virtual environment (`.venv`) tidak disertakan di repository, jadi buat dulu. Perintah berikut dijalankan dari folder `09/modul9`. Yang dibutuhkan: `uv`, Python 3.13, dan koneksi internet untuk memasang paket.

### 9.1 Siapkan venv (sekali saja)

```bash
cd 09/modul9
for d in graphql/server graphql/client grpc/server grpc/client; do
  (cd $d && uv venv --python 3.13 && uv pip install --python .venv/bin/python --only-binary :all: -r requirements.txt)
done
```

### 9.2 Tugas 1: GraphQL (dua terminal)

```bash
# Terminal 1: server
cd 09/modul9/graphql/server
source .venv/bin/activate
uvicorn graphql_server:app --port 8000
# buka http://127.0.0.1:8000 untuk GraphiQL, lalu jalankan:
# { buku { id kode judul tahunTerbit hargaSewa tersedia } }

# Terminal 2: client
cd 09/modul9/graphql/client
source .venv/bin/activate
python graphql-client.py
```

### 9.3 Tugas 2: gRPC (dua terminal)

```bash
# Terminal 1: server
cd 09/modul9/grpc/server
source .venv/bin/activate
python server.py

# Terminal 2: client
cd 09/modul9/grpc/client
source .venv/bin/activate
python client.py
```

### 9.4 Mengompilasi ulang `service.proto` (jika diubah)

```bash
cd 09/modul9/grpc/server
source .venv/bin/activate
python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. service.proto
cp service.proto service_pb2.py service_pb2_grpc.py ../client/
```

### 9.5 Praktik (tabel `sdm`)

Source code praktik ada di bagian [6.2](#62-source-code-praktik), dan langkah lengkapnya di [README Praktik](terminal-peratik/README.md#11-cara-menjalankan-ulang-ringkas). GraphQL server praktik dijalankan dengan `strawberry dev graphql-server`.

---

## 10. Catatan dan Temuan

Hal-hal berikut ditemukan saat menyusun dokumentasi ini. Semuanya sudah diperiksa pada modul atau berkas di repository.

| No | Temuan | Penjelasan dan saran |
|---|---|---|
| 1 | Judul modul tertulis **Modul 8** pada halaman pertama PDF, sedangkan header/footer dan nama berkas memakai **Modul 9**. | Dokumentasi ini mengikuti penomoran Modul 9. |
| 2 | Pada modul, perintah aktivasi venv tertulis `source .venv/bin/ac/tivate`. | Salah ketik. Yang benar `source .venv/bin/activate`. |
| 3 | Pada kode `server.py` di modul, cabang data tidak ditemukan memakai `user_pb2.SdmResponse()`. | Modul `user_pb2` tidak ada pada proyek. Yang benar `service_pb2.SdmResponse()`, dan itu yang dipakai di praktik maupun tugas. |
| 4 | Client GraphQL pada tugas dijalankan dengan `python graphql-client.pyv` (ada huruf `v` berlebih). | File tidak ditemukan. Nama yang benar `graphql-client.py`. Karena itu tidak ada output client GraphQL untuk tugas pada log. |
| 5 | Client GraphQL tugas memakai URL `http://localhost:8000/graphql`, sedangkan log server tugas mencatat permintaan GraphiQL ke path `/`. | Server tugas memakai `GraphQL(schema)` yang dipasang langsung, dan kemungkinan besar menerima permintaan di path mana pun, tetapi ini belum terbukti pada log. Jika client mendapat 404, ubah URL menjadi `http://localhost:8000/`. Pada praktik, `strawberry dev` memang melayani di `/graphql`. |
| 6 | Folder `modul9/grpc/src/graphql/server/` berisi `graphql-server.py` versi praktik (tabel `sdm`) yang posisinya berada di dalam `grpc`. | Tidak sesuai struktur modul (`src/graphql/server`). Berkas ini tidak dipakai oleh GraphQL server tugas. Pertimbangkan memindahkannya. |
| 7 | Folder `__pycache__` (berkas `.pyc`) dan database `.db` ikut tersimpan di repository. | `.pyc` adalah berkas buatan otomatis. Pertimbangkan menambahkan `.gitignore` berisi `__pycache__/` dan `.venv/`. |
| 8 | Ukuran `service_pb2_grpc.py` berbeda dengan contoh modul (3339 byte di modul, 3315 byte pada praktik, 3368 byte pada tugas). | Wajar berbeda, karena isi `.proto` dan versi `grpcio-tools` bisa tidak sama. Fungsinya sama. |
| 9 | Peringatan `ASGI 'lifespan' protocol appears unsupported` pada log Uvicorn tugas. | Hanya informasi, bukan error. Aplikasi Strawberry ASGI tidak memakai event startup/shutdown. |
| 10 | Baris `Traceback (most recent call last):` setelah menekan `Ctrl+C` pada gRPC server. | Normal saat server dihentikan paksa. Bukan kesalahan program. |

---

## 11. Kesimpulan

1. **Microservices** memisahkan client (frontend) dan service (backend). Pada modul ini dua service dibuat dengan teknologi berbeda untuk membaca database SQLite yang sama.
2. **GraphQL** (Strawberry dan gql) memberi client kebebasan memilih field yang diambil lewat satu endpoint `/graphql`. Praktik dan tugas membuktikannya: seluruh data tabel `sdm` (3 baris) dan `buku` (5 baris) berhasil ditampilkan di GraphiQL.
3. **gRPC** memakai kontrak `service.proto` yang dikompilasi menjadi stub, dengan data dikirim dalam format biner Protocol Buffers. Client berhasil mengambil satu data berdasarkan `id`, dan permintaan data yang tidak ada ditangani dengan status `NOT_FOUND`.
4. Kedua pendekatan saling melengkapi: GraphQL unggul dalam fleksibilitas query, sedangkan gRPC unggul pada kontrak yang ketat dan komunikasi antar-layanan.
5. Hasil praktik sesuai dengan contoh pada modul, dan tugas memenuhi kedua soal dengan tabel yang mencakup semua tipe data yang diminta.

---

## 12. Pembuat Modul

| | |
|---|---|
| **Penulis modul** | Dr. Bambang Purnomosidi D. P. |
| **Program studi** | Informatika |
| **Institusi** | Universitas Teknologi Digital Indonesia |
| **Judul modul** | Modul 9, Praktikum Sistem Terdistribusi dan Terdesentralisasi: Arsitektur Microservices untuk Sistem Terdistribusi (GraphQL dan gRPC) |
| **Panduan uv yang dirujuk modul** | NEO-X-School/notes (lihat [Referensi](#13-referensi)) |

Isi konsep, struktur direktori, dan soal tugas pada README ini mengacu pada modul tersebut. Praktik dan tugas di repository ini dikerjakan dengan mengikuti modul.

---

## 13. Referensi

Tautan berikut disebutkan di dalam modul:

1. Panduan praktis `uv`: <https://github.com/NEO-X-School/notes/blob/main/uv/00.md>
2. Strawberry (pustaka GraphQL untuk Python): <https://strawberry.rocks/>
3. gql (pustaka GraphQL client untuk Python): <https://github.com/graphql-python/gql>
4. Gambaran dasar GraphQL (sumber diagram pada modul): <https://scandiweb.com/blog/what-is-graphql-api-how-does-it-work/>
5. Pengantar gRPC (sumber diagram pada modul): <https://grpc.io/docs/what-is-grpc/introduction/>

Dokumentasi di repository ini:

- [README Praktik](terminal-peratik/README.md)
- [README Tugas](terminal-tugas/README.md)
