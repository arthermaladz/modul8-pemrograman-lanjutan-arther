# Modul 8 — Enkapsulasi di Python

Folder ini berisi contoh dan latihan praktikum tentang **enkapsulasi** dalam pemrograman berorientasi objek (OOP) menggunakan Python.

Enkapsulasi adalah cara mengatur data di dalam sebuah class dan menyediakan cara yang jelas untuk membaca atau mengubahnya. Dengan begitu, class dapat memeriksa data sebelum menerimanya.

## Materi yang Dipelajari

- **Access modifier**: penamaan atribut `public`, `_protected`, dan `__private`.
- **Name mangling**: cara Python mengubah nama atribut yang diawali dua garis bawah (`__`).
- **Property**: penggunaan `@property` dan setter untuk membaca atau mengubah data sambil melakukan validasi.
- **Pewarisan class**: penggunaan `super()` dan penulisan ulang method (*method overriding*).

> Garis bawah pada nama atribut adalah aturan penamaan dan bantuan untuk menghindari benturan nama. Ini bukan perlindungan keamanan. Khususnya, atribut `__private` masih bisa ditemukan melalui nama hasil *name mangling*, tetapi cara tersebut biasanya tidak digunakan dalam kode sehari-hari.

## Isi Folder

| Berkas | Isi |
| --- | --- |
| `KonsepEnkapsulasi.py` | Contoh atribut public dan protected serta method untuk menampilkan nilai. |
| `AccessModifiers.py` | Perbandingan atribut public, protected, dan private. |
| `SingleDoubleUnderscore.py` | Perbedaan satu dan dua garis bawah serta contoh *name mangling*. |
| `PropertyDecorators.py` | Property nilai mahasiswa dengan validasi nilai 0–100. |
| `LatihanAccessModifiers.py` | Simulasi rekening bank dengan aksi deposit dan penarikan. |
| `StudiKasusEnkapsulasi.py` | Class pengguna dengan validasi nomor telepon 12 digit. |
| `TugasAccessModifiers.py` | Class `Student` dan `GraduateStudent` dengan pewarisan. |

## Persiapan

Pastikan Python sudah terpasang. Periksa melalui terminal:

```powershell
python --version
```

Contoh-contoh di folder ini menggunakan pustaka bawaan Python, jadi tidak perlu memasang paket tambahan.

## Cara Menjalankan

Buka terminal di folder `Modul8_Arther`, lalu jalankan salah satu berkas, misalnya:

```powershell
python AccessModifiers.py
```

Untuk menjalankan contoh property:

```powershell
python PropertyDecorators.py
```

Beberapa berkas meminta masukan melalui terminal, misalnya:

```powershell
python LatihanAccessModifiers.py
```

Ikuti pertanyaan yang muncul. Untuk mengakhiri program yang memiliki pilihan keluar, masukkan pilihan `keluar` atau jawaban yang diminta oleh program.

## Urutan Belajar yang Disarankan

1. Mulai dari `KonsepEnkapsulasi.py` untuk melihat atribut dan method dalam sebuah class.
2. Bandingkan jenis penamaan atribut di `AccessModifiers.py` dan `SingleDoubleUnderscore.py`.
3. Pelajari validasi melalui `@property` di `PropertyDecorators.py`.
4. Lihat penerapannya pada rekening bank dan data pengguna.
5. Akhiri dengan `TugasAccessModifiers.py` untuk melihat pewarisan class dan `super()`.

## Catatan untuk Pemula

- `self` merujuk pada objek yang sedang digunakan.
- `__init__` dijalankan saat objek baru dibuat.
- Method adalah fungsi yang ditulis di dalam class.
- Jika data yang diberikan tidak sesuai aturan, contoh dapat menghasilkan `ValueError`. Artinya, Python memberi tahu bahwa nilai tersebut tidak dapat diterima.
- Jalankan setiap berkas secara terpisah agar lebih mudah memahami hasilnya.
