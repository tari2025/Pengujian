# TUGAS PRAKTIKUM WEEK 12

## IMPLEMENTASI DAN PENGUJIAN KEAMANAN APLIKASI

Nama: Deni Lestari  
NIM: 20240140004  
Kelas: D2  
Project: Medi-Chat

---

## 1. Validasi Input Server-Side

Pengujian dilakukan untuk memastikan backend mampu
menolak input yang tidak sesuai dengan ketentuan.

### 1.1 Memasukkan Angka Sangat Besar

**Input:**

- Nama Tindakan: Pemeriksaan Umum
- Tarif: 999999999999999999999

**Screenshot Hasil:**

![Validasi Angka Besar](images/validasi-angka-besar-hasil.png)

**Hasil dan Analisis:**

Server menolak input dan menampilkan pesan
"Tarif harus bilangan bulat 0 atau lebih".
Server memberikan HTTP status 400.

Validasi server-side berhasil menolak nilai tarif
yang tidak valid.

**Status: Berhasil.**

### 1.2 Mengosongkan Salah Satu Field

**Input:**

- Nama Tindakan: Pemeriksaan Umum
- Tarif: Kosong

**Screenshot Hasil:**

![Validasi Field Kosong](images/validasi-field-kosong-hasil.png)

**Hasil dan Analisis:**

Lengkapi berdasarkan respons server saat field tarif
dikosongkan.

### 1.3 Memasukkan Tipe Data yang Salah

**Input:**

- Nama Tindakan: Pemeriksaan Umum
- Tarif: abcdef

**Screenshot Hasil:**

![Validasi Tipe Data](images/validasi-tipe-data-hasil.png)

**Hasil dan Analisis:**

Server berhasil menolak input tarif berupa huruf
dan menampilkan pesan "Tarif harus bilangan bulat
0 atau lebih".

Hal ini menunjukkan bahwa backend melakukan
validasi terhadap tipe data yang diterima.

**Status: Berhasil.**

### 1.4 Mengirim Seluruh Input Kosong

**Input:**

- Nama Tindakan: Kosong
- Tarif: Kosong

**Screenshot Hasil:**

![Validasi Input Kosong](images/validasi-input-kosong-hasil.png)

**Hasil dan Analisis:**

Lengkapi berdasarkan respons server saat seluruh
field dikosongkan.

---

## 2. Input Sanitization

Pengujian dilakukan untuk mengetahui bagaimana
aplikasi menangani spasi tambahan dan markup HTML
pada input pengguna.

### 2.1 Pengujian Spasi Berlebih

**Input:**
Teks Deni Lestari dengan spasi tambahan.

**Screenshot Hasil:**

![Sanitasi Spasi](images/sanitasi-spasi-hasil.png)

**Hasil dan Analisis:**

Jumlah karakter sebelum sanitasi adalah 20 karakter,
sedangkan setelah sanitasi menjadi 15 karakter.

Fungsi trim() berhasil menghapus lima spasi
berlebih di akhir teks tanpa mengubah isi utama.

**Status: Berhasil.**

### 2.2 Pengujian Markup HTML

**Input:** `<b>tes</b>`

**Screenshot Hasil:**

![Sanitasi HTML](images/sanitasi-html-hasil.png)

**Hasil dan Analisis:**

Jumlah karakter sebelum dan sesudah sanitasi tetap
10 karakter karena fungsi trim() tidak menghapus
markup HTML.

Auto-escaping EJS membuat tag HTML ditampilkan
sebagai teks biasa dan tidak diproses sebagai
elemen HTML.

**Status: Output ditampilkan dengan aman.**

---

## 3. HTML Escaping

Pengujian dilakukan untuk membandingkan output
Auto-Escape dan Raw HTML pada EJS.

### 3.1 Pengujian Tag HTML Bold

**Payload:** `<b>apa gitu</b>`

**Screenshot Hasil:**

![HTML Bold](images/escaping-bold-hasil.png)

**Hasil dan Analisis:**

Apabila sesuai dengan hasil pengujian, Auto-Escape
menampilkan tag HTML sebagai teks biasa, sedangkan
Raw HTML menampilkan tulisan dalam bentuk tebal.

Perbedaan ini menunjukkan bahwa Auto-Escape
mencegah markup HTML diproses secara langsung.

### 3.2 Pengujian Tag HTML Image

**Payload:** `<img src=x onerror=alert(1)>`

**Screenshot Hasil:**

![HTML Image](images/escaping-image-hasil.png)

**Hasil dan Analisis:**

Auto-Escape menampilkan tag HTML sebagai teks biasa,
sedangkan Raw HTML memproses tag sebagai elemen gambar.

JavaScript tidak dijalankan karena demonstrasi
Raw HTML menggunakan iframe dengan sandbox.

Penggunaan Auto-Escape lebih aman untuk menampilkan
input pengguna dibandingkan Raw HTML tanpa pembatas.

**Status: Berhasil.**

---

## 4. SQL Injection

Pengujian dilakukan untuk memastikan input pengguna
tidak dapat memanipulasi query database PostgreSQL.

### 4.1 Pengujian Pencarian Normal

**Input:** Pemeriksaan

**Screenshot Hasil:**

![Pencarian Normal](images/sql-pencarian-normal.png)

**Hasil dan Analisis:**

Lengkapi berdasarkan hasil pencarian normal.

### 4.2 Pengujian SQL Injection

**Payload:** `' OR '1'='1`

**Screenshot Hasil:**

![SQL Injection](images/sql-injection-hasil.png)

**Hasil dan Analisis:**

Sistem menampilkan jumlah hasil 0 dan pesan
"Tidak ada data yang ditemukan".

Backend menggunakan parameterized query ($1),
sehingga input diperlakukan sebagai nilai pencarian,
bukan sebagai bagian dari perintah SQL.

Payload tidak berhasil memanipulasi query database
pada skenario pengujian tersebut.

**Status: Berhasil.**

---

## 5. Cross-Site Scripting (XSS)

**Payload:** `<script>alert('XSS')</script>`

**Screenshot Hasil:**

![Pengujian XSS](images/xss-hasil.png)

**Hasil dan Analisis:**

Script JavaScript yang dimasukkan pengguna ditampilkan
sebagai teks biasa pada chatbot Medi-Chat. Tidak muncul
popup alert dan chatbot tetap memberikan respons normal.

Penggunaan textContent pada tampilan pesan mencegah
input pengguna diproses sebagai kode HTML atau JavaScript.

**Status: Berhasil (aman pada skenario yang diuji).**

---

## 6. Kesimpulan

Berdasarkan pengujian yang telah dilakukan,
aplikasi Medi-Chat telah menerapkan mekanisme
keamanan berupa validasi server-side, sanitasi
input, HTML escaping, dan parameterized query.

Mekanisme tersebut membantu mencegah pemrosesan
input yang tidak valid dan mengurangi risiko
manipulasi query database serta pemrosesan
markup HTML yang tidak diinginkan.

Kesimpulan akhir mengenai XSS dan keamanan fitur
CRUD asli dilengkapi setelah pengujian selesai.

Pengujian dilakukan pada lingkungan localhost
untuk menjaga keamanan aplikasi dan database.
