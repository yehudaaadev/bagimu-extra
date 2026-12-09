# Panduan & Cara Kerja Role Administrator & Operator

Dokumen ini menjelaskan alur kerja, pembagian hak akses, rute, dan mekanisme teknis untuk peran **Administrator** (`Role::ADMIN`) dan **Operator** (`Role::OPERATOR`) pada sistem **Bagimu Extra**.

---

## 1. Pembagian Hak Akses

- **Pintu Masuk:** `GET/POST /admin/login` (`admin.login`, `throttle:10,1`), mendukung normalisasi otomatis `@gmail.com`. Jika MFA TOTP aktif, pengguna diarahkan ke verifikasi `GET/POST /admin/mfa` (`admin.mfa`, `throttle:5,1`).
- **Administrator (`role:admin`):** Memiliki kendali penuh atas seluruh modul operasional ditambah akses eksklusif ke **Audit Log (`/admin/logs`)** dan **Pengaturan Sistem (`/admin/settings`, identitas instansi, elibilitas, mode pemeliharaan, dan MFA)**.
- **Operator (`role:operator`):** Memiliki akses ke seluruh modul operasional harian (`role:admin,operator`) seperti siswa, eskul, periode, rombel, WA Blast, presensi, nilai, dan rekapitulasi, namun tidak dapat mengakses `/admin/logs` dan `/admin/settings`.

---

## 2. Alur Kerja Administratif

```mermaid
flowchart TD
    A["1. Pengaturan Identitas White-Label (/admin/settings)"] --> B["2. Master Data: Kelas, Eskul, Siswa, Pembina & Wali Kelas"]
    B --> C["3. Buka Periode & Jendela Pendaftaran (/admin/periodes)"]
    C --> D["4. Terbitkan Token & Kirim WA Blast ke Wali Kelas (/admin/wa-blast)"]
    D --> E["5. Pantau Registrasi, Status Rombel, Presensi & Nilai"]
    E --> F["6. Rekapitulasi & Super-Export 4-in-1 (/admin/rekap)"]
    F --> G["7. Tutup/Arsipkan Periode & Proses Kenaikan Kelas (/admin/kenaikan)"]
```

---

## 3. Daftar Modul & Rute

### A. Dashboard, Periode & Jendela Pendaftaran
| Modul | Metode & Rute | Nama Rute | Fungsi |
| :--- | :--- | :--- | :--- |
| **Dashboard** | `GET /admin` | `admin.dashboard` | Ringkasan partisipasi kesiswaan, notifikasi gagal, dan daftar tugas operasional. |
| **Periode & Jendela** | `Resource /admin/periodes`, `GET /admin/window`, `PUT /admin/periodes/{periode}/window` | `admin.periodes.*`, `admin.windows.*` | Mengelola tahun ajaran aktif & arsip, kontrol buka/tutup manual dan terjadwal. Periode `DITUTUP`/`DIARSIPKAN` terkunci dari pembukaan ulang; menghapus arsip membersihkan seluruh relasi anak secara aman. |

### B. Master Data (Eskul, Kelas, Siswa, Staf)
| Modul | Metode & Rute | Nama Rute | Fungsi |
| :--- | :--- | :--- | :--- |
| **Master Eskul & Jadwal** | `Resource /admin/eskuls`, `POST /admin/eskuls/{eskul}/jadwals`, `PUT/DELETE /admin/jadwals/{jadwal}` | `admin.eskuls.*`, `admin.jadwals.*` | CRUD eskul, kuota, jadwal latihan, dan *cascading update* nama eskul ke tabel `registrations`. |
| **Master Rombel Kelas** | `GET/POST /admin/kelas`, `POST /admin/kelas/sync`, `PUT/DELETE /admin/kelas/{schoolClass}` | `admin.kelas.*` | CRUD rombel, sinkronisasi dari data siswa, penegakan 1 Rombel = 1 Wali Kelas, sinkronisasi dua arah saat ganti nama kelas, dan pelepasan relasi bersih saat kelas dihapus. |
| **Direktori Siswa** | `Resource /admin/students`, `GET /admin/students/status-rombel`, `GET /admin/students/export`, `GET/POST /admin/students/import`, `GET /admin/students/import/template` | `admin.students.*` | CRUD siswa (otomatis `AKTIF`), import/export Excel, filter status pemilihan eskul, koreksi pasfoto/gender dua arah ke registrasi, dan pemantauan status rombel. |
| **Token & Hapus Massal Siswa** | `POST /admin/students/{student}/token`, `POST .../revoke`, `POST /admin/students/bulk-token`, `POST /admin/students/bulk-delete` | `admin.students.token`, `admin.students.revoke`, `admin.students.bulk-token`, `admin.students.bulk-delete` | Penerbitan/pencabutan token terisolasi periode aktif; hapus semua siswa wajib verifikasi kata sandi login admin (`Hash::check()`) dan menghapus akun `User` siswa secara atomik. |
| **Kelola Pembina & User** | `GET/POST /admin/users`, `PUT/DELETE /admin/users/{user}`, `PUT .../role`, `PUT .../password` | `admin.users.*` | CRUD akun staf/pembina dengan validasi 1 Eskul = 1 Akun Pembina Bersama dan normalisasi `@gmail.com`. |
| **Kelola Wali Kelas** | `GET/POST /admin/wali-kelas`, `PUT/DELETE /admin/wali-kelas/{user}`, `PUT .../password` | `admin.wali-kelas.*` | CRUD akun wali kelas termasuk nomor WhatsApp (`users.whatsapp`) dengan validasi 1 Rombel = 1 Wali Kelas. |
| **Undangan Staf** | `GET/POST /admin/invitations` | `admin.invitations.*` | Pengelolaan undangan akun staf/pembina. |

