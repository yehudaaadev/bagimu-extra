# Panduan & Cara Kerja Role Pembina Ekstrakurikuler

Dokumen ini menjelaskan alur kerja, hak akses, rute, dan mekanisme teknis untuk peran **Pembina Ekstrakurikuler** (`Role::PEMBINA`) pada sistem **Bagimu Extra**.

---

## 1. Hak Akses & Aturan Integritas

- **Middleware:** `auth`, `role:pembina`, dan `MaintenanceMode`.
- **Pintu Masuk:** Login melalui `GET/POST /pembina/login` (`pembina.login`, `throttle:10,1`), mendukung username, email penuh, maupun normalisasi otomatis `@gmail.com`.
- **Kepemilikan Eskul:** Setiap Pembina hanya dapat mengelola ekstrakurikuler yang terhubung langsung dengan akunnya (`eskuls.pembina_id`). Aturan sistem menegakkan **1 Eskul = 1 Akun Pembina Bersama** untuk mencegah konflik data.

---

## 2. Alur Kerja Pembina

```mermaid
flowchart TD
    A["1. Login Staf di /pembina/login"] --> B["2. Pantau Anggota & Indikator Kritis di /pembina/anggota"]
    B --> C["3. Kelola Eskul 4-Tab di /pembina/eskul/{eskul}"]
    C --> D["4. Presensi Lapangan: Scan Barcode/QR atau Input NIS (/pembina/eskul/{eskul}/scan)"]
    D --> E["5. Auto-Create Sesi Pertemuan & Kunci Kehadiran"]
    E --> F["6. Input Nilai Rapor Satuan/Massal (/pembina/nilai)"]
    F --> G["7. Kelola Jadwal, Kegiatan, Izin & Tinjau Arsip Multi-Periode"]
```

---

## 3. Daftar Fitur & Rute

### A. Dashboard & Direktori Anggota
| Fitur | Metode & Rute | Nama Rute | Fungsi |
| :--- | :--- | :--- | :--- |
| **Dashboard Pembina** | `GET /pembina` | `pembina.dashboard` | Ringkasan anggota, sesi pertemuan, dan akses cepat modul pembina. |
| **Direktori Anggota** | `GET /pembina/anggota` | `pembina.anggota.index` | Tabel seluruh murid binaan lengkap dengan rekap kehadiran (Hadir, Izin/Sakit/Alpa, Total Pertemuan), nilai, pencarian instan, dan badge peringatan dini kehadiran kritis (`< 75%`). |
| **Ekspor Anggota** | `GET /pembina/anggota/export` | `pembina.anggota.export` | Mengunduh data direktori anggota binaan ke format Excel. |

### B. Panel Eskul Binaan (4 Tab Terpadu)
| Fitur | Metode & Rute | Nama Rute | Fungsi |
| :--- | :--- | :--- | :--- |
| **Daftar Eskul Saya** | `GET /pembina/eskul` | `pembina.eskul.index` | Daftar ekstrakurikuler yang dibina oleh akun login. |
| **Detail Eskul (4 Tab)** | `GET /pembina/eskul/{eskul}` | `pembina.eskul.show` | Antarmuka 4 tab (`anggota`, `presensi`, `nilai`, `jadwal`) yang tersinkronisasi dengan query `?tab=` dan sidebar, serta mendukung penelusuran arsip tahun ajaran lampau (*read-only*). |
| **Ekspor Anggota Eskul** | `GET /pembina/eskul/{eskul}/export` | `pembina.eskul.export` | Mengunduh daftar anggota dari eskul tertentu. |
| **Tambah Anggota Manual** | `POST /pembina/eskul/{eskul}/anggota` | `pembina.anggota.store` | Memasukkan siswa yang belum memilih eskul melalui modal checklist dengan filter rombel dan pencarian nama/NIS. |
| **Keluarkan Anggota** | `DELETE /pembina/eskul/{eskul}/anggota/{registration}` | `pembina.anggota.destroy` | Mengeluarkan anggota dari eskul (dilindungi pengecekan riwayat) sekaligus memulihkan token login siswa (`login_token_revoked_at = null`) agar siswa bisa memilih eskul lain. |

