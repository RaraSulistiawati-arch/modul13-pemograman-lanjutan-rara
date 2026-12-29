# Modul 13: Variabel Instance dan Variabel Statis

Project ini berisi contoh dan latihan Python tentang **variabel instance** dan **variabel statis (class variable)**. Contohnya dibuat untuk membantu pemula memahami bagaimana data disimpan pada sebuah objek atau dibagikan oleh semua objek dari kelas yang sama.

## Isi Project

| File | Yang dipelajari |
|---|---|
| `VariabelInstance.py` | Membuat atribut yang dimiliki masing-masing objek, seperti merek dan warna mobil. |
| `VariabelStatis.py` | Mengakses variabel statis yang nilainya digunakan bersama oleh objek dalam satu kelas. |
| `ImplementasiStaticVariabledanPenggunaannya.py` | Menggunakan variabel dan method statis untuk menghitung luas serta keliling lingkaran. |
| `AksesStaticVariable_InstanceVariable.py` | Membandingkan jumlah mahasiswa (variabel statis) dengan nama tiap mahasiswa (variabel instance). |
| `Latihan.py` | Latihan membuat program pencatatan buku dan menghitung statistik harga. |
| `StudiKasus.py` | Contoh pengelolaan pegawai, termasuk jumlah pegawai dan nama perusahaan. |
| `Tugas.py` | Program interaktif sederhana untuk mengelola karyawan dan informasi perusahaan. |

## Persiapan

Pastikan Python 3 sudah terpasang di komputer. Tidak ada library tambahan yang perlu diinstal; semua contoh menggunakan fitur bawaan Python.

Untuk memeriksa instalasi Python, buka Terminal atau Command Prompt lalu jalankan:

```bash
python --version
```

Jika perintah `python` tidak tersedia di Windows, coba:

```bash
py --version
```

## Menjalankan Program

1. Buka Terminal atau Command Prompt.
2. Pindah ke folder project ini.
3. Jalankan file yang ingin dipelajari. Contohnya:

```bash
python VariabelInstance.py
```

Di Windows, Anda juga bisa menggunakan:

```bash
py VariabelInstance.py
```

Ganti `VariabelInstance.py` dengan nama file lain untuk menjalankan contoh yang berbeda. File `Latihan.py` dan `Tugas.py` meminta masukan melalui terminal, jadi ikuti petunjuk yang ditampilkan program.

## Konsep Singkat

- **Variabel instance** adalah data milik satu objek. Nilainya dapat berbeda antara satu objek dan objek lainnya, misalnya nama setiap mahasiswa.
- **Variabel statis** (disebut juga *class variable*) adalah data yang didefinisikan pada kelas dan digunakan bersama, misalnya jumlah objek yang sudah dibuat.
- **Method statis** dapat dipanggil melalui kelas tanpa membuat objek terlebih dahulu.
- **Method kelas** bekerja dengan kelas itu sendiri dan biasanya memakai parameter `cls`.

Silakan buka file Python satu per satu, baca komentar dan hasil yang ditampilkan, lalu coba ubah nilai atau membuat objek tambahan untuk melihat perbedaannya.
