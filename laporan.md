# LAPORAN PRAKTIKUM 05
## CRUD, VALIDASI & ERROR

### A. Tujuan Praktikum

Praktikum Pertemuan 5 bertujuan untuk memahami dan menerapkan operasi CRUD (Create, Read, Update, Delete) pada pengelolaan data jadwal. Selain itu, praktikum ini bertujuan untuk menerapkan validasi input menggunakan Zod serta menangani kesalahan (error) agar respons API memiliki format dan status HTTP yang konsisten.

### B. Persiapan Praktikum

Perangkat dan teknologi yang digunakan:

1. Visual Studio Code
2. Node.js dan npm
3. Laragon
4. MySQL 8.4.3
5. HeidiSQL
6. Prisma ORM
7. Express.js
8. Zod
9. Terminal PowerShell
10. Postman (jika digunakan untuk pengujian API)

### C. Struktur Folder

Struktur folder pengerjaan tugas individu:

```text
pertemuan5/
├── laporan.md
└── bukti/
    ├── 01-struktur-backend.PNG
    ├── 02-database-aktif.PNG
    ├── 03-prisma-generate.PNG
    ├── 04-backend-aktif.PNG
    ├── 05-pengujian-crud-berhasil.PNG
    ├── 06-pengujian-validasi-gagal.PNG
    ├── 07-pengujian-json-rusak.PNG
    ├── 08-pengujian-route-404.PNG
    ├── 09-pengujian-delete-database.PNG
    ├── 10-pengujian-kapasitas-501.PNG
    ├── 11-pengujian-kapasitas-pecahan.PNG
    ├── 12-pengujian-kapasitas-string.PNG
    ├── 13-relasi-database-cascade.PNG
    ├── 14-data-jadwal-sebelum-delete.PNG
    ├── 15-data-peserta-sebelum-delete.PNG
    ├── 16-hasil-cascade-peserta-terhapus.PNG
    └── 17-hasil-delete-jadwal.PNG
```

### D. Implementasi Praktikum

Implementasi praktikum menggunakan backend yang telah dibuat pada praktikum sebelumnya.

File utama yang dipelajari:

1. `praktikum-backend/src/app.js`

   File ini digunakan untuk mengatur routing API, validasi input, autentikasi, otorisasi, serta operasi CRUD jadwal.

2. `praktikum-backend/src/errors.js`

   File ini digunakan untuk menangani kesalahan yang terjadi selama proses request dan memberikan respons HTTP sesuai jenis kesalahannya.

### E. Langkah Menjalankan Praktikum

Langkah-langkah menjalankan praktikum:

1. Membuka aplikasi Laragon.
2. Mengaktifkan layanan database MySQL.
3. Memastikan database praktikum sudah tersedia.
4. Membuka HeidiSQL untuk memeriksa database.
5. Memastikan Prisma Client sudah tersedia.
6. Membuka folder backend melalui Visual Studio Code.
7. Membuka terminal pada folder `praktikum-backend`.
8. Menjalankan backend pada port 3000.
9. Membuka terminal baru untuk menjalankan pengujian.

Perintah pengujian:

```bash
node scripts/demo.mjs
```

### F. Hasil Pengujian

#### 1. Pengujian CRUD Berhasil

Pengujian dilakukan menggunakan script `demo.mjs` untuk memastikan seluruh proses pada backend berjalan sesuai dengan status HTTP yang diharapkan.

Pengujian meliputi health check, login, autentikasi, otorisasi, tambah jadwal, baca jadwal, ubah jadwal, pendaftaran peserta, penghapusan data, serta penanganan kondisi ketika data tidak ditemukan.

| No. | Pengujian | Status Diharapkan |
|---|---|---|
| 1 | Health check | 200 |
| 2 | Akses `/auth/me` tanpa login | 401 |
| 3 | Login dengan password salah | 401 |
| 4 | Login admin | 200 |
| 5 | Login mahasiswa | 200 |
| 6 | Akses `/auth/me` dengan token | 200 |
| 7 | Mahasiswa mencoba membuat jadwal | 403 |
| 8 | Membuat jadwal dengan kapasitas tidak valid | 400 |
| 9 | Create jadwal | 201 |
| 10 | Read detail jadwal | 200 |
| 11 | Update jadwal | 200 |
| 12 | Mendaftarkan peserta | 201 |
| 13 | Mendaftarkan peserta duplikat | 409 |
| 14 | Melihat daftar peserta sendiri | 200 |
| 15 | Menghapus keikutsertaan peserta | 204 |
| 16 | Delete jadwal | 204 |
| 17 | Read setelah delete | 404 |

Hasil aktual diisi berdasarkan hasil pengujian yang dijalankan.

#### 2. Pengujian Validasi Input Gagal

Pengujian dilakukan dengan mengirimkan data jadwal yang tidak memenuhi aturan validasi, yaitu:

- Judul kurang dari 3 karakter, menggunakan input `AB`.
- Kapasitas bernilai 0.

Hasil yang diharapkan adalah backend menolak data tersebut dan mengembalikan status HTTP 400 (Bad Request) dengan pesan kesalahan input tidak valid.

