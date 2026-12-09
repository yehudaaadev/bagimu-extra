# Cara Kerja Sistem Bagimu Extra

Dokumen ini menjelaskan arsitektur operasional, peran pengguna, alur kerja end-to-end, serta mekanisme integritas dan keamanan pada sistem manajemen ekstrakurikuler **Bagimu Extra**.

---

## 1. Gambaran Umum

Bagimu Extra adalah aplikasi web berbasis **Laravel 12 (PHP 8.2+)**, **Blade**, **Alpine.js v3**, dan **Tailwind CSS v4** yang mendigitalkan seluruh siklus administrasi ekstrakurikuler sekolah. Sistem menggunakan arsitektur *white-label* sehingga identitas sekolah (nama instansi, nama sekolah, motto, alamat, kontak, dan logo) dikonfigurasi langsung melalui panel admin tanpa mengubah kode sumber.

Sistem melayani empat peran pengguna dalam satu portal terpadu (rincian alur, rute, dan fitur masing-masing peran tersedia pada dokumen terpisah):
- **Administrator & Operator:** Mengelola master data, periode akademik, distribusi token, pemantauan operasional, dan ekspor laporan — lihat [docs/admin.md](admin.md).
- **Wali Kelas:** Memantau status pendaftaran rombel perwalian, mengelola anggota rombel, menyebarkan pengingat WhatsApp, dan mengunduh rekap nilai e-Rapor — lihat [docs/wali-kelas.md](wali-kelas.md).
- **Pembina Ekstrakurikuler:** Mengelola anggota eskul binaan, mencatat presensi lapangan (scan barcode/QR atau input manual), mengisi nilai rapor, dan melihat arsip periode sebelumnya — lihat [docs/pembina.md](pembina.md).
- **Siswa:** Melakukan pendaftaran ekstrakurikuler secara mandiri menggunakan NIS dan token sekali pakai, serta mengunduh Kartu Peserta standar ID-1 — lihat [docs/siswa.md](siswa.md).

---

## 2. Diagram Alur Kerja End-to-End

```mermaid
flowchart TD
    A["1. Persiapan Admin: Master Data, Eskul, Kelas & Periode Aktif"] --> B["2. Penerbitan Token Login 8 Digit per Siswa"]
    B --> C["3. Distribusi WA Blast Rekap Rombel ke Wali Kelas"]
    C --> D["4. Wali Kelas Meneruskan Daftar Token ke Grup Kelas"]
    D --> E["5. Siswa Login dengan NIS + Token"]
    E --> F["6. Gerbang Konfirmasi Tata Tertib"]
    F --> G["7. Siswa Memilih Eskul, Gender & Unggah Foto 3x4"]
    G --> H["8. Token Dicabut & Kartu Peserta ID-1 Diterbitkan"]
    H --> I["9. Operasional Pembina: Scan Barcode Presensi & Input Nilai"]
    I --> J["10. Rekapitulasi, Super-Export 4-in-1 & Arsip Periode"]
```

---

## 3. Tahapan Operasional Sistem

### Tahap 1: Konfigurasi Awal & Manajemen Master Data (Admin)
1. **Identitas Instansi (`/admin/settings`):** Admin mengatur nama sekolah, instansi, slogan, alamat, nomor kontak, dan mengunggah logo instansi ke direktori `public/uploads/`. Perubahan langsung diterapkan ke halaman login, navigasi, dan Kartu Peserta.
2. **Master Rombel Kelas (`/admin/kelas`):** Admin mendata rombel kelas dengan aturan integritas **1 Rombel = 1 Wali Kelas**. Perubahan nama kelas disinkronkan secara dua arah ke data siswa dan registrasi.
3. **Master Ekstrakurikuler (`/admin/eskuls`):** Admin mengatur daftar ekstrakurikuler, kuota maksimal, jadwal, dan penugasan pembina dengan aturan **1 Eskul = 1 Akun Pembina Bersama**. Perubahan nama eskul disinkronkan otomatis ke data registrasi berjalan.
4. **Direktori Siswa (`/admin/students`):** Admin mengelola data induk siswa (`students`). Seluruh formulir akun staf (Pembina dan Wali Kelas) menerapkan normalisasi otomatis akhiran `@gmail.com`.
5. **Periode & Jendela Pendaftaran (`/admin/periodes`):** Admin membuka tahun ajaran/semester aktif dan mengatur jendela pendaftaran (buka/tutup manual maupun terjadwal otomatis). Periode yang sudah berstatus `DITUTUP` atau `DIARSIPKAN` terkunci secara permanen agar data historis tidak berubah.

