# Modul 4 - Modul dan Paket Python

Repository ini berisi contoh praktikum untuk materi **modul, package, dan paket Python** pada Modul 4 Pemrograman Dasar Lanjutan.

Dokumen ini ditulis agar mudah dipahami oleh pemula.

## Apa yang Dipelajari?

Pada modul ini, kita belajar bagaimana:

- menggunakan modul bawaan Python;
- membuat modul sendiri;
- mengimpor modul dan fungsi;
- memberi nama alias pada modul;
- membuat dan menggunakan package;
- menginstal serta memakai paket tambahan dari PyPI;
- menggunakan modul eksternal untuk mengirim permintaan ke internet.

## Gambaran Singkat Modul dan Paket

### Modul

Modul adalah sebuah file Python (`.py`) yang berisi kode, seperti variabel atau fungsi.

Contoh modul buatan sendiri dalam project ini adalah [matematika.py](matematika.py). Modul tersebut berisi fungsi `tambah()`, `kurang()`, `kali()`, dan `bagi()`.

### Package

Package adalah folder yang berisi satu atau beberapa modul. Package pada project ini berada di folder [my_package](my_package). Folder tersebut memuat:

- `__init__.py`, yang menandai folder sebagai package;
- `modul1.py`, yang berisi fungsi `halo()`.

## Cara Menjalankan

### 1. Pastikan Python Sudah Terpasang

Buka terminal atau Command Prompt, kemudian jalankan:

```bash
python --version
```

Jika versi Python muncul, Python sudah dapat digunakan.

### 2. Masuk ke Folder Project

```bash
cd modul4-pemrograman-dasar-lanjutan-ferdi
```

Nama folder dapat berubah sesuai nama repository atau lokasi penyimpanan pada komputer.

### 3. Jalankan Salah Satu File

Contoh:

```bash
python PaketModulBawaan.py
```

Untuk contoh yang meminta input pengguna:

```bash
python LatihanImportMath.py
```

## Menginstal Paket `requests`

Beberapa file menggunakan paket `requests`. Jika paket belum terpasang, jalankan:

```bash
python -m pip install requests
```

Untuk menginstal berdasarkan requirements repository, jika file `requirements.txt` tersedia:

```bash
python -m pip install -r requirements.txt
```

## Struktur File

| File | Materi |
|---|---|
| `PaketModulBawaan.py` | Menggunakan modul bawaan `math` dan `datetime` |
| `ImportModul_BuiltIn.py` | Contoh menggunakan fungsi bawaan dari modul `math` |
| `ImportModul_math.py` | Beberapa fungsi pada modul `math` |
| `LatihanImportMath.py` | Latihan akar kuadrat, sinus, dan faktorial |
| `LatihanImportDateTime.py` | Menggunakan `datetime` dan menghitung selisih tanggal |
| `matematika.py` | Modul buatan sendiri berisi operasi matematika |
| `main.py` | Program kalkulator sederhana yang mengimpor `matematika.py` |
| `AliasingModul.py` | Memberi alias pada modul |
| `my_package/__init__.py` | Menandai folder `my_package` sebagai package |
| `my_package/modul1.py` | Modul di dalam package |
| `main_package.py` | Mengimpor dan menggunakan modul dari package |
| `InstalPaketPIP.py` | Contoh penggunaan paket `requests` |
| `TestRequest.py` | Contoh mengirim permintaan HTTP dengan `requests` |
| `ContohTipeData.py` | Pengingat tipe data dasar Python |
| `expl.py` | Contoh menghitung akar kuadrat dengan metode Newton-Raphson |

## Penjelasan Materi

### 1. Modul Bawaan Python

Python menyediakan modul bawaan, misalnya `math` untuk perhitungan matematika dan `datetime` untuk tanggal serta waktu.

```python
import math
import datetime

print(math.pi)
print(datetime.datetime.now())
```

Sebelum titik (`.`) adalah nama modul, sedangkan sesudah titik adalah fungsi atau variabel yang tersedia di dalam modul.

Contoh pada [PaketModulBawaan.py](PaketModulBawaan.py):

```python
import math
import datetime

print('Tanggal dan waktu sekarang: ', datetime.datetime.now())
print('Nilai konstanta pi: ', math.pi)
```

### 2. Mengimpor Modul dengan `import`

Perintah `import` digunakan untuk memuat modul agar dapat digunakan.

```python
import math

print(math.sqrt(16))
```

`sqrt(16)` berarti memanggil fungsi `sqrt` milik modul `math` untuk menghitung akar kuadrat dari `16`.

### 3. Mengimpor Modul Buatan Sendiri

File [matematika.py](matematika.py) dapat dipakai sebagai modul:

```python
import matematika

hasil = matematika.tambah(5, 7)
print(hasil)
```