#### 3. Pengujian JSON Rusak

Pengujian dilakukan dengan mengirimkan request menggunakan format JSON yang tidak valid.

Hasil yang diharapkan adalah server memberikan status HTTP 400 karena format JSON yang dikirim tidak sesuai.

#### 4. Pengujian Route Tidak Ditemukan

Pengujian dilakukan dengan mengakses method atau path yang tidak terdaftar pada API.

Hasil yang diharapkan adalah server memberikan status HTTP 404 (Not Found).

#### 5. Pengujian Data Setelah DELETE

Pengujian dilakukan dengan mengakses kembali data jadwal menggunakan ID `1007` setelah proses penghapusan berhasil dilakukan.

Hasil yang diharapkan adalah backend mengembalikan status HTTP 404 dengan pesan bahwa jadwal tidak ditemukan.

### Pengujian Validasi Kapasitas

Pengujian dilakukan dengan mengirimkan empat jenis nilai kapasitas untuk memastikan aturan validasi berjalan dengan benar.

| No. | Input Kapasitas | Status HTTP | Keterangan |
|---|---|---|---|
| 1 | 0 | 400 | Di bawah batas minimum |
| 2 | 501 | 400 | Melebihi batas maksimum |
| 3 | 1.5 | 400 | Bukan bilangan bulat |
| 4 | "abc" | 400 | Bukan angka |

Keempat pengujian diharapkan menghasilkan status 400 Bad Request karena nilai kapasitas tidak memenuhi aturan validasi.

### 6. Pemeriksaan Database dan Pengujian Cascade setelah DELETE

Pengujian ini dilakukan untuk memastikan bahwa penghapusan data jadwal juga menghapus data peserta yang memiliki relasi dengan jadwal tersebut.

**a. Pemeriksaan Relasi Database**

Pemeriksaan dilakukan pada struktur tabel untuk mengetahui hubungan antara tabel `peserta` dan `jadwal`.

**b. Data Sebelum Penghapusan**

Sebelum penghapusan, dibuat data jadwal sementara dan satu data peserta yang terhubung dengan jadwal tersebut.

**c. Proses Penghapusan Data**

Penghapusan dilakukan melalui endpoint:

```http
DELETE /api/v1/jadwal/1008
```

Proses dilakukan menggunakan token admin.

**d. Pemeriksaan Setelah Penghapusan**

Setelah proses penghapusan, dilakukan pemeriksaan terhadap database untuk memastikan data jadwal dan peserta yang memiliki relasi sudah terhapus.

**Kesimpulan Pengujian**

Penghapusan jadwal dengan relasi peserta diharapkan dapat berjalan dengan benar melalui penerapan aturan `ON DELETE CASCADE`.

### G. Pertanyaan Penjelasan Kode

**1. Dari mana input fitur ini berasal, dan di file mana input tersebut diperiksa?**

Input fitur berasal dari request yang dikirim oleh client melalui body, parameter URL, dan query URL. Input tersebut diperiksa pada file `praktikum-backend/src/app.js` menggunakan skema validasi Zod, seperti `jadwalSchema`, `idSchema`, dan `querySchema`.

**2. Fungsi mana yang mengubah data atau state, dan kapan respons ditampilkan kepada pengguna?**

Fungsi yang mengubah data adalah `db.jadwal.create()` untuk menambahkan jadwal, `ubahJadwal()` untuk memperbarui jadwal, dan `db.jadwal.delete()` untuk menghapus jadwal.

Respons ditampilkan kepada pengguna setelah operasi database berhasil dijalankan. Jika terjadi kesalahan, error diteruskan ke `errorHandler` untuk menghasilkan respons yang sesuai.

**3. Apa yang terjadi jika request gagal pada titik sebelum penyimpanan dan sesudah penyimpanan? Gunakan satu fungsi konkret dari source di atas.**

Contohnya pada fungsi POST `/jadwal`.

Jika request gagal sebelum proses `db.jadwal.create()` berhasil dijalankan, data belum tersimpan ke database. Misalnya, input kapasitas tidak memenuhi aturan validasi Zod.

Namun, jika proses `db.jadwal.create()` sudah berhasil menyimpan data tetapi terjadi kegagalan ketika respons dikirim kepada client, data kemungkinan sudah tersimpan meskipun client menerima respons gagal.

Oleh karena itu, perlu dilakukan pemeriksaan database untuk memastikan apakah data sudah tersimpan atau belum.

### H. Kesimpulan

Berdasarkan praktikum Pertemuan 5, dapat dipahami bahwa operasi CRUD digunakan untuk mengelola data jadwal melalui API. Validasi input menggunakan Zod membantu memastikan data yang diterima sesuai dengan aturan yang telah ditentukan.

Selain itu, penanganan error melalui `errorHandler` membuat respons API lebih konsisten dan memudahkan proses pengujian ketika terjadi kesalahan.

Dengan demikian, implementasi CRUD, validasi, dan error handling dapat membantu meningkatkan keandalan backend serta menjaga konsistensi data dalam database.