### C. Registrasi, Kenaikan Kelas & Komunikasi
| Modul | Metode & Rute | Nama Rute | Fungsi |
| :--- | :--- | :--- | :--- |
| **Data Registrasi** | `GET /admin/registrations`, `GET .../export`, `GET/PUT/DELETE .../registrations/{registration}`, `POST .../nilai`, `POST .../cabut`, `POST .../token`, `POST .../password` | `admin.registrations.*` | Manajemen pendaftar, sunting data, cabut kartu, reset token/password, dan ekspor data pendaftaran. |
| **Kenaikan Kelas** | `GET/POST /admin/kenaikan`, `POST /admin/kenaikan/keluarkan`, `GET /admin/kenaikan/arsip-keluar` | `admin.kenaikan.*` | Promosi kenaikan tingkat kelas per tahun ajaran, pencatatan siswa keluar/lulus, dan arsip siswa keluar. |
| **WhatsApp Blast** | `GET /admin/wa-blast`, `POST .../check`, `POST .../save-token`, `POST .../disconnect`, `POST .../send` | `admin.wa-blast.*` | Integrasi gateway Fonnte (`.env` `FONNTE_TOKEN` atau pengaturan), pemantau kuota 1.000 pesan akun gratis, dan siaran rekap token per rombel ke WhatsApp Wali Kelas. |
| **Pusat Notifikasi** | `GET /admin/notifikasi`, `POST /admin/notifikasi/{log}/retry` | `admin.notifikasi.*` | Log pengiriman pesan gateway beserta fitur kirim ulang (*retry*) nyata melalui `FonnteService`. |

### D. Monitoring, Rekapitulasi & Pelaporan
| Modul | Metode & Rute | Nama Rute | Fungsi |
| :--- | :--- | :--- | :--- |
| **Monitoring Presensi** | `GET /admin/kehadiran` (+ rute POST lock/unlock/store) | `admin.kehadiran.*` | Pemantauan kehadiran anggota eskul lintas periode (antarmuka *read-only* dengan dropdown periode). |
| **Manajemen Nilai** | `GET/POST /admin/nilai`, `GET /admin/nilai/export` | `admin.nilai.*` | Pengelolaan dan ekspor nilai capaian ekstrakurikuler lintas periode. |
| **Rekap & Super-Export** | `GET /admin/rekap`, `GET /admin/rekap/{eskul}`, `GET /admin/rekap/export`, `GET /admin/rekap/super-export` | `admin.rekap.*` | Rekapitulasi lintas tahun ajaran dan **Super-Export 4-in-1** (1 berkas Excel `.xls` SpreadsheetML berisi 4 sheet: Ringkasan Kesiswaan, Data Pendaftar, Rekap Presensi, dan Rekap Nilai Rapor). |
| **Laporan & Cetak** | `GET /admin/laporan`, `GET /admin/laporan/export`, `GET /admin/cetak` | `admin.laporan.*`, `admin.cetak.index` | Rekap laporan administratif dan tampilan cetak. |

### E. Pengaturan Sistem & Audit (Khusus `ADMIN`)
| Modul | Metode & Rute | Nama Rute | Fungsi |
| :--- | :--- | :--- | :--- |
| **Audit Log** | `GET /admin/logs` | `admin.logs.index` | Riwayat pencatatan seluruh aksi administratif penting (`AdminLog`). |
| **Pengaturan Sistem** | `GET/PUT /admin/settings`, `POST .../eligibility`, `POST .../maintenance`, `POST .../mfa`, `POST .../mfa/confirm`, `POST .../mfa/disable` | `admin.settings.*` | Konfigurasi identitas white-label (nama instansi, nama sekolah, slogan, alamat, kontak, upload/reset logo raster dengan proteksi `.htaccess`), aturan elibilitas, mode pemeliharaan, serta manajemen MFA TOTP Admin. |