### Tahap 2: Penerbitan & Distribusi Token (Admin -> Wali Kelas)
1. Admin menerbitkan token login 8 digit untuk siswa berstatus `AKTIF` yang belum mendaftar pada periode berjalan.
2. Pengiriman notifikasi menggunakan **WhatsApp Blast berbasis rombel** melalui gateway **Fonnte** (`FONNTE_TOKEN` pada `.env` atau pengaturan admin).
3. Alih-alih mengirim pesan satu per satu ke nomor siswa, sistem mengompilasi daftar nama dan token seluruh siswa dalam satu kelas menjadi **1 pesan rekap** yang dikirim ke nomor WhatsApp **Wali Kelas** (`users.whatsapp`). Mekanisme ini menghemat kuota pesan lebih dari 95% sekaligus menjaga batas kuota akun gratis (1.000 pesan) dengan jeda pengiriman anti-banned.
4. Wali Kelas meneruskan (*forward*) pesan rekap tersebut ke grup WhatsApp resmi kelas masing-masing.

### Tahap 3: Pendaftaran Mandiri & Penerbitan Kartu (Siswa)
1. **Autentikasi:** Siswa masuk melalui halaman login siswa menggunakan NIS dan token 8 digit. Sistem memverifikasi bahwa siswa belum mendaftar pada periode aktif.
2. **Gerbang Ketentuan (`/siswa/aturan`):** Siswa wajib membaca tata tertib dan mencentang persetujuan sebelum menekan tombol lanjut (`POST /siswa/aturan/konfirmasi`). Akses langsung ke formulir pendaftaran tanpa melewati gerbang ini akan ditolak dan dialihkan kembali.
3. **Pemilihan Ekstrakurikuler (`/siswa/daftar`):** Siswa melihat katalog ekstrakurikuler beserta jadwal dan sisa kuota secara real-time, memilih eskul, mengisi jenis kelamin, dan mengunggah pasfoto 3x4 (opsional, format `png/jpg/jpeg/webp`, maks 2 MB) dengan kontrol geser posisi X/Y interaktif.
4. **Penguncian Data & Pencabutan Token:** Setelah pendaftaran tersimpan, token login siswa langsung dicabut (`login_token_revoked_at`) dan pilihan eskul terkunci pada periode aktif.
5. **Kartu Peserta ID-1 (`/siswa/sukses`):** Sistem menampilkan Kartu Peserta Ekstrakurikuler standar internasional ID-1 (CR80: 85,6 mm x 54 mm) yang memuat kop instansi dinamis, pasfoto 3x4 (atau nama lengkap bila foto belum diunggah), biodata siswa, watermark nama diagonal, dan barcode Code 128 berbasis NIS. Siswa dapat mengunduh kartu dalam format **PDF biner** maupun **PNG resolusi tinggi** sebelum hitung mundur sesi berakhir.
6. **Cek Status & Cetak Ulang:** Siswa yang ingin mengunduh ulang kartu di kemudian hari dapat menggunakan portal cek status via NIS di halaman login tanpa memerlukan token baru.

### Tahap 4: Pemantauan Rombel & e-Rapor (Wali Kelas)
1. Melalui panel `/wali-kelas/siswa`, Wali Kelas memantau siswa mana saja di kelasnya yang sudah atau belum memilih ekstrakurikuler.
2. Wali Kelas dapat menambah siswa ke rombel (`+ Kelas Saya`) atau mengeluarkan siswa (individual maupun massal) dengan sinkronisasi otomatis ke data registrasi periode aktif.
3. Tersedia fitur 1-klik salin pesan pengingat WhatsApp untuk siswa yang belum mendaftar.
4. Pada akhir semester, Wali Kelas dapat mengekspor rekapitulasi nilai ekstrakurikuler rombel dalam format Excel (`.xls`) untuk keperluan pengisian e-Rapor.

### Tahap 5: Operasional Lapangan, Presensi & Penilaian (Pembina)
1. **Manajemen Anggota (`/pembina/eskul/{id}` & `/pembina/anggota`):** Pembina dapat melihat daftar anggota binaan, menambah anggota secara manual dari daftar siswa yang belum memilih eskul, atau mengeluarkan anggota. Jika anggota dikeluarkan, token login siswa otomatis dipulihkan agar siswa dapat mendaftar ke eskul lain.
2. **Presensi Lapangan Real-Time (`/pembina/scan`):**
   - Pembina memindai barcode Code 128 atau QR Code pada Kartu Pelajar menggunakan kamera perangkat (mendukung pustaka `Html5-QRCode` dan fallback native `BarcodeDetector`, pergantian kamera depan/belakang, serta unggah foto kartu).
   - Jika siswa tidak membawa kartu, pembina dapat menggunakan pencarian dan input cepat NIS/NISN tanpa memuat ulang halaman.
   - Bila sesi pertemuan untuk tanggal hari ini belum dibuat, sistem secara atomik (`DB::transaction()`) membuat sesi pertemuan baru secara otomatis.
