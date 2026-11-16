# Troubleshooting dan FAQ Error Umum

Dokumentasi solusi untuk kendala teknis dan kegagalan pengujian otomatis (CI) yang sering dialami selama praktikum PBWL.

---

## 1. Error: "PR Anda mengubah file di luar folder mahasiswa Anda"
- **Penyebab**: Terdapat modifikasi pada file di tingkat root (seperti `README.md`, `.gitignore`, file di direktori `.github/`), atau folder mahasiswa lain.
- **Solusi**: Kembalikan file di luar folder Anda ke versi branch utama:
  ```bash
  git checkout upstream/main -- <nama_file_yang_salah_edit>
  git commit -m "2504411000XX_Nama_MODULX_NamaAsprak"
  git push origin main
  ```

---

## 2. Error: "Syntax error detected in PHP files"
- **Penyebab**: Terdapat file PHP yang mengandung kesalahan sintaks (misalnya tanda titik koma hilang, salah penutupan kurung kurawal, atau penulisan tipe data yang tidak valid).
- **Solusi**: Jalankan pengecekan linter sintaks PHP di terminal lokal Anda sebelum melakukan push:
  ```bash
  php -l path/ke/file.php
  ```
  Perbaiki baris error yang ditunjukkan pada output terminal, lalu commit dan push kembali.

---

## 3. Error: "Ditemukan file yang dilarang dalam repositori"
- **Penyebab**: Terunggahnya file sensitif atau biner seperti file konfigurasi `.env`, database SQLite (`.sqlite`, `.sqlite3`, `.db`), atau arsip (`.zip`, `.rar`).
- **Solusi**: Hapus file tersebut dari riwayat Git lokal tanpa menghapus file fisik di perangkat Anda:
  ```bash
  git rm --cached <nama_file_terlarang>
  git commit -m "2504411000XX_Nama_MODULX_NamaAsprak"
  git push origin main
  ```
  Pastikan file konfigurasi lokal hanya merujuk pada `.env.example`.

---

## 4. Error: Persyaratan Versi PHP Laravel 13
- Laravel 13 mewajibkan minimal **PHP 8.3**.
- Periksa versi PHP lokal Anda:
  ```bash
  php -v
  ```
  Jika versi lokal masih PHP 8.1 atau 8.2, perbarui instalasi PHP lokal Anda atau gunakan binary PHP 8.3/8.4 pada konfigurasi web server lokal.