### C. Sesi Pertemuan, Presensi & Pemindai Lapangan
| Fitur | Metode & Rute | Nama Rute | Fungsi |
| :--- | :--- | :--- | :--- |
| **Daftar & Detail Sesi** | `GET /pembina/sesi`, `GET /pembina/sesi/{pertemuan}` | `pembina.sesi.index`, `pembina.sesi.show` | Manajemen sesi latihan harian (rute `/pembina/presensi` dialihkan ke `/pembina/sesi`). |
| **Buat / Hapus Pertemuan** | `POST /pembina/eskul/{eskul}/pertemuan`, `DELETE /pembina/pertemuan/{pertemuan}` | `pembina.pertemuan.store`, `pembina.pertemuan.destroy` | Menambah atau menghapus sesi pertemuan latihan. |
| **Simpan & Kunci Presensi** | `POST /pembina/eskul/{eskul}/kehadiran`, `POST /pembina/eskul/{eskul}/kehadiran/lock` | `pembina.kehadiran.store`, `pembina.kehadiran.lock` | Menyimpan status kehadiran (termasuk tombol 1-klik "Tandai Semua Hadir") dan mengunci sesi pertemuan. |
| **Pemindai Presensi** | `GET/POST /pembina/eskul/{eskul}/scan` | `pembina.scan.show`, `pembina.scan.store` | Memindai barcode Code 128 / QR Code Kartu Pelajar via kamera atau input manual NIS/NISN tanpa reload halaman. |

### D. Penilaian, Jadwal, Izin & Kegiatan
| Fitur | Metode & Rute | Nama Rute | Fungsi |
| :--- | :--- | :--- | :--- |
| **Penilaian Rapor** | `GET /pembina/nilai`, `POST /pembina/eskul/{eskul}/nilai` | `pembina.nilai.index`, `pembina.nilai.store` | Input nilai (0–100) dengan preset cepat (`75, 78, 80, 85`), konversi predikat otomatis (`A, B, C, D`), simpan satuan maupun tombol **Simpan Semua Nilai** secara massal. |
| **Jadwal Latihan** | `GET /pembina/jadwal`, `POST /pembina/eskul/{eskul}/jadwals`, `PUT/DELETE /pembina/jadwals/{jadwal}` | `pembina.jadwal.index`, `pembina.jadwals.*` | Mengelola hari, jam mulai/selesai, dan lokasi latihan eskul. |
| **Persetujuan Izin** | `POST /pembina/izin/{izin}/approve`, `POST /pembina/izin/{izin}/reject` | `pembina.izin.approve`, `pembina.izin.reject` | Menyetujui atau menolak pengajuan izin tidak hadir anggota. |
| **Kegiatan Eskul** | `Resource /pembina/kegiatan` | `pembina.kegiatan.*` | CRUD dokumentasi dan agenda kegiatan ekstrakurikuler. |
| **Pengaturan** | `GET /pembina/pengaturan` | `pembina.pengaturan.index` | Pengaturan akun pembina. |

---

## 4. Mekanisme Teknis Utama

1. **Pemindai Multi-Engine & Auto-Create Sesi:** Halaman `/pembina/eskul/{eskul}/scan` mendukung pustaka `Html5-QRCode`, fallback native `BarcodeDetector`, ganti kamera depan/belakang, unggah foto kartu, getar haptic, dan audio beep. Saat barcode dipindai pada hari yang belum memiliki sesi pertemuan, sistem otomatis membuat sesi pertemuan baru dalam transaksi atomik (`DB::transaction()`).
2. **Isolasi Statistik Periode Aktif:** Penghitungan total pertemuan eskul dan persentase kehadiran pada `/pembina/anggota` dan `/pembina/eskul/{eskul}` dibatasi hanya pada rentang tanggal periode aktif sehingga tidak tercampur data tahun ajaran lampau.
3. **Prioritas Periode pada Scanner:** Pencocokan NIS pada scanner memprioritaskan data pendaftaran di periode berstatus `DIBUKA` sebelum fallback ke data registrasi lainnya.