3. **Indikator Kehadiran Kritis:** Sistem menghitung persentase kehadiran siswa secara terisolasi pada rentang tanggal periode aktif dan menampilkan indikator peringatan dini bagi siswa dengan kehadiran di bawah 75%.
4. **Penilaian Rapor:** Pembina mengisi nilai capaian (skala 0–100) menggunakan input langsung maupun preset cepat (75, 78, 80, 85) dengan konversi predikat otomatis (A, B, C, D). Penyimpanan mendukung mode per siswa maupun **Simpan Semua Nilai** secara massal.
5. **Arsip Multi-Periode:** Pembina dapat meninjau data anggota, riwayat presensi, dan nilai dari tahun ajaran sebelumnya dalam mode hanya-baca (*read-only*).

### Tahap 6: Monitoring, Rekapitulasi & Pengarsipan (Admin)
1. **Monitoring Presensi & Nilai:** Admin memantau rekap kehadiran (`/admin/kehadiran` dalam mode *read-only*) dan mengelola penilaian (`/admin/nilai`) lintas periode melalui pemilih dropdown periode.
2. **Rekapitulasi & Super-Export 4-in-1 (`/admin/rekap`):** Admin dapat melihat statistik lintas tahun ajaran dan mengunduh satu berkas Excel (`.xls`) berformat SpreadsheetML yang berisi 4 lembar kerja terpisah:
   - Sheet 1: Ringkasan Kesiswaan
   - Sheet 2: Data Pendaftar Lengkap
   - Sheet 3: Rekap Presensi & Kehadiran
   - Sheet 4: Rekap Nilai Rapor & Predikat
3. **Pusat Notifikasi & Audit (`/admin/notifikasi`):** Admin memantau status pengiriman pesan WhatsApp, melakukan kirim ulang (*retry*) langsung ke Fonnte jika ada pengiriman gagal, serta memeriksa riwayat perubahan administratif melalui `AdminLog`.

---

## 4. Isolasi Multi-Periode & Integritas Data

- **Pemisahan Tahun Ajaran:** Validasi pendaftaran, penerbitan token, perhitungan total pertemuan, dan rekapitulasi kehadiran diisolasi berdasarkan periode aktif. Siswa yang naik kelas di tahun ajaran baru dapat kembali menerima token dan mendaftar tanpa menimpa arsip tahun sebelumnya.
- **Pembersihan Relasi Atomik:** Penghapusan siswa individual maupun massal (yang dilindungi verifikasi kata sandi login admin via `Hash::check()`) dibungkus dalam transaksi database untuk membersihkan akun `User` siswa terkait agar tidak meninggalkan data yatim (*orphan data*).
- **Konsistensi Dua Arah:** Pembaruan jenis kelamin, nama kelas, atau nama eskul pada master data secara otomatis disinkronkan ke tabel registrasi aktif.

---

## 5. Ringkasan Mekanisme Keamanan & Kinerja

| Aspek | Mekanisme yang Diterapkan |
| :--- | :--- |
| **Header Keamanan** | Injeksi `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`, dan HSTS otomatis pada HTTPS. |
| **Proteksi Sesi & CSRF** | Cookie `HttpOnly`, `SameSite: Lax`, flag `secure` pada produksi, rotasi sesi autentikasi, dan token CSRF pada seluruh permintaan tulis. |
| **Rate Limiting** | Pembatasan laju permintaan pada halaman login, verifikasi MFA Admin (maks. 5 permintaan/menit), dan pendaftaran siswa (maks. 10 permintaan/menit). |
| **Keamanan Unggahan** | Validasi ketat khusus gambar raster (`png`, `jpg`, `jpeg`, `webp`), penamaan berkas acak kriptografis, dan aturan `.htaccess` anti-eksekusi PHP pada `public/uploads/`. |
| **Akselerasi Navigasi** | Penerapan *Speculation Rules API* untuk prefetch tautan navigasi dan generator canvas native di sisi klien untuk unduhan PDF/PNG tanpa membebani server. |
