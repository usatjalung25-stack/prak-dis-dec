# Tugas Modul 9 – GraphQL dan gRPC (Data Buku Perpustakaan)


Dokumentasi praktikum **Modul 9**: membangun dua layanan yang membaca data yang sama (tabel `buku` di SQLite) dengan dua teknologi komunikasi yang berbeda.

| Tugas | Teknologi | Server | Client |
|-------|-----------|--------|--------|
| **Tugas 1** | GraphQL (Strawberry + Uvicorn) | `graphql_server.py` | GraphiQL (browser) dan `graphql-client.py` |
| **Tugas 2** | gRPC (grpcio + Protocol Buffers) | `server.py` | `client.py` |

Seluruh perintah dijalankan di terminal macOS. Prompt aslinya `usat@MacBook-Pro-usat`; pada README ini prompt dihilangkan supaya kode mudah disalin, sedangkan output terminal ditampilkan apa adanya.

---

## Daftar Isi

1. [Struktur Folder](#struktur-folder)
2. [Tugas 1 – GraphQL](#tugas-1--graphql)
   - [Terminal 1 (Server)](#tugas-1--terminal-1-server)
   - [Terminal 2 (Client)](#tugas-1--terminal-2-client)
   - [Output Tugas 1](#output-tugas-1)
   - [Pembahasan Tugas 1](#pembahasan-tugas-1)
3. [Tugas 2 – gRPC](#tugas-2--grpc)
   - [Terminal 1 (Server)](#tugas-2--terminal-1-server)
   - [Terminal 2 (Client)](#tugas-2--terminal-2-client)
   - [Output Tugas 2](#output-tugas-2)
   - [Pembahasan Tugas 2](#pembahasan-tugas-2)
4. [Perbandingan GraphQL vs gRPC](#perbandingan-graphql-vs-grpc)
5. [Kesimpulan](#kesimpulan)

---

## Struktur Folder

Struktur proyek yang dibuat di `~/modul9`:

```text
modul9/
├── graphql/
│   ├── server/
│   │   ├── requirements.txt
│   │   ├── perpustakaan.db
│   │   └── graphql_server.py
│   └── client/
│       ├── requirements.txt
│       └── graphql-client.py
└── grpc/
    ├── server/
    │   ├── requirements.txt
    │   ├── perpustakaan.db
    │   ├── service.proto
    │   ├── service_pb2.py          (hasil generate)
    │   ├── service_pb2_grpc.py     (hasil generate)
    │   └── server.py
    └── client/
        ├── requirements.txt
        ├── service.proto           (salinan)
        ├── service_pb2.py          (salinan)
        ├── service_pb2_grpc.py     (salinan)
        └── client.py
```

Folder dokumentasi ini sendiri berisi:

```text
09/terminal-tugas/
├── README.md
├── TUGAS1:TERMINAL1.rtf   (log terminal server GraphQL)
├── TUGAS1:TERMINAL2.rtf   (log terminal client GraphQL)
├── TUGAS2:TERMINAL1.rtf   (log terminal server gRPC)
├── TUGAS2:TERMINAL2.rtf   (log terminal client gRPC)
└── image/
    ├── tugas1.png          (output GraphiQL)
    └── tugas2.png          (output client gRPC)
```

---

# Tugas 1 – GraphQL

Pada tugas ini dibuat server **GraphQL** dengan library **Strawberry** yang dijalankan memakai **Uvicorn**. Server membaca tabel `buku` dari SQLite melalui **SQLModel**, lalu client mengambil datanya dengan query GraphQL.

## Tugas 1 – Terminal 1 (Server)

### Langkah 1 – Membersihkan lingkungan dan membuat folder proyek

```bash
deactivate 2>/dev/null
rm -rf ~/modul9
mkdir -p ~/modul9/graphql/server ~/modul9/graphql/client ~/modul9/grpc/server ~/modul9/grpc/client
cd ~/modul9
```

**Output:**

```text
Last login: Fri Nov 27 12:36:01 on ttys000
```

**Penjelasan kode:**

| Perintah | Fungsi |
|----------|--------|
| `deactivate 2>/dev/null` | Keluar dari virtual environment yang mungkin masih aktif. `2>/dev/null` membuang pesan error jika tidak ada venv aktif. |
| `rm -rf ~/modul9` | Menghapus folder `modul9` beserta isinya (jika sudah ada) supaya praktikum mulai dari kondisi bersih. |
| `mkdir -p ... ` | Membuat empat folder sekaligus: `graphql/server`, `graphql/client`, `grpc/server`, `grpc/client`. Opsi `-p` membuat folder induk otomatis dan tidak error bila folder sudah ada. |
| `cd ~/modul9` | Pindah ke folder kerja utama. |

### Langkah 2 – Membuat file `requirements.txt`

```bash
printf 'strawberry-graphql\nstarlette\nuvicorn\nsqlmodel\n' > graphql/server/requirements.txt
echo 'gql[aiohttp]' > graphql/client/requirements.txt
printf 'grpcio\ngrpcio-tools\nsqlmodel\n' > grpc/server/requirements.txt
printf 'grpcio\ngrpcio-tools\n' > grpc/client/requirements.txt
```

**Penjelasan kode:**

- `printf '...\n...' > file` menulis teks ke file dan `\n` menjadi pindah baris, sehingga setiap library berada di baris sendiri.
- `echo '...' > file` menulis satu baris ke file (cukup untuk client GraphQL yang hanya butuh satu paket).
- Isi tiap file:

| File | Isi | Kegunaan |
|------|-----|----------|
| `graphql/server/requirements.txt` | `strawberry-graphql`, `starlette`, `uvicorn`, `sqlmodel` | Framework GraphQL, toolkit ASGI, server ASGI, dan ORM untuk SQLite |
| `graphql/client/requirements.txt` | `gql[aiohttp]` | Library client GraphQL dengan transport HTTP asinkron (aiohttp) |
| `grpc/server/requirements.txt` | `grpcio`, `grpcio-tools`, `sqlmodel` | Runtime gRPC, compiler `.proto`, dan ORM |
| `grpc/client/requirements.txt` | `grpcio`, `grpcio-tools` | Runtime gRPC dan compiler `.proto` untuk client |

### Langkah 3 – Membuat database SQLite `perpustakaan.db`

```bash
sqlite3 graphql/server/perpustakaan.db <<'EOF'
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
EOF
```

**Penjelasan kode:**

- `sqlite3 <file>` membuka (atau membuat) database SQLite. `<<'EOF' ... EOF` adalah *here-document*: semua baris di antaranya dikirim sebagai input ke `sqlite3`. Tanda kutip pada `'EOF'` mencegah shell mengubah isi teksnya.
- `CREATE TABLE buku (...)` membuat tabel dengan kolom:

| Kolom | Tipe | Aturan |
|-------|------|--------|
| `id` | `INTEGER` | `PRIMARY KEY` (otomatis bertambah) |
| `kode` | `CHAR(6)` | `NOT NULL UNIQUE`, kode buku 6 karakter dan tidak boleh kembar |
| `judul` | `VARCHAR(100)` | `NOT NULL` |
| `tahun_terbit` | `INT` | `NOT NULL` |
| `harga_sewa` | `FLOAT` | `NOT NULL` |
| `tersedia` | `BOOLEAN` | `NOT NULL DEFAULT 1` (SQLite menyimpan boolean sebagai 0/1) |

- `INSERT INTO buku (...) VALUES ...` mengisi 5 baris data buku (BK0001 sampai BK0005). Kolom `id` tidak diisi karena dibuat otomatis.

### Langkah 4 – Menyalin database ke folder gRPC dan memeriksa isinya

```bash
cp graphql/server/perpustakaan.db grpc/server/
sqlite3 -header -column grpc/server/perpustakaan.db "SELECT * FROM buku;"
```

**Output:**

```text
id  kode    judul                     tahun_terbit  harga_sewa  tersedia
--  ------  ------------------------  ------------  ----------  --------
1   BK0001  Pemrograman Python Dasar  2021          5000.0      1       
2   BK0002  Sistem Terdistribusi      2019          7500.5      1       
3   BK0003  Basis Data Lanjut         2020          6000.0      0       
4   BK0004  Jaringan Komputer         2018          5500.75     1       
5   BK0005  Kecerdasan Buatan         2023          8000.25     0       
```

**Penjelasan kode:**

- `cp` menyalin database ke folder server gRPC agar kedua tugas memakai data yang sama.
- `sqlite3 -header -column ... "SELECT * FROM buku;"` menjalankan satu query langsung dari terminal. `-header` menampilkan nama kolom dan `-column` merapikan hasil dalam bentuk kolom.
- Output membuktikan bahwa tabel berhasil dibuat dan berisi 5 buku. Buku `BK0003` dan `BK0005` bernilai `tersedia = 0` (tidak tersedia), sisanya `1` (tersedia).

### Langkah 5 – Menyiapkan Python 3.13 dan virtual environment untuk keempat folder

```bash
uv python install 3.13
for d in graphql/server graphql/client grpc/server grpc/client; do
 (cd $d && uv venv --python 3.13 && uv pip install --python .venv/bin/python --only-binary :all: -r requirements.txt)
done
```

**Output:**

```text
Python 3.13 is already installed
```

Hasil instalasi untuk **`graphql/server`** (19 paket):

```text
Using CPython 3.13.18
Creating virtual environment at: .venv
Activate with: source .venv/bin/activate
Resolved 19 packages in 52ms
Installed 19 packages in 89ms
 + annotated-types==0.8.0
 + anyio==4.16.0
 + click==8.5.1
 + cross-web==0.9.0
 + graphql-core==3.3.2
 + h11==0.16.0
 + idna==3.20
 + packaging==26.4
 + pydantic==2.14.4
 + pydantic-core==2.50.5
 + python-dateutil==4.0.0
 + sqlalchemy==2.1.9
 + sqlmodel==0.0.50
 + starlette==1.10.0
 + strawberry-graphql==0.341.3
 + typing-extensions==4.16.0
 + typing-inspection==0.4.5
 + tzdata==2026.6
 + uvicorn==0.54.0
```

Hasil instalasi untuk **`graphql/client`** (14 paket):

```text
Using CPython 3.13.18
Creating virtual environment at: .venv
Activate with: source .venv/bin/activate
Resolved 14 packages in 19ms
Installed 14 packages in 42ms
 + aiohappyeyeballs==2.7.1
 + aiohttp==3.14.5
 + aiosignal==1.4.0
 + anyio==4.16.0
 + attrs==26.1.0
 + frozenlist==1.8.0
 + gql==4.4.0
 + graphql-core==3.3.2
 + idna==3.20
 + multidict==7.2.1
 + propcache==0.5.4
 + tenacity==9.2.1
 + typing-extensions==4.16.0
 + yarl==1.25.1
```

Hasil instalasi untuk **`grpc/server`** (11 paket):

```text
Using CPython 3.13.18
Creating virtual environment at: .venv
Activate with: source .venv/bin/activate
Resolved 11 packages in 18ms
Installed 11 packages in 50ms
 + annotated-types==0.8.0
 + grpcio==1.85.4
 + grpcio-tools==1.85.4
 + protobuf==7.36.2
 + pydantic==2.14.4
 + pydantic-core==2.50.5
 + setuptools==84.2.1
 + sqlalchemy==2.1.9
 + sqlmodel==0.0.50
 + typing-extensions==4.16.0
 + typing-inspection==0.4.5
```

Hasil instalasi untuk **`grpc/client`** (5 paket):

```text
Using CPython 3.13.18
Creating virtual environment at: .venv
Activate with: source .venv/bin/activate
Resolved 5 packages in 8ms
Installed 5 packages in 21ms
 + grpcio==1.85.4
 + grpcio-tools==1.85.4
 + protobuf==7.36.2
 + setuptools==84.2.1
 + typing-extensions==4.16.0
```

**Penjelasan kode:**

| Bagian | Fungsi |
|--------|--------|
| `uv python install 3.13` | `uv` memastikan Python 3.13 tersedia. Pesan "already installed" artinya sudah terpasang sebelumnya. |
| `for d in ...; do ... done` | Perulangan yang mengerjakan langkah yang sama untuk keempat folder. |
| `(cd $d && ...)` | Tanda kurung membuat *subshell*, jadi perintah `cd` tidak mengubah folder aktif terminal utama. |
| `uv venv --python 3.13` | Membuat virtual environment `.venv` dengan Python 3.13 di tiap folder, sehingga dependensi server dan client terpisah. |
| `uv pip install --python .venv/bin/python` | Memasang paket ke dalam `.venv` folder tersebut, bukan ke Python sistem. |
| `--only-binary :all:` | Hanya memakai paket *wheel* (biner jadi); tidak ada kompilasi dari source sehingga instalasi cepat dan aman. |
| `-r requirements.txt` | Membaca daftar paket dari file `requirements.txt`. |

Dependensi turunan ikut terpasang otomatis, misalnya `pydantic` dan `sqlalchemy` (dibutuhkan SQLModel), `graphql-core` (inti GraphQL), `protobuf` (serialisasi gRPC), dan `aiohttp` (transport HTTP client GraphQL).

### Langkah 6 – Membuat server GraphQL (`graphql_server.py`)

```bash
cd ~/modul9/graphql/server
cat > graphql_server.py <<'EOF'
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
EOF
```

**Penjelasan kode (bagian demi bagian):**

| Kode | Penjelasan |
|------|------------|
| `import typing`, `import strawberry`, dst. | Mengimpor `typing` untuk tipe `List`, `strawberry` untuk membuat skema GraphQL, `sqlmodel` untuk akses database, dan `strawberry.asgi.GraphQL` sebagai aplikasi ASGI. |
| `class Buku(SQLModel, table=True)` | **Model database.** Kelas ini dipetakan ke tabel `buku` (SQLModel memakai nama kelas huruf kecil sebagai nama tabel). Atribut kelas sama dengan kolom tabel. `id` bertipe `int \| None` karena nilainya dibuat database (`primary_key=True`). |
| `engine = create_engine("sqlite:///perpustakaan.db")` | Membuat koneksi ke file SQLite `perpustakaan.db` di folder yang sama. |
| `@strawberry.type class BukuType` | **Tipe GraphQL.** Mendefinisikan bentuk objek `Buku` yang boleh diminta client. Strawberry otomatis mengubah nama field menjadi camelCase di skema (misalnya `tahun_terbit` menjadi `tahunTerbit`, `harga_sewa` menjadi `hargaSewa`). |
| `def get_buku()` | **Resolver**: fungsi yang dijalankan saat client meminta `buku`. Ia membuka `Session`, menjalankan `select(Buku)` untuk mengambil semua baris, lalu mengubah tiap baris menjadi `BukuType`. |
| `@strawberry.type class Query` | Tipe `Query` adalah pintu masuk semua pembacaan data. Field `buku` bertipe daftar `BukuType` dan datanya diambil oleh resolver `get_buku`. |
| `schema = strawberry.Schema(query=Query)` | Menyusun skema GraphQL dari tipe `Query`. |
| `app = GraphQL(schema)` | Membungkus skema menjadi aplikasi ASGI yang bisa dijalankan Uvicorn. Aplikasi ini juga menyajikan antarmuka **GraphiQL** di browser. |

### Langkah 7 – Menjalankan server GraphQL

```bash
source .venv/bin/activate
uvicorn graphql_server:app --port 8000
```

**Output (percobaan pertama, lalu dihentikan dengan `Ctrl+C`):**

```text
(server) usat@MacBook-Pro-usat server % uvicorn graphql_server:app --port 8000
INFO:     Started server process [8986]
INFO:     Waiting for application startup.
INFO:     ASGI 'lifespan' protocol appears unsupported.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     127.0.0.1:49483 - "GET / HTTP/1.1" 200 OK
INFO:     127.0.0.1:49483 - "POST / HTTP/1.1" 200 OK
INFO:     127.0.0.1:49483 - "GET /favicon.ico HTTP/1.1" 200 OK
INFO:     127.0.0.1:49489 - "POST / HTTP/1.1" 200 OK
INFO:     127.0.0.1:49492 - "POST / HTTP/1.1" 200 OK
^CINFO:     Shutting down
INFO:     Finished server process [8986]
```

**Output (percobaan kedua, server dijalankan lagi):**

```text
(server) usat@MacBook-Pro-usat server % source .venv/bin/activate
(server) usat@MacBook-Pro-usat server % uvicorn graphql_server:app --port 8000

INFO:     Started server process [9125]
INFO:     Waiting for application startup.
INFO:     ASGI 'lifespan' protocol appears unsupported.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     127.0.0.1:49505 - "GET / HTTP/1.1" 200 OK
INFO:     127.0.0.1:49505 - "POST / HTTP/1.1" 200 OK
INFO:     127.0.0.1:49510 - "POST / HTTP/1.1" 200 OK
```

**Penjelasan kode dan output:**

- `source .venv/bin/activate` mengaktifkan virtual environment, ditandai prefix `(server)` pada prompt.
- `uvicorn graphql_server:app --port 8000` menjalankan variabel `app` dari file `graphql_server.py` di port 8000.
- Arti baris log:

| Baris log | Arti |
|-----------|------|
| `Started server process [8986]` | Proses server berjalan dengan PID 8986. |
| `ASGI 'lifespan' protocol appears unsupported.` | Hanya informasi. Aplikasi Strawberry ASGI tidak memakai event startup/shutdown, jadi bukan error. |
| `Uvicorn running on http://127.0.0.1:8000` | Server siap menerima permintaan di alamat ini. |
| `GET / ... 200 OK` | Browser membuka halaman GraphiQL. |
| `POST / ... 200 OK` | Query GraphQL dikirim dan berhasil diproses. |
| `GET /favicon.ico ... 200 OK` | Browser meminta ikon tab. |
| `^C` lalu `Shutting down` | Server dihentikan manual dengan `Ctrl+C`. |

- Percobaan pertama mencatat 1 kali `GET /` dan 3 kali `POST /`; percobaan kedua (setelah server dijalankan ulang untuk pengambilan hasil) mencatat 1 kali `GET /` dan 2 kali `POST /`. Semuanya berstatus `200 OK`.

---

## Tugas 1 – Terminal 2 (Client)

### Langkah 8 – Membuat client GraphQL (`graphql-client.py`)

```bash
cd ~/modul9/graphql/client
cat > graphql-client.py <<'EOF'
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
EOF
```

**Penjelasan kode:**

| Kode | Penjelasan |
|------|------------|
| `import asyncio` | Library untuk pemrograman asinkron; dibutuhkan karena `gql` dengan aiohttp berjalan secara `async`. |
| `from gql import Client, gql` | `Client` adalah objek client GraphQL, `gql` mengubah string query menjadi dokumen GraphQL yang tervalidasi sintaksnya. |
| `AIOHTTPTransport(url=...)` | Transport yang mengirim query lewat HTTP (aiohttp) ke alamat server, yaitu `http://localhost:8000/graphql`. |
| `client = Client(transport=transport)` | Membuat client memakai transport tersebut. |
| `query getBuku { buku { id kode judul tahunTerbit hargaSewa tersedia } }` | Query bernama `getBuku` yang meminta field `buku` dengan enam sub-field. Client hanya mendapat field yang diminta. Perhatikan penulisan camelCase (`tahunTerbit`, `hargaSewa`) sesuai skema. |
| `async with client as session` | Membuka sesi koneksi ke server dan menutupnya otomatis setelah selesai. |
| `await session.execute(query)` | Mengirim query ke server dan menunggu hasilnya berupa dictionary. |
| `for row in result["buku"]: print(row)` | Mencetak setiap buku (satu dictionary per baris). |
| `asyncio.run(main())` | Menjalankan fungsi `main` sebagai program asinkron. |

### Langkah 9 – Menjalankan client

```bash
source .venv/bin/activate
python graphql-client.pyv
deactivate
```

**Output:**

```text
Last login: Fri Nov 27 12:40:01 on ttys000
usat@MacBook-Pro-usat ~ % cd ~/modul9/graphql/client
usat@MacBook-Pro-usat client % source .venv/bin/activate
(client) usat@MacBook-Pro-usat client % python graphql-client.pyv
python: can't open file '/Users/usat/modul9/graphql/client/graphql-client.pyv': [Errno 2] No such file or directory
(client) usat@MacBook-Pro-usat client % deactivate
usat@MacBook-Pro-usat client %
```

**Penjelasan:**

- `source .venv/bin/activate` mengaktifkan venv client (prefix `(client)`).
- Perintah yang diketik adalah `python graphql-client.pyv` (ada huruf **`v`** berlebih di akhir nama file), sehingga Python menjawab `can't open file ... [Errno 2] No such file or directory`. Nama file yang benar adalah `graphql-client.py`. Ini kesalahan pengetikan, bukan kesalahan kode.
- `deactivate` keluar dari virtual environment.

---

## Output Tugas 1

Hasil query GraphQL ditampilkan lewat **GraphiQL** di browser (server berjalan di `http://127.0.0.1:8000`). Query yang dimasukkan:

```graphql
{ buku { id kode judul tahunTerbit hargaSewa tersedia } }
```

![Output Tugas 1 - GraphiQL](image/tugas1.png)

Isi respons JSON yang tampil di panel kanan gambar:

```json
{
  "data": {
    "buku": [
      { "id": 1, "kode": "BK0001", "judul": "Pemrograman Python Dasar", "tahunTerbit": 2021, "hargaSewa": 5000,    "tersedia": true  },
      { "id": 2, "kode": "BK0002", "judul": "Sistem Terdistribusi",     "tahunTerbit": 2019, "hargaSewa": 7500.5,  "tersedia": true  },
      { "id": 3, "kode": "BK0003", "judul": "Basis Data Lanjut",        "tahunTerbit": 2020, "hargaSewa": 6000,    "tersedia": false },
      { "id": 4, "kode": "BK0004", "judul": "Jaringan Komputer",        "tahunTerbit": 2018, "hargaSewa": 5500.75, "tersedia": true  },
      { "id": 5, "kode": "BK0005", "judul": "Kecerdasan Buatan",        "tahunTerbit": 2023, "hargaSewa": 8000.25, "tersedia": false }
    ]
  }
}
```

## Pembahasan Tugas 1

1. **Server berhasil berjalan.** Log Uvicorn menunjukkan server aktif di `http://127.0.0.1:8000` dan semua permintaan (`GET /`, `POST /`) dijawab `200 OK`.
2. **Data cocok dengan database.** Kelima buku pada respons GraphiQL identik dengan hasil `SELECT * FROM buku;` di langkah 4. Kolom `tersedia` yang di SQLite bernilai `1`/`0` tampil sebagai `true`/`false` karena dikonversi oleh tipe `bool` pada model.
3. **Nama field menjadi camelCase.** Di database dan kode Python namanya `tahun_terbit` dan `harga_sewa`, tetapi di GraphQL menjadi `tahunTerbit` dan `hargaSewa`. Konversi ini dilakukan otomatis oleh Strawberry, sehingga query harus memakai penulisan camelCase.
4. **Client memilih sendiri field yang diambil.** Query hanya meminta field yang tertulis. Bila `kode` dan `harga_sewa` dihapus dari query, respons tidak menyertakannya. Inilah keunggulan utama GraphQL dibanding endpoint tetap: tidak ada data berlebih (*over-fetching*).
5. **Client `graphql-client.py` belum menghasilkan output pada log yang terekam.** Percobaan menjalankannya gagal karena salah ketik nama file (`.pyv`), jadi hasil query yang terdokumentasi berasal dari GraphiQL. Satu hal yang perlu diperhatikan jika client dijalankan ulang: kode client menembak `http://localhost:8000/graphql`, sedangkan log server mencatat permintaan GraphiQL ke path `/`. Karena aplikasi `GraphQL(schema)` dipasang langsung tanpa routing path, kemungkinan besar ia menerima permintaan di path mana pun, tetapi hal ini tidak terbukti pada log yang ada. Jika client mendapat error 404, ubah URL menjadi `http://localhost:8000/`.
6. **Dua kali menjalankan server.** Server dijalankan, dihentikan dengan `Ctrl+C`, lalu dijalankan lagi (PID berbeda: 8986 dan 9125). Hal ini wajar; data tidak hilang karena tersimpan di file `perpustakaan.db`.

---

# Tugas 2 – gRPC

Pada tugas ini dibuat layanan **gRPC** untuk mengambil satu buku berdasarkan `id`. Kontrak layanan ditulis dalam file `service.proto` (Protocol Buffers), lalu kode Python-nya dihasilkan otomatis dan dipakai oleh server dan client.

## Tugas 2 – Terminal 1 (Server)

### Langkah 1 – Menyiapkan folder dan `requirements.txt`

```bash
deactivate 2>/dev/null
mkdir -p ~/modul9/grpc/server ~/modul9/grpc/client
cd ~/modul9/grpc
printf 'grpcio\ngrpcio-tools\nsqlmodel\n' > server/requirements.txt
printf 'grpcio\ngrpcio-tools\n' > client/requirements.txt
```

**Output:**

```text
Last login: Fri Nov 27 12:47:56 on ttys001
```

**Penjelasan kode:** Perintah ini memastikan tidak ada venv aktif, memastikan folder `grpc/server` dan `grpc/client` ada, masuk ke folder `grpc`, lalu menulis ulang daftar dependensi server (`grpcio`, `grpcio-tools`, `sqlmodel`) dan client (`grpcio`, `grpcio-tools`).

### Langkah 2 – Membuat ulang database

```bash
rm -f server/perpustakaan.db
sqlite3 server/perpustakaan.db <<'EOF'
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
EOF
sqlite3 -header -column server/perpustakaan.db "SELECT * FROM buku;"
```

**Output:**

```text
id  kode    judul                     tahun_terbit  harga_sewa  tersedia
--  ------  ------------------------  ------------  ----------  --------
1   BK0001  Pemrograman Python Dasar  2021          5000.0      1       
2   BK0002  Sistem Terdistribusi      2019          7500.5      1       
3   BK0003  Basis Data Lanjut         2020          6000.0      0       
4   BK0004  Jaringan Komputer         2018          5500.75     1       
5   BK0005  Kecerdasan Buatan         2023          8000.25     0       
```

**Penjelasan kode:**

- `rm -f` menghapus database lama tanpa error bila file tidak ada. Penghapusan ini perlu agar `CREATE TABLE buku` tidak bentrok dengan tabel yang sudah ada.
- Skema tabel dan data awal sama persis dengan Tugas 1 (lihat Langkah 3 Tugas 1), sehingga kedua layanan menampilkan data yang sama.
- `SELECT *` memverifikasi bahwa 5 baris sudah masuk.

### Langkah 3 – Membuat ulang virtual environment

```bash
uv python install 3.13
for d in server client; do
(cd $d && uv venv --python 3.13 && uv pip install --python .venv/bin/python --only-binary :all: -r requirements.txt)
done
```

**Output:**

```text
Python 3.13 is already installed
Using CPython 3.13.18
Creating virtual environment at: .venv

A virtual environment already exists at `.venv`. Do you want to replace it?
 · yes
Activate with: source .venv/bin/activate
Resolved 11 packages in 299ms
Installed 11 packages in 104ms
 + annotated-types==0.8.0
 + grpcio==1.85.4
 + grpcio-tools==1.85.4
 + protobuf==7.36.2
 + pydantic==2.14.4
 + pydantic-core==2.50.5
 + setuptools==84.2.1
 + sqlalchemy==2.1.9
 + sqlmodel==0.0.50
 + typing-extensions==4.16.0
 + typing-inspection==0.4.5
Using CPython 3.13.18
Creating virtual environment at: .venv
A virtual environment already exists at `.venv`. Do you want to replace it?
 · yes
Activate with: source .venv/bin/activate
Resolved 5 packages in 8ms
Installed 5 packages in 26ms
 + grpcio==1.85.4
 + grpcio-tools==1.85.4
 + protobuf==7.36.2
 + setuptools==84.2.1
 + typing-extensions==4.16.0
```

**Penjelasan:** Perintahnya sama dengan Tugas 1 tetapi hanya untuk `server` dan `client` di folder gRPC. Karena `.venv` sudah dibuat pada Tugas 1, `uv` bertanya apakah venv lama diganti, dan jawabannya `yes`, sehingga venv dibuat ulang bersih dan paket dipasang kembali (11 paket untuk server, 5 paket untuk client).

### Langkah 4 – Membuat kontrak layanan `service.proto`

```bash
cd ~/modul9/grpc/server
cat > service.proto <<'EOF'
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
EOF
```

**Penjelasan kode:**

| Kode | Penjelasan |
|------|------------|
| `syntax = "proto3";` | Memakai Protocol Buffers versi 3. |
| `package perpustakaan;` | Namespace agar nama pesan dan layanan tidak bentrok. |
| `message BukuRequest { int32 id = 1; }` | **Pesan permintaan**: client mengirim satu angka `id` buku. Angka `= 1` adalah *nomor field* yang dipakai untuk pengkodean biner, bukan nilai default. |
| `message BukuResponse { ... }` | **Pesan jawaban** berisi 6 field: `id`, `kode`, `judul`, `tahun_terbit`, `harga_sewa` (`double`), dan `tersedia` (`bool`). Tiap field punya nomor unik 1 sampai 6. |
| `service BukuService { rpc GetBuku (...) returns (...); }` | Mendefinisikan layanan dengan satu metode jarak jauh (RPC) `GetBuku` yang menerima `BukuRequest` dan mengembalikan `BukuResponse`. |

### Langkah 5 – Meng-generate kode Python dari `.proto` dan menyalin ke client

```bash
source .venv/bin/activate
python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. service.proto
ls -la service_pb2*
cp service.proto service_pb2.py service_pb2_grpc.py ../client/
```

**Output:**

```text
(server) usat@MacBook-Pro-usat server % ls -la service_pb2*
-rw-r--r--  1 usat  staff  1820 Nov 27 13:01 service_pb2.py
-rw-r--r--  1 usat  staff  3368 Nov 27 13:01 service_pb2_grpc.py
```

**Penjelasan kode:**

- `python -m grpc_tools.protoc` menjalankan compiler Protocol Buffers milik `grpcio-tools`.
  - `-I.` mencari file `.proto` di folder saat ini.
  - `--python_out=.` menghasilkan `service_pb2.py` (kelas pesan `BukuRequest` dan `BukuResponse`).
  - `--grpc_python_out=.` menghasilkan `service_pb2_grpc.py` (kelas `BukuServiceServicer` untuk server dan `BukuServiceStub` untuk client).
- `ls -la service_pb2*` membuktikan dua file hasil generate sudah ada (1820 byte dan 3368 byte).
- `cp ... ../client/` menyalin kontrak dan kode hasil generate ke folder client agar client memakai definisi yang sama persis dengan server.

### Langkah 6 – Membuat server gRPC (`server.py`)

```bash
cat > server.py <<'EOF'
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
EOF
```

**Penjelasan kode:**

| Kode | Penjelasan |
|------|------------|
| `import service_pb2`, `service_pb2_grpc` | Mengimpor kode hasil generate dari `service.proto`. |
| `class Buku(SQLModel, table=True)` | Model tabel `buku`, sama seperti pada server GraphQL. |
| `class BukuServiceServicer(...)` | Implementasi layanan. Kelas ini mewarisi kerangka `BukuServiceServicer` hasil generate dan mengisi logika metode `GetBuku`. |
| `def GetBuku(self, request, context)` | Dipanggil setiap client memanggil RPC `GetBuku`. `request` berisi `id` yang diminta, `context` dipakai untuk mengatur status dan pesan error. |
| `select(Buku).where(Buku.id == request.id)` | Query SQL: ambil buku yang `id`-nya sama dengan id permintaan. `results.first()` mengambil baris pertama atau `None` jika tidak ada. |
| `if buku is None: ... NOT_FOUND` | **Penanganan error.** Jika buku tidak ditemukan, server mengirim kode status gRPC `NOT_FOUND` dengan pesan `"Buku not found"`, lalu mengembalikan `BukuResponse()` kosong. |
| `return service_pb2.BukuResponse(...)` | Jika ditemukan, server mengisi keenam field jawaban dari data database. |
| `grpc.server(futures.ThreadPoolExecutor(max_workers=10))` | Membuat server gRPC dengan kolam 10 thread sehingga bisa melayani beberapa permintaan bersamaan. |
| `add_BukuServiceServicer_to_server(...)` | Mendaftarkan implementasi layanan ke server. |
| `add_insecure_port('[::]:50051')` | Server mendengarkan di port 50051 pada semua antarmuka jaringan tanpa enkripsi TLS (cukup untuk latihan lokal). |
| `server.start()` dan `wait_for_termination()` | Menjalankan server dan menahan program agar tidak langsung selesai sampai dihentikan manual. |
| `if __name__ == '__main__': serve()` | Menjalankan `serve()` hanya jika file dieksekusi langsung. |

### Langkah 7 – Menjalankan server gRPC

```bash
python server.py
```

**Output:**

```text
(server) usat@MacBook-Pro-usat server % python server.py
Server started. Listening on port 50051...
^CTraceback (most recent call last):
(server) usat@MacBook-Pro-usat server %
```

**Penjelasan:**

- Pesan `Server started. Listening on port 50051...` berasal dari `print` di fungsi `serve()` dan menandakan server siap menerima panggilan.
- Server dibiarkan berjalan agar client bisa terhubung, lalu dihentikan dengan `Ctrl+C` (`^C`). Baris `Traceback (most recent call last):` yang muncul setelahnya adalah akibat interupsi keyboard pada `wait_for_termination()`; ini normal saat server dimatikan paksa dan bukan kesalahan program.

---

## Tugas 2 – Terminal 2 (Client)

### Langkah 8 – Membuat client gRPC (`client.py`)

```bash
cd ~/modul9/grpc/client
cat > client.py <<'EOF'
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
EOF
```

**Penjelasan kode:**

| Kode | Penjelasan |
|------|------------|
| `grpc.insecure_channel('localhost:50051')` | Membuka saluran koneksi ke server gRPC di `localhost` port `50051`. Dipakai dengan `with` agar saluran otomatis ditutup. |
| `service_pb2_grpc.BukuServiceStub(channel)` | Membuat **stub**, yaitu objek perwakilan server di sisi client. Memanggil `stub.GetBuku(...)` terasa seperti memanggil fungsi biasa, padahal dikirim lewat jaringan. |
| `BukuRequest(id=1)` | Membuat permintaan untuk buku dengan `id = 1`. |
| `r = stub.GetBuku(request)` | Memanggil RPC dan menerima `BukuResponse`. |
| `print(f"id={r.id} kode={r.kode} ...")` | Mencetak seluruh field buku dalam satu baris. |
| `except grpc.RpcError as e` | Menangkap error dari server. `e.code()` memberi kode status (misalnya `NOT_FOUND`) dan `e.details()` memberi pesan teksnya. |
| `BukuRequest(id=10000)` | **Uji kasus gagal**: meminta `id = 10000` yang tidak ada di database, untuk melihat penanganan error server. |

### Langkah 9 – Menjalankan client

```bash
source .venv/bin/activate
python client.py
deactivate
```

**Output:**

```text
Last login: Fri Nov 27 13:02:57 on ttys001
usat@MacBook-Pro-usat ~ % cd ~/modul9/grpc/client
usat@MacBook-Pro-usat client % source .venv/bin/activate
(client) usat@MacBook-Pro-usat client % python client.py
id=1 kode=BK0001 judul=Pemrograman Python Dasar tahun_terbit=2021 harga_sewa=5000.0 tersedia=True
Error: StatusCode.NOT_FOUND - Buku not found
(client) usat@MacBook-Pro-usat client % deactivate
usat@MacBook-Pro-usat client %
```

**Penjelasan:** Prompt `(client)` menandakan venv client aktif. `python client.py` menjalankan dua panggilan berurutan dan hasilnya tampil dua baris, yang dibahas di bawah.

---

## Output Tugas 2

Tangkapan layar hasil menjalankan `client.py`:

![Output Tugas 2 - Client gRPC](image/tugas2.png)

Teks pada gambar:

```text
id=1 kode=BK0001 judul=Pemrograman Python Dasar tahun_terbit=2021 harga_sewa=5000.0 tersedia=True
Error: StatusCode.NOT_FOUND - Buku not found
```

## Pembahasan Tugas 2

1. **Panggilan pertama sukses (`id=1`).** Server menemukan buku `BK0001` lalu mengirim keenam field-nya. Hasilnya cocok dengan baris pertama tabel di database: kode `BK0001`, judul *Pemrograman Python Dasar*, terbit 2021, harga sewa 5000.0, tersedia `True`.
2. **Panggilan kedua gagal sesuai rancangan (`id=10000`).** Tidak ada buku dengan id tersebut, sehingga server menjalankan cabang `buku is None` dan mengembalikan status `NOT_FOUND` dengan pesan `"Buku not found"`. Client menangkapnya lewat `grpc.RpcError` dan mencetak `Error: StatusCode.NOT_FOUND - Buku not found`. Jadi baris error pada output **bukan bug**, melainkan bukti bahwa penanganan error berfungsi.
3. **Konversi tipe data.** Nilai `1` pada kolom `tersedia` di SQLite dikonversi menjadi `True` (`bool`), dan `harga_sewa` tampil sebagai `5000.0` karena bertipe `double`.
4. **Peran `service.proto`.** File ini adalah kontrak tunggal. Dari file inilah dihasilkan `service_pb2.py` dan `service_pb2_grpc.py`, lalu disalin ke client. Karena server dan client memakai definisi yang sama, format pesan dijamin konsisten. Jika `.proto` diubah, kode harus di-generate ulang dan disalin lagi ke client.
5. **Server harus berjalan lebih dulu.** Client terhubung ke `localhost:50051`; bila server belum aktif, panggilan akan gagal dengan error `UNAVAILABLE`. Pada percobaan ini server berjalan (Terminal 1) sehingga client mendapat jawaban.
6. **Tidak ada enkripsi.** `insecure_channel` dan `add_insecure_port` tidak memakai TLS. Ini sesuai untuk latihan lokal, tetapi untuk produksi perlu kredensial TLS.

---

# Perbandingan GraphQL vs gRPC

| Aspek | GraphQL (Tugas 1) | gRPC (Tugas 2) |
|-------|-------------------|----------------|
| Kontrak/skema | Skema GraphQL dibuat dari kelas Python (`@strawberry.type`) | File `service.proto` (Protocol Buffers) |
| Format data | JSON (teks) | Protocol Buffers (biner) |
| Cara client meminta data | Query bebas: client memilih field yang diinginkan | Memanggil metode tetap (`GetBuku`) yang mengembalikan semua field |
| Port pada praktikum | 8000 (HTTP) | 50051 |
| Hasil yang diambil | Semua buku sekaligus (`buku { ... }`) | Satu buku per `id` |
| Penanganan error | Error dikembalikan dalam respons JSON, status HTTP tetap 200 | Kode status gRPC, misalnya `NOT_FOUND` |
| Client untuk uji | GraphiQL di browser, atau `gql` di Python | Stub hasil generate (`BukuServiceStub`) |
| Kelebihan utama | Fleksibel, tidak ada over-fetching | Efisien, kontrak ketat, cocok untuk komunikasi antar-layanan |

---

# Kesimpulan

1. Kedua layanan berhasil dibuat dari data yang sama, yaitu tabel `buku` dengan 5 data di `perpustakaan.db`.
2. **GraphQL** terbukti berjalan: server Strawberry aktif di port 8000, dan GraphiQL menampilkan kelima buku dengan field yang diminta, termasuk penamaan camelCase (`tahunTerbit`, `hargaSewa`).
3. **gRPC** terbukti berjalan: server aktif di port 50051, client berhasil mengambil buku `id=1`, dan permintaan `id=10000` ditolak dengan status `NOT_FOUND` seperti yang dirancang.
4. Satu kendala yang terekam pada log adalah salah ketik `graphql-client.pyv` saat menjalankan client GraphQL, sehingga output client tersebut tidak muncul. Nama file yang benar adalah `graphql-client.py`.
5. GraphQL cocok ketika client membutuhkan fleksibilitas dalam memilih data, sedangkan gRPC cocok ketika dibutuhkan komunikasi antar-layanan yang cepat dan terdefinisi ketat lewat kontrak `.proto`.
