# TUGAS PRAKTIKUM WEEK 12

## IMPLEMENTASI DAN PENGUJIAN KEAMANAN APLIKASI

Project: Medi-Chat

---

## 1. Validasi Input Server-Side

Pengujian dilakukan untuk memastikan backend mampu
menangani dan menolak input yang tidak valid.

### 1.1 Memasukkan Angka Sangat Besar

**Input:**

- Nama Tindakan: Pemeriksaan Umum
- Tarif: 999999999999999999999

**Screenshot Hasil:**

![Validasi Angka Besar](images/validasi-angka-besar-hasil.png)

**Hasil dan Analisis:**

Server menolak input dan menampilkan pesan
"Tarif harus bilangan bulat 0 atau lebih"
dengan HTTP status 400.

Validasi server-side berhasil menolak nilai tarif
yang tidak sesuai dengan ketentuan.

**Status: Berhasil.**

### 1.2 Mengosongkan Salah Satu Field

**Input:**

- Nama Tindakan: Pemeriksaan Umum
- Tarif: Kosong

**Screenshot Hasil:**

![Validasi Field Kosong](images/validasi-field-kosong-hasil.png)

**Hasil dan Analisis:**

Pengujian dilakukan untuk memastikan server
memeriksa kelengkapan field tarif sebelum
memproses data.

Respons server ditunjukkan pada screenshot hasil
pengujian.

### 1.3 Memasukkan Tipe Data yang Salah

**Input:**

- Nama Tindakan: Pemeriksaan Umum
- Tarif: abcdef

**Screenshot Hasil:**

![Validasi Tipe Data](images/validasi-tipe-data-hasil.png)

**Hasil dan Analisis:**

Server menolak input berupa huruf dan menampilkan
pesan "Tarif harus bilangan bulat 0 atau lebih".

Hal ini menunjukkan bahwa backend mampu memvalidasi
tipe data yang diterima.

**Status: Berhasil.**

### 1.4 Mengirim Seluruh Input Kosong

**Input:**

- Nama Tindakan: Kosong
- Tarif: Kosong

**Screenshot Hasil:**

![Validasi Input Kosong](images/validasi-input-kosong-hasil.png)

**Hasil dan Analisis:**

Pengujian dilakukan dengan mengosongkan seluruh
field untuk mengetahui kemampuan backend dalam
memvalidasi kelengkapan input pengguna.

Respons server ditunjukkan pada screenshot hasil
pengujian.

---

## 2. Input Sanitization

Pengujian dilakukan untuk mengetahui bagaimana
aplikasi menangani spasi tambahan dan markup HTML
pada input pengguna.

### 2.1 Pengujian Spasi Berlebih

**Input:** Teks Deni Lestari dengan spasi tambahan.

**Screenshot Hasil:**

![Sanitasi Spasi](images/sanitasi-spasi-hasil.png)

**Hasil dan Analisis:**

Jumlah karakter sebelum sanitasi adalah 20 karakter,
sedangkan setelah sanitasi menjadi 15 karakter.

Fungsi `trim()` berhasil menghapus lima spasi
berlebih di akhir teks tanpa mengubah isi utama.

**Status: Berhasil.**

### 2.2 Pengujian Markup HTML

**Input:** `<b>tes</b>`

**Screenshot Hasil:**

![Sanitasi HTML](images/sanitasi-html-hasil.png)

**Hasil dan Analisis:**

Jumlah karakter sebelum dan sesudah sanitasi
tetap 10 karakter karena fungsi `trim()`
tidak menghapus markup HTML.

Auto-escaping EJS membuat markup HTML ditampilkan
sebagai teks biasa dan tidak diproses sebagai
elemen HTML.

**Status: Output ditampilkan dengan aman.**

---

## 3. HTML Escaping

Pengujian dilakukan untuk membandingkan penggunaan
Auto-Escape dan Raw HTML pada template EJS.

### 3.1 Pengujian Tag HTML Bold

**Payload:** `<b>apa gitu</b>`

**Screenshot Hasil:**

![HTML Bold](images/escaping-bold-hasil.png)

**Hasil dan Analisis:**

Pengujian membandingkan penggunaan `<%= input %>`
dan `<%- input %>`.

Auto-Escape digunakan untuk menampilkan markup
HTML sebagai teks biasa, sedangkan Raw HTML
memungkinkan browser memproses tag HTML sehingga
tulisan dapat ditampilkan dalam bentuk tebal.

Perbandingan output ditunjukkan pada screenshot
hasil pengujian.

### 3.2 Pengujian Tag HTML Image

**Payload:** `<img src=x onerror=alert(1)>`

**Screenshot Hasil:**

![HTML Image](images/escaping-image-hasil.png)

**Hasil dan Analisis:**

Auto-Escape menampilkan tag HTML sebagai teks biasa,
sedangkan Raw HTML memproses tag sebagai elemen
gambar sehingga muncul ikon gambar rusak.

JavaScript tidak dijalankan karena demonstrasi
Raw HTML menggunakan iframe sandbox.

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

Pencarian normal dilakukan sebagai pembanding
sebelum pengujian SQL Injection.

Sistem melakukan pencarian berdasarkan kata kunci
yang dimasukkan pengguna terhadap data biaya
layanan pada database PostgreSQL.

Hasil pencarian ditunjukkan pada screenshot
pengujian.

### 4.2 Pengujian SQL Injection

**Payload:** `' OR '1'='1`

**Screenshot Hasil:**

![SQL Injection](images/sql-injection-hasil.png)

**Hasil dan Analisis:**

Sistem menampilkan jumlah hasil 0 dan pesan
"Tidak ada data yang ditemukan".

Backend menggunakan parameterized query ($1),
sehingga payload diperlakukan sebagai teks
pencarian biasa, bukan sebagai perintah SQL.

Payload tidak berhasil memanipulasi query database
pada skenario yang diuji.

**Status: Berhasil.**

---

## 5. Cross-Site Scripting (XSS)

Pengujian dilakukan pada chatbot Medi-Chat untuk
mengetahui apakah script JavaScript yang dimasukkan
pengguna dapat dijalankan oleh browser.

**Payload:** `<script>alert('XSS')</script>`

**Screenshot Hasil:**

![Pengujian XSS](images/xss-hasil.png)

**Hasil dan Analisis:**

Script JavaScript yang dimasukkan pengguna
ditampilkan sebagai teks biasa pada chatbot
Medi-Chat.

Tidak terlihat popup alert dan chatbot tetap
memberikan respons secara normal.

Penggunaan `textContent` pada tampilan pesan
mencegah input pengguna diproses sebagai kode
HTML atau JavaScript.

**Status: Berhasil.**

---

## 6. Kesimpulan

Berdasarkan hasil pengujian keamanan, aplikasi
Medi-Chat telah menerapkan mekanisme perlindungan
berupa validasi input server-side, sanitasi input,
HTML escaping, parameterized query, dan
perlindungan terhadap XSS pada tampilan pesan.

Mekanisme tersebut membantu mencegah pemrosesan
input yang tidak valid, manipulasi query database,
dan eksekusi script yang tidak diinginkan pada
skenario yang telah dikonfirmasi.

Pengujian dilakukan pada lingkungan localhost
dengan menggunakan project dan database yang
telah dikembangkan sebelumnya.

Hasil pengujian terbatas pada skenario yang
dilakukan dan tidak menjamin seluruh aplikasi
bebas dari kerentanan keamanan.
