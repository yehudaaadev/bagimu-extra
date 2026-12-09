# Panduan & Cara Kerja Role Siswa

Dokumen ini menjelaskan alur kerja, hak akses, rute, dan mekanisme teknis untuk peran **Siswa** (`Role::STUDENT`) pada sistem **Bagimu Extra**.

---

## 1. Hak Akses & Batasan

- **Middleware:** `auth`, `role:student`, dan `MaintenanceMode` (akses ditutup otomatis saat mode pemeliharaan aktif).
- **Sifat Pendaftaran:** Satu siswa hanya dapat mendaftar **satu kali** pada periode akademik aktif. Setelah pendaftaran selesai, token login langsung dicabut (`login_token_revoked_at`) dan data pendaftaran terkunci.
- **Isolasi Multi-Periode:** Ketika tahun ajaran baru dibuka, siswa yang naik kelas dapat kembali diterbitkan token baru dan mendaftar ulang tanpa menimpa data arsip tahun sebelumnya.

---

## 2. Alur Kerja Siswa

```mermaid
flowchart TD
    A["1. Terima NIS & Token 8 Digit dari Wali Kelas"] --> B["2. Login di /siswa/login"]
    B --> C["3. Baca & Centang Persetujuan Tata Tertib (/siswa/aturan)"]
    C --> D["4. Pilih Eskul, Isi Gender & Unggah Foto 3x4 (/siswa/daftar)"]
    D --> E["5. Token Dicabut & Data Terkunci"]
    E --> F["6. Lihat & Unduh Kartu Peserta ID-1 PDF/PNG (/siswa/sukses)"]
    F --> G["7. Hitung Mundur Sesi & Auto-Logout"]
```

---

## 3. Rincian Setiap Tahap

### A. Autentikasi (Masuk ke Portal)
- **Login Reguler (`GET/POST /siswa/login`, `siswa.login`):** Siswa memasukkan **NIS** dan **Token 8 digit** yang diterbitkan sekolah (dibatasi `throttle:10,1`). Rute `/login` dan `/register` otomatis diarahkan ke halaman ini.
- **Direct / Magic Login (`GET /siswa/masuk`, `siswa.direct-login`):** Tautan masuk langsung (`throttle:15,1`) yang tetap mengarahkan siswa ke gerbang ketentuan terlebih dahulu.
- **Proteksi Data Terkunci:** Jika siswa sudah terdaftar pada periode aktif, sistem menolak login agar pilihan eskul tidak diubah sembarangan. Jika siswa dikeluarkan oleh Pembina atau pendaftaran direset Admin, token otomatis dipulihkan sehingga siswa dapat masuk kembali.

### B. Langkah 1 — Gerbang Ketentuan & Tata Tertib
- **Rute:** `GET /siswa` (`siswa.dashboard`), `GET /siswa/aturan` (`siswa.aturan`), dan `POST /siswa/aturan/konfirmasi` (`siswa.aturan.konfirmasi`).
- Siswa wajib membaca seluruh ketentuan pendaftaran ekstrakurikuler, mencentang kotak persetujuan *"Saya sudah baca dan memahami..."*, lalu menekan tombol lanjut.
- Sistem menyimpan penanda sesi `sekolah_dibaca = true`. Akses langsung ke `/siswa/daftar` atau pengiriman form tanpa melewati gerbang ini akan ditolak dan dialihkan kembali ke `/siswa/aturan`.

### C. Langkah 2 — Formulir Pemilihan Ekstrakurikuler
- **Rute:** `GET /siswa/daftar` (`siswa.daftar`) dan `POST /siswa/daftar` (`siswa.daftar.store`, `throttle:10,1`).
- **Katalog & Kuota Real-Time:** Siswa melihat daftar ekstrakurikuler aktif, jadwal latihan mingguan, dan sisa kuota tersedia.
- **Data Wajib & Opsional:**
  - Pemilihan ekstrakurikuler yang masih memiliki kuota.
  - Jenis kelamin (wajib dipilih dari daftar `Gender`).
  - Pasfoto 3x4 (opsional): format gambar raster `png`, `jpg`, `jpeg`, atau `webp` maksimal 2 MB. Tersedia bingkai pratinjau 3x4 dengan kontrol geser posisi (*drag*) X/Y interaktif (`0–100`, skala zoom `1.25x`).
- **Sinkronisasi Data:** Pilihan jenis kelamin, berkas foto (disimpan acak di `public/uploads/siswa/`), dan koordinat posisi (`foto_x`, `foto_y`) disimpan ke master `students` sekaligus `registrations` periode aktif.

### D. Langkah 3 — Halaman Sukses & Kartu Peserta ID-1
- **Rute:** `GET /siswa/sukses` (`siswa.sukses`).
- **Standar Kartu ID-1 (CR80):** Berdimensi presisi 85,6 mm x 54 mm, memuat:
  - Kop instansi dinamis (logo sekolah, nama instansi, nama sekolah, motto, dan label Kartu Ekstrakurikuler).
  - Pasfoto 3x4 sesuai posisi geser (atau placeholder nama lengkap bila foto tidak diunggah).
  - Enam baris biodata bersumber langsung dari NIS (Nama Lengkap, NIS/NISN, Tanggal Daftar, Jenis Kelamin, Alamat, Berlaku Sampai).
  - Watermark diagonal nama siswa pada area putih kartu.
  - Barcode fisik **Code 128** berbasis NIS untuk dipindai saat presensi lapangan.
- **Unduhan Mandiri:** Siswa dapat mengunduh dokumen **PDF biner** siap cetak maupun gambar **PNG resolusi tinggi** langsung dari kanvas peramban.
- **Hitung Mundur Sesi:** Setelah kartu tampil, sistem menjalankan hitung mundur otomatis sebelum mengeluarkan sesi (*auto-logout*) demi keamanan perangkat bersama.

---

## 4. Akses Publik & Pengalihan Rute

- **Beranda Publik (`GET /`):** Menampilkan katalog ekstrakurikuler aktif dan tabel jadwal latihan mingguan (rute `/eskul` dan `/jadwal` dialihkan ke `/`).
- **Cek Status & Cetak Ulang Kartu:** Siswa dapat mengecek status pendaftaran dan mengunduh ulang Kartu Peserta ID-1 menggunakan NIS langsung dari portal login tanpa memerlukan token baru.
- **Kompatibilitas Rute Lama:**
  - `/siswa/status` dialihkan ke `/siswa/sukses`.
  - `/siswa/profil`, `/siswa/kehadiran`, `/siswa/izin`, dan `/siswa/pengumuman` dialihkan ke `/siswa/aturan`.
