# Panduan & Cara Kerja Role Wali Kelas

Dokumen ini menjelaskan alur kerja, hak akses, rute, dan mekanisme teknis untuk peran **Wali Kelas** (`Role::WALI_KELAS`) pada sistem **Bagimu Extra**.

---

## 1. Hak Akses & Aturan Integritas

- **Middleware:** `auth`, `role:wali_kelas,admin`, dan `MaintenanceMode`.
- **Pintu Masuk:** Login melalui pintu staf `GET/POST /pembina/login` (`pembina.login`, `throttle:10,1`). Sistem mendukung login menggunakan username, email lengkap, maupun username dengan normalisasi otomatis sufiks `@gmail.com`.
- **Aturan 1 Rombel = 1 Wali Kelas:** Satu rombongan belajar hanya dapat dipegang oleh satu akun Wali Kelas.
- **Kanal WhatsApp Rombel:** Nomor WhatsApp Wali Kelas disimpan pada kolom `users.whatsapp` dan digunakan sebagai tujuan pengiriman rekap token kelas dari fitur WhatsApp Blast Admin.

---

## 2. Alur Kerja Wali Kelas

```mermaid
flowchart TD
    A["1. Terima Pesan Rekap Token Kelas via WhatsApp dari Admin"] --> B["2. Teruskan (Forward) Pesan Token ke Grup WA Kelas"]
    B --> C["3. Pantau Progres Pendaftaran Siswa di /wali-kelas/siswa"]
    C --> D["4. Kelola Anggota Rombel (+ Kelas Saya / Keluarkan Siswa)"]
    D --> E["5. Salin Pengingat WA 1-Klik untuk Siswa Belum Mendaftar"]
    E --> F["6. Pantau & Ekspor Nilai Akhir e-Rapor (.xls) di /wali-kelas/nilai"]
```

---

## 3. Daftar Fitur & Rute

| Fitur | Metode & Rute | Nama Rute | Fungsi |
| :--- | :--- | :--- | :--- |
| **Dashboard** | `GET /wali-kelas` | `wali-kelas.dashboard` | Ringkasan statistik pendaftaran dan partisipasi ekstrakurikuler pada rombel perwalian. |
| **Direktori Siswa** | `GET /wali-kelas/siswa` | `wali-kelas.siswa` | Menampilkan seluruh siswa dalam rombel beserta status pemilihan eskul secara real-time. |
| **Tambah ke Rombel** | `POST /wali-kelas/siswa/masukkan` | `wali-kelas.siswa.masukkan` | Memasukkan siswa ke rombel perwalian melalui modal checklist `+ Kelas Saya` dengan filter jenjang/kelas dan pencarian instan nama/NIS. |
| **Keluarkan Siswa** | `POST /wali-kelas/siswa/keluarkan` | `wali-kelas.siswa.keluarkan` | Mengeluarkan satu siswa dari rombel perwalian. |
| **Keluarkan Massal** | `POST /wali-kelas/siswa/keluarkan-massal` | `wali-kelas.siswa.keluarkan-massal` | Mengeluarkan beberapa siswa sekaligus menggunakan checklist massal (*bulk remove*). |
| **Rekap Nilai** | `GET /wali-kelas/nilai` | `wali-kelas.nilai` | Melihat daftar nilai akhir dan predikat ekstrakurikuler seluruh siswa di rombel. |
| **Cetak Nilai** | `GET /wali-kelas/nilai/cetak` | `wali-kelas.cetak-nilai` | Halaman cetak rekapitulasi nilai ekstrakurikuler rombel. |
| **Ekspor Nilai Excel** | `GET /wali-kelas/nilai/export` | `wali-kelas.export-nilai` | Mengunduh berkas Excel (`.xls`) rekapitulasi nilai ekstrakurikuler siap olah untuk e-Rapor. |
| **Pengaturan Akun** | `GET /wali-kelas/pengaturan` | `wali-kelas.pengaturan.index` | Mengelola preferensi akun Wali Kelas. |

---

## 4. Mekanisme Penting di Balik Layar

1. **Distribusi Token Hemat Kuota (>95%):** Wali Kelas berperan sebagai simpul distribusi rombel. Saat Admin menjalankan WA Blast, Wali Kelas menerima 1 pesan terkompilasi berisi nama dan token seluruh siswa di kelasnya (siswa yang sudah mendaftar ditandai `[Sudah Terdaftar: NamaEskul]`) untuk langsung diteruskan ke grup kelas.
2. **Pengingat WhatsApp 1-Klik:** Di halaman `/wali-kelas/siswa`, tersedia tombol salin pesan pengingat otomatis yang hanya memuat daftar siswa di rombel yang belum memilih ekstrakurikuler.
3. **Sinkronisasi Otomatis ke Registrasi:** Setiap aksi menambah (`masukkanSiswa`) atau mengeluarkan siswa (`keluarkanSiswa` / `bulkKeluarkanSiswa`) langsung menyinkronkan atribut `kelas` dan `nama_wali_kelas` pada tabel `registrations` periode aktif agar laporan pembina, admin, dan e-Rapor selalu konsisten.
