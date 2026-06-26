<div align="center">

# 🔐 Enigma Machine Simulator (CLI)

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)

![Repo Size](https://img.shields.io/github/repo-size/useripx/27-Enigma-Machine?style=for-the-badge&color=blue)

![Version](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)

![License](https://img.shields.io/badge/License-Free-green?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Selesai-brightgreen?style=for-the-badge)

![Semester](https://img.shields.io/badge/Semester-1-blueviolet?style=for-the-badge)

**Simulasi mesin enkripsi legendaris Perang Dunia II (Enigma Machine) menggunakan pemrograman Object-Oriented (OOP) dengan Python.**

*Dibuat oleh Yogi Ario Pratama — NPM: 2313020004 — Proyek Semester 1*

---

</div>

# Deskripsi

**Proyek 27 (Enigma)** adalah program Command Line Interface (CLI) yang mereplikasikan algoritma kriptografi klasik dari mesin sandi mekanik-elektrik Enigma. Mesin aslinya digunakan secara ekstensif pada pertengahan abad ke-20 untuk melindungi pesan komunikasi komersial, diplomatik, dan militer.

Implementasi ini menggunakan pendekatan Pemrograman Berorientasi Objek (*Object-Oriented Programming* / OOP) di mana terdapat kelas `Rotor` dan `Reflector` yang dikombinasikan ke dalam sistem mesin `Enigma`. Pengguna dapat memasukkan pesan (*plaintext*) untuk mendapatkan hasil sandi (*ciphertext*), maupun sebaliknya.

## Fitur Utama

- ⚙️ **Algoritma Rotor Realistis** — Mensimulasikan pergerakan (*rotation*), *forward encoding*, dan *backward encoding* layaknya komponen mekanik pada Enigma asli.
- 🪞 **Konfigurasi Reflektor** — Menggunakan logika substitusi statis melalui kelas `Reflector` sebelum sinyal (karakter) dipantulkan kembali melewati rotor.
- 🔄 **Enkripsi Simetris** — Dekripsi dilakukan dengan memanggil ulang fungsi enkripsi dengan susunan rotor yang direset, sebuah prinsip yang akurat secara historis dari desain Enigma (mesin bersifat *reciprocal*).
- 🧩 **Menu Interaktif** — Dilengkapi *loop* CLI yang memungkinkan pengguna untuk terus melakukan Enkripsi atau Dekripsi sebelum memilih untuk keluar.

## Struktur Project

```
27 Enigma/
└── Enigma.py       # Source code utama (memuat class Rotor, Reflector, Enigma)
```

## Cara Menjalankan

```bash
python Enigma.py
```

## Prasyarat

- **Python 3.x** harus sudah terpasang di perangkat Anda.
- Tidak ada instalasi dependensi luar (menggunakan *Standard Library* sepenuhnya).

## Screenshot (jika ada)

*(Antarmuka berjalan di atas terminal Console/CLI)*

### Menjalankan Program

1. Buka Terminal atau Command Prompt.
2. Arahkan direktori (menggunakan perintah `cd`) ke folder `27 Enigma`.
3. Jalankan berkas dengan mengeksekusi `python Enigma.py`.

### Output

```text
--------------------------------------------
Menu:
1. Enkripsi
2. Dekripsi
3. Keluar
Pilih opsi (1/2/3): 1
--------------------------------------------
Masukkan teks untuk dienkripsi: HALODUNIA
Teks terenkripsi: MFRQZIVOH

--------------------------------------------
...
```

### Penutup  

Proyek simulasi ini adalah bentuk pembelajaran fundamental logika substitusi karakter berulang serta penerapan algoritma pengkodean kompleks dalam bahasa modern Python.

### Debugging

Untuk melacak nilai indeks ketika karakter diolah, Anda bisa menambahkan perintah `print(idx)` di dalam fungsi `encode_forward` dan `encode_backward` pada kelas `Rotor`.

### Testing

Coba lakukan validasi *round-trip*:
1. Enkripsikan kata `SECRET` -> akan menghasilkan teks acak (misal: `XHPTAQ`).
2. Masuk ke mode Dekripsi.
3. Masukkan ciphertext `XHPTAQ` -> harus menghasilkan kembali teks `SECRET`. Jika tidak, berarti ada masalah pada reset posisi rotor.

### Performance

Sangat ringan. Waktu komputasi yang digunakan adalah O(N * R) di mana N adalah panjang karakter dan R adalah jumlah rotor (3 rotor dalam hal ini).

### Security

**Peringatan:** Meskipun Enigma memiliki nilai sejarah tinggi, algoritma ini telah lama terpecahkan dan **sangat rentan** (tidak aman) jika digunakan untuk standar kriptografi modern (seperti standar AES/RSA saat ini). Gunakan murni untuk tujuan edukasi.

### Documentation

Logika pengkodean terdapat pada *method* `encrypt` di class `Enigma` yang secara presisi mengatur alur perpindahan karakter: `Rotor Maju` -> `Reflektor` -> `Rotor Mundur` -> `Rotasi Posisi`.

### Teknologi

- **Python 3.x**
- Paradigma **OOP (Object-Oriented Programming)**

---

# Sumber Belajar

- [Numberphile - Flaw in the Enigma Code (YouTube)](https://www.youtube.com/watch?v=V4V2bpZlqx8)
- [How Enigma Machine Works](https://crypto.interactive-maths.com/enigma-machine.html)
- [Python OOP Documentation](https://docs.python.org/3/tutorial/classes.html)

## 👤 Author & Kontak

**Yogi Ario Pratama**

Jika Anda memiliki pertanyaan seputar kode ini atau ingin berdiskusi, silakan hubungi saya melalui WhatsApp:
📱 **[Chat via WhatsApp (wa.me/6281358113087)](https://wa.me/6281358113087)**

---

### 💖 Donasi

Dukungan Anda sangat berarti agar saya dapat terus semangat belajar dan mengembangkan proyek-proyek open-source lainnya. Jika berkenan memberikan donasi/apresiasi, Anda dapat menyalurkannya melalui:

💳 **Bank Seabank**

- No Rekening: **901497113744**
- Atas Nama: **Yogi Ario Pratama**

<div align="center">
  <br>
  <em>Terima kasih atas kunjungannya. Proyek Mata Kuliah — Semester 1 — Teknik Informatika UNP</em>
</div>
