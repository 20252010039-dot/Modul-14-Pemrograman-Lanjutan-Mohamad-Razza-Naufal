# Modul 14: Class Method dan Static Method

Selamat datang! Folder ini berisi contoh program Python untuk belajar tentang
**instance method**, **class method**, dan **static method**. Semua contoh
ditujukan untuk pemula dan bisa dijalankan satu per satu.

## Tujuan belajar

Setelah mempelajari contoh-contoh di folder ini, kamu diharapkan memahami:

- perbedaan data milik objek dan data milik class;
- kapan menggunakan `self` dan `cls`;
- perbedaan instance method, class method, dan static method;
- cara menggunakan method tersebut dalam contoh program sederhana.

## Persiapan

Pastikan Python sudah terpasang. Untuk mengeceknya, buka Terminal atau
Command Prompt, lalu jalankan:

```bash
python --version
```

Masuk ke folder Modul 14, kemudian jalankan file yang ingin dipelajari:

```bash
python StaticMethod.py
```

Jika perintah `python` tidak dikenali, coba gunakan `py` di Windows:

```bash
py StaticMethod.py
```

Beberapa program meminta masukan dari keyboard. Contohnya `Latihan.py` meminta
jari-jari lingkaran serta panjang dan lebar persegi panjang. `TUGAS2.py`
menampilkan menu perpustakaan yang bisa digunakan berulang kali sampai memilih
menu keluar.

## Tiga jenis method

Bayangkan **class** sebagai cetakan dan **objek** sebagai benda yang dibuat
dari cetakan tersebut. Misalnya, `Person` adalah class dan `person1` adalah
salah satu objeknya.

| Jenis method | Parameter otomatis | Kegunaan |
| --- | --- | --- |
| Instance method | `self` | Membaca atau mengubah data milik satu objek |
| Class method | `cls` | Membaca atau mengubah data milik class |
| Static method | Tidak ada | Menyimpan fungsi terkait class yang tidak membutuhkan data objek atau class |

### Instance method dan `self`

Instance method adalah method biasa di dalam class. Parameter pertama biasanya
bernama `self`, yang menunjuk ke objek yang sedang digunakan. Contohnya,
`self.name` berarti nilai `name` milik objek tersebut.

Lihat `PerbedaanStaticMethod_MetodeBiasa.py` untuk membandingkan instance
method dengan static method.

### Class method dan `cls`

Class method diberi dekorator `@classmethod`. Parameter pertamanya biasanya
bernama `cls`, yang menunjuk ke class—bukan ke satu objek tertentu. Method ini
cocok untuk mengelola data bersama milik class atau membuat objek dengan cara
khusus.

Contoh:

- `ClassMethod.py` menghitung jumlah objek `Person` yang dibuat.
- `CLS_PenggantiSelf.py` mengubah data class dan membuat objek anonim.
- `StudiKasus.py` mengaktifkan dan menonaktifkan mode debug aplikasi.

### Static method

Static method diberi dekorator `@staticmethod`. Python tidak mengirimkan
`self` atau `cls` secara otomatis. Gunakan method ini untuk fungsi yang
berhubungan dengan class, tetapi tidak memerlukan data objek maupun data class.

Contoh:

- `StaticMethod.py` menjumlahkan dua angka.
- `Case_StaticMethod.py` memeriksa tahun kabisat dan jumlah hari dalam bulan.
- `Book.validate_isbn` pada `Tugas.py` dan `TUGAS2.py` memeriksa bentuk ISBN.

## Daftar file

| File | Isi |
| --- | --- |
| `PerbedaanStaticMethod_MetodeBiasa.py` | Perbandingan instance method dan static method |
| `StaticMethod.py` | Contoh static method sederhana untuk penjumlahan |
| `ClassmethodVSStaticmethod.py` | Perbandingan class method dan static method |
| `ClassMethod.py` | Class method untuk melihat jumlah objek |
| `CLS_PenggantiSelf.py` | Mengubah data class dan membuat objek melalui `cls` |
| `Case_StaticMethod.py` | Fungsi kalender: tahun kabisat dan hari dalam bulan |
| `Latihan.py` | Menghitung luas dan keliling bangun serta jumlah perhitungan |
| `StudiKasus.py` | Mengubah konfigurasi mode debug menggunakan class method |
| `Tugas.py` | Contoh perpustakaan: validasi, pencarian, dan daftar buku |
| `TUGAS2.py` | Program perpustakaan dengan menu interaktif |

## Cara belajar yang disarankan

1. Mulai dari `PerbedaanStaticMethod_MetodeBiasa.py`.
2. Lanjutkan ke `ClassmethodVSStaticmethod.py`.
3. Coba `ClassMethod.py` dan `CLS_PenggantiSelf.py` untuk memahami `cls`.
4. Pelajari contoh static method di `StaticMethod.py` dan
   `Case_StaticMethod.py`.
5. Terakhir, jalankan `Tugas.py` dan `TUGAS2.py` untuk melihat penerapan
   konsep pada program perpustakaan.

Jalankan setiap file secara terpisah agar hasil dan alur programnya lebih
mudah dipahami.