Python akan mencari file `matematika.py` yang berada pada lokasi/lingkungan yang dapat dijangkau oleh program.

[main.py](main.py) adalah contoh program kalkulator yang menggunakan fungsi-fungsi pada modul `matematika.py`.

### 4. Memberi Alias pada Modul

Alias adalah nama singkat untuk modul.

```python
import matematika as m

print(m.tambah(5, 7))
```

Pada contoh tersebut, `matematika` dipanggil memakai alias `m`. Contoh lengkap ada di [AliasingModul.py](AliasingModul.py).

### 5. Mengimpor Sebagian Isi Modul

Selain mengimpor seluruh modul, kita dapat mengimpor fungsi tertentu:

```python
from matematika import tambah

print(tambah(5, 7))
```

Dengan cara ini, fungsi dapat dipanggil tanpa menulis nama modul di depan.

### 6. Package dan Modul di Dalamnya

Package adalah folder yang digunakan untuk mengelompokkan modul agar struktur project lebih rapi.

Contoh package pada project ini adalah folder `my_package`:

```text
my_package/
    __init__.py
    modul1.py
```

[main_package.py](main_package.py) mengimpor modul dari package:

```python
from my_package import modul1

modul1.halo()
```

Output yang diharapkan:

```text
Halo dari modul1!
```

Pada versi Python modern, `__init__.py` tidak selalu wajib untuk package sederhana, tetapi file tersebut tetap ada pada project ini sebagai bentuk pembelajaran dan untuk kompatibilitas.

### 7. Menggunakan Modul `datetime`

Modul `datetime` digunakan untuk mengolah tanggal dan waktu.

```python
import datetime

sekarang = datetime.datetime.now()
tanggal = sekarang.date()
```

[LatihanImportDateTime.py](LatihanImportDateTime.py) meminta pengguna memasukkan tanggal masa depan, lalu menghitung selisih hari dari tanggal sekarang.

### 8. Menggunakan Fungsi pada Modul `math`

Beberapa fungsi yang sering dipakai:

```python
import math

math.sqrt(16)          # akar kuadrat
math.pow(2, 3)         # pangkat
math.sin(math.pi / 2)  # sinus
math.log10(100)        # logaritma basis 10
math.factorial(5)      # faktorial
```

### 9. Paket Pihak Ketiga

Paket pihak ketiga adalah modul atau library yang dibuat oleh pihak lain dan perlu diinstal terlebih dahulu.

Contoh dalam project ini adalah `requests`, yaitu paket untuk mengirim permintaan HTTP:

```python
import requests

response = requests.get("https://api.github.com", timeout=10)
print(response.status_code)
```

Paket `requests` diinstal melalui `pip`:

```bash
python -m pip install requests
```

Beberapa contoh pada project ini membutuhkan koneksi internet. Jika tidak ada koneksi atau situs tujuan tidak dapat diakses, program dapat menampilkan pesan gagal.

## Urutan Belajar yang Disarankan

1. Jalankan [PaketModulBawaan.py](PaketModulBawaan.py).
2. Pelajari [ImportModul_math.py](ImportModul_math.py).
3. Jalankan [LatihanImportMath.py](LatihanImportMath.py) dan [LatihanImportDateTime.py](LatihanImportDateTime.py).
4. Pelajari [matematika.py](matematika.py), lalu jalankan [main.py](main.py).
5. Jalankan [AliasingModul.py](AliasingModul.py).
6. Pelajari package melalui [main_package.py](main_package.py).
7. Instal `requests`, lalu coba [InstalPaketPIP.py](InstalPaketPIP.py) atau [TestRequest.py](TestRequest.py).

## Kesalahan Umum

### 1. Modul Tidak Ditemukan

Pesan seperti `ModuleNotFoundError` dapat berarti:

- nama modul atau package salah;
- file modul tidak berada pada folder yang dapat dijangkau;
- package atau paket pihak ketiga belum diinstal;
- terminal belum berada pada folder project atau interpreter Python yang dipakai berbeda.

Pastikan nama file dan perintah `import` sama persis, serta instal paket yang diperlukan.

### 2. Paket Belum Terpasang

Jika muncul `ModuleNotFoundError: No module named 'requests'`, instal paketnya:

```bash
python -m pip install requests
```

### 3. Tidak Bisa Membagi dengan Nol

Fungsi `bagi()` pada [matematika.py](matematika.py) sudah memberi pesan khusus jika pembagi adalah nol. Secara umum, pembagian oleh nol tidak dapat dilakukan.

## Catatan

Project ini berasal dari contoh modul praktikum dan dapat dikembangkan oleh mahasiswa. Beberapa file adalah contoh sederhana, sehingga hasil atau perilakunya belum tentu dibuat untuk penggunaan produksi.
